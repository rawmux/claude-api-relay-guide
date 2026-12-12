# Claude Code Bash 沙箱隔离实战指南：开启配置、文件/网络/凭据规则与排障

让 Claude Code 跑构建、装依赖、执行测试时，终端会频繁弹出命令确认提示；如果为了图省事直接放开全权限，误删家目录文件或把本地凭据发往未知域名的风险又会骤增。Claude Code 内置了操作系统级别的 **Bash 沙箱（Bash Sandboxing）**，能在不依赖外部容器的情况下，直接由操作系统限制 Shell 命令的写入路径、出站域名和本地凭据读取。

本文依据 Claude Code 官方文档编写（配置键名、版本号要求、默认规则与排障方式核对于 **2026 年 12 月**），整理 Bash 沙箱与权限系统的协作顺序、开启与自检方法、文件系统/网络/凭据配置、严格模式与 `excludedCommands` 边界，以及高频报错排查。

---

## 一、沙箱工作机制与边界

### 1. 权限检查与沙箱隔离的两步顺序

Claude Code 执行一条 Shell 命令时，会先过权限系统，再进操作系统沙箱：

1. **权限系统（Permissions）决定「能不能执行」**：先匹配 `permissions` 中的 `deny` / `ask` / `allow` 规则以及当前权限模式（如默认手动确认、`acceptEdits`、`auto`、`bypassPermissions`）。
2. **Bash 沙箱（Sandboxing）限制「执行时能碰什么」**：命令启动后，由底层 OS 机制（macOS 使用 Seatbelt，Linux 与 WSL2 使用 `bubblewrap` + `socat`）限制写路径，并通过本地网络代理过滤出站域名。

默认未开启沙箱时，`touch ~/notes.txt` 会直接写入用户家目录；开启沙箱后，在 `~/my-app` 启动的会话中运行同一条命令，Linux/WSL2 会直接报错 `Read-only file system`，macOS 会报错 `Operation not permitted`。

### 2. 覆盖范围与沙箱外运行项

并非所有工具都运行在沙箱内，配置前先分清边界：

| 类别 | 是否受 Bash 沙箱约束 | 说明 |
|---|---|---|
| `Bash`、`PowerShell`、`Monitor` 工具及子进程 | 是 | 包含其中启动的构建工具、测试脚本、Subagents |
| 内置文件与网页工具（`Read`、`Edit`、`Write`、`WebFetch`、`WebSearch`） | 否 | 由 Claude Code 进程直接执行，仅受 `permissions` 规则与权限模式控制（若通过 `sed` 等 Shell 命令改文件则受沙箱限制） |
| 扩展进程（Hooks、本地 MCP Server、Plugin LSP/Monitor、Mods、`statusline`、`apiKeyHelper`） | 否 | 以当前用户完整权限运行 |
| 排除与逃生命令（`excludedCommands`、`!` 前缀交互命令、失败后通过 `dangerouslyDisableSandbox` 重试） | 否 | 直接在宿主机环境执行 |
| Worktree 内部执行的 Git 操作与 Computer Use 控制的桌面应用 | 否 | 由 Claude Code 主进程直接管理 |

> [!WARNING]
> **Bash 沙箱不是绝对安全边界**：任何能控制 Claude 执行命令的输入（例如恶意仓库里的指令）都有机会绕过单层 Bash 沙箱，比如诱导 Claude 申请在沙箱外重试命令，或把脚本写入可写目录后等待后续在沙箱外执行。如需强隔离，应将 Claude Code 运行在容器或虚拟机中，并开启 `sandbox.allowUnsandboxedCommands: false`。

---

## 二、前置依赖、开启方式与生效自检

### 1. 操作系统前置条件

- **macOS**：内置系统级沙箱支持，无需安装额外依赖。
- **Linux 与 WSL2**：需要安装 `bubblewrap` 与 `socat`。Debian / Ubuntu 安装命令：

```bash
sudo apt-get install bubblewrap socat
```

安装后重启 Claude Code。如果 Ubuntu 启用了 AppArmor 限制导致 `bubblewrap` 无法创建用户命名空间，需按后文第四节添加 AppArmor 规则。
- **Windows**：原生 Windows 不支持 Bash 沙箱，需在 WSL2 中运行 Claude Code 并安装上述两个包。

### 2. 两种沙箱模式对比

| `/sandbox` 中的模式 | 对应配置 | 行为与适用场景 |
|---|---|---|
| **Sandbox commands, with regular permissions**（默认） | `"autoAllowBashIfSandboxed": false` | 沙箱化命令仍按 `permissions` 规则和权限模式决定是否询问；适合仍需逐条审核命令的场景 |
| **Sandbox commands, with auto-allow** | `"autoAllowBashIfSandboxed": true` | 大多数沙箱内 Bash 命令免确认自动放行，显著减少弹窗；自 **v2.1.324** 起默认关闭，须手动开启 |

需要注意以下几类例外，即使开启了 `auto-allow` 仍会弹窗或受限：
- 命中 `Bash(...)` 的 `deny` 规则，或命中 `ask` 规则（例如 `Bash(git push *)`）；
- 命令参数包含受 `Read` / `Edit` 拒绝规则保护的路径（**v2.1.345+**，即使该路径在 `allowRead` 中）；
- 顶层 `rm` / `rmdir` 指向系统关键路径；
- `Monitor` 与 `PowerShell` 工具（`auto-allow` 仅覆盖 `Bash` 工具）；
- 处于 `plan` 或 `auto` 权限模式（**v2.1.345+** 起，`auto-allow` 不再绕过 `auto` 模式的分类器审查）；
- 以环境变量赋值开头的命令（如 `FOO=bar npm test`）。

### 3. 开启与自检步骤

- **单项目开启**：在会话中输入 `/sandbox`，在 **Mode** 标签页选择对应模式，配置会写入当前项目的 `.claude/settings.local.json`。如果面板只显示 **Dependencies** 标签页，说明缺少 `bubblewrap`/`socat` 或系统限制未解除。
- **全局开启**：写入 `~/.claude/settings.json`：

```json
{
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": true
  }
}
```

配置完成后，建议切到 **Manual** 权限模式、进入任意非家目录的项目，让 Claude 连续运行两条探针命令确认沙箱确实生效（若弹窗询问是否在沙箱外重试，务必选 **No**）：

```bash
touch ~/sandbox-probe
curl --noproxy '*' https://example.com
```

预期结果：
1. 第一条命令失败并报 `Read-only file system`（Linux/WSL2）或 `Operation not permitted`（macOS）；若 `~/sandbox-probe` 被创建出来，说明沙箱未运行，执行 `/sandbox` 或 `/status` 检查状态后记得清理该文件。
2. 第二条命令失败并报 `Could not resolve host`。

---

## 三、文件系统、网络与凭据规则详解

### 1. 文件系统读写规则与路径前缀陷阱

默认情况下，沙箱内命令可以读取宿主大部分文件（除默认隐藏的凭据目录外），并仅能写入**当前工作目录**、**系统每用户临时目录（`$TMPDIR`）**、通过 `--add-dir` / `/add-dir` / `permissions.additionalDirectories` 添加的目录，以及 `/tmp/claude`、`~/.npm/_logs`。

部分敏感配置文件即使位于工作目录内，默认也会禁止沙箱写入（包括 `.claude` 配置文件、`.mcp.json`、`.git/hooks`、`.git/config`、`.zshrc`、`.vscode`、`.idea` 及 `~/.claude` 大部分内容）；可在 `/sandbox` 的 **Config** 标签页查看 **Writes denied** 行确认完整列表。

在 `sandbox.filesystem` 中自定义 `allowWrite`、`denyWrite`、`denyRead`、`allowRead` 时，**路径前缀与 `permissions` 规则不同**：

| 写法 | `sandbox.filesystem.*` 中的含义 | `Read(...)` / `Edit(...)` 规则中的含义 |
|---|---|---|
| `/tmp/build` | 绝对路径 `/tmp/build` | 相对于配置根目录的相对路径 |
| `//tmp/build` | 绝对路径 `/tmp/build` | 绝对路径 `/tmp/build` |
| `~/work` | `$HOME/work` | `$HOME/work` |
| `./output` 或 `output` | 项目配置相对项目根；用户配置相对 `~/.claude` | 相对当前文件或配置根 |

Linux 与 WSL2 还有两个平台约束需要留意：
- **目录必须预先存在**：加入 `allowWrite` 的目录如果尚未创建，写入仍会报 `Read-only file system`。
- **通配符受限**：在 Linux/WSL2 上，`allowWrite` 和 `denyWrite` **只支持尾部 `/**`**（`./src/*` 不会匹配 `src` 下文件，应直接写 `./src`）；`denyRead` 与 `allowRead` 的非尾部通配符必须放在完整路径的第一级目录名之后（如 `/srv/**/*.pem` 有效，而 `/**/*.pem` 无效）。
- **禁止放开 `$PATH` 与 Shell 启动文件**：切勿把 `~/.bashrc`、`/usr/local/bin` 等加入 `allowWrite`，防止沙箱内命令写入可执行脚本后在沙箱外触发。

如果希望彻底禁止沙箱内命令读取工作目录外的个人文件，可在 **v2.1.257+** 中设置 `"permissions": { "blockReadsOutsideWorkingDirectories": true }`。

### 2. 网络代理、域名白名单与本地端口

启用沙箱后，OS 会阻断命令的直接对外网络连接，强制流量经过 Claude Code 启动的本地代理。代理按以下规则放行或拦截：

- `sandbox.network.allowedDomains`：支持精确域名（`github.com`）、子域名通配符（`*.npmjs.org`）、带端口限制（`api.example.com:443`）以及带括号的 IPv6（`"[::1]:443"`）。**不支持中间或尾部通配符**（`example.*` 无效），且裸域名不自动覆盖子域名（`bitbucket.org` 不包含 `ssh.bitbucket.org`）。
- `sandbox.network.deniedDomains`：优先级高于 `allowedDomains`，即使命中通配符也会拦截，且在托管配置下仍会从各级配置文件合并。
- `sandbox.network.strictAllowlist`：设为 `true` 时，白名单之外的所有域名直接静默拒绝，不再弹窗询问。
- `WebFetch(domain:...)` 权限规则也会自动同步进沙箱的域名放行/拒绝列表。

关于本地服务与 Unix Socket 的跨平台差异：

| 需求 | macOS 配置 | Linux / WSL2 配置 |
|---|---|---|
| 监听或连接 `localhost` 端口 | `"sandbox.network.allowLocalBinding": true` | 该键无效（每个沙箱进程拥有独立 loopback），需把对应命令加入 `excludedCommands` |
| 访问 Unix Socket（如 Docker / SSH Agent） | `"sandbox.network.allowUnixSockets": ["~/.ssh-agent.sock"]` | `allowUnixSockets` 无效，须用 `"allowAllUnixSockets": true`（注意这会同时放开 Docker socket 与 WSL2 的 Windows interop socket） |

### 3. 默认隐藏凭据与 `mask` 透明代注入

自 **v2.1.341** 起，除非将 `sandbox.credentials.preset` 设为 `"none"`，否则沙箱默认对命令隐藏以下 9 类常见凭据位置（`Read` 工具与沙箱外进程仍可读取，需配合 `Read(~/.aws/**)` 拒绝规则加固）：

| 凭据类型 | 默认隐藏路径 |
|---|---|
| SSH | `~/.ssh`（保留 `known_hosts`、`allowed_signers` 及最多 100 个 `*.pub` 公钥） |
| AWS / GCP / Azure | `~/.aws`、`~/.config/gcloud`、`~/.azure` |
| Okta / Vault | `~/.okta`、`~/.vault-token` |
| Terraform / GnuPG | `~/.terraform.d/credentials.tfrc.json`、`~/.terraformrc`、`~/.gnupg` |
| Claude Code | 本地登录凭据文件 |

注意：`.npmrc`、`~/.kube/config`、环境变量（如 `GITHUB_TOKEN`）、macOS Keychain 以及 `~/.claude.json` 中保存的 API Key **不在默认隐藏列表中**，需在 `sandbox.credentials` 中显式配置。

除直接 `"mode": "deny"` 外，`sandbox.credentials` 还支持 `"mode": "mask"`：沙箱内命令只能看到占位符（如假密钥或按字段脱敏后的 JWT），当流量经过开启了 `tlsTerminate` 的沙箱代理发往指定 `injectHosts` 时，由代理在出站侧替换为真实凭据。配置示例（写入 `~/.claude/settings.json`，`mask` 条目在项目级配置中会被忽略）：

```json
{
  "sandbox": {
    "credentials": {
      "files": [
        { "path": "~/.pgpass", "mode": "deny" },
        {
          "path": "~/.config/gh/hosts.yml",
          "mode": "mask",
          "extract": "oauth_token:\\s*(\\S+)",
          "onExtractNoMatch": "deny",
          "injectHosts": ["api.github.com"]
        }
      ],
      "envVars": [
        { "name": "NPM_TOKEN", "mode": "deny" },
        {
          "name": "GITHUB_TOKEN",
          "mode": "mask",
          "injectHosts": ["api.github.com"]
        }
      ]
    },
    "network": {
      "tlsTerminate": {},
      "allowedDomains": ["api.github.com"]
    }
  }
}
```

> [!NOTE]
> `files` 中的 `mask` 模式目前仅在 Linux 与 WSL2 支持占位符替换；在 macOS 上，`files` 的 `mask` 条目会按 `deny` 不可读处理。若文件超过 8 MiB、非 UTF-8 或使用通配符路径，也会回退为 `deny`。

---

## 四、严格模式、`excludedCommands` 与推荐配置模板

### 1. 关闭逃生通道：严格模式与强制沙箱启动

- `"sandbox.allowUnsandboxedCommands": false`（即 `/sandbox` → **Overrides** 中的 **Strict sandbox mode**）：彻底忽略 Claude 发起的 `dangerouslyDisableSandbox` 参数，禁止命令在沙箱失败后申请沙箱外重试（用户在用户级配置设 `false` 可覆盖项目级的 `true`，需 **v2.1.285+**）。
- `"sandbox.failIfUnavailable": true`：如果系统缺少依赖或环境不支持导致沙箱无法启动，直接退出或拒绝执行命令，而不是静默回退为无沙箱裸跑（可在会话内用 `/status` 查看 `Sandbox not running` 原因，需 **v2.1.327+**）。

### 2. `excludedCommands` 匹配规则与常见失效原因

对于确实不兼容沙箱的工具（例如 `docker compose`），可配置 `sandbox.excludedCommands` 使其在沙箱外运行。但它不是单纯的字符串包含匹配，**以下形态即使命中前缀仍会被强制留在沙箱内**：

- 复合命令中只有部分命中（例如仅配 `docker *`，执行 `npm ci && docker build .` 时整条命令仍走沙箱）；
- 包含 `cd`、`pushd`、`popd`（例如 `cd build && docker compose up`）；
- 包含命令替换、`if`/`for` 控制流、子 shell 或输入输出重定向（`2>&1` 除外，如 `docker build . > build.log` 或 `<<EOF` 会留沙箱）；
- 命令行前带环境变量（如 `AWS_PROFILE=prod aws s3 ls` 在 `aws *` 下仍进沙箱）或以 `sudo`、`eval`、`xargs`、`unshare` 开头；
- `git clone` / `git init` / `git worktree add` 目标路径含绝对路径、`~` 或 `..`；
- Linux/WSL2 下设置了 `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1` 时，`excludedCommands` 整体会被忽略。

### 3. 日常开发推荐配置模板（`~/.claude/settings.json`）

以下配置开启全局沙箱、启用沙箱内自动放行、禁用沙箱外重试、隐藏常见额外凭据，并预放行常用代码托管与包仓库域名：

```json
{
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": true,
    "allowUnsandboxedCommands": false,
    "excludedCommands": ["docker compose *"],
    "filesystem": {
      "denyRead": ["~/.pgpass", "~/.npmrc"]
    },
    "credentials": {
      "envVars": [
        { "name": "NPM_TOKEN", "mode": "deny" }
      ]
    },
    "network": {
      "allowedDomains": [
        "github.com",
        "*.githubusercontent.com",
        "registry.npmjs.org",
        "pypi.org",
        "files.pythonhosted.org"
      ],
      "strictAllowlist": false
    }
  }
}
```

---

## 五、高频报错与排障对照表

排障时可按 `Ctrl+O` 打开 Transcript 查看完整命令报错，或运行 `/status` 检查生效的配置来源。

| 报错现象或关键词 | 根因 | 解决方式 |
|---|---|---|
| `CONNECT tunnel failed, response 403` / `Connection blocked by network allowlist` | 目标域名未加入白名单、命中 `deniedDomains` 或 `WebFetch` 拒绝规则 | 将域名加入 `sandbox.network.allowedDomains`；若原因提示 `not in this command's allowed_domains`，说明处于 `auto` 模式且 Claude 未在命令参数声明该域名 |
| `resolved to a loopback address` | 白名单中的本地测试域名解析到了回环地址 | 在 `allowedDomains` 同时填入 IP 与端口，例如 `["myapp.test:3000", "127.0.0.1:3000"]` |
| `Network is unreachable` / `Operation not permitted`（`ssh`、`dig`、数据库客户端） | 这类工具忽略 `HTTPS_PROXY` 环境变量，直连被 OS 拦截 | 将对应最小命令前缀加入 `sandbox.excludedCommands` |
| `gh`、`gcloud`、`terraform` 在 macOS 报 TLS 校验失败 | macOS 沙箱默认阻断访问系统证书校验服务 `com.apple.trustd.agent` | 推荐将工具加入 `excludedCommands`；若使用自定义 MITM 代理可设 `sandbox.enableWeakerNetworkIsolation: true` |
| `aws`、`gcloud`、`az`、`vault` 提示未登录，或 GPG/SSH 提交报 `No secret key` / `Permission denied (publickey)` | **v2.1.341+** 默认隐藏 `~/.aws`、`~/.ssh`、`~/.gnupg` 等凭据目录，且默认阻断 SSH Agent socket | 对 `aws` / SSH 私钥文件可将其路径加入 `sandbox.filesystem.allowRead`（SSO/AssumeRole 另需建好 `~/.aws/cli/cache` 与 `~/.aws/sso/cache` 并加入 `allowWrite`）；`gcloud`/`az`/GPG 签名建议走 `excludedCommands` 或在外部终端提交 |
| `jest` 卡死或报错 | `watchman` 与沙箱不兼容 | 改用 `jest --no-watchman` |
| `Unable to create '.../index.lock'` | 在 Git 仓库子目录启动 Claude Code，导致仓库根 `.git` 目录处于可写目录之外 | 退出并在 Git 仓库根目录（或 Worktree 根目录）重新启动 `claude` |
| `could not lock config file .git/config` 或 `unable to unlink old` | `.git/config` 等属于受保护路径，沙箱禁止写入 | 在 Claude Code 外部终端执行 `git config` 或完成中断的 merge/checkout |
| `Sandboxed commands can't write through your symlinked home folder` | 家目录路径包含符号链接，`~/` 规则无法穿透 | 执行 `cd ~ && /bin/pwd -P` 查出真实路径（如 `/data/you`），先为各级 `deny` 规则补真实路径，再为 `allowWrite`/`allowRead` 补真实路径 |
| Linux/WSL2 出现 0 字节只读占位文件，或 `HEAD`/`objects`/`refs` 目录被重命名为 `*.claude-sandbox-quarantine-<hex>` | 沙箱保护路径的挂载掩码在异常中断后残留，或新目录结构触发了裸仓库防护 | 运行 `claude doctor` 按指引清理残留 mask 文件；对被隔离的 `objects`/`refs`，关闭会话并移走同级 `HEAD` 后改回原名 |
| `Ubuntu's AppArmor restriction on user namespaces stops bubblewrap here` | Ubuntu 内核启用了 `kernel.apparmor_restrict_unprivileged_userns=1` | 执行官方 AppArmor 配置写入 `/etc/apparmor.d/bwrap` 并 `sudo systemctl reload apparmor`，或临时 `sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0` |
| 容器内报 `Can't mount proc on /newroot/proc` | 非特权容器禁止内部 `bubblewrap` 挂载新 `/proc` | 确认外层容器已有足够隔离后，设置 `sandbox.enableWeakerNestedSandbox: true` |
| `Sandbox settings can't be changed here` | 托管配置或命令行 `--settings` 锁定了 `sandbox.enabled` 等键 | 运行 `/status` 查看 **Setting sources**，移除 `--settings` 覆盖或联系管理员 |
| `Sandboxing needs WSL2` | 当前运行在 WSL1 | 在 PowerShell 执行 `wsl --set-version <distro> 2` 升级到 WSL2 |

Ubuntu 添加 `bubblewrap` AppArmor Profile 完整命令：

```bash
sudo tee /etc/apparmor.d/bwrap > /dev/null <<'EOF'
abi <abi/4.0>,
include <tunables/global>

profile bwrap /usr/bin/bwrap flags=(unconfined) {
  userns,
  include if exists <local/bwrap>
}
EOF
sudo systemctl reload apparmor
```

---

## 六、参考资料

- [Bash sandboxing overview — Claude Code Docs](https://code.claude.com/docs/en/sandboxing)
- [Set up Bash sandboxing — Claude Code Docs](https://code.claude.com/docs/en/sandbox-setup)
- [Bash sandboxing reference — Claude Code Docs](https://code.claude.com/docs/en/sandbox-reference)
- [Troubleshoot Bash sandboxing — Claude Code Docs](https://code.claude.com/docs/en/sandbox-troubleshooting)
- [Settings reference (Sandbox settings) — Claude Code Docs](https://code.claude.com/docs/en/settings-reference#sandbox-settings)
