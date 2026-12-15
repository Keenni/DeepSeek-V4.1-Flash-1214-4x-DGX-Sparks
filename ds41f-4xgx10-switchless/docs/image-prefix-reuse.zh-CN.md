# 带图会话的前缀复用（dsfront）

**状态：** 已修复，改动在 `frontend/src/session.rs` 与 `frontend/src/server.rs`（2026-12-15）。

## 来龙去脉

### 现象

DeepSeek-V4.1-Flash-1214 的新原生后端（dsgb10/dsgx10，4× DGX Spark switchless 环）上线后
文本会话性能非常好，prefix cache 命中率 99.9%（TTFT 0.15–0.3 s）。但只要会话里出现过一张图片，
之后每一轮的 OpenAI `usage` 里 `cached_tokens` 都是 0，TTFT 从 0.2 s 暴涨到约 40 秒。

典型数字（335k tokens 的会话，历史里带一张 947 行的截图）：

| 步骤 | prompt tokens | cached tokens | TTFT |
|---|---:|---:|---:|
| 图片出现前的文本轮 | 334 151 | 333 598 | 0.248 s |
| 第一轮带图 | 334 772 | **0** | **40.059 s** |
| 后续每一轮带图 | 335 381 / 335 984 / 338 986 | **0** | ~39–44 s |

### 证据

dgx03 上 dsfront 的 `front.log`：

```
# 文本轮：同一 session 原地续写，命中 333 598
req 2303 plan: session 1884596637532396 in place: it shares 1123636 of 1125530 bytes, 333598 ids in common
req 2303 session 1884596637532396: prompt 334151 (cached 333598), completion 47, tool_calls; ttft 0.248 s

# 下一轮带截图（947 image rows）
req 2301 images: 1 (947 rows), encoder 655 ms; prompt 334772 ids; session 9717203485552920895 (not kept)
req 2301 session 9717203485552920895: prompt 334772 (cached 0), completion 285, tool_calls; ttft 40.059 s
```

session id 是 `(1 << 63) | random`，日志明确写着 `(not kept)`，`cached` 恒为 0；之后每轮
（req 2304/2308/2311…）同样如此，因为会话历史里那张图一直在。

### 根因

`frontend/src/server.rs` 的 `start_images()` 绕过了 session 表：

```rust
let session_id = (1u64 << 63) | u64::from_str_radix(&app.random_hex(15), 16).unwrap_or(1);
// Submit { session_id, base_session_id: 0, flags: FLAG_IMAGES | ..., prefix_hint: 0 }
// 没有 FLAG_KEEP：请求结束 engine 就释放该 session
```

上游 `docs/vision.md` 把这写成 v1 限制：*"an image request gets a session of its own that is not
kept and never enters the text session table … (and image turns are not prefix-cached; v1)"*。

engine 侧其实已经支持按 token-id 前缀续写：`Session::hist` 存的是 prompt ids（图片 span 是
一串 `IMAGE_TOKEN_ID`），`lcp(src->hist, prompt)` 能跨过图片；从图片之后的位置重启也不需要
重新注入图片 rows。只是前端从未请求保留 session，也从未匹配它。

另一个细节：图片 prompt 的 text 并不对应它的 ids（一个 `<|deepseek_image|>` 占位符会展开成
`rows` 个 image token），所以不能直接复用按文本匹配的 `SessionTable::plan`——它会把共享字节
换算成错误的 token 数。

### 修复

只改前端，engine 不动：

- `frontend/src/session.rs`
  - `Session` 增加 `prompt_ids_len`（图片 session 的 prompt token 数；文本 session 为 0）。
  - 新增 `SessionTable::plan_image(ids)`：按最长公共 **token-id** 前缀匹配。图片 session
    （`text`/`ends` 为空、`prompt_ids_len > 0`）在共享 ids 到达其 prompt 时原地续写
    （`common + PROMPT_SLACK >= prompt_ids_len`）；文本 session 只作为 fork 的 base，不被接管，
    这样文本请求仍能匹配它。阈值同 `MIN_SHARED`（64 个 id 或 64 个共享文本字节）。
  - 新增 `SessionTable::finish_image(session_id, prompt_ids, generated)`：存 `ids = prompt_ids
    + generated`、`prompt_ids_len = prompt_ids.len()`，`text`/`ends` 保持为空。文本匹配器会跳过
    它（text 为空），`plan_image` 按 ids 匹配它。
  - `load()` 支持加载 `text` 为空、ids 非空的图片 session（`prompt_ids_len = ids.len()`），
    所以 dsfront 重启后图片会话也能续（SIGTERM 保存 `front.table`，启动时加载）。
- `frontend/src/server.rs`
  - `start_images()` 调 `plan_image(ids)`，释放被淘汰 session，用 `PlanGuard` 保护（与文本轮
    一致），提交时带 `FLAG_KEEP`，`session_id` / `base_session_id` / `prefix_hint` 来自 plan；
    日志改为 `plan: …`。
  - `Gen` 增加 `image: bool`；`Gen::finish_session()` 按类型调用 `finish_image()` / `finish()`，
    `DONE` 与客户端断开（Drop）两处都走它。

### 实测验证（dgx03 线上 TP4，同一张 947 行截图，max_tokens=16，temperature=0）

同一图片连续 3 轮：

| 请求 | prompt tokens | cached tokens | TTFT / 总耗时 |
|---|---:|---:|---:|
| 第 1 轮（首次带图，冷） | 960 | 0 | 0.27 s（encoder 0.57 s） |
| 第 2 轮（同图，追加消息） | 973 | 966 | 0.105 s |
| 第 3 轮（同图，追加消息） | 993 | 980 | 0.240 s |

文本会话后插入图片：

| 请求 | prompt tokens | cached tokens | TTFT |
|---|---:|---:|---:|
| 文本第 1 轮（3 010 tokens） | 3 010 | 0 | 0.417 s |
| 插入图片（fork 自文本 session） | 3 978 | 3 022 | 0.282 s |
| 下一轮（原地续写） | 4 007 | 4 001 | 0.176 s |

dsfront 重启（SIGTERM → supervisor 拉起，加载 305 个 session）后同一图片会话仍原地续写：
prompt 975，cached 968，TTFT 0.173 s。

单元测试：`frontend/` 下 `cargo test --release`，68 + 2 个测试全过（含新增的
`image_sessions_match_by_ids_and_keep_text_sessions` 与
`an_image_session_survives_a_save_and_load`）。

### 补充修复：图片轮之后的文本轮（`plan_ids`）

`ENCODING=1214` 下所有文本请求走 `SessionTable::plan_ids()`（按 token-id 匹配），不是 `plan()`。
`plan_ids()` 原来用 `ends` 把共享前缀换算成文本字节数，并以 `shared_bytes >= MIN_SHARED` 过滤。
图片 session 没有 text/ends，`shared_bytes` 恒为 0：图片轮之后的文本轮到来时，图片 session 的
`common`（token-id 公共前缀）最大被选为 top，却又在 `best` 过滤时被丢掉，于是整条请求退回冷
prefill（`cached 0`，350k tokens 约 40 秒）。只修 `plan_image` 覆盖不到这条路径。

`plan_ids()` 已一并修复：`MIN_SHARED` 过滤同时接受 `common >= MIN_SHARED`（按 id 数）；in-place
判定对图片 session（`ends` 为空）改用 `common + PROMPT_SLACK >= prompt_ids_len`。线上实测：
文本 A（3 010 tokens）→ 带图 B（3 978，cached 3 072）→ 图片轮之后的文本 C（3 036，**cached 3 010**）
→ 带图 D（4 007，cached 4 006）。单元测试 `plan_ids_matches_an_image_session_by_its_common_ids`。

### 部署

```bash
cd ds41f-4xgx10-switchless/frontend
cargo build --release -j4
# dsgb10 服务布局（rank 0）：
cp target/release/dsfront /root/dsgb10/service/bin/dsfront.new
mv -f /root/dsgb10/service/bin/dsfront.new /root/dsgb10/service/bin/dsfront
kill -TERM "$(cat /root/dsgb10/service/run/front.pid)"   # supervisor 自动拉起 dsfront，engine 不重启
```

SIGTERM 会保存 `run/front.table`，新 dsfront 启动时加载。回滚：恢复旧二进制（或 `git revert`
后重新编译替换 dsfront）。

### 遗留 / 后续

- 每轮仍会重新编码 prompt 里的所有图片（约 0.5 s/张）并把 spans/rows 发给 engine；本修复消除的是
  全量 prefill，不是编码开销。按图片 hash 缓存 encoder 输出可另做。
- 修复前创建的会话表里没有图片 session；升级后第一次带图会 fork 自文本 session（复用文本前缀），
  之后原地续写。
- `input_image`（Responses API）与音频仍不支持，与之前一致。
