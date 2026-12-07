# Claude Code Skills 实战指南：按需加载、触发控制、动态注入与常见配置坑

把团队规范、发布检查表或固定排障流程全都塞进 `CLAUDE.md`，每轮对话都会固定占用上下文 token。Claude Code 的 **Skills** 机制支持将可复用指令拆成独立的 `SKILL.md`：平时只把名称和简短描述放进上下文，真正触发时才加载正文；如果配置了 `disable-model-invocation: true`，连描述都不会进入常规上下文，只有手动输入 `/skill-name` 时才加载。

目前自定义斜杠命令（`.claude/commands/`）已并入 Skills 体系。原有命令文件仍可继续使用，但新功能推荐直接写成 Skill 目录，支持附带参考文档与脚本文件。

本文依据 Claude Code 官方 Skills 文档编写（内容、版本号与参数核对于 **2026 年 12 月**），梳理加载作用域与同名优先级、Frontmatter 字段与触发控制、参数替换与动态上下文注入、`context: fork` 子代理隔离、上下文预算管理，以及高频配置坑与排障命令。

---

## 一、快速上手与 7 层加载作用域

### 1. 最小可用 Skill 目录结构

每个 Skill 是一个包含 `SKILL.md` 的文件夹，建议将 `SKILL.md` 正文控制在 **500 行以内**，把长篇 API 手册或示例拆到同目录附属文件中，让 Claude 按需读取：

```text
~/.claude/skills/summarize-changes/
├── SKILL.md          # 必需：YAML frontmatter + 核心指令
├── reference.md      # 可选：详细规范（用到时再读）
└── scripts/
    └── check.sh      # 可选：辅助脚本（直接执行，不占上下文）
```

一个能读取当前 Git 未提交改动并汇总风险的最小示例（`~/.claude/skills/summarize-changes/SKILL.md`）：

```yaml
---
description: Summarizes uncommitted changes and flags anything risky. Use when the user asks what changed, wants a commit message, or asks to review their diff.
---

## Current changes

!`git diff HEAD`

## Instructions

Summarize the changes above in two or three bullet points, then list any risks you notice such as missing error handling, hardcoded values, or tests that need updating. If the diff is empty, say there are no uncommitted changes.
```

在 Claude Code 中既可以直接提问（例如 `What did I change?`）让模型按 `description` 自动匹配，也可以输入 `/summarize-changes` 手动调用。

### 2. 7 种作用域与加载范围

| 作用域 | 存放路径 | 生效范围 | 关键说明 |
|---|---|---|---|
| **Enterprise（企业）** | 托管配置目录下的 `.claude/skills/<name>/SKILL.md` | 下发该配置的机器上所有用户 | Linux 典型路径如 `/etc/claude-code/.claude/skills/<name>/` |
| **Personal（个人）** | `~/.claude/skills/<name>/SKILL.md` | 本机所有项目与桌面定时任务 | 不会带入 Cowork 或云端会话 |
| **Project（项目）** | `.claude/skills/<name>/SKILL.md` | 当前仓库会话与项目云端线程 | 提交到 Git 后团队成员共享 |
| **Nested（子目录）** | `<subdir>/.claude/skills/<name>/SKILL.md` | 在 `<subdir>` 启动，或读写该目录文件时按需加载 | 开启沙盒（sandbox）时不会在读写文件后自动懒加载 |
| **Additional dir（附加目录）** | `--add-dir` 或 `/add-dir` 传入目录的 `.claude/skills/` | 当前会话 | `settings.json` 中的 `permissions.additionalDirectories` 仅授权文件读写，**不会**加载 Skill |
| **Plugin（插件）** | `<plugin>/skills/<name>/SKILL.md` | 启用对应插件的会话 | 默认带命名空间前缀 `/plugin-name:skill-name` |
| **claude.ai 同步** | 账户开启的 Skills，终端自动缓存至 `~/.claude/skills/synced/` | Cowork、云端会话及 `/login` 终端会话（v2.1.273+） | 仅单向下载，本地编辑 `~/.claude/skills/synced/` 会被覆盖 |

使用作用域时的几个关键边界：

- **Monorepo 与 Git Worktree**：启动时会从当前目录向上扫描到仓库根目录；若用 `/cd` 切目录（v2.1.246+）会加载新目录的项目 Skill。在 `--worktree` 或 `git worktree add` 创建的联动 worktree 中，仅向上扫描到 worktree 根目录；若 worktree 根目录没有 `.claude/skills`，**v2.1.277+** 会回退加载主工作区的项目 Skill。
- **附加目录同名隔离**：通过 `--add-dir ../cli` 引入的 Skill 若与项目内 Skill 同名，**v2.1.309+** 会自动为其加上目录前缀（如 `/cli:verify`），避免冲突。
- **软链接与保留名**：企业、个人、项目目录下的 `<skill-name>` 支持软链接且去重加载。不要使用 `synced`（任意大小写）或 `anthropic-skills`（及 `anthropic-skills:` 前缀）作为自定义目录名，前者用于云端同步目录，后者会被静默跳过。
- **同目录插件化**：在个人或项目 Skill 目录内补充 `.claude-plugin/plugin.json`，可作为 `<name>@skills-dir` 插件加载其自带的 `agents`、`hooks` 与 `.mcp.json`。

### 3. 同名覆盖优先级

| 冲突场景 | 生效规则 |
|---|---|
| Enterprise / Personal / Project 同名 | **Enterprise > Personal > Project** |
| 本地 Skill 与内置 Skill / 命令同名 | 本地 Skill 覆盖默认名称（如 `/doctor`），原命令别名（如 `/checkup`）仍可用；但 `ship`、`ship-local`、`steward` 无法覆盖内置版本 |
| `SKILL.md` 与 `.claude/commands/<name>.md` 同名 | **Skill 优先** |
| 根项目 Skill 与子目录 Nested Skill 同名 | 两者共存，子目录可通过 `/<subdir>:<name>` 单独调用 |
| 本地 Skill 与 Plugin Skill 同名 | 两者共存，Plugin Skill 带有 `/plugin-name:<name>` 前缀 |
| 本地 Skill 与 `claude.ai` 同步 Skill 短名冲突 | 本地 Skill 保留短名 `/<name>`，同步 Skill 仅保留 `/anthropic-skills:<name>` |

---

## 二、Frontmatter 字段速查与触发控制

YAML Frontmatter 必须以文件**第 1 行**的 `---` 开头，否则整份文件都会被当作普通正文处理，所有字段均不生效。未知字段会被静默忽略而不报错；布尔字段除 `true`/`false` 外也接受 `yes`/`no`/`on`/`off`/`1`/`0`。

### 1. 常用 Frontmatter 字段表

| 字段 | 作用 | 关键约束与默认值 |
|---|---|---|
| `name` | `/` 菜单展示与调用名 | 默认取目录名；插件 Skill 设此字段会替换最后一段名称 |
| `description` | 供 Claude 判断何时自动加载 | 强烈建议填写；`description` + `when_to_use` 在列表中合计截断上限 **1,536 字符** |
| `when_to_use` | 补充触发短语或示例请求 | 拼接到 `description` 后，共同计入 1,536 字符上限 |
| `argument-hint` | 自动补全时的参数提示 | 如 `[issue-number]`；避免在描述里写 `<branch>`（会转义为 `&lt;branch&gt;`），改用 `[branch]` 或本字段 |
| `arguments` | 声明具名位置参数 | 支持空格分隔或 YAML 列表，如 `[issue, branch]` 对应 `$issue`、`$branch` |
| `disable-model-invocation` | 禁止模型自动调用 | 设为 `true` 时，描述不进常规上下文、不预加载进子代理、不自动执行；默认 `false` |
| `user-invocable` | 是否允许用户从 `/` 调用 | 设为 `false` 时从 `/` 菜单隐藏，仅由 Claude 按需加载；默认 `true` |
| `allowed-tools` | 调用期间临时免确认的工具 | 主会话中用户发送下一条消息后失效；若组织启用 `allowManagedPermissionRulesOnly`（v2.1.282+）会被忽略 |
| `disallowed-tools` | 激活期间从可用池移除的工具 | 如禁用 `AskUserQuestion`；无法移除 `EndConversation` |
| `model` | 手动 `/name` 调用本轮的模型 | 支持 `/model` 可选值或 `inherit`；仅在模型自动调用时不切换会话主模型 |
| `effort` | 本轮或 Fork 子代理的推理强度 | 可选 `low` / `medium` / `high` / `xhigh` / `max`（视模型支持）；不覆盖环境变量 `CLAUDE_CODE_EFFORT_LEVEL` |
| `context` | 设为 `fork` 启用隔离执行 | 在独立子代理中执行正文任务，不带当前对话历史 |
| `agent` | `context: fork` 使用的子代理类型 | 可选 `Explore`、`Plan`、`general-purpose`（默认）或 `.claude/agents/` 自定义子代理 |
| `background` | `context: fork` 是否后台运行 | 默认 `true`；设为 `false` 则阻塞等待结果后再继续当前回合 |
| `paths` | 仅在匹配文件路径时激活 | Glob 格式，相对主工作目录（子代理、非 Git 仓库或 `cd` 后改按当前工作目录） |
| `shell` | 指定 `` !`cmd` `` 的解释器 | 可选 `bash`（默认）或 `powershell` |
| `hooks` | Skill 作用域生命周期 Hook | 若组织配置 `strictPluginOnlyCustomization` 锁定 `hooks`，会连带使该 Skill 的 `allowed-tools` 失效 |
| `metadata` / `license` / `compatibility` | 开放规范元数据 | Claude Code 仅保留不主动解析；`compatibility` 最长 500 字符 |

### 2. 三种触发模式与 `skillOverrides` 外部覆盖

| 配置方式 | 用户 `/name` 调用 | 模型自动调用 | 常规会话中的上下文占用 |
|---|---|---|---|
| 默认（两者均未禁用） | 支持 | 支持 | 始终加载名称与描述，触发时加载正文 |
| `disable-model-invocation: true` | 支持 | **禁止** | **不占描述预算**，仅手动调用时加载正文（适合 `/deploy`、`/commit` 等有副作用操作） |
| `user-invocable: false` | **禁止**（从 `/` 隐藏） | 支持 | 始终加载名称与描述，适合仅供模型参考的背景知识 |

如果团队仓库里的 `SKILL.md` 不方便直接修改，可在 `.claude/settings.local.json` 或 `settings.json` 中通过 `skillOverrides` 覆盖可见性（或在 `/skills` 菜单中按 `Space` 切换并 `Esc` 保存）：

```json
{
  "skillOverrides": {
    "legacy-context": "name-only",
    "deploy": "off"
  }
}
```

四个可选状态为 `"on"`（名称+描述+菜单）、`"name-only"`（仅名称+菜单，节省描述预算）、`"user-invocable-only"`（对模型隐藏、仅手动调用）、`"off"`（完全隐藏，强行调用返回错误）。注意 `skillOverrides` 不影响插件 Skill（插件通过 `/plugin` 管理）。

### 3. 跨平台（`claude.ai` / Skills API）字段限制

Claude Code 支持上表全部字段，但如果你需要把同一个 `SKILL.md` 上传到 `claude.ai`、通过 Skills API 调用或使用 `anthropics/skills` 的 `package_skill.py` 打包，**只能保留 Agent Skills 开放规范的 6 个字段**：

```text
name, description, license, compatibility, metadata, allowed-tools
```

若出现 `argument-hint`、`disable-model-invocation`、`context` 等 Claude Code 扩展字段，上传或打包会直接报错 `Unexpected key(s) in SKILL.md frontmatter`。此外，`` !`cmd` `` 动态命令注入仅在 Claude Code 本地或云端运行时执行，在 `claude.ai` 网页对话和 Skills API 中不会运行。

---

## 三、参数替换、动态注入与子代理隔离

### 1. 参数与内置路径变量

| 占位符 | 展开内容 | 注意事项 |
|---|---|---|
| `$ARGUMENTS` | 调用时传入的完整参数文本 | 若正文中未出现任何参数占位符，会自动在末尾追加 `ARGUMENTS: <your input>` |
| `$ARGUMENTS[N]` / `$N` | 第 `N` 个位置参数（从 `0` 开始） | 支持引号包裹含空格参数；缺省位置时**保留原样字面文本** |
| `$name` | Frontmatter `arguments` 声明的具名参数 | 按位置顺序映射；缺省时展开为**空字符串** |
| `${CLAUDE_SESSION_ID}` | 当前会话 ID | 适合写入带会话标识的日志文件路径 |
| `${CLAUDE_EFFORT}` | 当前生效的 effort 级别 | 值为 `low` / `medium` / `high` / `xhigh` / `max` |
| `${CLAUDE_SKILL_DIR}` | 当前 `SKILL.md` 所在目录 | 同时在正文和 `allowed-tools` 的 Bash 规则中展开 |
| `${CLAUDE_PROJECT_DIR}` | 项目根目录 | 同时在正文和 `allowed-tools` 中展开 |
| `${CLAUDE_PLUGIN_ROOT}` / `${CLAUDE_PLUGIN_DATA}` | 插件安装目录 / 插件持久化数据目录 | 仅在插件 Skill 中展开 |

如需在正文中写字面金额如 `$1.00`，用单个反斜杠转义 `\$1.00`；传入参数值本身包含 `$1` 或 `$ARGUMENTS` 时会按字面文本插入，不再二次展开。

将 `${CLAUDE_SKILL_DIR}` 同时写进 `allowed-tools` 与正文，可让 Skill 附带的脚本免审批执行：

```yaml
---
name: render-chart
description: Render a chart from a CSV file
allowed-tools: Bash("${CLAUDE_SKILL_DIR}/scripts/render.sh" *)
---

Run `"${CLAUDE_SKILL_DIR}/scripts/render.sh" $0` to render the chart.
```

在终端交互输入时，还可以在一条消息开头连续叠加最多 **6 个**（第 1 个 + 最多 5 个）内联用户可调用 Skill，例如 `/write-tests /fix-issue 123`，末尾的 `123` 会同时作为每个 Skill 的 `$ARGUMENTS`（遇到 `context: fork` 类型的 Skill 或 `-p` 非交互模式时停止向后展开）。

### 2. 动态上下文注入（`` !`command` `` 与 ```` ```! ````）

在渲染发送给模型之前，Claude Code 会先执行 `` !`command` ``（单行，须位于行首或空白符之后）或 ```` ```! ```` 代码块（多行），把标准输出与标准错误直接替换进正文。注入过程**只扫描一次原始文件**，命令输出里的特殊标记不会二次执行。

带动态采集的 PR 摘要模板（`.claude/skills/pr-summary/SKILL.md`）：

```yaml
---
name: pr-summary
description: Summarize changes in a pull request
context: fork
agent: Explore
allowed-tools: Bash(gh *)
---

## Pull request context
- PR diff: !`gh pr diff`
- PR comments: !`gh pr view --comments`
- Changed files: !`gh pr diff --name-only`

## Your task
Summarize this pull request and list high-risk file changes.
```

使用动态注入必须注意的 4 条运行规则：

1. **权限预校验不弹窗**：常规模式下，未命中 `allow` 规则的注入命令不会弹出确认框，而是**直接中止整次 Skill 调用**并报错 `Shell command permission check failed for pattern "..."`。务必在 `allowed-tools` 或权限规则里预放行（在包含 `HEAD` 与 `refs`/`commondir` 的 bare repository 风格目录中，含 `git` 的命令会忽略 Skill 里的 `allowed-tools`，需通过 `/permissions` 授权）。
2. **退出码处理**：默认 Bash 环境下超时时间为 **2 分钟**（与 Bash 工具一致）。除 `grep`、`git diff` 等特定检索/对比命令允许退出码 `1` 外，任何非 0 退出码都会直接中止整次 Skill 调用（报错 `Shell command failed for pattern "..."`）。预期可能返回非 0 的检查脚本，应在末尾加上 `|| true`。
3. **Hook 事件差异**：注入命令在加载阶段执行，**不会**触发 `PreToolUse` Hook，需要审计或拦截时应监听 `PreSkillShellCommand` Hook。
4. **组织级禁用开关**：若在 `settings.json` 中设置 `"disableSkillShellExecution": true`，所有个人、项目、插件、附加目录与同步 Skill 的注入命令都会被替换为 `[shell command execution disabled by policy]`（内置与企业托管 Skill 不受影响）。

### 3. `context: fork` 子代理隔离

设置 `context: fork` 后，Claude Code 会启动一个全新子代理执行 `SKILL.md` 正文：

- **不是对话分叉**：`context: fork` 不会继承当前聊天的上下文历史，正文必须把任务目标写完整；单纯的规范条文（没有明确执行步骤）设 `context: fork` 会导致子代理空转无有效输出。
- **内置代理差异**：`agent: Explore` 与 `agent: Plan` 启动时默认不加载 `CLAUDE.md` 与 `git status`，以压缩体积；需要完整项目规则时使用默认 `general-purpose` 或自定义子代理。
- **前后台与回滚边界**：`context: fork` 默认在后台运行（`background: true`），在主会话非阻塞；但在 `-p` 非交互模式、Agent SDK、设置 `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1`、同一 Skill 仍在运行或定时任务触发时，会自动转为前台等待。需要注意，后台运行的 Fork Skill 修改的文件**不受主会话 `/rewind` 检查点管理**，回退需使用 `git`。

---

## 四、上下文预算、生命周期与内置工具

### 1. 列表预算与压缩截断机制

- **描述列表预算（每轮固定开销）**：所有未禁用自动触发的 Skill 会以「名称 + 描述」列表形式常驻上下文，总字符预算为当前**模型上下文窗口的 1%**。超出预算时，系统从使用频率最低的 Skill 开始裁剪描述，仅保留名称。可通过 `settings.json` 的 `skillListingBudgetFraction`（如设为 `0.02` 提高到 2%）、环境变量 `SLASH_COMMAND_TOOL_CHAR_BUDGET` 调整总预算，或通过 `skillListingMaxDescChars` 调整单条 1,536 字符截断上限。
- **正文的持久化与 `allowed-tools` 作用域**：Skill 被触发后，渲染出的正文作为单条消息保留在会话上下文中（重复调用相同输出内容时不会重复贴入全文）；但 `allowed-tools` 的免审批授权会在**下一条用户消息发出时自动失效**。
- **自动压缩（Auto-compaction）保留配额**：对话触发上下文压缩后，系统会按「最近一次调用时间倒序」重新挂载已用 Skill，每个 Skill 最多保留前 **5,000 token**，所有重挂载 Skill 共享 **25,000 token** 总预算。因此，**最核心的约束必须写在 `SKILL.md` 顶部**。

### 2. 实用内置 Skills 与诊断命令

Claude Code 自带多款基于 Prompt 编排的内置 Skill（可通过 `disableBundledSkills: true` 关闭，`/doctor` 需额外设 `DISABLE_DOCTOR_COMMAND` 或 `skillOverrides` 隐藏）：

- `/doctor` 与 `/doctor prompt-audit`（v2.1.283+）：检查安装健康度、MCP/Skill 上下文占用、过大的 `CLAUDE.md`（可一键迁移至按需加载的 Skill），以及规则冲突审计；v2.1.305+ 在订阅套餐下支持结合近 7 天 `/usage` 数据给出省额度建议。仅查安装环境不在会话内操作可运行终端命令 `claude doctor`。
- `/skill-doctor`（v2.1.252+）：统计本机非内置/非企业 Skill 的上下文成本与实际调用次数，识别长期闲置的高占用 Skill（仅限本机终端运行，不支持 Remote Control 远程连接）。
- `/run`、`/verify`、`/run-skill-generator`：自动探索或录制项目启动与真机验证配方（保存至 `.claude/skills/run-<name>/` 或 `.claude/skills/verify/SKILL.md`）。**v2.1.286+** 起，若会话启动时本地存在名称为 `verify` 或 `simplify` 且允许模型调用的 Skill，Claude Code 会在每次提交代码前（纯文档或测试改动除外）自动指示模型先运行该检查。
- `/claude-api`：接入 Anthropic SDK 的辅助 Skill（代码导入 `anthropic` 或 `@anthropic-ai/sdk` 时自动激活），包含 `cost-optimize`（v2.1.247+，排查缓存/模型/Effort 成本）、`prompt-audit`（v2.1.221+）、`api-version`（v2.1.307+）、`preserved-thinking-migration`（v2.1.282+）等子命令。

---

## 五、6 个高频配置坑与排障命令

1. **Frontmatter 完全没生效，或模型根本匹配不到 Skill**
   - 原因：文件第一行不是 `---`（例如前面多了一行空行或标题），导致整份文档被当成正文；或者 YAML 缩进/冒号格式错误，系统会以空元数据加载正文，导致 `/skill-name` 可手动运行但自动触发失灵；也可能目录/文件名包含零宽字符或 `<` `>` 被静默拒绝。
   - 解决：确保 `---` 处于第 1 行，并用内置校验器检查：

```bash
# 校验项目或个人 Skill 目录的 Frontmatter 格式（v2.1.233+）
claude plugin validate .claude/skills
claude plugin validate ~/.claude/skills
```

2. **Skill 太多导致部分技能不再自动触发**
   - 原因：Skill 列表总长度超过上下文窗口 1% 预算，低频 Skill 的 `description` 被系统静默裁掉，只剩名称。
   - 解决：在会话内运行 `/context` 查看裁剪后实际发给模型的 `Skills` 占用，运行 `/skill-doctor` 找出从未用过的高占用 Skill，在 `skillOverrides` 中将低频项设为 `"name-only"` 或 `"off"`，并把核心触发关键词放在 `description` 最前面。

3. **对话变长或压缩后，Claude 开始漏掉 Skill 里的硬性规则**
   - 原因：Skill 正文只在触发时加载一次，后续回合不会重读文件；发生自动压缩后，每个 Skill 仅保留前 **5,000 token**，且总计超过 **25,000 token** 的较早 Skill 会被整篇丢弃。
   - 解决：把不可妥协的红线（如编辑前拦截、自动格式化）迁移到 `Hooks`（`PreToolUse` / `PostToolUse`）；把最关键的执行要求放在 `SKILL.md` 前半部分，压缩后可手动重新输入 `/skill-name` 恢复全文。

4. **包含 `` !`command` `` 的 Skill 每次运行都直接报错中止**
   - 原因：注入命令未命中允许规则（触发 `Shell command permission check failed`），或脚本返回了非 0 状态码（触发 `Shell command failed`）。
   - 解决：在 Frontmatter 补充准确的 `allowed-tools: Bash(...)`（脚本路径优先使用 `"${CLAUDE_SKILL_DIR}/..."`），并对允许返回非 0 的检测命令追加 `|| true`。

5. **本地正常的 `SKILL.md` 上传到 `claude.ai` 或 Skills API 报错 `Unexpected key(s)`**
   - 原因：`claude.ai` 上传、Skills API 和 `package_skill.py` 仅校验 `agentskills.io` 基础规范的 6 个字段（`name`、`description`、`license`、`compatibility`、`metadata`、`allowed-tools`），不接受 `argument-hint`、`context`、`disable-model-invocation` 等扩展字段。
   - 解决：需要多平台分发时，删去扩展字段，仅保留上述 6 个标准字段。

6. **设置了 `paths` 的 Skill 不触发，或 Monorepo 子目录 Skill 在 `/` 菜单里找不到**
   - 原因：`paths` 默认相对主工作目录匹配，在子代理、非 Git 目录或 `cd` 切换目录后基准会变化；子目录 `.claude/skills/` 启动时不加载，必须等模型实际读写该目录文件后才加载，且**开启沙盒（sandbox）时该自动懒加载机制不生效**。
   - 解决：Monorepo 子目录或独立 git worktree 场景，直接在对应目录启动 `claude`，或在会话内运行 `/cd <subdir>` / `/add-dir <subdir>`（v2.1.257+）提前加载。

常用本地排障命令与会话内指令速查：

```bash
# 1. 终端静态校验所有 SKILL.md 的 YAML Frontmatter（v2.1.233+）
claude plugin validate .claude/skills

# 2. 开启调试输出排查被拒绝的名称（搜索 [names]）或预算超限告警
claude --debug --debug-file /tmp/claude-skills-debug.log

# 3. 无头模式下等待 claude.ai 同步 Skill 下载完成后再执行
CLAUDE_CODE_SYNC_SKILLS=1 claude -p "列出当前可用规范"
```

会话内常用交叉排查命令：`/skills`（查看各来源分组及同步短名冲突说明）、`/reload-skills`（热重载修改后的 `SKILL.md`）、`/context`（核对 Skills 列表实际占用）、`/status`（排查是否因 `allowManagedPermissionRulesOnly` 导致 `allowed-tools` 被企业策略忽略）。

---

## 参考资料

以下内容核对于 2026 年 12 月：

- [Extend Claude with skills (Claude Code Docs)](https://code.claude.com/docs/en/skills)
- [Model pricing (Anthropic Docs)](https://platform.claude.com/docs/en/about-claude/pricing)
