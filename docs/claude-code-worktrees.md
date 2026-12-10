# Claude Code 并行会话与 Git Worktree 隔离实战指南：`--worktree`、`.worktreeinclude`、子代理隔离与排障

多个 Claude Code 会话或子代理同时修改同一个仓库时，如果不做工作区隔离，后写的改动会直接覆盖前一个任务的文件，Git 暂存区也会混在一起。Claude Code 内置了基于 Git Worktree 的隔离机制，给每个会话或子代理分配独立的工作目录和分支，同时复用同一份仓库历史与远程配置。

本文依据 Claude Code 官方文档编写（CLI 参数、版本号、Hook 行为与环境变量核对于 **2026 年 12 月**），整理 `--worktree` 启动与退出清理、隔离边界与共享配置、`.worktreeinclude` 自动拷贝、子代理隔离、非 Git 仓库接入，以及高频报错排查。

---

## 一、基础用法：启动、交互切换与退出清理

### 1. 用 `--worktree`（`-w`）开启隔离会话

在 Git 仓库根目录传入 `--worktree` 或 `-w` 并指定名称，Claude Code 会在仓库根目录的 `.claude/worktrees/<name>/` 下创建独立工作树，并新建分支 `worktree-<name>`：

```bash
# 终端 A：开发认证功能
claude --worktree feature-auth

# 终端 B：并行修复登录跳转 Bug
claude -w fix-login
```

- **省略名称**：直接运行 `claude --worktree` 不传名称时，Claude Code 会自动生成随机名称（例如 `bright-running-fox`）。
- **`.gitignore` 建议**：把 `.claude/worktrees/` 写入项目 `.gitignore`，防止工作树目录在主工作区里显示为未跟踪文件。
- **工作区信任（Workspace Trust）**：交互式启动 `--worktree` 需要当前目录已通过工作区信任确认；如果从未在该仓库运行过 `claude`，需先执行一次 `claude` 完成信任确认，否则 `--worktree` 会报错退出。使用 `-p`（非交互模式）运行 `claude -p --worktree` 时会跳过该信任检查。

### 2. 在会话内动态切换：`EnterWorktree` 与常见缺失原因

在普通交互会话中，可以直接让 Claude「在 worktree 中工作」，Claude 会调用内置工具 `EnterWorktree` 创建并切入新工作树。如果已经在某个工作树中，再次向 `EnterWorktree` 传入 `.claude/worktrees/` 下的目标路径，可直接切换到另一个工作树，原工作树目录保持不变。

当 Claude 试图进入 `.claude/worktrees/` 之外的路径时，Claude Code 会弹出确认提示；该提示无法通过 `EnterWorktree` 权限规则或「don't ask again」跳过，仅在 `bypassPermissions` 模式下跳过。

> [!NOTE]
> **Hook 路径不会随工作树移动**：进入工作树后，Hook 命令里的 `${CLAUDE_PROJECT_DIR}` 仍然指向启动会话时的主仓库根目录；而传入 Hook 的 stdin JSON 中的 `cwd` 字段会更新为当前工作树根目录（若 Claude 执行 `cd` 还会继续变化）。需要操作工作树内文件的 Hook 脚本应读取输入 JSON 的 `cwd`。

如果对话中提示找不到 `EnterWorktree` 或 `ExitWorktree` 工具，通常是因为配置中开启了 `permissions.blockWritesOutsideWorkingDirectories`。该开关启用后，Claude Code 会移除或拒绝这两个工具的调用。此时有三种替代方式：

1. 交互会话直接用 `claude --worktree` 启动；
2. 后台会话改用 `claude --bg --worktree`，或将 `worktree.bgIsolation` 设为 `"none"`，或先手动用 `git worktree add` 在启动目录下建好工作树再让 Claude 编辑；
3. 在会话内运行 `/status` 查看加载的配置文件来源，移除该配置项后重启 Claude Code（若来自组织托管配置需联系管理员调整）。

### 3. 退出时的清理规则

从 Claude Code 创建的 Git 工作树退出交互会话时，程序会自动检查工作区是否存在变更、未跟踪文件、已检出子模块内的未提交改动，以及新提交：

| 工作树退出状态 | Claude Code 的处理方式 |
|---|---|
| 检测到仍有其他会话占用同一工作树 | 保留工作树和分支，终端输出 `Worktree kept at` 提示路径 |
| 工作区干净且为未命名会话 | 自动删除工作树目录及其分支 |
| 工作区干净但属于已命名会话 | 弹窗询问是否保留，方便后续恢复继续 |
| 存在未提交修改、未跟踪文件或新提交 | 弹窗询问保留（Keep）或删除（Remove）；选择删除会一并清理目录和分支 |
| 切换到了其他分支且有新提交 | 弹窗询问；无论保留或删除，都保留该分支及其提交，选择删除仅清理工作树目录与原本创建的工作树分支 |
| 无法验证状态（例如无法统计变更或检查子模块） | 提示具体无法检查的项目并弹窗确认，不自动删除 |

> [!WARNING]
> **gitignored 文件不计入未提交更改**：像 `.env`、本地构建产物这类被 `.gitignore` 忽略的文件不会阻止自动清理。退出工作树前如果需要保留新生成的本地文件，先手动拷贝出来。

使用 `-p` 运行的非交互模式没有退出确认弹窗，Claude Code 不会自动删除工作树，且会保留创建时加上的 `git worktree lock`（直到后续会话的定期清理扫描释放）。手动删除时若提示被锁定，先解锁再删：

```bash
git worktree unlock .claude/worktrees/<name>
git worktree remove .claude/worktrees/<name>
```

---

## 二、隔离边界与共享范围

### 1. Claude Code 如何强制限制跨区修改

通过 `--worktree`（未加 `--tmux`）启动，或通过 `EnterWorktree` 进入工作树后，会话进入隔离状态。以下 4 项检查会同步约束主会话、派生出的子代理以及后台会话：

1. **文件编辑路径检查**：拦截目标路径落回主工作区的 `Edit`、`Write` 和 `NotebookEdit` 调用。
2. **命令工作目录检查**：拦截工作目录解析为主工作区、或无法确认是否离开主工作区的 Bash、PowerShell 与 Monitor 命令。
3. **Git 跨目录重定向检查**：拦截通过 `git -C`、`--git-dir`、`GIT_DIR`、`GIT_WORK_TREE` 或先 `cd` 回主工作区再执行 `git` 的 Bash / Monitor 命令。
4. **动态命令形态检查**：当命令文本无法静态验证是否只操作工作树（例如运行时拼接命令名、语法无法解析、使用 `${!name}` 或 `${ command; }` 展开）时直接拒绝，并提示改写为拆分后的常规命令。该检查无法关闭。

> [!IMPORTANT]
> 上述检查针对工具目标路径、命令工作目录和命令行文本生效，**不会追踪普通 Shell 命令本身写向何处**。例如一条在工作树内运行的 `cp` 或输出重定向依然受 `permissions` 与 `sandboxing` 规则管控，不由工作树隔离拦截。PowerShell 命令目前仅执行工作目录检查。

### 2. 工作树与主工作区共享哪些内容

无论是 `claude --worktree` 还是手动 `git worktree add` 创建的工作树，以下 4 类状态都会与主工作区共享：

- **共享 `.git` 目录**：工作树内的 Git 操作写入主仓库的 `.git` 目录。在启用文件沙盒（sandbox）时，从工作树根目录启动（`--worktree` 的默认方式）可以正常执行 `git commit`；如果在工作树的子目录里直接启动 `claude`，默认可能因写锁路径受限而报 `index.lock` 错误。
- **项目级插件（Plugins）**：主工作区项目作用域启用的插件在工作树中同样加载。
- **Bash 权限永久授权**：在工作树会话中点击「Yes, and don't ask again」时，规则会写入主工作区的 `.claude/settings.local.json`，在主工作区和其他工作树中同样生效，删除工作树后依然保留（Windows 及不以仓库根为配置基准的特殊场景除外）。
- **未跟踪的 Skills、Agents 与 Commands 回退加载**：当工作树根目录没有 `.claude/skills`（例如该目录被 gitignore）时，Claude Code 会回退读取主工作区的项目 Skills（需 Claude Code **v2.1.277** 及以上版本）。`.claude/agents` 与 `.claude/commands` 也遵循同样的回退规则；如果工作树自身存在对应目录，则只加载工作树内的版本。

从桌面端（Desktop）启动的工作树会话则略有不同：settings、Hooks、Skills、Agents、Commands 和 `.mcp.json` 全部从主工作区根目录读取，Hook 的 `${CLAUDE_PROJECT_DIR}` 指向主工作区，只有 `CLAUDE.md` 与 `.claude/rules/` 从工作树目录加载。

---

## 三、子代理隔离、`.worktreeinclude` 与基线分支配置

### 1. 子代理工作树隔离（`isolation: worktree`）

需要多个子代理并行改代码又不互相覆盖时，可以在 `.claude/agents/` 下的自定义子代理 Frontmatter 中声明 `isolation: worktree`，或在对话里直接要求 Claude 为子代理开启 worktree：

```markdown
---
name: refactorer
description: 在多个模块间执行批量重构并跑通测试
isolation: worktree
---

按要求完成受影响文件的重构，运行对应测试并返回修改清单与测试结果。
```

运行结束后的处理逻辑：

- 如果工作树 `git status` 干净且没有新提交，Claude Code 直接清理该工作树；
- 如果包含修改文件、未跟踪文件或新提交，则先保留在 `.claude/worktrees/` 下，等待超出 `cleanupPeriodDays` 天数后由定期清理扫描回收（检查子模块内部改动需 **v2.1.274** 及以上版本）。

需要注意两个细节：

1. **防误删文件锁**：Claude Code 会为运行中的子代理和后台工作树加上 `git worktree lock`，防止并发清理删掉正在使用的目录；进程退出后定期扫描会自动解锁，但用户手动执行 `git worktree lock` 加的锁不会被程序自动释放。
2. **指令加载边界**：子代理在 `.claude/worktrees/` 下的独立工作树运行时，其启动指令继承自发起它的主会话，**读取工作树内文件时不会加载工作树分支上不同的根目录 `CLAUDE.md` 或 `.claude/rules/`**。

### 2. 用 `.worktreeinclude` 自动拷贝忽略文件

由于工作树是全新检出的跟踪文件视图，主工作区中被 `.gitignore` 忽略的 `.env`、本地密钥文件默认不会带过去。在项目根目录放置 `.worktreeinclude`，即可在每次创建 Git 工作树时（含 `--worktree`、子代理隔离和桌面端并行会话）自动拷贝：

```text
# .worktreeinclude（语法与 .gitignore 相同）
.env
.env.local
config/secrets.json
```

匹配规则有两个约束：

- **必须同时满足两项条件**：文件路径既要匹配 `.worktreeinclude` 中的模式，又必须确实被 `.gitignore` 忽略，已受 Git 跟踪的文件不会被重复拷贝。
- **整目录忽略时的 `**/` 匹配**：如果目标文件位于被 `.gitignore` 整目录忽略的文件夹内，以 `**/` 开头的模式只有当目录本身匹配该模式，或 `**/` 后的第一段目录名正好在该目录路径中时才会生效（例如 `**/.claude/skills/*.md` 可以命中被整目录忽略的 `.claude/`）。若需从被整目录忽略的 `vendor/` 下拷贝配置，应写成 `vendor/**/config.json` 而不是 `**/config.json`（该行为在 **v2.1.239** 引入；此前版本要求整忽略目录本身匹配模式才拷贝）。

### 3. 基线分支（`worktree.baseRef`）、PR/MR 检出与复用重置

新工作树默认从远程仓库默认分支（`"fresh"`）创建，也可以在 `settings.json` 中改为基于当前本地 `HEAD` 创建：

```json
{
  "worktree": {
    "baseRef": "head"
  }
}
```

| 配置项值 | 分支起点 | 适用场景与行为细节 |
|---|---|---|
| `"fresh"`（默认） | 远程默认分支（`origin/HEAD`，通常为 `main`） | 若超过 24 小时未拉取远程，会尝试静默 fetch（最长等待 5 秒，需交互输密码/确认 SSH 主机时直接按失败处理并回退到本地缓存或 `HEAD`） |
| `"head"` | 当前本地 `HEAD` | 保留本地尚未推送的提交和当前分支改动，适合让子代理在当前开发进度上继续工作（注意在工作树内启动时，`head` 解析为该工作树的 `HEAD`） |

`worktree.baseRef` 不支持直接填写某个分支名；如果需要从指定已有分支创建工作树，请使用手动 `git worktree add`。

**直接基于 PR / MR 创建工作树**：向 `--worktree` 传入 `#编号`、GitHub PR 链接或 GitLab MR 链接（需加引号避免 `#` 被 Shell 当作注释），Claude Code 会自动拉取对应提交并创建到 `.claude/worktrees/pr-<number>`：

```bash
claude --worktree "#1234"
```

拉取引用规则由 `origin` 域名决定：`github.com` 拉取 `pull/<number>/head`；`gitlab.com` 拉取 `merge-requests/<number>/head`；自建实例按 URL 类型或探测结果选择（若两者指向不同提交会报错 `Cannot use PR/MR #<number>`）。SSH 需要提前通过 `ssh-agent` 加载密钥并完成过一次 `git fetch` 确认主机指纹，否则无交互拉取会报 `Failed to fetch PR/MR #<number>`。

**复用同名工作树的自动重置条件**：传入已存在的工作树名时，Claude Code 默认直接打开原目录；仅当基线为 `"fresh"`，且同时满足「未开启沙盒写入限制、无未提交或未跟踪文件、仍在初始创建分支、无独立提交或提交已合入默认分支且远程分支已删」时，才会自动重置回默认分支最新提交。启用沙盒且使用 `"fresh"` 基线时，建议先手动 `git fetch origin`，再用新名字启动工作树。

---

## 四、恢复会话、手动管理与非 Git 仓库接入

### 1. 恢复工作树会话的三种情况

1. **显式指定工作树恢复**：在主工作区运行 `claude --worktree <name> --resume <session-id>`。如果 `.claude/worktrees/` 下的目录名包含 `+` 号（路径中斜杠转换而来），传参时需把 `+` 改回 `/`。
2. **仅用 `--resume` / `--continue` 恢复**：只要原会话未在退出时删除工作树，在交互式恢复、`-p` 非交互恢复或 Agent SDK 恢复时，Claude Code 会校验该工作树仍为独立于主工作区的有效 checkout 并自动切回隔离状态（注意：**v2.1.212** 之前的版本在 `-p` 非交互恢复时不会自动回切）。若使用 `--fork-session`，则会在当前启动目录创建分叉会话，原工作树保持不动。
3. **从哪里发起恢复**：对于 `.claude/worktrees/` 下由 Claude Code 创建的 Git 工作树，从主工作区或工作树内部执行 `--resume` 均可回切；如果是手动 `git worktree add` 建在外部的工作树、无 Git 元数据的 Hook 工作树，或处于子目录中，必须从主工作区发起恢复，否则会被拒绝。

### 2. 手动用 Git 管理工作树

当需要检出仓库里**已经存在的分支**，或想把工作树放到仓库目录树之外时，直接用原生 Git 命令创建后进入目录启动 `claude`：

```bash
# 基于已有分支 fix-issue-456 创建外部工作树
git worktree add ../project-bugfix fix-issue-456
cd ../project-bugfix
claude

# 查看与清理
git worktree list
git worktree remove ../project-bugfix
```

### 3. 非 Git 版本控制：`WorktreeCreate` 与 `WorktreeRemove` Hook

如果项目使用 SVN、Perforce 或 Mercurial，可以在 `settings.json` 中配置 `WorktreeCreate` 和 `WorktreeRemove` Hook 替换默认 Git 逻辑。在非 Git 仓库运行 `/batch` 技能（把大任务拆分为多个工作树子代理）也依赖这两个 Hook，且要求 Claude Code **v2.1.281** 及以上版本。

配置时需注意 Hook 契约：

- Hook 开启后 `.worktreeinclude` **不会生效**，必须在 Hook 脚本内自行复制 `.env` 等本地文件；
- 命令型 Hook（`type: "command"`）必须把**创建的目录路径输出在 stdout 的最后一行**，所有工具日志都要重定向到 stderr（`>&2`）；HTTP 型 Hook 需返回 `{"hookSpecificOutput": {"hookEventName": "WorktreeCreate", "worktreePath": "/abs/path"}}`；
- Hook 创建的目录必须位于**任何 Git 仓库目录之外**，否则 Git 仍会把路径解析到外层仓库导致隔离校验拒绝；
- 若同时使用 `--worktree` 与 `--tmux`，Claude Code 会在加载插件前创建工作树，因此插件提供的 `WorktreeCreate` Hook 不会生效，必须写在 `settings.json` 中（而在 **v2.1.300** 之前，单独使用 `--worktree` 也不会触发插件里的 `WorktreeCreate` Hook）；
- 子代理或 workflow agent 结束时，Claude Code 不会自动调用 `WorktreeRemove`，需按需自行清理；`WorktreeRemove` 通过输入 JSON 的 `worktree_path` 接收路径，且 Claude Code 不会删除 Hook 自行创建的分支。

以下是 SVN 接入示例配置（写入 `.claude/settings.json` 或 `~/.claude/settings.json`）：

```json
{
  "hooks": {
    "WorktreeCreate": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash -c 'NAME=$(jq -r .name); DIR=\"$HOME/.claude/worktrees/$NAME\"; svn checkout https://svn.example.com/repo/trunk \"$DIR\" >&2 && echo \"$DIR\"'"
          }
        ]
      }
    ],
    "WorktreeRemove": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash -c 'DIR=$(jq -r .worktree_path); rm -rf \"$DIR\"'"
          }
        ]
      }
    ]
  }
}
```

---

## 五、高频报错与踩坑排查

| 报错关键词 / 现象 | 常见根因 | 排查与处理方法 |
|---|---|---|
| 符号链接路径报错（Worktree creation fails on a symlinked path） | `.claude`、`.claude/worktrees` 或目标目录本身是符号链接（**v2.1.212** 起强制拦截防止写到仓外） | 移除对应路径上的 symlink 后重试 |
| Git LFS 文件在工作树里变成文本指针 | 运行过 `git lfs install --local` 把 filter 写进了仓库本地 `.git/config`；出于安全考虑（**v2.1.247** 起），Claude Code 创建工作树时默认跳过仓库自身的 filter driver | 改用全局 `git lfs install`，或进入工作树后手动执行 `git lfs pull` |
| `The repository git config has a conditional include (includeIf)` 或 `Git was not run: ... sets <key>` | 仓库 `.git/config` 内包含 `includeIf` 或 `lfs.customtransfer.<name>.path` 等可执行扩展配置 | 将合法配置迁移到全局 `~/.gitconfig`，清理仓库本地 `.git/config` 中的敏感条目后重试 |
| `Refusing to use <path> as an isolation worktree`（后缀 `launch from the parent checkout` / `it contains the protected checkout`） | 从工作树内部启动了恢复，或者工作树路径把主工作区包在了里面（如返回了 `$HOME`） | 回到主工作区目录重新执行恢复；确保 Hook 或 `EnterWorktree` 返回的目录不包含主仓库 |
| `has git metadata that could not be resolved`（主工作区提示） | 主仓库 `.git` 权限异常、触发 `dubious ownership`，或 **v2.1.302** 之前配合 Git 2.56+ 时主工作区存在指向失效路径的游离 `.git` 文件 | **切勿删除工作树目录**；修复主工作区 Git 权限或升级 Claude Code 后重试 |
| `-p` 或 Agent SDK 恢复失败且 `stream-json` 报 `startup_failure_reason` | 非交互模式拒绝不安全工作树或无法验证工作树时直接中止，并在 `result` 的 `startup_failure_reason` 中返回 `worktree_unverified` 或 `worktree_resume_refused`（**v2.1.274** 起） | 根据 `errors` 字段末尾描述对症处理；若提示绑定已清除，下次恢复会回到主目录无隔离运行（如禁用了 transcript 写入则需加 `--fork-session`） |
| `belongs to a different repository` / `is a leftover worktree` | 移动或复制整个项目目录后，Git 内部记录的 worktree 路径仍指向旧位置 | 换一个新的工作树名称，或确认目录无未保存改动后删除残留目录重试（复制后同路径可能报 `is already checked out`） |
| `Can only use --worktree in a git repository` | 当前目录不是 Git 仓库且未配置 `WorktreeCreate` Hook | 先 `git init` 并创建至少一次提交，或配置非 Git VCS 的 `WorktreeCreate` Hook |

---

## 参考资料

- [Run parallel sessions with worktrees - Claude Code Docs](https://code.claude.com/docs/en/worktrees)
- [Run agents in parallel - Claude Code Docs](https://code.claude.com/docs/en/agents)
- [Hooks reference (WorktreeCreate / WorktreeRemove) - Claude Code Docs](https://code.claude.com/docs/en/hooks)
- [Create custom subagents - Claude Code Docs](https://code.claude.com/docs/en/sub-agents)
