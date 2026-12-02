# Claude Code Hooks 实战指南：生命周期拦截、退出码 2 与自动化配置

在 `CLAUDE.md` 中反复要求「不要修改 `.env`」「编辑完代码后运行格式化」，Claude Code 在长对话或复杂任务中仍可能遗漏，因为 `CLAUDE.md` 属于提示词级的软引导。**Hooks** 则是挂载在 Claude Code 生命周期节点上的确定性触发器（Shell 命令、HTTP 请求、MCP 工具调用、Prompt 评估或子代理验证）：到达指定节点时由客户端自动执行，不依赖模型自觉遵守。即使在 `bypassPermissions` 或 `--dangerously-skip-permissions` 模式下，`PreToolUse` Hook 的拒绝规则依然生效。

本文依据 Claude Code 官方 Hooks 文档（内容与版本号核对于 **2026 年 12 月**），拆解核心生命周期事件、5 种处理器类型、退出码 `0` / `1` / `2` 与 JSON 输出规则、4 套可直接复制的配置模板及常见排查方法。

---

## 一、生命周期事件与 5 种处理器类型

Claude Code 共提供 **34 个**生命周期事件，覆盖会话启停、提示词提交、工具调用、上下文压缩、模型切换与配置变更等环节。日常开发最常用的是以下核心事件：

| Hook 事件 | 触发时机 | 常见 `matcher` 过滤内容 | 典型用途 |
|---|---|---|---|
| `PreToolUse` | 工具调用执行前（可拦截或改写入参） | 工具名（如 `Edit\|Write`、`Bash`、`mcp__.*`） | 拦截敏感文件编辑、禁止高危命令、校验入参 |
| `PostToolUse` | 工具调用成功后 | 工具名（如 `Edit\|Write`、`Bash`） | 自动格式化代码、记录命令日志、后台跑单测 |
| `PostToolUseFailure` | 工具调用失败后 | 工具名 | 上报失败详情或向 Claude 注入补救提示 |
| `PermissionRequest` | 即将弹出权限确认框时 | 工具名（如 `ExitPlanMode`） | 对特定安全操作自动放行或拒绝 |
| `UserPromptSubmit` | 用户提交提示词后、模型处理前 | 不支持 `matcher` | 拦截违规提示词、注入当前分支或环境状态 |
| `SessionStart` | 新建、恢复、清空或压缩后启动会话 | `startup`、`resume`、`clear`、`compact`、`fork` | 压缩后重新提醒构建命令、写入 `CLAUDE_ENV_FILE` |
| `Stop` | Claude 完成本轮回复准备停止时 | 不支持 `matcher` | 检查测试或 lint 是否通过，未通过则要求继续修复 |
| `SubagentStop` | 子代理完成任务准备结束时 | 子代理类型（如 `Explore`、`Plan` 或自定义名） | 验收子代理产出是否完整 |
| `Notification` | Claude Code 发出等待输入或状态通知时 | `permission_prompt`、`idle_prompt` 等 | 切换窗口时触发系统桌面通知或终端铃声 |
| `ConfigChange` | 会话期间配置文件被修改时 | `user_settings`、`project_settings`、`local_settings`、`policy_settings`、`skills` | 记录配置审计日志或拦截未授权更改 |
| `CwdChanged` / `FileChanged` | 工作目录变更 / 被监听文件变动时 | `CwdChanged` 无；`FileChanged` 为 `\|` 分隔的字面文件名（如 `.envrc\|.env`） | 配合 `direnv` 自动刷新项目环境变量 |

### 1. 5 种处理器类型与默认超时

每个事件下的 `hooks` 数组支持配置 5 种处理器（通过 `type` 指定）：

| `type` 值 | 执行方式 | 默认 `timeout`（秒） | 适用场景 |
|---|---|---|---|
| `command` | 运行本地 Shell 命令或可执行程序 | **600**（`UserPromptSubmit` / `PreModelSwitch` / `PostModelSwitch` 为 **30**；`MessageDisplay` 为 **10**） | 绝大多数本地校验、格式化、通知与拦截 |
| `http` | 向指定 URL 发送 POST JSON 请求 | **600**（同上述特定事件降级规则） | 团队统一审计服务、远程策略校验 |
| `mcp_tool` | 调用已配置 MCP 服务器的指定工具 | **600**（同上述特定事件降级规则） | 复用现有 MCP 安全扫描或工单系统 |
| `prompt` | 单轮调用 Claude 模型返回 `{"ok": true/false}` | **30** | 需要语义判断的拦截或 `Stop` 完成度检查 |
| `agent` | 拉起子代理（最多 **50** 轮工具调用）检查仓库 | **60**（`UserPromptSubmit` 为 **30**） | 实验性特性：需读代码或跑测试后再做裁决 |

> **特殊预算说明**：所有类型的 `SessionEnd` Hook 共享 **1.5 秒**的总预算；若你在配置中设置了更长的单条 `timeout`，Claude Code 会将预算相应提升至最多 **60 秒**。同一事件命中多个 `prompt` 或 `agent` Hook 时，最多同时并发执行 **12** 个，其余排队等待。

### 2. 配置位置与作用域

| 配置文件路径 | 生效范围 | 适用场景 |
|---|---|---|
| `~/.claude/settings.json` | 本机所有项目（仅自己） | 桌面通知、个人常用命令审计、全局环境变量同步 |
| `.claude/settings.json` | 当前项目（提交 Git 共享） | 团队统一护栏、代码自动格式化、`direnv` 集成 |
| `.claude/settings.local.json` | 当前项目（不入库） | 个人临时调试 Hook、本地专属脚本路径 |
| 托管策略配置（Managed policy） | 组织全员（IT/管理员下发） | 合规审计与强制策略；可配 `allowManagedHooksOnly` 禁用本地 Hook |
| 插件 `hooks/hooks.json` / Skill 或 Subagent frontmatter | 启用插件或运行对应技能/子代理时 | 随插件、Skill 或自定义代理打包分发 |

在任意生效的 `settings.json` 中设置 `"disableAllHooks": true` 可临时关闭非托管层面的 Hook（注意项目配置会覆盖用户配置）。

---

## 二、4 套可直接复制的高频实战模板

### 1. `PreToolUse`：拦截敏感文件修改（`.env`、锁文件、`.git/`）

在项目根目录创建 `.claude/hooks/protect-files.sh`：

```bash
#!/bin/bash
INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')

# 统一将 Windows 反斜杠转为正斜杠，确保以下模式在跨平台下正常匹配
FILE_PATH="${FILE_PATH//\\//}"

PROTECTED_PATTERNS=(".env" "package-lock.json" ".git/")

for pattern in "${PROTECTED_PATTERNS[@]}"; do
  if [[ "$FILE_PATH" == *"$pattern"* ]]; then
    echo "Blocked: $FILE_PATH matches protected pattern '$pattern'" >&2
    exit 2
  fi
done

exit 0
```

赋予脚本可执行权限（缺少执行权限会导致脚本无法运行）：

```bash
chmod +x .claude/hooks/protect-files.sh
```

在项目 `.claude/settings.json` 中注册（建议加上 `"onFailure": "block"`，防止脚本路径错误或 `jq` 缺失时静默放行，要求 Claude Code **v2.1.295+**）：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/protect-files.sh",
            "args": [],
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```

> **安全边界提示**：匹配 `Edit|Write` 的 Hook 无法拦截模型通过 `Bash` 重定向修改文件。若需彻底锁死 `.env` 等敏感文件，应同时在 `settings.json` 的 `permissions.deny` 中配置 `Edit(/.env)` 规则，并结合官方沙盒（Sandboxing）限制命令可写目录。

### 2. `PostToolUse`：编辑后自动格式化 + 后台异步跑单测

日常需要即时生效的代码格式化（如 Prettier / Ruff）可直接用同步 `command`；耗时的单测套件则应加上 `"async": true` 放到后台执行，避免阻塞 Claude 继续工作：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "f=$(jq -r '.tool_input.file_path') && npx prettier --write --ignore-unknown \"$f\""
          },
          {
            "type": "command",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/run-tests-async.sh",
            "args": [],
            "async": true
          }
        ]
      }
    ]
  }
}
```

对应的 `.claude/hooks/run-tests-async.sh`（同样需要 `chmod +x`）：

```bash
#!/bin/bash
INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')

if [[ "$FILE_PATH" != *.ts && "$FILE_PATH" != *.js ]]; then
  exit 0
fi

RESULT=$(npm test 2>&1)
EXIT_CODE=$?

if [ $EXIT_CODE -eq 0 ]; then
  MSG="Tests passed after editing $FILE_PATH"
else
  MSG="Tests failed after editing $FILE_PATH: $RESULT"
fi

jq -nc --arg msg "$MSG" '{hookSpecificOutput: {hookEventName: "PostToolUse", additionalContext: $msg}}'
```

- **`async: true` 的特性**：后台命令不会受 `timeout` 限制，结束后通过 `additionalContext` 在下一轮对话中把测试结果反馈给 Claude；但在 `-p` 非交互模式下，会话结束时会直接终止仍在运行的后台 Hook。
- **`asyncRewake: true`**：如果希望后台任务失败时立即唤醒 Claude 处理，可改用 `"asyncRewake": true`；当脚本以退出码 `2` 退出时，Claude Code 会唤醒模型并将 stderr（若 stderr 为空则取 stdout）作为系统提醒喂给模型（`asyncRewake` 仍受 `timeout` 约束）。

### 3. `SessionStart` + `CwdChanged`：压缩后恢复关键提示与自动同步 `direnv`

上下文压缩（`/compact`）后模型容易遗忘关键工作流，同时切换目录后 `Bash` 工具默认不会继承 `direnv` 环境变量。两者都可以通过写入 stdout 或 `$CLAUDE_ENV_FILE` 解决：

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "compact",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'Reminder: use Bun, not npm. Run bun test before committing.'"
          }
        ]
      },
      {
        "hooks": [
          {
            "type": "command",
            "command": "direnv export bash > \"$CLAUDE_ENV_FILE\""
          }
        ]
      }
    ],
    "CwdChanged": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "direnv export bash > \"$CLAUDE_ENV_FILE\""
          }
        ]
      }
    ]
  }
}
```

### 4. `Notification`：等待审批或空闲时发桌面通知

在用户级 `~/.claude/settings.json` 中配置以下规则，可在切到其他窗口干活时收到提醒：

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "permission_prompt|idle_prompt",
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude Code needs your attention\" with title \"Claude Code\"'"
          }
        ]
      }
    ]
  }
}
```

- **触发时机**：`permission_prompt` 会在权限弹窗等待约 **6 秒**未操作后触发；`idle_prompt` 会在 Claude 回复结束约 **60 秒**无用户输入后触发。
- **跨平台命令**：Linux 可改为 `notify-send 'Claude Code' 'Claude Code needs your attention'`（需桌面通知守护进程和 `libnotify-bin`）；macOS 若使用 `osascript` 无弹窗，需先在终端手动跑一次 `osascript -e 'display notification "test"'`，再到「系统设置 > 通知」中为 **Script Editor** 开启允许通知。
- **终端转义方式**：Hook 进程无 `/dev/tty` 控制终端，如果用 Ghostty、Warp、Kitty、iTerm2 等终端，也可在 JSON 输出中返回 `terminalSequence` 字段（支持 OSC `0`/`1`/`2`/`9`/`99`/`777` 与 BEL）由 Claude Code 代发通知。

---

## 三、退出码、JSON 输出与 `if` 精细过滤

### 1. 退出码 `0`、`1`、`2` 的真实含义

很多人在 Shell 脚本里习惯出问题就写 `exit 1`，但在 Claude Code Hook 机制中，`exit 1` 默认**拦不住操作**：

| 退出码 | 默认行为 | 注意事项 |
|---|---|---|
| **`0`** | 成功放行；若 stdout 打印了单个合法 JSON 对象则按其字段控制 | 在 `UserPromptSubmit`、`UserPromptExpansion`、`SessionStart`、`PostModelSwitch` 中，纯文本 stdout 会直接注入 Claude 上下文；`exit 0` 的 stderr 不会传给 Claude |
| **`2`** | **阻塞拦截**（仅限支持拦截的事件） | 需将拦截原因写入 **stderr**；若同时输出了含拦截原因的合法 JSON，则优先采用 JSON 中的原因 |
| **其他非零值（如 `1`、`127`）** | **非阻塞错误**：仅在记录中提示错误，原操作继续执行 | 除非配置了 `"onFailure": "block"`（`command` / `http` 需 v2.1.295+，`mcp_tool` 需 v2.1.328+），或该事件本身规定任何非零即失败（如 `WorktreeCreate`、`WorktreeRemove`） |

常见事件在收到 **退出码 `2`** 时的具体表现差异：

| 事件 | 能否阻止动作 | 退出码 `2` 的实际效果 |
|---|---|---|
| `PreToolUse` | 可以 | 阻止本次工具调用，将 stderr 喂回给 Claude 作为工具错误 |
| `PermissionRequest` | **不能** | 不读取退出码 `2` 作为决策；需通过 JSON 输出中的 `hookSpecificOutput.decision` 拒绝 |
| `UserPromptSubmit` | 可以 | 拦截该提示词提交 |
| `Stop` / `SubagentStop` | 可以 | 阻止停止，并将 stderr 喂回给 Claude / 子代理继续工作 |
| `PostToolUse` / `PostToolUseFailure` | 不能 | 工具已执行完毕，但会将 stderr 展示给 Claude |
| `ConfigChange` | 可以 | 阻止配置变更生效（`policy_settings` 除外），界面不额外报错 |
| `PreCompact` / `PreModelSwitch` | 可以 | 阻止上下文压缩 / 阻止模型切换 |
| `SessionStart` / `Notification` / `Setup` | 不能 | `SessionStart` 仅向用户提示 stderr，`Notification` 与 `Setup` 会直接忽略 |

### 2. 结构化 JSON 输出格式

需要精细控制（例如对 `PreToolUse` 给出 `allow` / `deny` / `ask` / `defer` 决策，或使用 `updatedInput` 改写参数、用 `additionalContext` 追加上下文）时，脚本应以 `exit 0` 退出，并**只向 stdout 输出单个合法 JSON 对象**：

- **权限决策类（`PreToolUse`）**，字段必须嵌套在 `hookSpecificOutput` 下：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "Use rg instead of grep for better performance"
  }
}
```

- **阻止继续或要求修复类（`Stop`、`PostToolUse`、`UserPromptSubmit` 等）**，使用顶层 `decision` 与 `reason`：

```json
{
  "decision": "block",
  "reason": "Unit tests failed, fix the failing cases before stopping."
}
```

- **文本截断上限**：JSON 中的 `additionalContext`、`systemMessage`、`initialUserMessage` 以及纯文本 stdout 单字段均存在 **10,000 字符**上限；超出后（`PreCompact` 纯文本除外），Claude Code 会将完整内容写入会话目录文件，并仅把文件路径与前 **2,000 字符**预览传给模型。

### 3. 用 `if` 字段做参数级过滤（减少脚本拉起开销）

在 `PreToolUse`、`PostToolUse`、`PostToolUseFailure`、`PermissionRequest`、`PermissionDenied` 与 `PreSkillShellCommand` 这 **6 个**事件上，可在处理器中添加 `if` 字段（使用权限规则语法），例如仅在执行 `git` 子命令时才拉起脚本：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "if": "Bash(git *)",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/check-git-policy.sh",
            "args": []
          }
        ]
      }
    ]
  }
}
```

注意两点限制：第一，`if` 写在上述 6 个事件之外时该 Hook 根本不会运行；第二，遇到无法拆分的复杂 Bash 语法（如特定命令替换或变量展开）时，Claude Code 会保守地触发 Hook，因此硬性安全策略仍应由 `permissions.deny` 或脚本内部自行兜底。

---

## 四、常见踩坑与排查命令

### 1. 脚本输出了合法 JSON，决策却完全不生效

常见原因有两个：

1. **Shell 启动文件污染了 stdout**：虽然 Hook 在非交互式 Shell 中运行，但部分环境（如设置了 `BASH_ENV` 或 Git Bash）仍会加载 `~/.bashrc` / `~/.zshrc`。若配置里有 `echo "Shell ready"`，输出会变成：

```text
Shell ready
{"decision": "block", "reason": "Not allowed"}
```

由于首字符不是 `{`，Claude Code 会把整段当成普通文本直接忽略。排查方法是启动 `claude --debug`，在日志中搜索 `Hook output does not start with {`。修复时把启动文件里的输出包进交互式判断即可：

```bash
if [[ $- == *i* ]]; then
  echo "Shell ready"
fi
```

2. **JSON 字段放错了层级**：例如把 `permissionDecision` 或 `additionalContext` 写在了 JSON 顶层，而未放进 `hookSpecificOutput` 对象内。Claude Code 会解析成功但静默忽略未识别字段，可在 `--debug` 日志中搜索 `Hook JSON output had unrecognized keys` 定位。

### 2. `Stop` Hook 死循环触发连续 8 次保护上限

在 `Stop` Hook 中要求「测试不通过就不准停」时，如果每次 Claude 修复后准备停下又被同一个 Hook 拦住，在连续拦截 **8 次**（中间未发生新的工具调用）后，Claude Code 会强制中止循环并允许结束本轮。

标准写法是在脚本开头检查输入 JSON 中的 `stop_hook_active` 字段，一旦为 `true` 就直接放行，或设置环境变量 `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` 调高阈值：

```bash
#!/bin/bash
INPUT=$(cat)
if [ "$(echo "$INPUT" | jq -r '.stop_hook_active')" = "true" ]; then
  exit 0
fi
```

### 3. 多 Hook 并发与权限模式叠加规律

- **并发执行，不互相短路**：同一事件命中多个 Hook 时，所有处理器并发运行至结束。即使其中一条返回 `deny`，同一批里的记录日志 Hook 仍会执行完。
- **`PreToolUse` 合并优先级**：当多个 `PreToolUse` Hook 返回不同决策时，按最严格者生效：`deny` > `defer` > `ask` > `allow`。不要让多个 Hook 同时返回 `updatedInput` 改写同一工具入参，官方不保证合并顺序。
- **与权限模式关系**：Hook 返回 `deny` 可穿透 `bypassPermissions` 与 `dontAsk` 模式生效；但 Hook 返回 `allow` 无法绕过 `settings.json` 中的 `permissions.deny` 禁止规则，也无法在 `plan` 模式下直接放行文件编辑。

### 4. 排障入口与本地模拟测试

```bash
# 1. 手工模拟 stdin 测试 Hook 脚本输出与退出码
echo '{"tool_name":"Bash","tool_input":{"command":"rm -rf /tmp/test"}}' | ./.claude/hooks/my-hook.sh
echo $?

# 2. 启动时写入独立调试日志，并在另一个终端实时跟踪
claude --debug-file /tmp/claude-hooks.log
tail -f /tmp/claude-hooks.log
```

会话内常用排障快捷方式：

| 操作 | 作用 |
|---|---|
| `/hooks` | 列出当前会话已加载的所有 Hook（Skill 内置 Hook 需先调用该 Skill 才会显示） |
| `Ctrl+O` | 打开详细记录视图，查看阻塞报错、非阻塞警告与后台 Hook 完成状态 |
| `/debug` | 会话进行中临时开启调试日志并输出日志文件路径 |

---

## 参考资料

以下内容核对于 2026 年 12 月：

- [Automate actions with hooks (Claude Code Docs)](https://code.claude.com/docs/en/hooks-guide)
- [Hooks reference (Claude Code Docs)](https://code.claude.com/docs/en/hooks)
