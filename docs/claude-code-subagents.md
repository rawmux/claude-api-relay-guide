# Claude Code Subagents 实战指南：上下文隔离、模型路由与常见配置坑

在主会话中直接让 Claude 跑全量测试、排查长日志或大范围检索代码，会把大量过程输出和无关文件留在主上下文里，既挤占上下文窗口，又拉高后续每轮对话的输入费用。Claude Code 的 **Subagents（子代理）** 机制把这类高噪音、可独立交付的子任务拆到隔离上下文中执行，主会话只接收提炼后的最终结果，同时支持为不同子代理单独指定更便宜或更合适的模型。

本文依据 Claude Code 官方 Subagents 与 Anthropic 官方 Pricing 文档编写（内容、版本号与价格核对于 **2026 年 12 月**），整理内置子代理行为、5 层作用域优先级、模型路由降本策略、可直接复制的实战配置模板以及高频配置坑排查。

---

## 一、内置子代理与 5 层配置作用域

### 1. 内置子代理与启动加载差异

Claude Code 在交互会话中默认注册了多个内置子代理，按需自动委派，且继承主会话的权限规则：

| 子代理 | 默认模型 | 工具集差异 | 启动时是否加载 `CLAUDE.md` 与 Git 状态 | 适用场景 |
|---|---|---|---|---|
| `Explore` | 跟随主会话（主会话为 Fable 时：直连/订阅/`ANTHROPIC_BASE_URL` 网关切为 `opus` 别名对应模型；云厂商/Apps 网关保持 Fable） | 含 `Bash` 与 MCP，排除 `Edit`、`Write`、`NotebookEdit` | **不加载** `CLAUDE.md` 与 Git 状态快照 | 只读代码搜索、目录发现（支持 `quick` / `medium` / `very thorough` 三档深度） |
| `Plan` | 继承主会话（单独设 `CLAUDE_CODE_SUBAGENT_MODEL` 不影响它） | 含 `Bash` 与 MCP，排除 `Edit`、`Write`、`NotebookEdit` | **不加载** `CLAUDE.md` 与 Git 状态快照 | `plan` 模式下隔离调研上下文 |
| `General-purpose` | 继承主会话（按模型优先级） | 具备子代理可用的全部工具 | 加载全部层级 `CLAUDE.md` 与 Git 状态快照 | 需要边探索边修改的多步骤复杂任务 |
| `claude-code-guide` | Haiku | 只读说明与文档查询 | — | 解答 Claude Code 功能与配置问题 |
| `statusline-setup` | Sonnet | 状态栏配置相关 | — | 运行 `/statusline` 时触发 |
| `web-fetch` | Haiku（不可用时退回主会话模型） | 网页抓取 | 不加载 `CLAUDE.md` | 支持该子代理的会话中读取网页 |

如果需要关闭内置子代理：
- 仅禁用 `Explore` 和 `Plan`：设置环境变量 `CLAUDE_CODE_DISABLE_EXPLORE_PLAN_AGENTS=1`（需 Claude Code **v2.1.198+**）。
- 在无头模式 `claude -p` 或 Agent SDK 中关闭所有内置类型：设置 `CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS=1`。
- 按名称禁用单个子代理：在 `settings.json` 的 `permissions.deny` 中加入 `"Agent(Explore)"`。

### 2. 5 层配置作用域与优先级

同名子代理发生冲突时，按以下顺序由高到低覆盖：

| 优先级 | 存放位置 | 作用范围 | 创建与维护方式 |
|---|---|---|---|
| 1（最高） | Managed settings 下的 `.claude/agents/` | 组织级全员 | 管理员通过托管配置下发 |
| 2 | `--agents '<JSON>'` CLI 参数 | 当前会话（不落盘） | 启动时传入；`claude -p` 模式下支持传 JSON 文件路径（**v2.1.281+**） |
| 3 | 项目 `.claude/agents/` | 当前项目（提交 Git 共享） | 从当前工作目录向上扫描至仓库根，越靠近工作目录优先级越高；支持子目录递归 |
| 4 | 用户 `~/.claude/agents/` | 本机所有项目 | 手动创建或让 Claude 生成；支持子目录递归 |
| 5（最低） | 插件内的 `agents/` | 启用该插件的工作区 | 随插件安装；子目录会拼入命名空间，如 `my-plugin:review:security` |

两点硬性边界需要注意：
1. **描述总长度上限**：除内置子代理外，所有已加载子代理的 `description` 合并超过 **15,000 token** 时，启动阶段会弹出告警。`description` 只写触发条件，详细执行步骤写进正文 System Prompt（仅在子代理被调用时加载）。
2. **插件子代理安全限制**：来自插件的子代理会直接忽略 Frontmatter 中的 `hooks`、`mcpServers` 和 `permissionMode` 字段；如确需这些字段，需将定义文件复制到 `.claude/agents/` 或 `~/.claude/agents/`。

### 3. 三种显式触发方式

除靠 `description` 让 Claude 自动委派外，还可以显式指定：

```text
# 1. 自然语言指名
Use the code-reviewer subagent to check the auth module

# 2. @ 提及（单次任务委派给指定子代理）
@agent-code-reviewer 检查这次登录逻辑的边界条件
```

```bash
# 3. 让整个主会话直接以指定子代理身份运行（替换默认系统提示词，但仍按常规流程加载 CLAUDE.md）
claude --agent code-reviewer
```

也可以在项目 `.claude/settings.json` 中设置 `"agent": "code-reviewer"` 作为项目默认入口；若同时传 `--agent` 参数，CLI 参数优先。

---

## 二、Frontmatter 核心字段与模型路由省钱

子代理文件为带 YAML Frontmatter 的 Markdown，仅 `name` 和 `description` 为必填项，多词字段统一使用驼峰命名（camelCase）：

| 字段 | 作用与关键限制 |
|---|---|
| `name` | 唯一标识（最长 **256 字符**），不能以 `-` 开头，不能包含 `:`；项目/用户目录下子文件夹不影响 `name` |
| `description` | 决定主会话何时委派；鼓励主动触发可包含 `Use proactively` |
| `tools` / `disallowedTools` | 控制可用工具；两者同时存在时先执行 `disallowedTools` 移除，再从剩余工具池解析 `tools` |
| `model` | 填模型别名（`haiku`/`sonnet`/`opus`/`fable`）、完整模型 ID（如 `claude-opus-5-5`）或 `inherit` |
| `effort` | 覆盖子代理思考/推理力度（`low`/`medium`/`high`/`xhigh`/`max`），优先级低于 `CLAUDE_CODE_EFFORT_LEVEL` |
| `permissionMode` | `default`（别名 `manual`）、`acceptEdits`、`auto`、`dontAsk`、`bypassPermissions`、`plan` |
| `maxTurns` | 最大工具轮次；达到上限后返回带部分结果标记的输出并可后续恢复（部分标记需 **v2.1.246+**） |
| `autoCompactWindow` | 单独调低该子代理的自动压缩阈值，必须为 `>= 100000` 的纯整数（**v2.1.296+**） |
| `skills` | 启动时预注入完整内容的 Skill 列表（最多前 **32 个**去重名；不支持 `disable-model-invocation: true` 的 Skill） |
| `mcpServers` | 为子代理单独声明内联 MCP 配置（不污染主会话上下文）或按名称复用会话已有服务 |
| `hooks` | 仅在该子代理生命周期内生效的 `PreToolUse` / `PostToolUse` / `Stop` Hook |
| `memory` | 跨会话持久化记忆目录：`user` / `project` / `local`（启动注入 `MEMORY.md` 前 200 行或 25KB，受自动记忆总开关控制） |
| `omitClaudeMd` | 设为 `true` 跳过用户、项目和本地 `CLAUDE.md`（保留托管策略，**v2.1.271+**） |
| `background` | 设为 `true` 强制保持后台运行 |
| `isolation` | 设为 `worktree` 在独立 Git worktree 中运行（默认从默认分支拉出；无改动时自动清理） |
| `experimental.cacheTtl` | 在 `experimental` 嵌套块下设 `cacheTtl: 5m` 或 `1h`（**v2.1.248+**，订阅额度模式下忽略 `1h`） |

### 1. 模型选择优先级与 40 倍价差路由

多个来源同时指定模型时，Claude Code 按以下顺序取最先命中的一项：

1. 本次调用时传入的 `model` 参数（仅支持模型别名，不支持完整 ID 或 `inherit`）
2. 子代理定义中的 `model` 字段
3. 环境变量 `CLAUDE_CODE_SUBAGENT_MODEL`（注意：单独设置此变量**不会**覆盖内置 `Explore` 和 `Plan`）
4. 主会话模型（嵌套子代理则继承召唤它的父子代理模型）

对照 Anthropic 官方定价（美元 / 百万 token，核对于 **2026-12**）：

| 模型 | 输入 | 5m 缓存写 | 缓存读 | 输出 | 相对 Haiku 5.5 输入/输出倍数 |
|---|---|---|---|---|---|
| Claude Opus 5.5 | $4.00 | $5.00 | $0.20 | $20.00 | 40x |
| Claude Sonnet 5.5 | $2.00 | $2.50 | $0.10 | $10.00 | 20x |
| Claude Haiku 5.5（<=10 万 token） | $0.10 | $0.125 | $0.01 | $0.50 | 1x |

在检索仓库、跑单测提取报错、批量扫描日志等任务上，Opus 5.5 与 Haiku 5.5 的标准输入输出单价相差 **40 倍**。常用两条降本配置：

- **覆盖内置 `Explore` 默认模型**：在 `~/.claude/agents/Explore.md` 或项目 `.claude/agents/Explore.md` 中定义一个同名子代理并写 `model: haiku`，即可接管内置检索并锁定为 Haiku。
- **全局强制所有子代理跑在同一低价模型（v2.1.257+）**：在 `settings.json` 同时配置 `CLAUDE_CODE_SUBAGENT_MODEL` 与 `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`，会强制忽略所有子代理定义里的 `model` 字段（对话 Fork 与设了 `model: inherit` 的 `context: fork` Skill 例外）：

```json
{
  "env": {
    "CLAUDE_CODE_SUBAGENT_MODEL": "haiku",
    "CLAUDE_CODE_SUBAGENT_MODEL_FORCE": "1"
  }
}
```

### 2. 非 Fork 子代理 vs 会话 Fork（`/subtask`）

当子任务依赖主会话里几十轮积累的背景（若新开子代理反而要重新读一遍文件）时，直接在终端输入 `/subtask <任务描述>`（或在未开启 Agent View 时使用 `/fork`）会派生一个 **Fork 子代理**。二者的成本与缓存差异如下：

| 维度 | Fork 子代理（`/subtask`） | 普通自定义子代理 |
|---|---|---|
| 初始上下文 | 继承主会话完整历史消息 | 全新空上下文（仅含自身提示词与委派描述） |
| 系统提示词与工具池 | 与主会话完全一致 | 来自子代理定义文件（后台运行会精简部分内置工具） |
| Prompt Cache | 与主会话共享前缀缓存，首轮直接命中 | 独立提示词与工具定义，拥有独立缓存条目 |
| 适用场景 | 基于当前讨论并行试错、顺手写测试 | 日志清洗、独立模块审查、隔离权限操作 |

---

## 三、可直接复制的实战配置模板

### 1. 低成本只读代码审查子代理（`~/.claude/agents/code-reviewer.md`）

使用 `haiku` 配合 `omitClaudeMd: true` 与 `memory: project` 积累团队审查偏好，只开放只读与 Git 对比工具：

```markdown
---
name: code-reviewer
description: Review code changes for bugs, security risks, and maintainability. Use proactively after editing code.
tools: Read, Grep, Glob, Bash
disallowedTools: Write, Edit, NotebookEdit
model: haiku
effort: medium
memory: project
omitClaudeMd: true
maxTurns: 15
---

你是一名专注代码质量与安全边界的审查员。被调用时先执行 `git diff` 定位本次改动，重点检查空值边界、错误处理、并发安全与敏感信息泄露。

输出按 Critical / Warning / Suggestion 三级列出，只报告确认存在的问题及对应文件路径和行号。发现团队固定规范或常见纠偏时，精简记录到你的 agent memory 中。
```

### 2. 带 `PreToolUse` Hook 的只读数据库查询子代理（`.claude/agents/db-reader.md`）

只开放 `Bash` 并在 Frontmatter 中挂载校验脚本，一旦检测到 SQL 写关键字通过退出码 `2` 拦截（仍建议配合数据库只读账号使用）：

```markdown
---
name: db-reader
description: Execute read-only SQL queries to inspect data or generate reports.
tools: Bash
model: haiku
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/validate-readonly-query.sh"
---

你是只读数据分析助手，仅执行 SELECT 查询回答数据问题。如用户要求修改表结构或写入数据，直接说明权限仅限只读。
```

配套脚本 `./scripts/validate-readonly-query.sh`（记得执行 `chmod +x ./scripts/validate-readonly-query.sh`）：

```bash
#!/bin/bash
set -euo pipefail

INPUT=$(cat)
COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command // empty')

if [ -z "$COMMAND" ]; then
  exit 0
fi

if echo "$COMMAND" | grep -iE '\b(INSERT|UPDATE|DELETE|DROP|CREATE|ALTER|TRUNCATE|REPLACE|MERGE)\b' > /dev/null; then
  echo "Blocked: Write operations not allowed. Use SELECT queries only." >&2
  exit 2
fi

exit 0
```

### 3. `isolation: worktree` 隔离重构子代理与 CLI 临时 JSON 用法

让高改动风险的重构在独立 Git worktree 中运行，同时把 Playwright MCP 仅挂载给测试子代理避免占用主会话上下文：

```markdown
---
name: isolated-fixer
description: Reproduce failing tests and apply fixes in an isolated git worktree.
tools: Read, Edit, Write, Bash, Grep, Glob
model: sonnet
isolation: worktree
maxTurns: 25
---

在当前隔离 worktree 中定位失败用例、实施最小改动并运行相关测试验证。完成后只返回失败原因、修改文件清单与测试通过结果。
```

如果只是临时脚本或 CI 流水线跑一次，不想在仓库留文件，可用 `--agents` 传入 JSON：

```bash
claude -p "Check recent diff for regressions" --agents '{
  "quick-auditor": {
    "description": "Fast diff auditor",
    "prompt": "Run git diff and report regressions concisely.",
    "tools": ["Read", "Grep", "Bash"],
    "model": "haiku"
  }
}'
```

---

## 四、运行机制与常见配置坑排查

### 1. 前台/后台运行、嵌套与并发上限

- **默认后台化**：在交互式终端、VS Code 和 Desktop 中，从 **v2.1.232 / v2.1.302** 起 Fork 模式默认开启，除 `web-fetch` 外的自定义子代理默认在后台启动；后台子代理只保留核心常用工具（`Read`、`Grep`、`Glob`、`LSP`、`Bash`、`Edit`、`Write`、`WebFetch`、`WebSearch`、`Skill`、`ToolSearch`、`Monitor`、`SendMessage` 等及全部 MCP 工具，其中后台 `LSP` 需 **v2.1.280+**），其余内置工具会被自动剥离。
- **需要主会话原地等待结果**：在 `settings.json` 的 `env` 中设置 `"CLAUDE_CODE_FORK_SUBAGENT": "0"` 关闭 Fork 模式即可让 Claude 阻塞等待子代理返回；或设 `"CLAUDE_CODE_DISABLE_BACKGROUND_TASKS": "1"` 全局关闭后台任务。
- **嵌套深度与并发限制**：子代理默认最多向下嵌套 **3 层**（可通过 `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` 调整，设为 `1` 禁止嵌套）；单会话默认并发上限为 **20 个**（**v2.1.217+** 可通过 `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` 调整，超限会报错 `Concurrent subagent limit reached`）。

### 2. 5 个高频配置坑

1. **Frontmatter 写完不生效且没有任何报错**
   - `---` 没有写在文件第 1 行、缺少 `name`/`description`、`name` 含 `:` 或以 `-` 开头时，Claude Code 会把该文件当普通文档跳过；字段名拼错（如写成 `max_turns`）或把 `autoCompactWindow` 写成 `200k`（YAML 解析为 `200`，低于 `100000` 最小阈值）会被静默忽略。
   - 排查方法：先跑 `claude plugin validate .claude/agents` 检查 YAML 语法，再用 `claude --debug` 启动并在 `~/.claude/debug/<session-id>.txt` 中搜索 `does not recognize or apply` 或 `invalid autoCompactWindow`。

2. **写了 `disallowedTools: Bash(git push *)` 导致子代理完全无法执行命令**
   - `disallowedTools` 中带括号参数（如 `Bash(git push *)`）会**直接移除整个 `Bash` 工具**，不会只拦子命令。若要保留 `Bash` 只禁特定子命令，请在 `settings.json` 的 `permissions.deny` 中配置 `Bash(git push *)`。

3. **项目内子代理的 `hooks` 与内联 `mcpServers` 未执行**
   - 自 **v2.1.238** 起，项目 `.claude/agents/`（以及 `--add-dir` 引入目录）里的内联 `mcpServers` 和 Frontmatter `hooks` 必须在交互式信任弹窗确认工作区信任后才加载。父目录信任不继承，`-p` 无头模式也不会自动信任；插件提供的子代理则会无条件忽略这两个字段。

4. **误以为 `permissionMode` 或主会话记忆必定生效**
   - 当主会话处于 `bypassPermissions`、`acceptEdits`、`auto` 或 `plan` 模式时，子代理配置里的 `permissionMode` 会被主会话模式覆盖；只有主会话处于 `default` 或 `dontAsk` 时，子代理的 `permissionMode`（`bypassPermissions` 除外，**v2.1.267+**）才生效。
   - 非 Fork 子代理不会加载主会话的 Auto Memory 和 Output Style，且上下文窗口按子代理自身所用模型计算（切到小窗口模型时窗口同步变小）。

5. **恢复已结束子代理失败**
   - 通过 `SendMessage` 向已结束子代理发消息即可沿用完整历史和已预热缓存继续工作，但内置 `Explore` 和 `Plan` 结束时可能不返回可供恢复的 Agent ID；在 `/tasks` 中按 `x` 手动中止的子代理也无法靠 `SendMessage` 自动恢复（需在面板中进入其记录输入消息）。
   - 重启会话后按名称发消息仅对最近一次压缩之后命名的子代理有效（**v2.1.299+**），更早期命名的需去 `~/.claude/projects/{project}/{sessionId}/subagents/agent-{agentId}.meta.json` 查出 ID 后按 ID 恢复。

### 3. 常用排障命令

```bash
# 1. 校验本地子代理目录的 YAML Frontmatter 语法
claude plugin validate .claude/agents
claude plugin validate ~/.claude/agents

# 2. 启动调试日志，排查被跳过的字段或未信任导致跳过的内联 MCP/Hook
claude --debug

# 3. 排查同类目录下同名子代理冲突
claude doctor
```

会话内可运行 `/tasks` 查看后台或已结束子代理实际使用的模型、`effort` 级别，并按 `Enter` 打开其独立 Transcript 记录（**v2.1.242+** 支持显示模型与 `effort`，**v2.1.319+** 支持在 `Earlier in this session` 中重新打开已移出列表的历史子代理记录）。

---

## 参考资料

以下内容核对于 2026 年 12 月：

- [Create custom subagents (Claude Code Docs)](https://code.claude.com/docs/en/sub-agents)
- [Model pricing (Anthropic Docs)](https://platform.claude.com/docs/en/about-claude/pricing)
- [Prompt caching (Anthropic Docs)](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
