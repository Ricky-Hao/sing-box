# URLTest 选择并发修复

URLTest 把 TCP 和 UDP 选择作为一对原子发布。`Selected`、`References`、`DialContext`、`ListenPacket` 和选择更新读取同一次发布的状态，网络 I/O 无需持有选择锁。保留三项原有回归，涵盖请求入口、并发更新和阻塞拨号，并在并发用例中检查引用来自同一次发布。

v1.14.7 包含 `37fffa325b157cd8b97880970bd0187cfe932346`，为 TCP 和 UDP 分别加上原子读写。原版在并发更新时可能报告混合的 TCP/UDP 引用，本组沿用上游的原子类型并合并发布。补丁可独立应用。[上游提交](https://github.com/SagerNet/sing-box/commit/37fffa325b157cd8b97880970bd0187cfe932346)

来源：旧 fork `678d3c3bdf163ad33209f990d79348a334c586b0` 相对 `c005f35300ce76427dc285481ec5695f5b179cd2` 的净差异；历史 `194182bfe64ca14b29cc8b3a047ef60ac7f0c0c5` 中的 URLTest 锁和回归部分。所有上游合并修正包含在最终源 SHA，不另保留历史修正层。

本组涉及 `protocol/group/urltest.go` 的选择快照、`urltest_race_test.go`，以及 `fallback_test.go` 中的通用 outbound manager 夹具、`fallback_race_test.go` 中的通用 race outbound 夹具。Fallback 的业务测试由 Fallback 组补齐。精确范围见 manifest。

```sh
python3 tools/patchset.py generate --target .work/urltest-lock --source .work/application --only urltest-concurrency-fix
python3 tools/patchset.py test --target .work/urltest-lock --only urltest-concurrency-fix --tier all
```

契约用 `go test -race -run ^TestURLTestSelection ./protocol/group` 实际运行原回归；不把编译当作并发证据。限制：仅修复选择状态，不改变探测策略。

替代条件：新固定 base 的选择状态同步和不跨网络 I/O 的语义等价，原回归通过；记录完整替代 SHA、祖先关系和检查结果。Fallback 仍需的夹具要保留其明确归属，不因锁上游化而丢失有效测试。

本组交付可独立应用/验证/淘汰的修复，夹具是完成原测试所需部分；不按层、文件或历史提交拆组。历史修正并回本组，共享文件按 hunk 单一责任，真实依赖，源码修改按准确前序 tree 回写 patch。
