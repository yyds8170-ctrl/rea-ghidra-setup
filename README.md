[English](README.en.md) | 简体中文

# REA + Ghidra 云电脑一键部署

[![CI](https://github.com/yyds8170-ctrl/rea-ghidra-setup/actions/workflows/ci.yml/badge.svg)](https://github.com/yyds8170-ctrl/rea-ghidra-setup/actions/workflows/ci.yml)
[![release](https://img.shields.io/github/v/release/yyds8170-ctrl/rea-ghidra-setup)](https://github.com/yyds8170-ctrl/rea-ghidra-setup/releases)
[![license](https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-blue.svg)](LICENSE)
[![platform](https://img.shields.io/badge/platform-Linux%20%7C%20macOS%20%7C%20Windows-lightgrey.svg)](#我该用哪个快速选择)
[![ghidra](https://img.shields.io/badge/Ghidra-12.1.4-4b4a9b.svg)](#版本历史)
[![jdk](https://img.shields.io/badge/JDK-21-orange.svg)](#版本历史)
[![rea](https://img.shields.io/badge/rea-6.9.0-green.svg)](#版本历史)
[![node](https://img.shields.io/badge/Node-24.22.3-blue.svg)](#版本历史)

在云电脑 / Linux 服务器上一键部署 **REA（Reverse Engineer Anything）+ Ghidra**，让 AI 智能体在没有源码的情况下分析二进制、App、抓包，产出带证据的结论。

- **REA**：`github.com/morluto/rea`，开源逆向编排框架（MCP server + CLI），MIT 协议
- **Ghidra**：`github.com/NationalSecurityAgency/ghidra`，NSA 开源反编译引擎，Apache-2.0
- 本仓库仅包含**安装/卸载/验证脚本、技能文件与使用文档**（不内置上述第三方二进制）

> **维护者 / Maintainer：洋洋（[yyds8170-ctrl](https://github.com/yyds8170-ctrl)）**
>
> 本项目是**独立的第三方部署/编排工具**，与 NSA、Ghidra、morluto、REA 及各自权利人**无隶属、无背书、无赞助关系**；「Ghidra」「REA」等名称归各自权利人，本项目仅做指示性说明。第三方版权与许可证始终保留，详见 [NOTICE](NOTICE)、[TRADEMARKS](TRADEMARKS.md)。

## 目录

- [30 秒快速开始](#30-秒快速开始)
- [我该用哪个？（快速选择）](#我该用哪个快速选择)
- [实测结果](#实测结果2026-10ubuntu-2204-x86_64-云电脑)
- [架构示意](#架构示意)
- [常见问题 FAQ](#常见问题-faq)
- [目录树](#目录树)
- [版本历史](#版本历史)

## 30 秒快速开始

```bash
# Linux / macOS
git clone https://github.com/yyds8170-ctrl/rea-ghidra-setup.git
cd rea-ghidra-setup
./rea-ghidra install && ./rea-ghidra verify
```

```powershell
# Windows（免管理员，用户态解压）
git clone https://github.com/yyds8170-ctrl/rea-ghidra-setup.git
cd rea-ghidra-setup
.\rea-ghidra.ps1 install
.\rea-ghidra.ps1 verify
```

不想 clone？也可以一行命令直接跑（脚本会引导你确认安装）：

```bash
# Linux / macOS
curl -fsSL https://raw.githubusercontent.com/yyds8170-ctrl/rea-ghidra-setup/main/install.sh | bash
```

```powershell
# Windows PowerShell
irm https://raw.githubusercontent.com/yyds8170-ctrl/rea-ghidra-setup/main/install.ps1 | iex
```

> 提示：`curl | bash` 前可先 `curl -fsSL <url> -o install.sh` 审阅内容再执行。包管理器（Homebrew / Scoop）
> 资产与步骤见 [packaging/README.md](packaging/README.md)。

装完即得 JDK21 + Ghidra 12.1.4 + 便携 Node 24.22.3，并自动通过 9 项端到端验证。子命令一览与自更新/回滚见 [docs/entry.md](docs/entry.md)。

直接调用 REA 时用统一包装器：`./rea-ghidra run <命令> [--json|--out <文件>|--quiet] [-- 透传...]`，另有 `domains` 与 `d1..d10` 领域入口（校验命令归属、叠加稳定退出码 0/2/3/4），详见 [docs/command-wrapper.md](docs/command-wrapper.md)。

能力地图里"本机可测/需安装工具"的命令已由 `scripts/run-domain-cases.sh` 纳入 Linux CI 自动化断言（多格式 pyc/sqlite/wasm/pcap、objdump/pwntools/gdb/rizin、平台自检；前置缺失显式 skip），覆盖清单与 passed/skipped 口径见 [docs/domain-cases.md](docs/domain-cases.md)。

打 `v*` 标签发版前的最终验证结论（verify.sh 9/9、完整 CI 9/9、domain-cases 16/0/0、三架构 fixture、MCP 握手、196 命令覆盖矩阵与已知限制）汇总在 [docs/release-validation.md](docs/release-validation.md)。

## 我该用哪个？（快速选择）

```mermaid
flowchart TD
    Q["我在什么环境？"] --> L["Linux / WSL2 / Crostini / 云电脑"]
    Q --> M["macOS（Intel / Apple Silicon）"]
    Q --> W["Windows 10/11 x64"]
    Q --> D["任意宿主，想用容器"]
    L --> LI["bash install.sh && bash verify.sh"]
    M --> MI["bash install-macos.sh && bash verify-macos.sh"]
    W --> WI[".\\install.ps1 && .\\verify.ps1"]
    D --> DI["docker build -t rea-ghidra . && 容器内 verify.sh"]
```

> 不确定时先运行 `bash scripts/detect-env.sh`（识别系统 / 架构 / 运行环境）。下表是不依赖 mermaid 的可靠兜底：

| 系统 / 环境 | 安装 | 验证 | 说明 |
| --- | --- | --- | --- |
| Linux（物理机 / 虚拟机 / WSL2 / 云电脑） | `bash install.sh` | `bash verify.sh` | x86_64 完整；arm64 自动构建 native |
| Windows 10/11 x64（物理机 / 虚拟机 / VDI） | `.\install.ps1` | `.\verify.ps1` | 用户态免管理员；自带 PE fixture |
| macOS（Intel / Apple Silicon） | `bash install-macos.sh` | `bash verify-macos.sh` | Apple Silicon 自动构建 native、去隔离 |
| ChromeOS | 先开 Crostini，再 `bash install.sh` | `bash verify.sh` | 仅 x86_64 完整；arm64 需建 native |
| Docker（任意宿主） | `docker build -t rea-ghidra .` | 容器内 `verify.sh` | 支持 amd64/arm64；或 `docker compose` |

完整的「4 系统 × 5 运行环境」逐项状态见 [平台×环境支持矩阵](docs/platform-support-matrix.md)。

## 实测结果（2026-10，Ubuntu 22.04 x86_64 云电脑）

- JDK 21 + Ghidra 12.1.4 安装并通过 `rea doctor --provider ghidra` 全部检查（含 native decompiler）
- 对含校验/折扣逻辑的 ELF 程序反编译成功，`confidence: observed`，核心逻辑被完整还原。以下为真实输出：

```c
// rea decompile ./demo secret_check 的输出（Ghidra 12.1.4）
int secret_check(int code)
{
  int iVar1;
  int code_local;
  if (code == 0x539) {            // 0x539 = 1337（正确密码）
    iVar1 = 1;
  } else if (code < 0x2329) {     // 0x2329 = 9001
    iVar1 = 0;
  } else {
    iVar1 = 2;
  }
  return iVar1;
}
```

## 架构示意

```mermaid
flowchart LR
    Entry["统一入口 rea-ghidra"] --> Ins["install.sh / install-macos.sh / install.ps1"]
    Ins --> Tools[("~/tools<br/>JDK21 · Ghidra 12.1.4 · 便携 Node 24.22.3<br/>current-ghidra / current-jdk 链接")]
    Tools --> P1["① REA MCP server<br/>↔ Claude / Cursor"]
    Tools --> P2["② Ghidra headless<br/>分析 / 反编译"]
    Tools --> P3["③ export / batch<br/>静态导出 JSON / C"]
```

三条使用路径：① 把 REA 注册为 MCP server，让 Claude/Cursor 直接调用逆向工具；② 用 `rea analyze/decompile` 或 Ghidra headless 做分析反编译；③ 用 `ghidra-export`/`batch-analyze` 把任意二进制批量导出成机器可读 JSON/C，不依赖 REA。

## 一键安装（Linux：物理机 / 虚拟机 / WSL2 / Crostini / 云电脑）

```bash
bash install.sh
source ~/.bashrc    # zsh 用户：source ~/.zshrc
```

> **国内网络用户**：下载慢/超时就用镜像加速（Node/JDK 走 npmmirror、华为云、TUNA，npm 走 npmmirror，仍过官方校验和）：
> ```bash
> REA_MIRROR=cn bash install.sh     # Windows: $env:REA_MIRROR='cn'; .\install.ps1
> ```
> ⚠️ **注意**：Ghidra zip（约 570MB）不走 Node/JDK 那些国内镜像（`REA_MIRROR` 只作用于 Node/JDK/npm），
> 而是走内置的「官方直连 + GitHub 代理池」（`REA_GITHUB_PROXIES`，默认 `gh-proxy.com`，v2.3 起内置，仍过官方 digest 校验）。
> 国内网络如仍遇 `release-assets.githubusercontent.com` 超时：安装器内置指数退避重试 + 断点续传（`curl -fL -C -`），
> 还不行就用**离线包**（`--offline-dir`，见 [docs/offline.md](docs/offline.md)）或设置 `https_proxy` 代理。
> 详见 [docs/mirrors.md](docs/mirrors.md)。默认 `auto` 会自动探测，海外/CI 不受影响。

### 非交互 / 参数化安装（自动化、CI）

不带任何参数时行为与历史完全一致；需要自动化时用命令行参数完全控制，无需任何交互：

```bash
bash install.sh --dry-run                 # 预览将要做什么，不改动系统
bash install.sh --yes                     # 非交互安装（本机已装则幂等跳过）
REA_MIRROR=cn bash install.sh -y --prefix "$HOME/tools"
bash install.sh --yes --skip-node --no-native --provider ghidra
```

Windows PowerShell：`pwsh -File .\install.ps1 -DryRun`、`-Yes -SkipNode` 等。

| 参数（bash / PS） | 作用 |
| --- | --- |
| `--help` / `-Help` | 打印用法并退出 0 |
| `--dry-run` / `-DryRun` | 只打印安装计划，不下载/解压/写环境变量 |
| `--yes` / `-Yes` | 显式非交互（当前安装本就无交互） |
| `--prefix <dir>` / `-ToolsDir <dir>` | 安装根目录（默认 `~/tools`） |
| `--mirror auto\|cn\|global` / `-Mirror` | 镜像模式 |
| `--skip-node` / `-SkipNode` | 不装便携 Node（用系统 Node） |
| `--no-native` / `-NoNative` | 跳过 native decompiler 自动构建 |
| `--provider <名>` / `-Provider` | 设 `REA_ANALYSIS_PROVIDER`（如 `ghidra`） |
| `--offline-dir <dir>` / `-OfflineDir` | 离线包目录 |
| `--ghidra-version/--node-version/--rea-version` | 临时覆盖版本（PS：`-GhidraVersion` 等） |

未知参数打印用法到 stderr 并退出码 **2**。

### 把 REA 接到 MCP 客户端（Claude Desktop / Cursor 等）

装完后用一条命令把 REA 注册为 MCP server（先预览、再确认、自动备份、幂等）：

```bash
bash scripts/mcp-setup.sh --list                 # 检测本机客户端与目标路径
bash scripts/mcp-setup.sh --dry-run --client claude-desktop
bash scripts/mcp-setup.sh --client claude-desktop --yes
bash scripts/mcp-setup.sh --check                # 原生 stdio 握手 + Ghidra provider 自检
```

Windows：`pwsh -File .\scripts\mcp-setup.ps1 -List/-DryRun/-Client claude-desktop -Yes/-Check`。
详见 [docs/mcp.md](docs/mcp.md)。

- 无需 root，JDK 与 Ghidra 装在 `~/tools`，脚本幂等可重复运行；自动识别运行环境与 CPU 架构
- 安装前自动检查磁盘空间（`~/tools` 约 2.6GB、临时目录约 0.8GB）
- 环境要求：Linux **x86_64**（完整支持）或 **arm64**（自动构建 native decompiler）、`curl`、`unzip`、`tar`；REA 6.9 需 Node 22.23.4+ / 24.22.1+ / 26.12.1+（不支持 23/25；缺失时安装器自动装便携 Node 24.22.3）
- 物理机 / 虚拟机 / WSL2 / Docker / 云电脑各环境的差异与注意事项见 [docs/platform-linux.md](docs/platform-linux.md)
- **版本集中管理**：Ghidra / JDK / Node / REA 的锁定版本统一在 [`config/versions.env`](config/versions.env)，升级只改这一个文件；`bash scripts/check-versions.sh` 可检查一致性并探测上游最新版
- 临时覆盖版本仍可用环境变量：`GHIDRA_VERSION=12.1.4 GHIDRA_BUILD=Ghidra_12.1.4_build GHIDRA_DATE=20260921 bash install.sh`

> **其它操作系统 / 运行环境**：Windows、macOS、ChromeOS 以及虚拟机 / WSL /
> Docker / 云电脑（VDI）的安装与验证，请见 [docs/README.md](docs/README.md) 文档导航与
> [平台×环境支持矩阵](docs/platform-support-matrix.md)。

## 一键安装（Windows 10/11 x64，免管理员）

```powershell
git clone https://github.com/yyds8170-ctrl/rea-ghidra-setup.git
cd rea-ghidra-setup
powershell -ExecutionPolicy Bypass -File .\install.ps1   # 推荐 pwsh 7
# 重新打开终端后：
powershell -ExecutionPolicy Bypass -File .\verify.ps1
```

- JDK21 / Ghidra / 便携 Node 全部以**用户态 zip** 解压到 `%USERPROFILE%\tools`，只写用户级环境变量，**不需要管理员**
- Windows x64 的 `win_x86_64` native decompiler 为**官方预编译**；验证用仓库自带预编译 PE fixture，**不需要 C 编译器**
- 物理机 / 虚拟机 / 云电脑 VDI / ARM64（受限）等差异见 [docs/platform-windows.md](docs/platform-windows.md)

## 一键安装（macOS：Intel / Apple Silicon）

```bash
bash install-macos.sh
source ~/.zshrc        # bash 用户：source ~/.bash_profile
bash verify-macos.sh
```

- Apple Silicon 上自动构建 `mac_arm_64` native decompiler（需 Xcode 命令行工具），并解除 Gatekeeper 隔离
- 详见 [docs/platform-macos.md](docs/platform-macos.md)

## 一键安装（ChromeOS：Linux 开发环境 / Crostini）

ChromeOS 本体不能直接运行 JDK/Ghidra；先在 **设置 → 高级 → 开发者 → Linux 开发环境** 打开 Crostini（Debian 容器），然后在「终端」里走与 Linux 完全相同的流程：

```bash
sudo apt update && sudo apt install -y curl unzip tar make gcc build-essential
git clone https://github.com/yyds8170-ctrl/rea-ghidra-setup.git
cd rea-ghidra-setup
bash scripts/detect-env.sh    # 确认 Crostini / 架构 / native 是否需自建
bash install.sh && bash verify.sh
```

- x86_64 Chromebook 完整支持（官方预编译 native）；ARM64 Chromebook 需在容器内构建 `linux_arm_64`（安装器自动处理）
- 详见 [docs/platform-chromeos.md](docs/platform-chromeos.md)

## 不确定该用哪个脚本？先识别环境

```bash
bash scripts/detect-env.sh            # 人类可读：系统 / 发行版 / 架构 / 运行环境 / native 目录 / 推荐安装器
bash scripts/detect-env.sh --shell    # KEY=VALUE，便于脚本 eval
bash scripts/detect-env.sh --json     # JSON
```

可识别 `physical`（物理本机）/ `wsl` / `crostini`（ChromeOS）/ `docker` / `vm`（虚拟机与云电脑 VDI），并给出对应 Ghidra native 目录（`linux_x86_64`、`linux_arm_64`、`mac_arm_64`、`win_x86_64`…）与推荐安装命令。

## 端到端验证

```bash
bash verify.sh
```

脚本会真实编译 `examples/demo` 并调用 Ghidra provider，自动校验：

1. 前置依赖（node / gcc / analyzeHeadless）
2. demo 与 demo_stripped 编译无警告
3. `analyze` 识别 ELF / 架构 / 函数数 / 字符串
4. `decompile secret_check` 置信度 `observed`，且常量 `0x539`（1337）可见
5. `decompile calc_discount` 置信度 `observed`，且常量 `0x32`（50）可见
6. 剥离符号的 `demo_stripped` 仍可被导入分析

全部通过退出码 0，可直接作为 CI 步骤。可覆盖：`REA_VERSION=6.9.0 ./verify.sh`。

## Docker 容器（无需本机安装）

```bash
# 构建镜像（含 JDK21 + 便携 Node 24.22.3 + Ghidra 12.1.4 + 全局 rea）
docker build -t rea-ghidra .

# 分析当前目录下的二进制
docker run --rm -v "$PWD:/workspace" rea-ghidra analyze ./demo --provider ghidra --format json

# 反编译
docker run --rm -v "$PWD:/workspace" rea-ghidra decompile ./demo secret_check --provider ghidra

# 容器内跑自检
docker run --rm --entrypoint bash rea-ghidra /opt/rea-ghidra-setup/verify.sh
```

镜像默认入口为 `rea`，工作目录 `/workspace`，**多架构支持 `linux/amd64` 与 `linux/arm64`**（arm64 镜像内自动源码构建 `linux_arm_64` native decompiler）。也可用 Compose：

```bash
docker compose build
docker compose run --rm rea analyze ./demo --provider ghidra --format json
```

完整说明（多架构 buildx、WSL2/VDI/Crostini、rootless、内存与超时）见 [docs/platform-docker.md](docs/platform-docker.md)。

## 不依赖 REA：原生 Ghidra 批量反编译

如果只想把整个二进制反编译出来（不需要 Node / npm / REA），用 Ghidra 原生脚本：

```bash
# 每个函数一个 .c（默认）
./scripts/ghidra-decompile.sh ./demo ./out

# 合并为一个 decompiled.c
./scripts/ghidra-decompile.sh ./demo ./out combined
```

底层为 `analyzeHeadless -postScript DecompileAll.java`（见 `scripts/`），在本机已实测可批量导出全部函数。

## 使用方法

```bash
# 整体分析（ELF 段结构、函数、字符串等）
npx -y rea-agents@latest analyze ./demo --provider ghidra --format json

# 反编译指定函数
npx -y rea-agents@latest decompile ./demo secret_check --provider ghidra --format json

# 用 snapshot 缓存分析结果，多个命令复用、显著加速
npx -y rea-agents@latest analyze ./demo --provider ghidra --snapshot ./demo.snap --format json

# 静态分析 Electron / JavaScript 应用（无需 Ghidra）
npx -y rea-agents@latest analyze-javascript-application /path/to/app --json

# 就绪检查
npx -y rea-agents@latest doctor --provider ghidra
```

全局安装：`npm install --global rea-agents`，之后用 `rea` 命令。`verify.sh` 会优先使用全局 `rea`。

### 环境变量调优

| 变量 | 作用 | 默认 |
| --- | --- | --- |
| `GHIDRA_INSTALL_DIR` | Ghidra 安装目录（REA 据此定位） | 由安装脚本写入 |
| `JAVA_HOME` | JDK 21 目录 | 由安装脚本写入 |
| `GHIDRA_HEADLESS_MAXMEM` / `GHIDRA_MAXMEM` | Ghidra JVM 堆上限（如 `512M`、`2G`） | `2G` |
| `REA_GHIDRA_STARTUP_TIMEOUT_MS` | 导入/分析/桥接启动超时（毫秒），大二进制可调大 | `330000` |
| `REA_ANALYSIS_PROVIDER` | 多个引擎时强制指定（如 `ghidra`） | 自动选择 |
| `REA_GHIDRA_LANGUAGE_ID` / `REA_GHIDRA_COMPILER_SPEC_ID` | 强制处理器语言/编译器规格（如 Borland PE） | 自动识别 |
| `REA_GHIDRA_DISABLED_ANALYZERS` | 关闭指定自动分析器（逗号分隔） | 默认全开 |
| `REA_DL_RETRIES` / `REA_DL_CONNECT_TIMEOUT` / `REA_DL_MAX_TIME` | 下载内核单源重试次数 / 连接超时秒 / 单源总超时秒 | `5` / `15` / `1800` |
| `REA_MIRROR` | 镜像模式：`auto`（探测）/ `cn`（国内镜像优先）/ `global`（仅官方） | `auto` |
| `REA_GITHUB_PROXIES` | Ghidra 等 GitHub release 的代理前缀列表（逗号/分号/空格分隔）；`none` 只走官方 | 内置 `https://gh-proxy.com/` |

## 卸载

```bash
bash uninstall.sh        # 交互确认，仅删除本项目安装的 JDK/Ghidra 与 .bashrc 环境块
bash uninstall.sh --yes  # 跳过确认
```

全局安装的 REA 用 `npm uninstall --global rea-agents`；清理 REA 缓存（可选）：`rm -rf ~/.rea`。

## 故障排查

- **`doctor` 报 unsupported host（如 Ubuntu 22.04）**：REA 的 Hopper 原生基线是 Ubuntu 24.04+，但 **Ghidra provider 有独立要求**，在 22.04 实测可正常分析。以 `verify.sh` 的实际结果为准。
- **启动超时 / 大二进制卡住**：调大 `REA_GHIDRA_STARTUP_TIMEOUT_MS`（如 `600000`），并确认 MCP 客户端自身的超时也足够长。
- **内存不足 / Java 启动失败**：用 `GHIDRA_HEADLESS_MAXMEM` 调整堆；小目标可设 `512M`，大目标需要更大。
- **native decompiler 缺失**：`doctor` 会点名。x86_64 官方包自带；macOS 与 Linux ARM64 官方归档有时需按官方文档用源码构建（`make ghidra_opt`）。
- **容器内 AppArmor 报错**：Docker 场景用 `--security-opt apparmor:unconfined`（仅本地测试）。
- **按名反编译失败**：剥离符号（strip）后的二进制函数名变为 `FUN_xxxx`，请改用地址，或先 `analyze` 定位。

## 能力覆盖

| 目标 | 依赖 |
| --- | --- |
| 原生二进制（exe/so/dll）：伪代码、汇编、字符串、调用图 | Ghidra / Hopper / IDA |
| Android APK（方法级反编译） | JADX + JDK；真机操作需 adb |
| JavaScript / Electron 应用、.NET 程序集 | 开箱即用（静态分析） |
| 网站实测、HAR/SAZ 抓包、固件、WASM、EVM、SQLite、pcap | 各专项工具，按需配置 |

### 给一个链接/网站做逆向（CDP 被动观察）

不止本地二进制——**给一个 URL 也能分析**。REA 通过 CDP attach 你自己开着目标页的
Chrome，产出 DOM 结构、脚本/资源清单、网络/console/WebSocket 观察、JS bundle 静态解析、
视口截图。一键入口：

```bash
scripts/web-analyze.sh --doctor                                     # 先查环境
scripts/web-analyze.sh --cdp http://127.0.0.1:9222 --deep --bundle --out /tmp/web-out
scripts/web-analyze.sh --har ./抓包.har                            # HAR 离线复盘
```

详见 [docs/web-analysis.md](docs/web-analysis.md)。前置：用调试端口起一个专用 Chrome  profile
（`--remote-debugging-port=9222 --user-data-dir=/tmp/rea-browser-profile`）并手动打开目标页。

## 能力边界（请理性看待）

- **服务端逻辑拿不到**：能拆本机客户端，拆不到对方机房；推荐/风控/计价等核心通常在服务端
- **强加固 / 混淆 / 加壳**：VMP 等高强度虚拟化保护当前难以还原，且可能产生误判
- **护城河无法复制**：网络效应、牌照、生态、品牌不是反编译能得到的

## 合规红线（务必阅读）

本工具仅限**合法的安全研究、学习、互操作、软件保藏，以及对你拥有或获授权的软件进行分析**。

- 中国《著作权法》第五十条第（五）项：为"计算机软件反向工程研究"可避开技术措施，但**不得向他人提供**避开技术措施的技术/装置
- 《计算机软件保护条例》第十七条：为学习研究设计思想与原理可使用软件；第六条：保护不延及思想、处理过程、操作方法
- **"研究/分析"通常有豁免，"重建/复刻/商用"无明确豁免**；多数商业软件用户协议含禁止反编译条款
- 商用复刻请采用**净室隔离**：逆向组只产出功能说明书，实现组另起会话、不看反编译代码
- 分析结论会进入 Agent 上下文并发送给模型服务商，涉密/客户交付件请先评估

禁止：绕过 DRM / 授权 / 反作弊、开发外挂、未授权入侵或抓取线上系统、复制发布他人受版权保护的代码与素材。

## 常见问题 FAQ

- **需要管理员 / root 权限吗？** 不需要。JDK21 / Ghidra / 便携 Node 全部以用户态 zip 解压到 `~/tools`（Windows 为 `%USERPROFILE%\tools`），只写用户级环境变量。
- **公司网络被墙 / 下载慢？** 用镜像加速：`REA_MIRROR=cn ./rea-ghidra install`（Node/JDK 走 npmmirror、华为云、TUNA，npm 走 npmmirror），仍过官方校验和防篡改。详见 [docs/mirrors.md](docs/mirrors.md)。
- **为何要求 JDK 21？JDK17 报错怎么办？** Ghidra 12.x 硬要求 JDK21；脚本会自动检测并改用便携 JDK21。如仍报错，确认 `JAVA_HOME` 指向 JDK21 或重跑 install。
- **能离线 / 内网部署吗？** 能。有网机器用 `prepare-offline` 准备已校验离线包，内网 `OFFLINE_DIR` 离线安装。见 [docs/offline.md](docs/offline.md)。
- **如何卸载？** Linux `./uninstall.sh`、macOS `./uninstall-macos.sh`、Windows `.\uninstall.ps1`，只删本项目安装内容。
- **如何自更新 / 回滚？** `./rea-ghidra self-update`（git 副本 ff-only；tarball 副本校验 checksums 后覆盖，旧文件自动备份）；多版本并存时 `current` 查看、`rollback` 切回。见 [docs/entry.md](docs/entry.md)。
- **上游新版谁来跟？** 仓库每周一 UTC 自动巡检 rea-agents / Ghidra / JDK21 / Node 上游漂移：patch 级自动开 PR、CI 绿后直接 squash 合并，minor/major 与命令删改等人审。见 [docs/weekly-audit.md](docs/weekly-audit.md)。
- **Windows SmartScreen / macOS Gatekeeper 拦截？** Windows 用户态 zip 提示点“仍要运行”；macOS 安装脚本自动解除隔离属性。详见平台文档。
- **能并存多个 Ghidra 版本吗？** 可以，都解压到 `~/tools`；`current-ghidra` 软链指向当前生效版本，`rollback` 在并存多版本目录时切换。

## 目录树

```
.
├── rea-ghidra                # v3.0 统一入口（Linux/macOS：install/doctor/verify/mcp/export/batch/fixtures/walkthrough/version/self-update/current/rollback/uninstall/detect-env）
├── rea-ghidra.ps1            # v3.0 统一入口（Windows PS5.1/7，同上子命令）
├── install.sh                # Linux 一键安装 JDK21 + Ghidra + 环境变量
├── install-macos.sh          # macOS 一键安装（Intel + Apple Silicon）
├── install.ps1               # Windows 一键安装（PowerShell，用户态免管理员）
├── uninstall.sh              # Linux 卸载脚本（仅删本项目安装内容）
├── uninstall-macos.sh        # macOS 卸载脚本
├── uninstall.ps1             # Windows 卸载脚本
├── verify.sh                 # Linux 端到端自检（编译 + 真实分析 + 断言）
├── verify-macos.sh           # macOS 端到端自检（Mach-O）
├── verify.ps1                # Windows 端到端自检（预编译 PE fixture）
├── config/
│   └── versions.env          # 版本号单一事实源（Ghidra/JDK/Node/REA）
├── lib/
│   ├── common.sh / common.ps1        # 共用：版本加载/URL/架构/环境识别
│   ├── download.sh                    # 健壮下载内核：重试/超时/续传/原子落地/多源 failover（bash）
│   ├── mirrors.sh                     # 国内镜像策略：REA_MIRROR / Node·JDK 候选 / npmmirror registry
│   ├── args.sh                         # 非交互参数解析：--help/--dry-run/--yes/--prefix/--mirror/版本覆盖
│   ├── checksums.sh / checksums.ps1    # 下载物 SHA-256 校验（上游 + 离线清单）
│   └── （common.ps1 内含 Save-RemoteFile 等 PS 等价下载/镜像内核）
├── docs/                     # 按「操作系统 × 运行环境」组织的文档（见 docs/README.md）
│   ├── README.md             # 文档导航（按平台快速选择）
│   ├── platform-linux.md     # Linux：物理机/虚拟机/WSL/Docker/VDI
│   ├── platform-windows.md   # Windows：物理机/虚拟机/VDI/ARM64
│   ├── platform-macos.md     # macOS：Intel/Apple Silicon
│   ├── platform-chromeos.md  # ChromeOS：Crostini（x86_64 完整 / ARM64 受限）
│   ├── platform-docker.md    # Docker：linux/amd64 + linux/arm64（多架构 buildx）
│   ├── configuration.md      # 环境变量调优 + MCP 接入（mcp add/setup）+ 代理镜像
│   ├── mirrors.md            # 国内镜像加速（REA_MIRROR=cn）+ 校验防篡改说明
│   ├── mcp.md                 # MCP 客户端一键注册 + stdio 连接自检（--list/--dry-run/--check）
│   ├── export.md              # Ghidra 静态分析导出（functions/strings/symbols/calls/decompiled）
│   ├── batch.md               # 批量并行分析 + 快照缓存（--jobs/--snapshot/失败隔离/summary.json）
│   └── entry.md               # v3.0 统一入口：子命令全表/self-update 校验/current·rollback 边界
│   ├── offline.md            # 离线/内网安装（prepare-offline + OFFLINE_DIR + 镜像 save/load）
│   ├── troubleshooting.md    # 跨平台故障排查
│   └── platform-support-matrix.md  # 平台×环境支持矩阵
├── Dockerfile                # 多架构容器镜像（JDK21 + 便携 Node 24.22.3 + Ghidra + rea，arm64 自动建 native）
├── docker-compose.yml        # Compose 模板（挂载工作目录、透传 rea 命令与内存/超时）
├── skill/SKILL.md            # 逆向工程智能体技能（可装入 Agent）
├── scripts/
│   ├── DecompileAll.java     # Ghidra 原生批量反编译脚本（v2.2 起，向后兼容保留）
│   ├── ghidra-decompile.sh   # 不依赖 REA 的批量反编译包装（旧入口，见 ghidra-export）
│   ├── ghidra/               # v2.7 导出脚本库（6 类，scripts/ghidra/Export*.java）
│   │   ├── ExportFunctions.java / ExportStrings.java / ExportSymbols.java
│   │   ├── ExportCalls.java / ExportDecompiled.java / ExportAll.java
│   ├── ghidra-export.sh / ghidra-export.ps1  # 静态分析导出包装器（--kind functions|strings|symbols|calls|decompiled|all）
│   ├── selftest-export.sh    # 导出回归（对 examples/demo 断言 5 类产物）
│   ├── batch-analyze.sh / batch-analyze.ps1   # 批量并行 + 快照缓存（--jobs/--retries/--snapshot/--continue）
│   ├── selftest-batch.sh     # 批量并行 + 缓存命中 + 失败隔离回归
│   ├── build-fixtures.sh     # v2.9 交叉编译多架构 fixture（ELF32/AArch64/PE32）
│   ├── detect-env.sh         # 识别 OS/架构/运行环境（physical/wsl/crostini/docker/vm）
│   ├── doctor.sh             # 只读自检：Node/JDK21/Ghidra/native/内存/磁盘（Linux/macOS）
│   ├── doctor.ps1            # 只读自检（Windows）
│   ├── build-ghidra-native.sh # 从源码构建 arm64/macOS native decompiler
│   ├── prepare-offline.sh    # 有网机器上准备已校验离线包（Linux/macOS）
│   ├── prepare-offline.ps1   # 同上（Windows x64）
│   ├── verify-check.js       # 跨平台统一的 analyze/decompile 断言（Node，三个 verify 共用）
│   ├── selfcheck-checksums.sh # 校验和链路自检（三源 + 真实下载 Node）
│   ├── selftest-download.sh   # 下载内核单测（failover/无半截文件/续传 416，离线可跑）
│   ├── check-mirrors.sh        # 镜像/源连通性与 Range 探测（REA_MIRROR=cn 实测各源）
│   ├── mcp-setup.sh / mcp-setup.ps1  # MCP server 一键注册 + stdio 握手自检（--list/--dry-run/--client/--check）
│   └── check-versions.sh     # 版本一致性 + 上游最新版检查
├── examples/
│   ├── demo.c                # 反编译测试程序（secret_check / calc_discount / main）
│   ├── Makefile              # 编译 demo（含符号）与 demo_stripped（剥离）
│   ├── walkthrough.sh        # v2.9 端到端中文引导（doctor→verify→导出→批量缓存→MCP 预览）
│   ├── fixtures_src/fixture.c # v2.9 多架构 fixture 源码（编译产物进 fixtures/，gitignore）
│   └── bin/windows-x64/      # 仓库自带的预编译 Windows PE fixture（demo.exe / demo-stripped.exe）
├── VERSION                   # 当前版本号
├── CHANGELOG.md              # 版本变更记录（Keep a Changelog）
├── .github/
│   ├── workflows/ci.yml      # CI：lint（每次）/ e2e 三平台 matrix + docker amd64/arm64 + 校验和（每周·手动）
│   ├── workflows/release.yml # 推 v* 标签时创建 GitHub Release（含源码快照）
│   └── dependabot.yml        # Actions 与 Docker 基础镜像更新提醒
├── CONTRIBUTING.md / SECURITY.md
├── CODE_OF_CONDUCT.md        # 行为准则（Contributor Covenant 2.1）
├── NOTICE                    # 第三方归属 + 无隶属声明（Ghidra/REA 版权归各自权利人）
├── TRADEMARKS.md             # 商标声明（中英）
├── CITATION.cff              # 引用元数据
├── LICENSE                   # PolyForm Noncommercial 1.0.0（含真实 Required Notice）
└── .gitignore / .dockerignore
```

> `.github/` 下另有 `CODEOWNERS`、`FUNDING.yml`、`ISSUE_TEMPLATE/`（bug/feature/config）、`pull_request_template.md`。

## 版本历史

- **v6.1.8（2026-12-30，复测轮：全量 CI 10/10 复绿）**
  - 上游复核与 v6.1.7 一致：REA 7.2.0 held/blocked（help 233 条，基线 198 条 +0/-0），Node 24.24.0 待联动，运行时锁定不变；再次触发全量 workflow_dispatch（run 52672825327）**10/10 全绿**（e2e macos 25 步成功）；前次取消的 check-run annotation 为 GitHub macOS arm64 runner 容量受限，非仓库问题。
- **v6.1.7（2026-12-30，周巡检复核，运行时锁定不变）**
  - 上游复核：REA 仍 7.2.0（help 233 条，基线 198 条 +0/-0），仍需 Ghidra 12.2 + JDK25，按规则 held/blocked；Node 24.24.0（minor）待联动，维持 REA 6.9.0 / Node 24.22.3 / Ghidra 12.1.4 / JDK21。12-28 定时 CI 的 macos e2e 为 runner 排队环境性取消，非代码回退。
- **v6.1.6（2026-12-23，上游 7.2.0 巡检记录，运行时锁定不变）**
  - 上游核对：REA 7.2.0（7.x 线 minor，help 233 条，相对基线 +35/-0，相对 7.1.0 净增 3）仍需 Ghidra 12.2 + JDK25，按规则 held/blocked；Node 24.24.0（minor，纯增量）待联动，维持 REA 6.9.0 / Node 24.22.3 / Ghidra 12.1.4 / JDK21。
- **v6.1.5（2026-12-16，上游 7.1.0 巡检记录，运行时锁定不变）**
  - 上游核对：REA 7.1.0（7.x 线 minor，help 230 条，相对基线 +32）仍需 Ghidra 12.2 + JDK25，按规则 held/blocked；Node 24.24.0（minor，纯增量）待联动，维持 REA 6.9.0 / Node 24.22.3 / Ghidra 12.1.4 / JDK21。
- **v6.1.4（2026-12-02，修复 CI pyc 案例 + 上游 7.0.0 巡检）**
  - 修复 domain-cases 的 `inspect-python-pyc`：runner 滚动到 Ubuntu 26.04（Python 3.14.4），REA 6.9.0 的 pyc 解析仅支持到 3.13；CI 用 `setup-python` 钉 3.12 编译 fixture；
  - 上游核对：REA 7.0.0（major，仍需 Ghidra 12.2 + JDK25）与 Node 24.23.0（minor，纯增量）按规则 held/blocked，维持 REA 6.9.0 / Node 24.22.3。
- **v6.1.3（2026-11-18，REA 6.9.0 适配 + 命令基线 198 + Ghidra 兼容策略复核）**
  - REA 锁定 6.8.0 → 6.9.0，命令基线补到 198 条；离线包、SBOM、能力地图与文档同步到 6.9.0 / Node 24.22.3 口径。
- **v6.1.2（2026-11-07，命令基线补齐 + 兼容边界 + 幂等实测）**
  - 命令基线从 175 补到 177：纳入 REA 官方的 `completions`（shell 补全）与 `mcp`（MCP 注册）两个集成入口，weekly-audit 命令 diff 清零；
  - 实测 install/uninstall 幂等（重复安装跳过、二次卸载不残留、verify 9/9）与 MCP 写入幂等（备份/合并/不动其它客户端条目）；
  - 标注 Ghidra 兼容边界：REA 6.8.0 仅支持 12.1.x，上游 12.2 暂不兼容故锁 12.1.4。
- **v6.1.1（2026-11-07，CI bash3.2 非 ASCII 检查门修复）**
  - 修复两处脚本中 `$变量` 后紧跟全角标点（macOS bash 3.2 在 set -u 下会误判变量名），改为 `${var}` 显式界定。
- **v6.1.0（2026-11-06，可复现测试体系 + 跨平台 PS1 + 边界加固 + MCP/HAR 端到端）**
  - 新增 `tests/` 离线可复现测试体系（117 项，含全仓库 shellcheck 回归门）、SPDX SBOM 与 `verify-integrity` 供应链校验；
  - PowerShell 脚本跨平台化（Linux 下 verify.ps1 9/9 通过，修复并发/退出码/路径硬编码）；
  - install/uninstall 边界与幂等加固（解压失败、只读目录、卸载残留、重试 safe_rm）；
  - MCP `--check` 25 项端到端、HAR 多格式离线复盘与凭证打码；新增真实性能基准文档。
- **v6.0.6（2026-11-06，杜绝导入失败假成功）**
  - Ghidra 导入失败（空/垃圾/非二进制）现在正确返回失败码，不再误报成功；批量坏目标正确隔离。
- **v6.0.5（2026-11-05，离线清单精确化 + 凭证防泄露）**
  - 修复离线清单混入陈旧/跨平台文件；.gitignore 新增凭证文件忽略规则；全量安全审计确认无密钥泄露。
- **v6.0.4（2026-11-05，端到端真实跑通 + 删除加固）**
  - CDP 网站分析、10 案例断言、报告生成、批量并行+缓存全部真实端到端跑通；修复虚拟化文件系统 rm 瞬时失败。
- **v6.0.3（2026-11-05，巡检脚本兼容两段版本号 + Ghidra 12.2 边界）**
  - 修复漂移脚本对两段版本号 12.2 的提取失败、新增 REA 白名单 blocked 约束；中英文档说明 Ghidra 12.2 需 JDK25 且 REA 不支持，默认保持 12.1.4。
- **v6.0.2（2026-11-05，修复 version --raw 开关绑定）**
  - 修复 Windows e2e：PowerShell 双连字符开关无法绑定的问题，version 分支显式映射，CI 版本断言恢复。
- **v6.0.1（2026-11-05，PowerShell 跨平台健壮性修复）**
  - 修复主入口单参数反向范围 bug、四个 Windows 专用脚本加平台守卫（非 Windows 不再崩溃）、参数错误改友好提示。Linux pwsh 实测 13 个 ps1 全通过，175 基线对账无缺无多。
- **v6.0.0（2026-11-05，收官里程碑）**
  - 双语最终发布验证报告、全量同步；完整 CI 9/9、verify 9/9、Release 三资产。
- **v5.6.0（领域案例断言）**
  - 多格式样本生成器 + 断言运行器 + domain-cases CI 作业，CI 16/0/0。
- **v5.5.0（每周巡检 + 自动升级）**
  - weekly-audit 5-job 流水线：漂移检测、自动开升级 PR、CI 门禁、patch 绿后自动合并、minor/major 人审。
- **v5.4.0（统一命令包装器）**
  - bash + PowerShell 双端 run/domains/d1..d10，稳定退出码 0/2/3/4。
- **v5.3.0（175 命令全量能力地图，中英双语）**
  - 10 领域文件 + 覆盖矩阵 + 命令基线入库，逐条 7 字段。
- **v5.2.0（适配 REA 6.8.0）**
  - 升级 6.8.0、便携 Node 24.22.2、修复 Windows cache 符号链接问题。
- **v5.1.1（2026-10-18，v5.1.0 体检修复）**
  - 全面体检后补齐文档缺口：skill 路由表残留错误命令修正、补 `docs/web-analysis.en.md` 英文版、`README.en.md` 补网站入口。web-analyze.sh 错误路径退出码与端到端复测通过。
- **v5.1.0（2026-10-18，网站/URL 分析一键化）**
  - 新增 `scripts/web-analyze.sh`：给一个网址也能分析——attach 已开目标页的 Chrome（CDP），一键产出 DOM/脚本/网络/console/WebSocket 观察 + JS bundle 静态解析 + 视口截图，HAR 抓包可离线复盘。
  - 新增 `docs/web-analysis.md`（三种模式/前置/边界）与 `examples/web-demo/` 本地示例；README 与 skill 同步补入口。本机 CDP 端到端实测通过。
- **v5.0.1（2026-10-16，四则外部审查修复）**
  - `ghidra-export.sh` 新增 TMPDIR 点前缀兜底：TMPDIR 指向含 `.`/`..`/点开头元素的目录（如 `~/xxx/.tmp`）时，Ghidra `ProjectLocator` 会拒绝项目目录导致导出 FAIL（实测复现），现自动检测并改用无点目录（默认 `/tmp`）兜底，不影响正常 TMPDIR。
  - Dockerfile 与三平台安装器提示统一加 `--omit=optional` 安装 rea-agents：跳过 frida 等可选依赖（静态反编译用不到；受限网络下其 prebuild 下载失败会触发极慢的源码编译），需要动态插桩的用户可自行全量安装。
  - `skill/SKILL.md` 顶部新增「快照基线」说明：标注基于 rea-agents 6.5.0 + Ghidra 12.1.4 验证、静态快照会随上游过期、升级后以官方 `rea setup` 与文档为准。
  - README 镜像章节补准 Ghidra 网络说明：`REA_MIRROR` 只作用于 Node/JDK/npm，Ghidra 走内置「官方直连 + `REA_GITHUB_PROXIES` 代理池」（默认 gh-proxy.com，仍过官方 digest 校验），另有重试/断点续传与离线包兜底。
- **v5.0.0（2026-10-15，收官里程碑）**
  - 完成 v4.1→v4.3 周期收官：全量文档同步，新增文档站「里程碑」状态页（记录各版 tag/commit/CI/Release 资产/验证摘要与风险清单），最终体检全绿（见 docs-site/milestones.md）。
- **v4.3.0（2026-10-15，路径/编码/供应链加固）**
  - 批量分析目标收集改 NUL 安全（`find -print0` + `read -d ''`），文件名含换行/特殊字符不再被错拆。
  - WSL 下把安装目录指到 `/mnt/*` 时主动告警（跨盘 IO 慢），建议装 `~/tools`。
  - `check-versions.sh` 补上游漂移巡检：便携 Node vs LTS、CI 固定的 GHA action 清单与最新 major 比对；只报告不盲目升级。
- **v4.2.0（2026-10-15，安装锁 + 半成品自愈）**
  - 安装原子互斥锁：`install.sh`/`install-macos.sh` 解压前在 `<TOOLS_DIR>/.install.lock` 用 `mkdir` 拿锁，防止两个安装并发写同一目录互相破坏；活锁冲突→新退出码 14（`RC_BUSY`）。
  - 中断自愈：上次被 Ctrl-C/kill -9 残留的死锁自动接管不阻塞；解压到一半、缺标志二进制的 JDK/Ghidra 目录重装前自动清理。
  - 新增 `scripts/selftest-install-lock.sh`（7 项断言，接入 lint-build）；CI `~/tools` 缓存加 `restore-keys` 兜底。
- **v4.1.0（2026-10-15，退出码体系）**
  - 命名退出码统一（0 成功 / 2 用法错 / 10 缺依赖 / 11 校验失败 / 12 上游或资源不可用 / 13 磁盘不足）：install / install-macos / export / batch / args 全部错误路径迁移；非 TTY 时 stderr 输出一行机器可读 JSON 错误 envelope，CI 与上层脚本可直接解析。
  - batch 7 个取值参数缺值守卫（原来 `set -u` 下 unbound 崩溃）、`--offline-dir` 缺值补退出。
  - 新增 `docs/exit-codes.md` 与文档站「退出码」页（中英）；lint-build 新增退出码 + JSON 错误断言。
- **v4.0.5（2026-10-15，路径健壮性修复版）**
  - D1：`install.sh`/`install-macos.sh` 写入 rc 的 `JAVA_HOME`/`GHIDRA_INSTALL_DIR`/`PATH` 统一加双引号——`TOOLS_DIR` 含空格/中文不再被分词（`\$PATH` 转义保持原样）。
  - D2：`ghidra-export.sh` 目标改为 bash 数组按 argv 原样累加（严格单目标），并绕行 Ghidra `checkValidFilename` 对非 ASCII 叶子名的拒绝（暂存为 ASCII 临时名后导入）——含空格/中文路径与中文文件名均可导出。
  - D3：`batch-analyze.sh` 目标数统计去掉 GNU `grep -z` 扩展、改主 shell 计数器——含空格+中文批量目录全流程（并行/快照缓存/断点续跑/垃圾隔离）实测通过。
  - D4：`uninstall.sh` 改为逐行安全删除——含空格安装前缀可正确卸载。
- **v4.0.4（2026-10-15，体检修复版）**
  - 体检修复（依据 46 项 bash 测试 + 10 项 Ghidra 回归实测证据）：
  - 便携 Node 下载进度/校验日志原打 stdout，被命令替换捕获后污染 `~/.bashrc` 环境块、损坏 PATH——统一改打 stderr，rc 环境块恢复为纯 `export PATH=...` 行。
  - batch-analyze 原仅看退出码，垃圾二进制“无产出但退出 0”被误记 success——现校验产物文件存在且非空，否则记 failed、不写快照；新增随机垃圾文件回归用例。
  - 离线包落后锁定版本（node 22.19.0→24.22.0、rea-agents 6.4.0→6.5.0）——已真跑 `prepare-offline.sh` 刷新并重生成校验清单、删旧包；离线缺当前版本包时改为醒目告警回退，不再静默。
  - `--help` 按硬编码行号截取会泄露 `set -e...`/`SCRIPT_DIR=` 等源码行——加 `# END USAGE` 哨兵锚定注释块。
  - install 幂等重跑重复下载 Node——改为复用 `~/tools` 下已满足版本的便携 Node。
  - batch `summary.json` 累积历史结果——非 `--continue` 运行前清空本次旧结果（`--continue` 保留语义不变）。
  - `build-fixtures.sh` 在无交叉工具链的普通 x86_64 必然失败——新增必成的 native x86_64 目标并先清空旧产物。
  - 统一入口补 `uninstall`/`detect-env` 子命令；`verify.sh`/`uninstall.sh` 补 `--help`（旧行为是 `--help` 却直接跑 9 项 e2e / 进入交互删除）。
- **v3.3（2026-10-15，合规与治理）**
  - 修复 LICENSE 中 PolyForm 模板占位符（Yoyodyne），替换为真实版权人（见 [LICENSE](LICENSE)）；文末新增规范 Required Notice。
  - 新增 [NOTICE](NOTICE)（第三方归属 + 无隶属声明，保留 Ghidra/NSA、REA/morluto 全部版权与许可）、[TRADEMARKS](TRADEMARKS.md)（商标指示性合理使用声明，中英）、[CITATION.cff](CITATION.cff)（引用元数据）。
  - 新增社区健康文件：[CODE_OF_CONDUCT](CODE_OF_CONDUCT.md)（Contributor Covenant 2.1）、issue/PR 模板、CODEOWNERS、FUNDING；README 标注 Maintainer。
  - 纯合规/文档版本，不改安装/分析功能。
- **v3.2（2026-10-15，国际化）**
  - 新增完整英文 README（`README.en.md`）与英文文档索引（`docs/README.en.md`）；8 篇关键文档英译对照（entry/mcp/export/batch/mirrors/configuration/troubleshooting/platform-support-matrix）；中英互链语言切换；支持矩阵刷新；纯文档版本，不改功能。
- **v3.1（2026-10-15，文档美化）**
  - README 重构：顶部徽章行（CI/release/license/platform/Ghidra/JDK/rea/Node）、目录 TOC、30 秒快速开始、mermaid 环境决策树与架构示意图、常见问题 FAQ（8 条）、目录树校正。
  - docs/README.md 索引补全（entry/mcp/export/batch/mirrors/offline 分组链接）；新增 `scripts/check-docs-links.sh` 死链检查器并接入 CI lint。
  - 纯文档版本，不改任何安装/分析逻辑。
- **v3.0（2026-10-15，major 一体化体验）**
  - **统一入口**：`./rea-ghidra`（bash）/ `.\rea-ghidra.ps1`（PS5.1/7）一条命令收敛 `install/doctor/verify/mcp/export/batch/fixtures/walkthrough/version/self-update/current/rollback/uninstall/detect-env`，全部透传到既有脚本并保留退出码，不复制逻辑。
  - **self-update 安全**：git 副本只 `pull --ff-only`（未提交改动先提示、不覆盖）；tarball 副本下载 tar.gz+checksums 强校验 sha256，不一致拒绝；`--check`/`--dry-run` 不写盘。
  - **多版本 current/rollback**：安装器原子维护 `~/tools/current-ghidra`/`current-jdk` 软链，发现优先读 current；`current` 列出版本与链接，`rollback` 在多版本并存时切回上一个（单版本如实提示无可回滚）。详见 [docs/entry.md](docs/entry.md)。
- **v2.9（2026-10-15）**
  - **上游跟进 + 供应链安全**：先验证后改锁——便携 Node `22.19.0→24.22.0`、REA `6.4.0→6.5.0`（Ghidra 12.1.4/JDK21 不变）。改锁前本机真下 node v24.22.0 并通过官方 SHASUMS256；`doctor ghidra available=true`、MCP 握手 `server=rea 6.5.0`、verify 9/9。
  - Release 供应链：新增 `checksums.txt`（tar.gz sha256）+ SBOM（`anchore/sbom-action@v0.17.4` spdx-json，空组件不阻断、失败兜底手写 SPDX 2.3）。
  - **多架构 fixture 回归**：`scripts/build-fixtures.sh`（`i686-linux-gnu` 交叉 ELF32、aarch64、mingw PE32；产物 gitignore）；CI 新增 `fixture-multiarch` 作业，Ghidra 跨架构导入断言 `x86:LE:32` / `AARCH64:LE:64`。
  - **端到端 walkthrough**：`examples/walkthrough.sh`（doctor→verify→导出→批量缓存→MCP 预览，幂等只读、不写用户客户端配置）。
  - 镜像复核：v24.22.0 npmmirror（302→CDN）/华为云（200）可达，TUNA 404 继续排除。
- **v2.8（2026-10-15）**
  - **批量并行分析 + 快照缓存**：新增 `scripts/batch-analyze.sh`/`.ps1`（PS5.1 兼容，Start-Job 节流）。在 v2.7 单目标导出之上编排多目标：`--jobs N`（默认 CPU 封顶 4）并行、`--retries` 失败重试、`--snapshot DIR` 按 sha256+kind+schema 缓存、`--continue` 断点续跑、失败隔离（单目标挂不影响其它，全部跑完才汇总）、`summary.json`。
  - 新增 `scripts/selftest-batch.sh`；e2e Linux 接入；新增 [docs/batch.md](docs/batch.md)。
  - 本机实测：3 个小目标 `--jobs 3` 首次约 48s 全部 success；第二次同 snapshot **1s、3/3 全命中缓存**；无效 Ghidra 环境下 worker 正确报 failed 且不传染退出。
  - 顺带修复 v2.7 遗留：`ghidra-export.sh` 末尾产物打印 `[ -f ] && printf` 在单类（非 all）导出时因空产物使脚本误退出 1——改为 if 语句。
- **v2.7（2026-10-15）**
  - **Ghidra 静态分析导出（无需 REA）**：新增 `scripts/ghidra/` 6 个原创 GhidraScript（ExportFunctions/Strings/Symbols/Calls/Decompiled/ExportAll）+ 包装器 `scripts/ghidra-export.sh`/`.ps1`（`--kind functions|strings|symbols|calls|decompiled|all`）。纯 analyzeHeadless 能力，导出函数清单/字符串/符号/调用边/逐函数伪代码为机器可读 JSON。
  - 新增 `scripts/selftest-export.sh` 回归；e2e 三平台接入（Windows 对 PE fixture 跑 functions）；新增 [docs/export.md](docs/export.md)。
  - 本机实测（Ghidra 12.1.4）：对 `examples/demo` 一次 `--kind all` 产出 functions=21（含 main）、strings=83、symbols=102、calls=14、decompiled=18（含 main 伪代码），全部 JSON 经 python3 解析通过；selftest 6 项断言全 PASS；旧 `ghidra-decompile.sh`/`DecompileAll.java` 保留向后兼容。
- **v2.6（2026-10-15）**
  - **MCP 一键对接 + 连接自检**：新增 `scripts/mcp-setup.sh`/`scripts/mcp-setup.ps1`。`--list` 检测 Claude Desktop/Cursor/VS Code/Claude Code；`--dry-run` 预览标准 stdio JSON（npx 绝对路径 + `--mcp` + env）；`--client <名> --yes` 备份 `.bak` 后只合并 `mcpServers.rea`、不删其它条目、幂等；`--check` 做原生 MCP stdio `initialize` 握手（实测 JSONL 无 Content-Length 帧），有 Ghidra 时再跑 `doctor --provider ghidra --json` 断言 provider 可用。
  - 安装器结尾只打印 MCP 注册提示，不静默改客户端配置；新增 [docs/mcp.md](docs/mcp.md)。
  - CI：lint-build/lint-ps 加 mcp-setup 自检；e2e 三平台跑 `--check` 并用临时 HOME 真实注册、断言注册 JSON。
  - 本机实测：bash 与 pwsh 7.6.7 下 `--list/--dry-run/--check` 全过（握手 `server=rea 6.4.0`、Ghidra provider `12.1.4`）；临时 HOME 注册备份/合并/幂等正确。
- **v2.5（2026-10-15）**
  - **非交互参数化安装**：bash 新增共享解析器 `lib/args.sh`（install.sh/install-macos.sh 复用），PowerShell 在 install.ps1/uninstall.ps1 用 `param()` 等价实现。统一参数：`--help/--dry-run/--yes/--prefix/--mirror/--skip-node/--no-native/--provider/--offline-dir/--ghidra-version/--node-version/--rea-version`（PS 为 `-Help/-DryRun/-Yes/-ToolsDir/-Mirror/-SkipNode/-NoNative/-Provider/-OfflineDir/-GhidraVersion/-NodeVersion/-ReaVersion`）。
  - **`--dry-run`**：零副作用预览安装计划（平台/架构/有效镜像模式/TOOLS_DIR/各组件版本/provider/是否离线/是否跳过 Node·native/磁盘需求/步骤预览），退出 0。参数解析在 load_versions 与平台专属动作之前，CI 的 ubuntu 上跑 install-macos.sh 也能 `--help/--dry-run` 提前退出。
  - **`--no-native`**：新增 SKIP_NATIVE，跳过 native decompiler 自动构建；安装结尾按平台给「下一步」（source rc / verify / doctor / cn 提示）。默认（无参）行为完全不变。
  - CI：lint-build 加 CLI 参数自检（字段断言 + 未知参数退出 2 + 覆盖值可见）；lint-ps 加 pwsh `-DryRun/-Help/未知参数` 自检。
  - 本机实测：`--help/--dry-run` 退出 0 且字段齐全；`--no-such-flag` 退出 2；`bash install.sh --yes` 幂等（已装全跳过）；verify.sh 仍 **9/9**。
- **v2.4（2026-10-15）**
  - **国内镜像加速**：新增 `REA_MIRROR=auto|cn|global`（bash `lib/mirrors.sh` + PS `common.ps1` 等价）。`cn` 镜像优先、官方兜底；`global` 仅官方；`auto`（默认）对官方 nodejs.org 做约 5s 短探测，可达→官方优先，超时→镜像，保证 GitHub Actions 海外不劣化。
  - **Node 镜像**（cn 模式）：npmmirror（`registry.npmmirror.com/-/binary/node/...`，同目录带 SHASUMS256.txt）+ 华为云（`repo.huaweicloud.com/nodejs/...`）；实测 npmmirror 与华为云 Content-Length 与官方一致（TUNA nodejs-release 当时未镜像 v22.19.0（404），未写入）。
  - **JDK（Temurin）镜像**：先从 Adoptium assets JSON 取 `package.link/name/checksum/size`，TUNA `mirrors.tuna.tsinghua.edu.cn/Adoptium/21/jdk/<arch>/<os>/<文件名>` 在前、GitHub release 官方兜底；实测 TUNA Content-Length 与 Adoptium `package.size` 完全一致。
  - **npm 镜像**：cn 模式下 npx/全局安装经 `npm_config_registry=https://registry.npmmirror.com` 拉取 rea-agents，**仅本次进程生效，不改用户全局 .npmrc**；install/verify 共用统一逻辑。
  - **安全不变**：镜像只是候选，官方源始终最终兜底；任何镜像下载的 Node/JDK/Ghidra 仍必须过官方/Adoptium/GitHub digest 强校验，不匹配即删即止；权威 checksum 不可达时维持“警告放行”。
  - 新增 `scripts/check-mirrors.sh`（各源 Range 探测 OK/FAIL）；`doctor.sh` 增加镜像模式提示（cn 为 WARN，不阻断）；新增 [docs/mirrors.md](docs/mirrors.md)。
  - 本机实测：cn 模式经 npmmirror 真实下载 Node 22.19.0 并对官方 SHASUMS256 校验一致；JDK TUNA Content-Length==package.size；`REA_MIRROR=cn verify.sh` 与 `REA_MIRROR=global verify.sh` 均 **9/9**。
- **v2.3（2026-10-15）**
  - **健壮下载内核**：新增 `lib/download.sh`（`download`/`github_proxy_urls`）与 PowerShell `lib/common.ps1`（`Save-RemoteFile`/`Get-GithubProxyUrls`）等价实现——指数退避重试（默认 5 次，`REA_DL_RETRIES` 可配）、连接/总超时（`REA_DL_CONNECT_TIMEOUT`=15s、`REA_DL_MAX_TIME`=1800s）、断点续传（bash `curl -C -`→`wget -c`；PS 显式 `curl.exe -C -`→`Start-BitsTransfer`→`Invoke-WebRequest`）、先下到 `.part` 再原子落地、多源 failover；bash 兼容 macOS 自带 bash 3.2，curl 新参数先探测后再加；自动把大写代理变量补成小写透传。所有交付物下载（`fetch_artifact`/`install_node_portable`/`prepare-offline` 及 PS 对应）由裸 `curl` 切到该内核，**校验和逻辑不变且在多源之后强校验**。
  - **Ghidra 大文件 GitHub 代理池多源回退**：候选顺序 = 官方直连 → 内置 `https://gh-proxy.com/` 前缀（`<代理><原始 github url>`）；可用 `REA_GITHUB_PROXIES` 追加/覆盖（设为 `none` 只走官方）。代理只用于公开 release，产物仍须过 GitHub API digest。Node/JDK 本版仍走官方源（国内镜像在后续版本）。
  - 新增 `scripts/selftest-download.sh`：本地 Range 感知 http 服务，离线验证「主源坏→第二源成功且哈希正确」「全坏源→非零退出且无半截文件」「预置等大 `.part`→416 当成功」三场景，全部通过。
  - 新建 [CHANGELOG.md](CHANGELOG.md)（Keep a Changelog 风格，追溯 1.0→2.3）。
  - 本机实测：`shellcheck -x` 零告警、`scripts/selfcheck-checksums.sh` 通过（真实下载 Node 并强校验）、Ghidra 官方 Range 探测 206（代理不可达时优雅回退）、`verify.sh` 仍 **9/9**。
- **v2.2（2026-10-14）**
  - **下载物 SHA-256 校验**：新增 `lib/checksums.sh` / `lib/checksums.ps1`，三个平台安装器（`install.sh`/`install-macos.sh`/`install.ps1`）对 JDK（Adoptium JSON `package.checksum`）、Node（官方 `SHASUMS256.txt`）、Ghidra（GitHub release `digest`）逐一强校验；**不匹配即删除中止**，离线/限流无清单时才警告放行。本机实测：JDK/Node/Ghidra 三源校验全部一致，篡改样本被拒（退出 1）
  - **离线安装**：新增 `scripts/prepare-offline.sh` 与 `scripts/prepare-offline.ps1`，在有网机器生成已校验离线包（JDK+Node+Ghidra+`rea-agents.tgz`+`SHA256SUMS.txt`/`MANIFEST.txt`），目标机用 `OFFLINE_DIR=<目录> bash install.sh` 离线安装；本机完整生成离线包并验证“离线取包→清单校验”与“篡改拒绝”链路。新增 [docs/offline.md](docs/offline.md)
  - 新增 [docs/troubleshooting.md](docs/troubleshooting.md)：汇总真实踩坑（JDK 版本、Node 门禁、macOS bash 3.2 多字节/Gatekeeper/Mach-O 下划线、Windows JDK17 注入/`%APPDATA%\npm`/路径与 NTFS、arm64 native、Docker QEMU/AppArmor）
  - 新增 [`.github/workflows/release.yml`](.github/workflows/release.yml)：推 `v*` 标签自动 shellcheck、`git archive` 源码快照并用 `softprops/action-gh-release` 创建 Release
- **v2.1（2026-10-14）**
  - 新增跨平台只读诊断 `scripts/doctor.sh`（Linux/macOS）与 `scripts/doctor.ps1`（Windows）：检查 Node 版本门禁、JDK 21、`analyzeHeadless(.bat)`、对应架构 native decompiler、macOS Gatekeeper 隔离、`!`/`^` 路径禁忌、磁盘与堆内存；PASS/WARN/FAIL 汇总，任一 FAIL 退出 1；健康/干净环境本机均验证
  - 新增 [docs/configuration.md](docs/configuration.md)：环境变量（`GHIDRA_HEADLESS_MAXMEM` / `GHIDRA_MAXMEM` / `REA_GHIDRA_STARTUP_TIMEOUT_MS` 等，均按 REA 官方文档核实）、MCP 接入（`rea mcp add` / `rea mcp doctor` / `rea setup` / 手动 `claude_desktop_config.json`）、代理与 npm 镜像
  - [skill/SKILL.md](skill/SKILL.md) 增加跨平台「一键部署 + 自检」小节，按系统指向 install/verify 与 doctor
  - CI matrix 在安装与端到端之间新增 doctor 步骤（三平台均须 0 FAIL）
- **v2.0（2026-10-14）**
  - [平台×环境支持矩阵](docs/platform-support-matrix.md) 定稿：从「规划」措辞更新为**实测状态**，含 4 系统×5 环境总表、逐格说明、CPU 架构与 native decompiler 对照表、CI 实测覆盖表、脚本文件速查表
  - **arm64 实测升级**：`docker-arm64` 作业在原生 `ubuntu-24.04-arm` runner 上构建 `linux_arm_64` native 并在 arm64 容器内 `verify.sh` **9/9**（ELF arch=arm64, procs=34），Docker arm64 由「受限」升级为「支持」
  - README 新增「我该用哪个？（快速选择）」决策表，配合 `scripts/detect-env.sh` 一眼定位脚本；文档导航同步更新
- **v1.9（2026-10-14）**
  - **Docker 多架构**：`Dockerfile` 改用 buildx 注入的 `TARGETARCH` 自动选择 JDK（x64/aarch64）与 Node（x64/arm64）；**linux/arm64 镜像内自动 `make ghidra_opt` 构建 `os/linux_arm_64` native decompiler**，构建期按架构校验对应 `decompile` 就位；支持 `docker buildx build --platform linux/amd64,linux/arm64`
  - 新增 [`docker-compose.yml`](docker-compose.yml)：模板化构建与挂载（`./:/workspace`），透传 `GHIDRA_HEADLESS_MAXMEM` / 启动超时，`docker compose run --rm rea <命令>` 即用
  - 新增 [docs/platform-docker.md](docs/platform-docker.md)：amd64/arm64 构建、QEMU 与原生 arm64 runner 取舍、WSL2/VDI/Crostini/rootless/SELinux/内存超时排障
  - CI 新增 `docker-arm64` 作业（原生 `ubuntu-24.04-arm` runner，免 QEMU 构建 arm64 镜像并在容器内跑 `verify.sh`）；与既有 amd64 `docker` 作业并存，每周/手动触发
- **v1.8（2026-10-14）**
  - **跨平台 CI 合并为 matrix**：原来的 `e2e` / `e2e-macos` / `e2e-windows` 三个作业合并为一个 `e2e (linux/macos/windows)` 矩阵作业，通过 `include` 为每个平台指定 runner、shell、安装/验证命令、独立缓存路径与 key，`fail-fast: false`；每周/手动触发，缓存命中后约 4-6 分钟
  - **统一三端 verify 断言**：抽出 [`scripts/verify-check.js`](scripts/verify-check.js)（Node，零依赖），`verify.sh` / `verify-macos.sh` / `verify.ps1` 全部调用它做 `analyze` / `decompile` / `count` 断言与函数名解析（`funcname`），断言逻辑与常量（`0x539`/`0x32`）只在一处维护；Linux 不再依赖 python3
  - 三端反编译前统一用 `rea search --kind procedures` 解析 Ghidra 内真实函数名（Mach-O 为 `_secret_check` 等），避免平台符号差异
  - 失败时统一打印 REA 的 JSON 错误信封（`error`/`message`/`rejections`）
  - CI 实测：Linux（ELF）、macOS arm64（Mach-O + 自建 `mac_arm_64`）、Windows x64（PE，用户态）三端 `verify` 均 9/9，docker 作业通过
- **v1.7（2026-10-14）**
  - 新增 **ChromeOS 支持（文档化）**：[docs/platform-chromeos.md](docs/platform-chromeos.md)，明确 ChromeOS 本体不支持、唯一途径为 **Crostini（Linux 开发环境 / Debian 容器）**，容器内复用 Linux 流程；x86_64 完整支持、ARM64 需构建 `linux_arm_64`、Crostini 内可装 Docker、不支持通用嵌套虚拟化；给出磁盘/内存建议、`/mnt/chromeos` 文件共享、登出即停等注意事项
  - 新增 [`scripts/detect-env.sh`](scripts/detect-env.sh)：一键识别 OS / 发行版 / CPU 架构 / 运行环境（`physical`/`wsl`/`crostini`/`docker`/`vm`），输出对应 Ghidra native 目录、native 是否需自建与推荐安装器；支持 `--json` / `--shell` 机器可读输出
  - `lib/common.sh` 新增 `is_docker()`、`env_token()`、`env_label()`，集中运行环境识别（`install.sh` 改为复用，顺带识别 Docker 容器）
  - CI 侧修复 macOS（Mach-O 符号带 `_` 前缀，用 `search --kind procedures` 解析真实函数名后再 decompile）与 Windows（fixture 复制到本地 C: 临时卷，满足 REA Windows P0「本地 NTFS、拒绝重解析点」；失败时打印 stderr 与非 JSON stdout）
- **v1.6（2026-10-14）**
  - 新增 **Windows 支持（PowerShell）**：`install.ps1` / `verify.ps1` / `uninstall.ps1` + `lib/common.ps1`，覆盖 Windows 10/11 x64
  - 全程**用户态、免管理员**：Temurin JDK21 / Ghidra / 便携 Node 以 zip 解压到 `%USERPROFILE%\tools`，用 `[Environment]::SetEnvironmentVariable(...,'User')` 写用户级变量，PATH 分号分隔且幂等；自动把 `%APPDATA%\npm` 加入 PATH；校验路径不含 `!`/`^`
  - 校验官方自带 `win_x86_64\decompile.exe`；Node 版本门禁与 bash 版一致（`^22.19||^24.11||>=26`，经单测）
  - 仓库自带**预编译 PE fixture** `examples/bin/windows-x64/demo.exe`（含导出函数）与 `demo-stripped.exe`，Windows 验证无需 C 编译器；`demo.c` 增加可移植 `REA_EXPORT` 宏（ELF 上为空、行为不变）
  - 已在 Linux 主机用 Ghidra 实测该 PE fixture：`format=pe`、`secret_check`/`calc_discount` 均 `observed` 且含 `0x539`/`0x32`、stripped 可分析
  - 新增 [docs/platform-windows.md](docs/platform-windows.md)：物理机 / 虚拟机 / WSL（改用 Linux 流程）/ 云电脑 VDI / Windows on ARM64（受限）与 fixture 重新生成说明
  - CI 新增 `lint-ps`（每次：PSScriptAnalyzer + 语法解析，Error/Warning 均失败）与 `e2e-windows`（windows-latest x64，真实安装+验证，每周/手动）
  - 修复：所有「`$变量` 后紧跟中文」的展开加花括号，兼容 macOS 自带 bash 3.2 的非 UTF-8 解析
- **v1.5（2026-10-14）**
  - 新增 **macOS 支持**：`install-macos.sh` / `verify-macos.sh` / `uninstall-macos.sh`，覆盖 Intel（x64）与 Apple Silicon（arm64）
  - 适配 macOS 特有 JDK 布局（Temurin tar.gz 的 `<bundle>/Contents/Home`）；安装后自动 `xattr -dr com.apple.quarantine` 解除 Gatekeeper 隔离（REA 不代做）
  - 自动检测并从源码构建缺失的 native decompiler：`mac_arm_64`（Apple Silicon）/ `mac_x86_64`（Intel），`build-ghidra-native.sh` 已支持 `ARCH_TYPE`/`OSDIR` 覆盖
  - 环境变量幂等写入 `~/.zshrc`（默认）与 `~/.bash_profile`（兼容 bash）
  - `verify-macos.sh` 用 clang 编译 Mach-O demo，复用同一组断言（analyze/decompile/stripped，9 项），用 Node 解析 JSON（macOS 不依赖 python3）
  - 新增 [docs/platform-macos.md](docs/platform-macos.md)：物理机 / 虚拟机（Apple Silicon 仅 arm64 guest）/ 云 Mac / Docker Desktop 差异与 Gatekeeper、Xcode CLT 排障
  - CI 新增 `e2e-macos`（macos-latest = arm64，真实安装+构建 native+验证，每周/手动）；ShellCheck 覆盖根目录所有 `.sh`
- **v1.4（2026-10-14）**
  - Linux 安装加固：启动时自动识别**操作系统 / 运行环境（物理机 / 虚拟机·容器 / WSL2 / Crostini）/ 架构（x64·aarch64）**并打印
  - 支持 **arm64（aarch64）**：JDK 自动选 Temurin aarch64；新增 [`scripts/build-ghidra-native.sh`](scripts/build-ghidra-native.sh)，在官方未预编译时从源码构建 `os/linux_arm_64`（及后续 macOS）native decompiler，安装器自动调用
  - 新增**便携 Node 24.22.0**：系统 Node 缺失或版本不满足 REA 要求（`^22.19 || ^24.11 || >=26`）时自动下载到 `~/tools/node`，无需 root（`SKIP_NODE=1` 可跳过）；版本门槛经单元测试，正确拒绝 23/25 等不支持版本
  - 环境变量同时幂等写入 `~/.bashrc` 与 `~/.zshrc`（存在时）；PATH 增加 `Ghidra/support` 与便携 Node bin
  - 新增 [docs/platform-linux.md](docs/platform-linux.md)：逐一覆盖物理本机 / 虚拟机 / WSL2 / Docker / 云电脑 VDI 的步骤、资源建议、`/mnt/c` 与 `.wslconfig` 等坑，以及 arm64 构建、代理与故障排查
  - 本机实测：安装器在 x86_64 上 5 步全过、`rea doctor` 全 healthy、便携 Node 下载可用、`verify.sh` 9/9 不劣化
- **v1.3（2026-10-14）**
  - 新增版本号「单一事实源」[`config/versions.env`](config/versions.env)：Ghidra / JDK / Node / REA 版本集中管理；`install.sh`、`verify.sh`、`Dockerfile` 全部改为读取它，不再各自硬编码（刻意用 `REA_NODE_VERSION` 避免与 fnm/nvm 注入的 `NODE_VERSION` 冲突）
  - 新增 [`lib/common.sh`](lib/common.sh)：跨平台 bash 共用的版本加载、下载 URL 构造、日志与架构/WSL/Crostini 检测函数
  - 新增 [`scripts/check-versions.sh`](scripts/check-versions.sh)：校验版本字段齐全、检测脚本/Dockerfile 是否重新硬编码版本，并探测 npm 与 GitHub 上游最新版（离线/限流自动跳过）
  - `Dockerfile` 改为从 `versions.env` 读取版本，并用版本无关软链 `/opt/tools/ghidra`、`/opt/tools/jdk21` 定位，升级版本无需改 ENV
  - 新增 `docs/` 文档目录：[文档导航](docs/README.md) 与 [平台×环境支持矩阵](docs/platform-support-matrix.md)（4 系统 × 5 运行环境，后续版本逐格补齐）；新增 `VERSION` 文件
  - CI lint 增加全量 ShellCheck（含 `lib/`、`scripts/`）与版本一致性检查
  - 本机实测：`install.sh` 幂等通过、`rea doctor` 报告 ghidra healthy（native decompiler 匹配 linux/x64）、`verify.sh` 9/9
  - 核对上游：Ghidra 12.1.4、rea-agents 6.4.0 仍为最新
- **v1.2（2026-10-14）**
  - 新增 Docker 支持（`Dockerfile` + `.dockerignore`）：镜像含 JDK21 + Node22 + Ghidra + 全局 `rea`；CI 构建镜像并在容器内跑 `verify.sh`
  - 新增原生 Ghidra 批量反编译：`scripts/DecompileAll.java` + `scripts/ghidra-decompile.sh`（`separate`/`combined`，不依赖 REA/Node）
  - `verify.sh` 增加 `calc_discount` 反编译校验（observed，含 `0x32`=50）
  - 新增 `CONTRIBUTING.md`、`SECURITY.md`
  - 新增 Dependabot（GitHub Actions、Docker 基础镜像）
  - 核对上游：Ghidra 12.1.4、REA 6.4.0 仍为最新
  - CI 实测：宿主机 e2e 与容器内（docker run verify.sh）均 9/9 通过；
    期间通过容器内验证逐步补全 libc6-dev、python3 等缺失依赖
- **v1.1（2026-10-14）**
  - 新增 `verify.sh` 端到端自检（编译 + analyze/decompile + 断言，8 项检查）
  - 新增 `uninstall.sh` 卸载脚本
  - 新增 `examples/Makefile`，并修复 `demo.c` 缺失的 `#include <stdlib.h>`
  - 新增 GitHub Actions CI：ShellCheck + 编译（每次），完整端到端（每周/手动）
  - `install.sh` 增加磁盘空间检查；环境变量块改为始终同步最新路径（支持升级版本）
  - CI 适配：`install.sh` 检测到 GitHub Actions 时写 `GITHUB_ENV`/`GITHUB_PATH`；
    `verify.sh` 校验 JDK 版本，预置 JDK 低于 21 时自动改用 `~/tools/jdk-21`
  - 核对上游：REA 6.4.0、Ghidra 12.1.4；补充故障排查、环境变量调优文档
  - 已在 CI 干净 runner 实测：lint-build 与完整 e2e 均 success，8/8 检查通过
- **v1.0（2026-10）**：首次发布，云电脑一键部署 JDK21 + Ghidra 12.1.4，含逆向技能与实测
