# Claude API 中转站怎么选：避坑清单 + 自测脚本（2026）

国内直接用 Anthropic 官方 API，要过支付、KYC、封号三关，所以很多人用中转站。中转站的问题是水很深：便宜的可能掺了别的模型，看着便宜的可能在缓存和 token 计数上多收，有的站用两个月就跑路了。

这个仓库不推荐具体站点，只干两件事：

1. 一份**选站清单**，列出充值前该看哪几项；
2. 一个**自测脚本** [`check_relay.py`](check_relay.py)，拿到任何一个站的 Key，几分钟测出首字延迟、token 计数和缓存是否真的生效。

## 一、充值前看这 6 项

**1. 模型是不是真的**

低价站常见的做法：用户请求 Opus，后端转给便宜模型或国产模型。只问模型「你是谁」没用，模型自报身份可以被 system prompt 改掉。比较靠谱的办法：

- 同一段固定文本，同一个 Claude 模型算出的 `usage.input_tokens` 是固定的。有些渠道转发时会附带少量标识，多出几十个 token 不一定有问题；但差出几百上千，或者和别的站差距悬殊，就要怀疑后面换了模型或被塞了大段 system prompt。脚本里的「计数测试」就是测这个。
- 拿你手上真实的难任务（大仓库重构、长链路 debug）跑一遍，对比官方渠道或你信得过的渠道。体感差距通常一两次就能看出来。

**2. 缓存有没有真的生效、按什么价格算**

Claude Code 这类工具每轮都带大段上下文，缓存命中率决定了你实际花多少钱。要看两点：

- 第二次发相同前缀，返回里 `cache_read_input_tokens` 是否大于 0。有的站根本没开缓存，全按原价输入算。
- 缓存读取的单价是不是按官方比例。官方价目表里缓存读远低于普通输入；有的站把缓存读按输入的 15%、30% 收，账面单价低，实际更贵。

**3. 账单能不能逐条查**

至少要能看到每次请求的模型、输入/输出/缓存 token 和扣费。只给一个总余额的站，哪天账单异常你也查不出原因。

**4. 速度**

看首字延迟（TTFT）和输出速度，晚高峰（20:00–23:00）再测一次。脚本会打印这两个数。

**5. 稳定性和跑路风险**

运营时间、有没有公开的状态页或用户群、出故障时有没有公告。不管哪家，**用多少充多少，不要大额预充**。

**6. 价格要算全**

对比时用「人民币/百万 token」，把输入、输出、缓存读、缓存写都算上。只看「几折」不够，因为各家折扣的基准不一样。

---

## 二、自测脚本

只依赖 Python 3 标准库，不用装任何包。

```bash
export RELAY_KEY=你的key
python3 check_relay.py --base-url https://某站域名 --model claude-sonnet-5-5
```

会跑三项：

| 测试 | 看什么 | 正常表现 |
|---|---|---|
| 流式延迟 | 首字延迟、总耗时、输出 token/s | 首字 1–3 秒内，晚高峰别差太多 |
| 计数 | 固定文本的 `input_tokens` | 同一模型、同一文本，各站应基本一致；把结果贴到 Issue 里可以横向对比 |
| 缓存 | 连发两次相同长前缀，第二次的 `cache_read_input_tokens` | 第二次大于 0 |

脚本每项测试都会真实扣费，一次全跑完大概几分钱到几毛钱（取决于模型）。

---

## 文档目录

- [Claude Code 接入自定义网关 / Base URL](docs/claude-code-gateway.md)：环境变量与设置文件配置、VS Code / CI 适配、`curl` 验证及 401/403/429/529/400 排查
- [Prompt Caching 原理与命中排查](docs/prompt-caching.md)：缓存匹配规则、官方费率、最小长度阈值及不命中排查
- [Claude API Token 计数与上下文预算指南](docs/token-counting.md)：`/v1/messages/count_tokens` 免费预计算、新旧分词器差异、工具/图片/PDF/思考块开销及上下文窗口限制
- [Claude 模型选型与 Effort 调优指南](docs/model-selection.md)：Haiku / Sonnet / Opus / Fable 5.x 规格与单任务成本对比、`effort` 调优、多模型编排及 Claude Code 配置
- [Claude Code 省钱设置与上下文控制指南](docs/claude-code-saving-tips.md)：会话清理与压缩、缓存 TTL 控制、`Read` 屏蔽规则与 Hook 日志截断、`effort` 调优及子代理分流配置
- [Claude API 模型核验指南：能验证什么、不能验证什么](docs/api-authenticity.md)：响应体 `model` 字段、HTTP 响应头、`thinking`/`tool_choice` 400 边界探测、分词器校准与 `signature` 校验边界
- [Claude Code 记忆机制与 CLAUDE.md 指南](docs/claude-code-memory.md)：4 层作用域加载顺序、`.claude/rules/` 按路径规则、`AGENTS.md` 共存配置、Auto Memory 与排障命令
- [Claude Code Hooks 实战指南](docs/claude-code-hooks.md)：34 个生命周期事件、5 种处理器类型、退出码 0/1/2 与 JSON 输出规则、`if` 过滤、异步测试及排障命令
- [Claude Code 权限模式与细粒度规则指南](docs/claude-code-permissions.md)：6 种权限模式对比与启动优先级、`deny`/`ask`/`allow` 规则语法与路径锚点、配置模板及 5 个隐形坑排查
- [Claude Code Subagents 实战指南](docs/claude-code-subagents.md)：内置子代理差异、5 层作用域优先级、模型路由 40 倍降本配置、实战模板及 5 个高频配置坑排查
- [Claude Code 接入 MCP 实战指南](docs/claude-code-mcp.md)：4 种传输协议接入、3 层作用域与凭据安全机制、Tool Search 按需加载与网关兼容、超时/输出限制及 6 个配置坑排查
- [Claude Code Skills 实战指南](docs/claude-code-skills.md)：7 层加载作用域与同名优先级、Frontmatter 触发控制、参数替换与动态注入、`context: fork` 隔离、预算截断及 6 个配置坑排查
- [Claude Code 无头模式与自动化脚本实战指南](docs/claude-code-headless.md)：`claude -p` 与 `--bare` 隔离、`--json-schema` 与 `stream-json` 解析、无人值守权限与预算上限、多用户缓存优化及 CI 排障
- [Claude Code 并行会话与 Git Worktree 隔离实战指南](docs/claude-code-worktrees.md)：`--worktree` 启动与清理、4 类隔离检查边界、`.worktreeinclude` 拷贝、`isolation: worktree` 子代理、非 Git `WorktreeCreate` Hook 及高频报错排查
- [Claude Code Bash 沙箱隔离实战指南](docs/claude-code-sandboxing.md)：权限与 OS 沙箱执行顺序、两类模式与探针自检、文件/网络/凭据保护、`excludedCommands` 边界及高频报错排查
- [Claude Code 会话恢复、分支与 Checkpoint 回溯实战指南](docs/claude-code-sessions.md)：`--continue`/`--resume`/`--from-pr`、重传参数与权限模式边界、`/branch` 分叉、`/rewind` 撤销能力边界及 JSONL 导出与清理
- [Claude Code 自定义状态栏实战指南](docs/claude-code-statusline.md)：`statusLine` 配置与 300ms 防抖机制、`prompt_cache`/上下文/费用 JSON 字段、Bash/Python 缓存脚本及空白排查
- [Claude Code 大型代码库与 Monorepo 实战指南](docs/claude-code-large-codebases.md)：目录启动边界与分层 `CLAUDE.md`/`claudeMdExcludes`、`Read` 拒绝规则与 LSP 代码智能、稀疏 Worktree、`--add-dir` 与子目录 Skills 组合配置
- [Claude Code 配置诊断、性能排障与常见报错实战指南](docs/claude-code-troubleshooting.md)：`/doctor`/`/context` 等内置诊断、`--safe-mode` 与 `CLAUDE_CONFIG_DIR` 二分隔离、2.5GB 内存与自动压缩循环排查、重试与网关超时调优及高频 400/5xx 报错速查
- [Claude Code 网关协议兼容与企业网络配置指南](docs/claude-code-gateway-protocol.md)：多厂商端点与请求/响应头透传契约、归因块与缓存兼容、beta 字段配对与降级开关、流式四大看门狗超时、代理/CA/mTLS 及 `/v1/models` 发现排查
- [Claude Code OpenTelemetry 监控、指标事件与审计实战指南](docs/claude-code-monitoring.md)：OTLP/Prometheus 接入与分流、8 大指标与 GenAI Token 口径换算、核心事件关联、Traces Beta 与网关 `traceparent` 透传、`modelPricing` 合同费率及隐私与排障清单
- [Claude API 批处理（Message Batches API）实战指南](docs/batch-processing.md)：50% 折扣与 Prompt Caching 叠加计费、独立限流与免 Ramp Limit、完整生命周期 `curl`/Python 模板、300K 扩展输出（Beta）及 6 个常见坑排查

---

## 三、官方价格参考

对比各渠道价格时，先换算成和官方价的比例，再看缓存。以下为 Anthropic 官方价（美元 / 百万 token，核对于 2026-12-19）：

| 模型 | 输入 | 5 分钟缓存写 | 1 小时缓存写 | 缓存读 | 输出 |
|---|---|---|---|---|---|
| Claude Fable 5.2 | 8 | 10 | 16 | 0.20（0.025 倍） | 40 |
| Claude Opus 5.5 | 4 | 5 | 8 | 0.20（0.05 倍） | 20 |
| Claude Sonnet 5.5 | 2 | 2.50 | 4 | 0.10（0.05 倍） | 10 |
| Claude Haiku 5.5（≤10 万 token） | 0.10 | 0.125 | 0.20 | 0.01 | 0.50 |

规律：5 分钟缓存写 = 输入 × 1.25，1 小时缓存写 = 输入 × 2；缓存读大多数模型是输入 × 0.1，上表几款新模型更低。某个渠道的缓存读折算下来明显高于这个比例，就是在缓存上多收了。

缓存最小长度：Fable 5.2 / Opus 5.5 / Sonnet 5.5 / Haiku 5.5 等新模型 512 token，Opus 4.8 / Sonnet 5 / Sonnet 4.6 为 1024，Opus 4.7 为 2048，Opus 4.6 / Haiku 4.5 为 4096。低于最小长度不会缓存，也不报错。

来源：[Pricing](https://platform.claude.com/docs/en/about-claude/pricing)、[Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)。价格以官方页面为准。

---

## 四、贡献

欢迎提 Issue：

- 贴出你用脚本测到的结果（注明测试日期、模型，**不要贴 Key**，站点名可写可不写）；
- 指出清单里不准确的地方，或补充新的坑。

## 更新记录

- 2026-12-19：新增 `docs/batch-processing.md` Claude API 批处理（Message Batches API）实战指南；核对官方价格与缓存最小长度无变动
- 2026-12-18：新增 `docs/claude-code-monitoring.md` Claude Code OpenTelemetry 监控、指标事件与审计实战指南；核对官方价格与缓存最小长度无变动
- 2026-12-17：新增 `docs/claude-code-gateway-protocol.md` Claude Code 网关协议兼容与企业网络配置指南；核对官方价格与缓存最小长度无变动
- 2026-12-16：新增 `docs/claude-code-troubleshooting.md` Claude Code 配置诊断、性能排障与常见报错实战指南；核对官方价格与缓存最小长度无变动
- 2026-12-15：新增 `docs/claude-code-large-codebases.md` Claude Code 大型代码库与 Monorepo 实战指南；核对官方价格与缓存最小长度无变动
- 2026-12-14：新增 `docs/claude-code-statusline.md` Claude Code 自定义状态栏实战指南；核对官方价格与缓存最小长度无变动
- 2026-12-13：新增 `docs/claude-code-sessions.md` Claude Code 会话恢复、分支与 Checkpoint 回溯实战指南；核对官方价格与缓存最小长度无变动
- 2026-12-12：新增 `docs/claude-code-sandboxing.md` Claude Code Bash 沙箱隔离实战指南；核对官方价格与缓存最小长度无变动
- 2026-12-10：新增 `docs/claude-code-worktrees.md` Claude Code 并行会话与 Git Worktree 隔离实战指南；核对官方价格与缓存最小长度无变动
- 2026-12-08：新增 `docs/claude-code-headless.md` Claude Code 无头模式与自动化脚本实战指南；核对官方价格与缓存最小长度无变动
- 2026-12-07：新增 `docs/claude-code-skills.md` Claude Code Skills 实战指南；核对官方价格与缓存最小长度无变动
- 2026-12-06：新增 `docs/claude-code-mcp.md` Claude Code 接入 MCP 实战指南；核对官方价格与缓存最小长度无变动
- 2026-12-04：新增 `docs/claude-code-subagents.md` Claude Code Subagents 实战指南；核对官方价格与缓存最小长度无变动
- 2026-12-03：新增 `docs/claude-code-permissions.md` Claude Code 权限模式与细粒度规则指南；核对官方价格与缓存最小长度无变动
- 2026-12-02：新增 `docs/claude-code-hooks.md` Claude Code Hooks 实战指南；核对官方价格与缓存最小长度无变动
- 2026-12-01：新增 `docs/claude-code-memory.md` Claude Code 记忆机制与 CLAUDE.md 指南；核对官方价格与缓存最小长度无变动
- 2026-11-30：新增 `docs/api-authenticity.md` Claude API 模型核验指南；核对官方价格与缓存最小长度无变动
- 2026-11-29：新增 `docs/claude-code-saving-tips.md` Claude Code 省钱设置与上下文控制指南；核对官方价格与缓存最小长度无变动
- 2026-11-28：新增 `docs/model-selection.md` 模型选型与 Effort 调优指南；核对官方价格与缓存最小长度无变动
- 2026-11-27：新增 `docs/token-counting.md` Token 计数与上下文预算指南；核对官方价格与缓存最小长度无变动
- 2026-11-26：新增 `docs/claude-code-gateway.md` Claude Code 自定义网关配置与报错排查文档；核对官方价格与缓存最小长度无变动
- 2026-11-25：新增 `docs/prompt-caching.md` 缓存机制与排查文档
- 2026-11-25：初版
