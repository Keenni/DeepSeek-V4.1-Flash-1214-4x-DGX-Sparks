# Image-turn prefix reuse (dsfront)

**Status:** fixed in `frontend/src/session.rs` and `frontend/src/server.rs` (2026-12-15).

## Summary

Before this fix, any chat-completions request that carried an image was given a fresh random
session id, sent without `FLAG_KEEP`, and never entered `SessionTable`. The engine therefore
prefilled the whole prompt on every image turn (`cached 0`). In an agent loop whose history keeps
one image (the usual case: a screenshot read early in a conversation stays in the transcript), every
subsequent turn carried that image and re-prefilled the entire context.

Measured on a 4× DGX Spark ring (TP4) serving `DeepSeek-V4.1-Flash-1214`: a 335k-token session
with one 947-row screenshot went from ~0.2 s TTFT to **~40 s TTFT on every turn**, with
`cached_tokens = 0` in the OpenAI `usage`. Text-only requests on the same server kept 99.9 % cache
hits.

## Evidence

`front.log` of dsfront (rank 0):

```
# text turn, same server, in place, cache hit
req 2303 plan: session 1884596637532396 in place: it shares 1123636 of 1125530 bytes, 333598 ids in common
req 2303 session 1884596637532396: prompt 334151 (cached 333598), completion 47, tool_calls; ttft 0.248 s

# the next turn carries the screenshot (947 image rows)
req 2301 images: 1 (947 rows), encoder 655 ms; prompt 334772 ids; session 9717203485552920895 (not kept)
req 2301 session 9717203485552920895: prompt 334772 (cached 0), completion 285, tool_calls; ttft 40.059 s
```

The session id was `(1 << 63) | random` and the log line said `(not kept)`; `cached` was always 0.
The same pattern repeated for every later turn (req 2304, 2308, 2311, …), because the conversation
history kept the image.

## Root cause

`start_images()` in `frontend/src/server.rs` bypassed the session table:

```rust
let session_id = (1u64 << 63) | u64::from_str_radix(&app.random_hex(15), 16).unwrap_or(1);
// Submit { session_id, base_session_id: 0, flags: FLAG_IMAGES | ..., prefix_hint: 0 }
// no FLAG_KEEP -> the engine frees the session when the request ends
```

`docs/vision.md` documented this as a v1 limitation: *"an image request gets a session of its own
that is not kept and never enters the text session table … (and image turns are not prefix-cached;
v1)"*. The engine side already supported continuing a session by token-id prefix:
`Session::hist` stores the prompt ids (image spans are runs of `IMAGE_TOKEN_ID`), `lcp(src->hist,
prompt)` can cross them, and a restart after the image does not need to re-inject its rows. Only the
front-end never asked for the session to be kept or matched.

An image prompt's text does not spell its ids (one `<|deepseek_image|>` placeholder expands to a
span of `rows` image tokens), so the text-based matcher (`SessionTable::plan`) cannot be used
directly: it would map shared bytes to token counts incorrectly for image sessions.

## Fix

Front-end only; the engine is unchanged.

- `frontend/src/session.rs`
  - `Session` gains `prompt_ids_len` (the prompt length in ids for an image session; 0 for a text
    session).
  - `SessionTable::plan_image(ids)`: matches sessions by longest shared **token-id** prefix. An
    image session (empty `text`/`ends`, `prompt_ids_len > 0`) is continued in place when the shared
    ids reach its prompt (`common + PROMPT_SLACK >= prompt_ids_len`); a text session is only
    forked from (`base_session_id`), never taken over, so its text stays usable by text requests.
    Matching uses the same `MIN_SHARED` threshold (64 ids or 64 shared text bytes).
  - `SessionTable::finish_image(session_id, prompt_ids, generated)`: stores `ids = prompt_ids +
    generated`, `prompt_ids_len = prompt_ids.len()`, and keeps `text`/`ends` empty. The text matcher
    skips these sessions (empty text) and `plan_image` matches them by ids.
  - `load()` accepts a saved session with empty text and non-empty ids as an image session
    (`prompt_ids_len = ids.len()`), so image sessions survive a dsfront restart (the session table
    is saved on SIGTERM and loaded on start).
- `frontend/src/server.rs`
  - `start_images()` calls `plan_image(ids)`, releases evicted sessions, wraps the plan in a
    `PlanGuard` (same as text turns), sends `FLAG_KEEP` and `session_id` / `base_session_id` /
    `prefix_hint` from the plan. Its log line now prints `plan: …` like a text turn.
  - `Gen` gains `image: bool`; `Gen::finish_session()` calls `finish_image()` for image requests
    and `finish()` for text requests (both on `DONE` and on client disconnect / drop).

## Verification

All on the live TP4 (dgx03, 4× DGX Spark ring) with `deepseek-v4.1-flash-1214-heretic`,
`max_tokens = 16`, temperature 0, the same 947-row screenshot:

| request | prompt tokens | cached tokens | TTFT / wall |
|---|---:|---:|---:|
| round 1 (first image turn, cold) | 960 | 0 | 0.27 s (encoder 0.57 s) |
| round 2 (same image, one more message) | 973 | 966 | 0.105 s |
| round 3 (same image, one more message) | 993 | 980 | 0.240 s |

Text conversation followed by an image turn:

| request | prompt tokens | cached tokens | TTFT |
|---|---:|---:|---:|
| text round 1 (3 010 tokens) | 3 010 | 0 | 0.417 s |
| image inserted (fork of the text session) | 3 978 | 3 022 | 0.282 s |
| next image turn (in place) | 4 007 | 4 001 | 0.176 s |

Restart of dsfront (SIGTERM → supervisor restarts it, session table reloaded with 305 sessions)
then the same image conversation continued in place: prompt 975, cached 968, TTFT 0.173 s.

Unit tests: `cargo test --release` in `frontend/` — 68 + 2 tests pass, including new
`image_sessions_match_by_ids_and_keep_text_sessions` and `an_image_session_survives_a_save_and_load`.

## Follow-up: text turns after image turns (`plan_ids`)

With `ENCODING=1214`, every text request takes `SessionTable::plan_ids()` (the token-id matcher),
not `plan()`. `plan_ids()` measured the shared prefix in *text bytes* via `ends` and filtered on
`shared_bytes >= MIN_SHARED`. An image session has no text/ends, so `shared_bytes` was 0: when a
text turn arrived after an image turn, the image session won `common` (largest token-id prefix) but
was then filtered out, and the request fell back to a cold prefill (`cached 0`, ~40 s for 350k
tokens). `plan_image` alone did not cover this path.

Fixed in `plan_ids()` too: the `MIN_SHARED` filter accepts `common >= MIN_SHARED` (ids) as well as
`shared_bytes`, and the in-place test uses `common + PROMPT_SLACK >= prompt_ids_len` for an image
session (empty `ends`). Verified on the live ring: text A (3 010 tokens) -> image B (3 978,
cached 3 072) -> text C after the image (3 036, **cached 3 010**) -> image D (4 007, cached 4 006).
Unit test `plan_ids_matches_an_image_session_by_its_common_ids`.

## Deploying

```bash
cd ds41f-4xgx10-switchless/frontend
cargo build --release -j4
# in the dsgb10 service layout (rank 0):
cp target/release/dsfront /root/dsgb10/service/bin/dsfront.new
mv -f /root/dsgb10/service/bin/dsfront.new /root/dsgb10/service/bin/dsfront
kill -TERM "$(cat /root/dsgb10/service/run/front.pid)"   # supervisor restarts dsfront; engine stays up
```

SIGTERM saves `run/front.table`; the new dsfront loads it on start. The engine is not restarted.
Rollback: restore the previous binary (or `git revert` this change, rebuild and replace dsfront).

## Limitations / follow-ups

- Every image turn still re-encodes all images in the prompt through the vision encoder (about
  0.5 s per image) and sends all spans/rows to the engine; the fix removes the full-prompt prefill,
  not the encoder work. Caching encoder output by image hash would be a separate improvement.
- A session created before this fix has no image session in the table; the first image turn after
  the upgrade forks from its text session (reusing the text prefix), and later turns continue in
  place.
- `input_image` (Responses API) and audio parts remain refused, as before.
