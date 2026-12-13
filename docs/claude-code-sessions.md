# Claude Code 会话恢复、分支与 Checkpoint 回溯实战指南

在终端里用 Claude Code 处理长任务时，经常会遇到几种典型问题：第二天用 `claude --continue` 恢复会话后发现昨天加的 `--add-dir` 或 MCP 配置没生效；想基于当前上下文试另一种改法，又怕把原有对话历史弄乱；让 Claude 改崩了几个文件想撤销，执行 `/rewind` 后却发现有几个文件没还原。

本文依据 Claude Code 官方文档编写（命令参数、版本号、快捷键与存储规则核对于 **2026 年 12 月**），梳理会话恢复入口、跨重启参数与权限模式边界、`/branch` 会话分支、`/rewind` Checkpoint 回溯限制，以及 JSONL 历史数据的导出与清理方式。

---

## 一、会话恢复、命名与选择器

Claude Code 会按项目目录持续把对话写入本地记录文件，退出终端或执行 `/clear` 后，都可以通过以下入口找回：

| 命令 / 操作 | 作用 | 适用场景 |
|---|---|---|
| `claude --continue` | 直接打开当前目录最近一次会话 | 接着昨天或刚才最后一条对话继续 |
| `claude --resume` | 打开交互式会话选择器（Session Picker） | 从历史会话列表里挑选或搜索 |
| `claude --resume <name>` | 按自定义名称或 AI 生成标题恢复会话 | 明确记得任务名称时快速切入 |
| `claude --resume <session-id>` | 按会话 ID 恢复（支持跨项目查找） | 恢复 `-p`、`/loop` 或其他目录的会话 |
| `claude --resume <transcript-path>` | 按 `.jsonl` 记录文件绝对路径直接恢复 | 从备份或指定路径加载历史记录 |
| `claude --from-pr <number>` | 按关联 PR 编号过滤会话选择器 | 针对特定 Pull Request 续写或修补 |
| `/resume [name]` | 在运行中的会话内直接切换历史会话 | 不退出当前进程直接切到另一条任务 |

### 1. 会话命名与自动标题规则

并行处理多个任务时，给会话起名比翻看首句提示词更可靠：

- **启动时命名**：`claude -n auth-refactor`
- **会话中命名**：`/rename auth-refactor`（名称会同时显示在输入框提示栏）
- **选择器内改名**：在 `claude --resume` 列表选中条目后按 `Ctrl+R`
- **Plan 模式自动命名**：在 Plan 模式中接受计划后，若尚未手动命名，系统会根据计划生成标题
- **远程重命名同步**：自 **v2.1.221** 起，在 claude.ai 或 Claude 移动端重命名 Remote Control 会话会同步回本地 CLI

未手动命名的交互会话会获得两个自动标签：**默认显示名**（如 `my-app-3f`，仅用于 `claude agents` 等运行中会话列表识别，不能用于 `--resume`）和 **AI 生成标题**（由后台轻量模型总结首句提示词生成，可用于 `--resume <title>`；若设置 `CLAUDE_CODE_DISABLE_TERMINAL_TITLE=1` 或直接运行 `claude -p` 则不生成）。

按名称恢复时，命令行与斜杠命令在遇到同名冲突时行为不同：

| 命令 | 唯一匹配 | 多个同名匹配 |
|---|---|---|
| `claude --resume <name>` | 直接恢复 | 打开选择器并把 `<name>` 预填到搜索框 |
| `/resume <name>` | 直接恢复 | 报错提示，需执行无参数的 `/resume` 打开选择器 |

### 2. 会话选择器（Session Picker）快捷键

执行 `claude --resume` 或会话内输入 `/resume` 后，可用快捷键快速定位与拓宽范围：

| 快捷键 | 作用 |
|---|---|
| `↑` / `↓` 或 `k` / `j` | 上下移动光标 |
| `Enter` | 恢复高亮会话 |
| `Space`（或 `Ctrl+V`） | 预览会话内容（兼容拦截空格的终端时用 `Ctrl+V`） |
| `Ctrl+R` | 重命名当前高亮会话 |
| `/` 或非 `Space`/`j`/`k` 字符 | 进入搜索过滤，支持直接粘贴 GitHub / GitLab / Bitbucket 的 PR 或 MR 链接检索对应会话 |
| `Ctrl+W` | 在当前仓库的**所有 Git Worktree** 间切换范围（仅多 Worktree 仓库显示） |
| `Ctrl+B` | 仅显示当前 Git 分支的会话，再按一次恢复全分支 |
| `Ctrl+A` | 扩展到本机**所有项目**的会话，再按一次切回当前仓库 |
| `Esc` | 退出搜索模式或关闭选择器 |

### 3. 默认不会出现在列表中的会话

Session Picker 和 `claude --continue` 默认只列出当前工作树（及通过 `/add-dir` 挂载过当前目录）的普通交互会话，以下几类会被跳过：

- **非交互与定时会话**：以 `/loop` 作为首句的会话、`claude -p` 无头运行以及 Agent SDK 创建的会话不会进入 Picker。若要接续，需传具体 ID 运行 `claude --resume <session-id>`，或运行 `claude -p --continue`（该命令会包含 `-p`、SDK 与 `/loop` 会话）。
- **子终端内嵌会话**：在 Claude 打开的终端窗口里再启动的交互会话，默认不出现在宿主终端的 Picker 中（`tmux` 除外）。可通过 `claude --resume <session-id>` 恢复，或在启动时设置 `CLAUDE_CODE_FORCE_SESSION_PERSISTENCE=1`。
- **后台会话（`bg`）**：自 **v2.1.257** 起，`claude --continue` 可接续**已结束**的后台会话；如果最近一次会话仍在后台运行，`claude --continue` 会退出并提示该会话 ID，需改用 `claude attach <id>`。自 **v2.1.285** 起，执行 `claude --resume <session>` 可直接附着到运行中的后台会话（若同时传了管道输入、`--model`、`--permission-mode`、`--output-format json`、`--max-turns` 等参数则会退出报错，此时需加 `--fork-session` 复制一份，或先执行 `claude stop <id>` 再恢复）。

---

## 二、恢复时什么会保留、什么必须重传

通过记录文件恢复会话时，并非所有启动状态都会自动还原。

### 1. 会自动恢复与不会恢复的项目

**自动保留：**
- 对话历史（若曾执行 `/compact`，加载最近一次压缩摘要及之后的完整消息）
- 当时的会话模型（另有全局规则覆盖时除外）
- 未完成的 `/goal` 目标及会话级定时任务（后台 Bash 与 Monitor 任务不会恢复；中断的后台子代理或工作流会在记录中标注未完成）

**不会保留，恢复时必须在命令行重新传入的选项：**
- `--mcp-config`（MCP 服务配置）
- `--plugin-dir`（临时加载的插件目录）
- `--add-dir`（包括之前会话里用 `/add-dir` 添加的额外目录）
- `--settings`（额外设置文件）
- `--fallback-model`（回退模型）
- `--tools`、`--allowedTools`、`--disallowedTools`

> [!NOTE]
> 如果是重新打开**仍在运行中的后台会话**，或用 `--bg` 按完整 session ID 恢复已停止的后台会话，则不要重复传上述启动参数。

### 2. 权限模式在恢复时的变化规则

不同恢复路径对权限模式的处理差异很大，也是最容易误以为「配置失效」的地方：

| 原会话结束时的模式 | 恢复方式 | 恢复后的权限模式 |
|---|---|---|
| `bypassPermissions` | 终端恢复 | **回到新会话默认模式**（需显式加 `--dangerously-skip-permissions` 或配置 `permissions.defaultMode`） |
| `plan` | 终端直连（`--continue` / 唯一名称或 ID `--resume`） | 保持 `plan` 模式（若加了 `--fork-session` 则回到新会话默认模式） |
| `plan` | 选择器或会话内 `/resume` | 保持 `plan` 模式（传了 `--permission-mode` 或 `--fork-session` 时除外） |
| `plan` | 无头模式 `claude -p --resume`（**v2.1.246+**） | 仅当同时传入 `--permission-prompt-tool`、未禁用提示且未加 `--fork-session` 时保持 `plan` |
| `auto` | 终端恢复 | 仅当当前账号仍满足 `auto` 模式条件时保持 |
| 手动模式 | 终端恢复 | 保持手动模式；若配置文件设了 `defaultMode`，以配置为准 |

此外，若存在拒绝 `ExitPlanMode` 工具的 `deny` 规则，或开启了 `permissions.denyInsteadOfPrompting`，恢复 `plan` 模式时也会回落到默认权限模式。

### 3. 恢复长会话时的缓存与费用提醒

恢复会话时，Claude Code 需要重新发送完整历史前缀：

- **Prompt Caching 有效期内**：若原会话系统的提示词未因版本升级或 `--append-system-prompt` 变化，且距离上次请求未超过缓存 TTL（使用 API Key 或自定义网关时默认 5 分钟），前缀可直接命中缓存。
- **缓存过期或切换模型后**：下一轮对话及紧接着执行的 `/compact` 都会把整段历史当作未命中缓存的输入重新计费，首轮响应也会明显变慢。因此在官方订阅计划下恢复长会话或跨模型恢复时，终端会弹出 `Resume this conversation?` 估算弹窗提示首轮开销；使用自定义网关接入时同样建议先判断当前任务是否还需要完整历史，不需要时直接开新会话更省钱。

---

## 三、分支探索与 Checkpoint 回溯

Claude Code 提供两种回退机制：**`/branch`（会话分叉）** 用于保留原线并尝试新思路；**`/rewind`（Checkpoint 回溯）** 用于在当前会话内撤销文件改动或局部压缩对话。

### 1. 用 `/branch` 或 `--fork-session` 分叉实验

在会话中执行 `/branch`，会复制当前对话历史并切换到新分支会话（返回两个 session ID，原会话在磁盘保持不变）：

```text
/branch try-streaming-approach
```

若在命令行从已有会话开新分支，使用 `--fork-session`：

```bash
claude --continue --fork-session
claude --resume auth-refactor --fork-session
```

> [!WARNING]
> **严禁在两个终端同时恢复同一个 `session-id`**：并发写入同一份 JSONL 会导致消息相互覆盖丢失。要在多个终端基于同一上下文并行推进，必须给每个命令加上 `--fork-session`。

两种分叉方式继承的运行时状态略有差异：

| 状态项 | 会话内 `/branch` | 命令行 `--fork-session` |
|---|---|---|
| 对话历史与文件状态 | 复制分叉点前的历史 | 复制分叉点前的历史 |
| 「本会话内允许」的临时权限授权 | **继承**（仍在同一进程运行） | **不继承**（新进程需重新确认） |
| 进行中的后台子代理与后台 Bash | 继续运行，输出落入**新分支** | 不跨进程延续 |
| Remote Control 连接 | 跟随切换到新分支 | 独立新进程 |

### 2. 用 `/rewind` 打开 Checkpoint 回溯菜单

Claude Code 在每一轮用户消息开始时自动记录一次 Checkpoint，并在本地保存最近 **100 个** Checkpoint 的文件修改快照（默认保留天数由 `cleanupPeriodDays` 控制，默认 30 天）。

在会话内输入 `/rewind`（别名 `/undo`），或在输入框为空时**连按两次 `Esc`**（Vim 模式下需在 `NORMAL` 模式连按两次 `Esc`）打开回溯菜单，选中目标回合后有 5 个动作可选：

| 选项 | 对磁盘文件的影响 | 对对话上下文的影响 | 适用场景 |
|---|---|---|---|
| **Restore code and conversation** | 还原文件到该点之前 | 回退对话，并将当时提示词填回输入框 | 这条路线改错了，代码和对话一起撤回重发 |
| **Restore conversation** | 保持当前代码不变 | 回退对话，并将当时提示词填回输入框 | 代码改对了，只想丢掉后面冗余的问答 |
| **Restore code** | 还原文件到该点之前 | 保留完整对话历史 | 让 Claude 基于失败日志重新换方案，但先还原现场 |
| **Summarize from here** | 不改文件 | 把该点**之后**的对话压缩成摘要 | 前半段需求明确，后半段试错太啰嗦，收紧上下文 |
| **Summarize up to here** | 不改文件 | 把该点**之前**的对话压缩成摘要 | 只保留最近几轮细节，压缩早期探索过程 |

关于 `/rewind` 的几个实用技巧：

- **误按 `/clear` 后同进程反悔**：在同一个 Claude Code 进程里执行过 `/clear` 后，立刻执行 `/rewind`，列表顶部会出现 `/resume <session-id> (previous session)` 条目，选中即可回到被清空前的会话（退出进程或切换其他会话后该入口消失）。
- **保持 Prompt Caching 命中**：相比 `/compact` 生成全新摘要文本导致对话层缓存失效，`/rewind` 直接截断回早期前缀，只要仍在缓存 TTL 内，下一轮即可直接命中该时间点留下的缓存。
- **定向摘要**：选择 `Summarize` 类选项时，用方向键高亮该项后直接输入指导语（界面提示 `add context (optional)`）再按回车，可指定摘要保留重点；若直接按数字键会立即以默认方式压缩。
- **回退对话后记得发一条消息再退出**：仅回退对话后若直接退出终端，被撤回的消息在下次恢复时可能重新出现。执行 `Restore conversation` 后向 Claude 发送一条新提示词，新的历史才会正式落盘。

### 3. `/rewind` 的 5 个能力边界

1. **纯 Bash 命令修改的文件不追踪**：Checkpoint 只记录 Claude 通过内置文件编辑工具修改过的文件。如果某文件只被 `sed`、`python -c` 或其他 Bash 命令改过，`/rewind` 不会追踪也无法还原它，必须靠 Git 回退（但对于 Claude 已经编辑过的文件，后续 Bash 对它的修改也会被纳入该回合快照）。
2. **后台与普通 Subagent 的修改默认不还原**：Subagent 在独立上下文修改的文件通常不进主会话 Checkpoint。只有在前台运行的 `context: fork` Skill（显式设 `background: false`）修改的文件才会随主回合还原；后台 Subagent 或后台 `/code-review --fix` 改动的新文件，只能用 Git 还原。
3. **会覆盖外部手工修改**：如果你在某个 Checkpoint 之后手动改过 Claude 之前编辑过的文件，选择代码恢复会把你的手工改动一并覆盖回快照状态。
4. **模型生成途中插队的消息没有独立快照**：排队提示（界面标记为 `No code restore`）没有单独的文件恢复点，需选中开启该回合的第一条消息进行回退。
5. **符号链接与硬链接会被跳过**：如 dotfile 管理器软链进来的配置文件，或 `pnpm` 使用硬链接落盘的依赖文件，恢复时会跳过并提示 `Restored the code, but skipped N files`。回退前执行 `/debug` 开启调试日志，可在 `~/.claude/debug/<session-id>.txt` 中查看被跳过的具体路径。

---

## 四、Transcript 存储、导出与安全清理

### 1. 存储位置与命名规则

默认情况下，会话记录按 JSONL 格式保存在：

```text
~/.claude/projects/<project>/<session-id>.jsonl
```

其中 `<project>` 是工作目录路径把非字母数字字符替换为 `-` 后的结果；若转换后超过 **200 个字符**，Claude Code 会截断并拼接完整路径哈希。

官方明确说明 `.jsonl` 内部条目格式会随版本变动，**不要写脚本直接解析原始 JSONL 字段**，应使用官方提供的导出和脚本接口：

- **人工阅读归档**：在会话中运行 `/export` 复制到剪贴板或导出纯文本；也可直接带文件名参数 `/export session-notes.txt`（自 **v2.1.327** 起，目标文件不能已存在）。
- **脚本获取结构化结果**：用 `-p --resume` 让现有会话输出 JSON，或由 `SessionEnd` Hook 读取入参里的 `transcript_path`：

```bash
claude -p --resume <session-id> --output-format json "总结本次会话修改的文件与未决问题" | jq -r '.result'
```

### 2. 存储路径、保留期与隐私控制

常用环境变量与 `settings.json` 配置如下：

| 目的 | 配置方式 | 说明 |
|---|---|---|
| 更改默认 `~/.claude` 根目录 | `CLAUDE_CONFIG_DIR`（环境变量） | 隔离多租户或多套配置 |
| 自定义 `<project>` 子目录名 | `CLAUDE_CODE_PROJECT_DIR_NAME`（环境变量） | **v2.1.234+**，需同时设置 `CLAUDE_CONFIG_DIR`；仅限 1–64 位字母、数字、`-`、`_`；必须在启动 `claude` 前的 Shell 环境中设置，写在 `settings.json` 的 `env` 中无效 |
| 修改 30 天自动清理周期 | `cleanupPeriodDays`（`settings.json`） | 默认 `30` 天，最小 `1`，设为 `0` 会校验报错；`claude -p --bare` 会跳过清理扫描 |
| 限制 Desktop/Cowork 记录保留期 | `desktopSessionCleanupPeriodDays`（`settings.json`） | **v2.1.248+**，默认长期保留，设置后按天数清理 |
| 全局禁止写入历史与记录 | `CLAUDE_CODE_SKIP_PROMPT_HISTORY=1`（环境变量） | 所有模式均不写入 prompt 历史与 transcript |
| 单次无头运行不落盘 | `claude -p --no-session-persistence` | 仅本次 `-p` 执行不保存会话记录 |
| 限制 `-p`/SDK 记录文件体积 | `CLAUDE_CODE_TRANSCRIPT_LOCAL_GC`（环境变量） | 控制自动化的本地记录膨胀 |

### 3. 用 `claude purge` 彻底清理项目本地数据

需要清理某个敏感项目的会话记录、自动记忆、Debug 日志与文件历史快照时，使用 `claude purge`（**v2.1.288** 之前为 `claude project purge`）：

```bash
# 1. 先预览清理清单，不实际删除
claude purge ~/work/my-repo --dry-run

# 2. 交互确认后删除该项目全部本地会话状态
claude purge ~/work/my-repo

# 3. 脚本中免确认删除，或传 --all 清理全部项目
claude purge ~/work/my-repo --yes
```

执行 `claude purge` 会删除对应项目在 `projects/`（含记录与 auto memory）、`tasks/`、`debug/`、`file-history/`、匹配的 `history.jsonl` 行以及 `~/.claude.json` 中的项目条目；会保留账号信息与全局设置（`~/.claude.json` 主体、`settings.json`、`plugins/`）。需注意 `shell-snapshots/`、`~/.claude/backups/`（保留最近 5 份 `~/.claude.json` 备份）、临时目录粘贴图片和 `/heapdump` 生成的 `.heapsnapshot` 文件不会被 `claude purge` 清除，敏感环境需手动检查清理。

---

## 五、高频问题排查

1. **`claude --continue` 找不到刚结束的会话，提示无记录**
   - 检查刚才的会话是否以 `claude -p`、`/loop` 或在内嵌子终端中启动（这几类默认不进 `--continue` 列表）；或检查当前是否在另一个 Git Worktree 目录中。
   - 运行 `claude --resume` 按 `Ctrl+W`（切换全工作树）或 `Ctrl+A`（切换全机项目）查找；也可以直接在 `~/.claude/projects/` 下查看 `session-id` 后运行 `claude --resume <session-id>`。
2. **`claude --resume <session-id>` 报 `No conversation found with session ID`**
   - 跨项目按 ID 查找时，只有当本机仅有一个其他项目目录存在该 ID 且包含消息时才会自动定位。如果手工复制过 `.jsonl` 文件导致多个项目下存在相同 ID，会拒绝模糊匹配并报错；删掉重复副本或直接传 `.jsonl` 绝对路径即可恢复。
3. **恢复会话后 MCP 工具、`/add-dir` 目录或自定义 `--settings` 消失**
   - `--mcp-config`、`--add-dir`（含交互 `/add-dir`）、`--settings`、`--plugin-dir`、`--fallback-model` 和工具黑白名单不会随 transcript 恢复，重启时需在命令行补全对应参数。
4. **恢复会话后不再处于 `plan` 模式**
   - 检查是否同时传了 `--fork-session`、`--permission-mode`、存在禁用 `ExitPlanMode` 的 `deny` 规则，或开启了 `permissions.denyInsteadOfPrompting`。在 `claude -p --resume` 中恢复 `plan` 模式还需升级到 **v2.1.246+** 并传入 `--permission-prompt-tool`。
5. **`/rewind` 报错 `No files were restored` 或提示跳过文件**
   - 若快照距离上次保存已超过 `cleanupPeriodDays`（默认 30 天），快照文件已被定期清理。
   - 若提示 `Restored the code, but skipped N files`，通常是命中了软链接或 `pnpm` 硬链接；先执行 `/debug` 开启日志后再复现，从 `~/.claude/debug/<session-id>.txt` 中定位具体文件路径并手动或用 Git 恢复。

---

## 参考资料

- [Manage sessions - Claude Code Docs](https://code.claude.com/docs/en/sessions)
- [Checkpointing - Claude Code Docs](https://code.claude.com/docs/en/checkpointing)
- [Explore the .claude directory - Claude Code Docs](https://code.claude.com/docs/en/claude-directory)
- [How Claude Code uses prompt caching - Claude Code Docs](https://code.claude.com/docs/en/prompt-caching)
