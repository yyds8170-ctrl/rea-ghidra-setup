# 更新日志

本项目格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

文档中文；未列出的内部整理不单独记录。

## [6.1.8] - 2026-12-30（复测轮：全量 CI 10/10 复绿 + 平台容量取消证据留档）

### Upstream（复核）
- 上游与 6.1.7 一致：`npm view rea-agents` latest 仍为 **7.2.0**（无新发布），Ghidra 最新仍为 12.2
  build（20261016），Node v24 最新 24.24.0，JDK 21 GA 21.0.13.1+2-LTS。本次 `npx rea-agents@latest --help`
  实测成功（260 行，rea@7.2.0），与解包 7.2.0 的 help 逐字一致；本地 6.9.0 help 与基线 **198 条**逐条一致
  （**+0 / -0**），7.2.0 相对基线仍 **+35 / -0**，相对 7.1.0 净增 3 条（`cluster-artifacts`、
  `inspect-file-strings`、`inspect-python-wheel`）；Ghidra 策略文件与 7.1.0 逐字一致（verified build 12.2 +
  JDK 25，12.1.x 判 `unsupported`）。运行时锁定不变：REA 6.9.0 / Ghidra 12.1.4 / JDK 21 / Node 24.22.3。

### CI 复测
- 12-30 03:05 UTC 的 workflow_dispatch（run 52668028621）中 e2e (macos) 再次 cancelled：runner 为空、0 步、
  正好 15 分钟后取消。其 check-run annotation 原文为 `The job was not acquired by Runner of type hosted even
  after multiple attempts`（failure）与 `Due to capacity constraints, jobs targeting macOS arm64 runners may
  experience longer queue times.`（notice），与 12-28 定时 run 52288066782 的 annotation 一致，确认是 GitHub
  macOS arm64 托管 runner 容量受限，非仓库代码或配置问题。
- 随后再次触发全量 workflow_dispatch（run **52672825327**）：**10/10 全绿**——e2e (macos) 25 步成功
  （verify-macos.sh 9/9，run-cases 10 个二进制通过）、e2e (linux) / e2e (windows) 25 步成功、domain-cases
  passed=16 failed=0、docker / docker-arm64 / fixture-multiarch / checksum / lint-ps / lint-build 均 success。

### Validation
- 复测与 6.1.7 一致：`tests/run.sh` **117/117 通过**（带 OFFLINE_DIR 时 python unittest 32/32、无 skip）；
  ShellCheck **52 个脚本零告警**；`verify.sh` **9/9**（procs=28 strings=83）；`run-cases.sh` **10 个二进制**；
  `mcp-setup.sh --check` 握手通过，stdio `tools/list` **255** 个工具、Ghidra provider 12.1.4；导出自测
  functions=21 strings=83 symbols=102 calls=14 decompiled=18；批量端到端 3 成功 + 缓存命中 3 + 失败隔离 +
  空产物隔离通过；报告 md/html + 10 个 JSON 产物齐全；文档 **88 md / 585 链接，死链 0**；**13** 个 PS1 文件
  pwsh 7.5.2 语法解析通过。
- 未实测项同上：needs-device（真机/存活调试目标）、needs-macos、needs-jeb、ChromeOS、Docker 容器与
  本机便携 pwsh 不在本 Linux 环境复现；macOS/Windows 装机与 PS1 侧由 CI runner 交叉回归覆盖。

## [6.1.7] - 2026-12-30（周巡检复核，运行时锁定不变）

### Upstream（weekly audit 2026-12-30）
- **REA latest 仍为 7.2.0，无新发布**，维持 held/blocked 与 6.9.0 锁定：本地解包 6.9.0 官方 help 与基线
  **198 条逐条一致（+0 / -0）**，无重复、字典序正确；7.2.0 help 仍 **233** 条，相对基线 **+35 / -0**，
  相对 7.1.0（230 条）净增 3 条、无删除（`cluster-artifacts`、`inspect-file-strings`、`inspect-python-wheel`），
  结论与 6.1.6 一致。`engines` 门禁未变（`^22.23.4 || ^24.22.1 || >=26.12.1`），bin 入口未变；其 Ghidra
  策略仍为 verified build **12.2** + **JDK 25**，12.1.x 判 `unsupported`，前置 12.2 / JDK25 三平台改造未联动，
  按规则新 major 线不自动跟。
- **Node**：v24 同 major 最新仍 **24.24.0**（24.22.3 → 24.24.0，minor，落在 engines `^24.22.1` 范围），
  主链路 held，单独升 Node 需同步离线包、CI 缓存键与 SBOM，本轮保守不跟，留待 REA 联动；v26.15.1 跨 major 不跟。
- **Ghidra 12.2 / JDK21 21.0.13.1+2**：Ghidra 12.2 对 REA 6.9.0 属 compatible unverified-build，保守锁
  verified 12.1.4；JDK 仅锁 major 21，安装时拉最新 GA。

### CI 复核
- 12-28 定时 CI 的 e2e (macos) 步骤被取消：job 未分到 runner（runner 为空）、约 15 分钟后 cancelled，其余 9 个
  job（含 linux / windows / domain-cases）全部成功；判定为托管 macos runner 排队环境性取消，非代码回退。
  本轮重新触发全量 workflow_dispatch 复测。

### Validation
- 本机回归：`tests/run.sh` **117/117 通过**；ShellCheck 全仓库 **52 个脚本零告警**；`verify.sh` **9/9**
  （procs=28 strings=83，Ghidra 12.1.4）；`run-cases.sh` **10 个二进制**断言全过；`mcp-setup.sh --check`
  握手通过，stdio `tools/list` 返回 **255** 个工具，Ghidra provider 12.1.4 可用；导出自测
  functions=21 strings=83 symbols=102 calls=14 decompiled=18；批量端到端 3 成功 + 缓存命中 3 + 失败隔离 +
  空产物隔离通过；报告 md/html 与 10 个 JSON 产物齐全；文档 **88 md / 585 链接，死链 0**；**13** 个 PS1 文件
  pwsh 7.5.2 语法解析通过。
- 未实测项如实标注：needs-device（真机/存活调试目标）、needs-macos、needs-jeb、ChromeOS、Docker 容器与
  本机便携 pwsh 不在本 Linux 环境复现；macOS/Windows 装机与 PS1 侧由 CI runner 交叉回归覆盖。

## [6.1.6] - 2026-12-23（上游 7.2.0 巡检记录，运行时锁定不变）

### Upstream（weekly audit 2026-12-23）
- **REA latest 7.2.0（7.x 线 minor）标记 held/blocked，维持 6.9.0**：help 命令清单 **233** 条，
  相对 6.9.0 基线 198 条 **+35 / -0**（无命令移除）；相对 7.1.0（230 条）净增 **3** 条、无删除。
  `engines` 门禁未变（`^22.23.4 || ^24.22.1 || >=26.12.1`）；bin 入口未变（`rea` / `rea-agents`）；
  顶层依赖 **44 项无增删**，8 项版本变化：cross-spawn 7.1.2 → 8.0.0（内部使用的 major bump）、
  tokenx 2.2.2 → 2.3.0、isomorphic-git 1.44.19 → 1.45.3、ws 8.23.0 → 8.23.2、
  playwright-core 1.65.1 → 1.65.2、@babel/parser 与 @babel/types 8.1.3 → 8.1.5、@zip.js/zip.js 2.25.0 → 2.25.1。
  其 Ghidra 策略仍为 verified build **12.2** + **JDK 25**，12.1.x 判 `unsupported`（与 7.1.0 策略逐字一致）。
  前置 12.2 / JDK 25 三平台改造与 CI 回归尚未完成，按规则新 major 线不自动跟，待链路就绪后再联动。
  7.2.0 相对 7.1.0 新增命令：`cluster-artifacts`、`inspect-file-strings`、`inspect-python-wheel`。
- **Node v24 最新 24.24.0**（24.22.3 → 24.24.0，minor）：同 major v24 内向后兼容，落在 engines `^24.22.1`
  范围内。主链路 held，单独升 Node 需同步离线包、CI 缓存键与 SBOM，本轮保守不跟，留待 REA 联动时一起升级；
  v26.15.1 跨 major 不跟。
- Evidence schema 观察延续：`subject.format/architecture` 与 `subject.identity` 两种读取路径并存
  （6.10.1 曾迁到 `subject.identity`，7.0.0 / 7.1.0 / 7.2.0 两种路径并存），未来联动时复核断言器两层兼容。

### Validation
- 本机回归：`tests/run.sh` **117/117 通过**；ShellCheck 全仓库 **52 个脚本零告警**；`verify.sh` **9/9**；
  `run-cases.sh` **10 个二进制**断言全过；`mcp-setup.sh --check` 握手通过，stdio `tools/list` 返回 **255**
  个工具，Ghidra provider 12.1.4 可用；导出自测 functions=21 strings=83 symbols=102 calls=14 decompiled=18；
  批量端到端 3 成功 + 缓存命中 3 + 失败隔离 + 空产物隔离通过；报告 md/html 与 10 个 JSON 产物齐全；
  文档 **88 md / 585 链接，死链 0**；12 个 PS1 文件语法解析通过。
- 未实测项如实标注：needs-device（真机/存活调试目标）、needs-macos、needs-jeb、ChromeOS、Docker 容器与
  本机便携 pwsh 不在本 Linux 环境复现；macOS/Windows 装机与 PS1 侧由 CI runner 交叉回归覆盖。

## [6.1.5] - 2026-12-16（上游 7.1.0 巡检记录，运行时锁定不变）

### Upstream（weekly audit 2026-12-16）
- **REA latest 7.1.0（7.x 线 minor）标记 held/blocked，维持 6.9.0**：help 命令清单 **230** 条，
  相对 6.9.0 基线 198 条 **+32 / -0**（无命令移除）；相对 7.0.0（219 条）净增 **11** 条、无删除。
  `engines` 门禁未变（`^22.23.4 || ^24.22.1 || >=26.12.1`）；bin 入口未变（`rea` / `rea-agents`）；
  依赖仅 patch 升级（cross-spawn / ignore / isomorphic-git / tokenx），无顶层依赖增删。其 Ghidra 策略仍为
  verified build **12.2** + **JDK 25**，12.1.x 判 `unsupported`。前置 12.2 / JDK 25 三平台改造与 CI
  回归尚未完成，按规则新 major 线不自动跟，待链路就绪后再联动。
  7.1.0 相对 7.0.0 新增命令：`identify-native-toolchain`、`inspect-baml`、`inspect-evtx-archive`、
  `inspect-firmware-architecture-candidates`、`inspect-firmware-mmio`、
  `inspect-procedure-hardware-instructions`、`inspect-uniffi-library`、`inventory-managed-features`、
  `recover-protobuf-descriptors`、`sample-windows-process`、`search-instructions`。
- **Node v24 最新 24.24.0**（24.22.3 → 24.24.0，minor，Krypton 2026-12-07）：同 major v24 内向后兼容，
  落在 engines `^24.22.1` 范围内。主链路 held，单独升 Node 需同步离线包、CI 缓存键与 SBOM，本轮保守不跟，
  留待 REA 联动时一起升级；v26.15.0 跨 major 不跟。
- 7.1.0 Evidence schema 观察：`subject.format/architecture` 与 `subject.identity` 两种读取路径并存，
  未来联动时复核断言器读取路径是否需两层兼容。

### Validation
- 本机回归：`tests/run.sh` **117/117 通过**；ShellCheck 全仓库 **52 个脚本零告警**；`verify.sh` **9/9**；
  `run-cases.sh` **10 个二进制**断言全过；`mcp-setup.sh --check` 握手通过，stdio `tools/list` 返回 **255**
  个工具，Ghidra provider 12.1.4 可用；报告导出与批量端到端通过；文档 **88 md / 585 链接，死链 0**。
- 未实测项如实标注：needs-device（真机/存活调试目标）、needs-macos、needs-jeb、ChromeOS、Docker 容器与
  本机便携 pwsh 不在本 Linux 环境复现；macOS/Windows 装机与 PS1 侧由 CI runner 交叉回归覆盖。

## [6.1.4] - 2026-12-02（修复 CI pyc 案例被 runner Python 3.14 拒绝 + 上游 7.0.0 巡检记录）

### Fixed
- **修复 domain-cases 的 `inspect-python-pyc` 在远端 CI 稳定失败**（passed=15 / failed=1，rc=1）。
  根因：GitHub `ubuntu-latest` 已滚动到 Ubuntu 26.04（系统 Python 3.14.4），而 REA 6.9.0 的
  pyc marshal code layout 仅钉到 CPython 3.13；3.14 magic（3627）在 marshal profile 表中缺失，
  parser 判 `unsupported` 拒绝。本地 3.10 / 3.11 / 3.12 编译的 pyc 均可正常解析，故此前本地不可复现。
  修复：`ci.yml` 的 domain-cases 作业用 `actions/setup-python@v5` 钉 **Python 3.12** 编译 pyc fixture，
  不再依赖 runner 系统解释器版本；3.12 编译产物经 REA 6.9.0 解析回归通过（5 个 code objects，常量命中）。

### Upstream（weekly audit 2026-12-02）
- **REA latest 7.0.0（新 major）标记 held/blocked，维持 6.9.0**：help 命令清单 **219** 条，相对
  6.9.0 基线 198 条 **+21 / -0**（无命令移除）；`engines` 门禁未变（`^22.23.4 || ^24.22.1 || >=26.12.1`）。
  其 Ghidra 策略仍为 verified build **12.2** + **JDK 25**，12.1.x 判 `unsupported`。按升级规则新 major
  不自动跟，且 12.2 / JDK 25 三平台改造与 CI 回归尚未完成，待链路就绪后再联动。
- **Node v24 最新 24.23.0**（24.22.3 → 24.23.0，minor）：changelog 为纯增量 API（buffer / http /
  perf_hooks 等），无破坏性移除，落在 engines `^24.22.1` 范围内。主链路 held，单独升 Node 需同步离线包、
  CI 缓存键与 SBOM，本轮保守不跟，留待 REA 联动时一起升级；v26.14.0 跨 major 不跟。
- 7.0.0 Evidence schema 观察：`format` / `architecture` 仍在 `subject` 下（与 6.9.0 同路径；6.10.1 曾
  迁到 `subject.identity`），未来联动时复核断言器读取路径。

### Validation
- 本机回归：`tests/run.sh` **117/117 通过**；ShellCheck 全仓库 **52 个脚本零告警**；`verify.sh` **9/9**；
  `run-cases.sh` **10 个二进制**断言全过；`mcp-setup.sh --check` 握手通过，stdio `tools/list` 返回 **255**
  个工具，Ghidra provider 12.1.4 可用；文档 **88 md / 585 链接，死链 0**。
- 未实测项如实标注：needs-device（真机/存活调试目标）、needs-macos、needs-jeb、ChromeOS、Docker 容器与
  本机便携 pwsh 不在本 Linux 环境复现；macOS/Windows 装机与 PS1 侧由 CI runner 交叉回归覆盖。

## [6.1.3] - 2026-11-18（上游 REA 6.9.0 适配 + 命令基线 +21 + Ghidra 兼容策略复核）

### Upstream
- **REA 锁定 6.8.0 → 6.9.0**（2026-11-12 发布，向后兼容 minor）：解包 6.8.0/6.9.0
  两份 npm tgz 比对，`engines` 门禁未变（`^22.23.4 || ^24.22.1 || >=26.12.1`，不支持 Node 23/25），
  bin 入口未变（`rea` / `rea-agents`），命令只增不减；依赖增量为 playwright-core、zod 升级与
  graphql 新增、@electron/asar 移除。便携 Node 同 major v24 patch：24.22.2 → **24.22.3**。
- **Ghidra 兼容策略按版本分流**（实测 6.9.0 `GhidraReleasePolicy`）：verified build 仍为 12.1.4；
  同 major 12 内 minor≥1 判 `compatible`（12.2 可运行但带 unverified-build 限制，provider 身份仍报
  实测版本）；仅 major≠12 才判 `unsupported`。6.8.0 分支保留旧的硬阻断规则。仓库保守仍锁定已验证的
  **Ghidra 12.1.4 + JDK 21**，不自动跟随 12.2；major≠12 的越线版本标 `blocked`。

### Added
- 命令基线从 177 条补到 **198 条**（Commands 口径 175 → **196**，本轮 +21 / -0）：新建
  `config/command-baseline/rea-6.9.0.txt`（字典序），旧 `rea-6.8.0.txt` 保留以追踪演进；
  `command-domain.tsv` 重建为 198 行（命令/领域/可测性）。
- 21 条新命令逐条写入能力地图（10 领域、7 字段、中英双语），覆盖二进制加固、ELF unwind 范围、
  原生初始化/收尾函数、Windows 快捷方式、桌面应用捕获四连、API 契约、Playwright trace、V8 code
  cache、浏览器场景校验、Android JNI 绑定、NTFS 日志、内核 build config、发布产物暴露审计、产物
  比对、内置指引与引导工作流；覆盖矩阵重建为 196 行。

### Changed
- 离线预置包换新：`node-v24.22.3-linux-x64.tar.gz`、`rea-agents-6.9.0.tgz`，重算 SHA256 与
  MANIFEST；SPDX SBOM 随 v6.1.3 重生成，版本/组件校验和与 `versions.env` 一致。
- 全仓库文档与脚本注释同步到 6.9.0 / 24.22.3 / 196 命令口径；包装器基线计数与 TSV 198 行对齐。

### Validation
- 本机回归：`tests/run.sh` **117/117 通过**；ShellCheck 全仓库 **52 个脚本零告警**；
  `verify.sh` **9/9**；`run-cases.sh` **10 个二进制**（5 案例 × 带符号/strip）断言全过；
  `mcp-setup.sh --check` 握手通过，stdio `tools/list` 返回 **255** 个工具，Ghidra provider 12.1.4 可用。
- 未实测项如实标注：needs-device（真机/存活调试目标）、needs-macos、needs-jeb、ChromeOS、Docker
  容器与本机便携 pwsh 不在本 Linux 环境复现；macOS/Windows 装机与 PS1 侧由 CI runner 交叉回归覆盖。

### Weekly audit（2026-11-25）
- 上游复核：REA latest **6.10.1**（命令清单 206 / Commands 204，相对 6.9.0 **+8 / -0**；MCP `tools/list` 263 个工具）。
  其 Ghidra 策略跳变到 verified build **12.2**、最低 **JDK 25**，12.1.x 的 bridge 无法编译；
  当前安装器 / CI / 离线包仍锁 **12.1.4 + JDK 21**，跨 major 前置尚未完成三平台改造与 CI 回归。
  按升级规则 **REA 暂留 6.9.0，6.10.1 标记 held/blocked**，待链路改造并在 CI 验证通过后再联动。
- 6.10.1 Evidence schema 微调：`format` / `architecture` 迁至 `subject.identity` 下（未来联动时复核断言器两层读取兼容）。

## [6.1.2] - 2026-11-07（命令基线补齐 completions/mcp + SBOM 同步 + Ghidra 兼容边界）

### Fixed
- 命令基线 `rea-6.8.0.txt` 从 175 补到 177：纳入 REA 官方的两个集成入口命令
  `completions`（shell 补全）与 `mcp`（MCP server 注册）。此前 weekly-audit 的命令
  diff 一直报"+2 new"，补齐后重跑 `audit_collect_drift.py` 为 +0/-0。
- SPDX SBOM 的项目版本随 v6.1.1 一起刷新到 6.1.1，修复
  `test_versions_match_versions_env` 断言失败（测试 117/117 恢复）。

### Docs
- `config/versions.env` 注明 Ghidra 兼容边界：REA 6.8.0 官方仅支持 12.1.x，
  上游 12.2（2026-10）暂不兼容，故锁 12.1.4，巡检探测到 12.2 应 hold 人工。


## [6.1.1] - 2026-11-07（CI bash3.2 非 ASCII 紧邻检查门修复）

### Fixed
- `ci-offline-gate.sh` 与 `verify-integrity.sh` 中 `$OFFLINE_DIR）`/`$n（` 变量后紧跟
  全角标点，macOS 自带 bash 3.2 在 set -u 下会把中文标点字节误并入变量名。改为
  `${var}` 显式界定，通过 CI 的 bash3.2 非 ASCII 紧邻检查门。


## [6.1.0] - 2026-11-06（可复现测试体系 + 跨平台 PS1 + 安装边界加固 + MCP/HAR 端到端）

多方向并行深化：新增离线可复现测试与供应链校验、PowerShell 脚本真实跨平台运行、
install/uninstall 边界与幂等加固、MCP 与 HAR 离线复盘端到端、性能基准文档。

### Added
- **离线可复现测试体系**：`tests/` 统一入口 `tests/run.sh`（bash 单测 + Python 校验），
  117/117 通过，含全仓库 52 个脚本的 shellcheck 回归门（`-S warning` 零告警）。
  新增 `tests/python/` 校验 SPDX SBOM 与依赖漂移脚本。
- **供应链完整性**：`packaging/rea-ghidra-setup.spdx.json`（SPDX 2.3 SBOM），
  `scripts/verify-integrity.sh` 负向回归（篡改/删除/清单改动全检出），
  `scripts/gen-sbom.sh` 从 `config/versions.env` 与离线清单再生成 SBOM，
  `scripts/ci-offline-gate.sh` 离线质量门。
- **MCP 端到端**：`mcp-setup.sh --check` 升级为 25 项端到端健康检查（initialize→
  initialized→tools/list 全量工具→tools/call 含错误信封）；`examples/web-samples/`
  提供离线 MCP stdio 驱动与 HAR 1.2 样本集。
- **HAR 离线复盘**：`web-analyze.sh --har` 改用官方 `inspect-web-network-capture`，
  支持 HAR/SAZ/qlog/mitm 多格式；凭证打码覆盖敏感头与 URL query token，且不误伤
  业务 body（如 item_token 保留），无敏感信息时零副作用原样透传。
- **性能基准文档**：`docs/benchmark.md` / `.en.md`，真实测量（单目标墙钟 ~30s，
  8 目标 j1=282s→j4=214s 仅 1.32×，8GB 内存为瓶颈建议 `--jobs 2`，缓存命中 ~219×）。

### Fixed
- **PowerShell 跨平台与并发**：`rea-wrap.ps1`/`rea-ghidra.ps1` 空子命令崩溃并吞掉
  REA 退出码；`batch-analyze.ps1` 的 `Start-Job` 不继承父变量导致作业全崩；
  `common.ps1`/`ghidra-export.ps1`/`verify.ps1` 硬编码 Windows 路径使 Linux 下真实
  JDK/Ghidra 不可见；`run-cases.ps1` 的 `Write-Output` 污染返回值致 10 例全误报。
  修复后 verify.ps1 在 Linux 真实 9/9 通过（pwsh 7.5.2/7.6.9 双运行时交叉验证）。
- **install/uninstall 边界**：解压失败退出码与 RC_USAGE 撞码、TOOLS_DIR 只读父目录
  无干净错误；卸载残留悬空软链与便携 Node；新增带重试 `safe_rm` 应对 hpvs_fs 的
  "Directory not empty"。隔离 prefix 下真实安装→重入→自愈→卸载全链路 rc=0。
- **依赖漂移脚本**：`audit_collect_drift.py` 的 `semver_level` 改元组字典序比较，
  修正 lock 6.8.0 vs upstream 6.7.9 的误报。

### Docs
- 补全 `docs/entry` 子命令全表（run/domains/d1–d10）；修正 mirrors 文档 Node 版本表述；
  0 死链（86 文件/564 链接）；platform-docker 镜像 Node 同步为 24.22.2。

### 验证
- `tests/run.sh` 117/117；`shellcheck -x *.sh lib/*.sh scripts/*.sh` 零告警；
  SBOM versionInfo 与 VERSION(6.1.0) 一致；全量密钥扫描无命中；
  verify.sh 9/9 不回退。


## [6.0.6] - 2026-11-06（杜绝 Ghidra 导入失败被误报成功）

### Fixed
- **ghidra-export.sh 假成功 bug**：analyzeHeadless 对空文件、随机垃圾、纯文本等
  无法导入的输入只打印 ERROR REPORT，进程退出码仍为 0；旧脚本不校验产物就报
  "完成"并返回 0，会让批量分析/CI 把失败误判为成功（假绿）。现在 headless 跑完后
  按 kind 校验期望产物（functions/strings/...json）真实存在且非空，缺失即返回
  RC_UPSTREAM(12) 并提示常见原因。batch-analyze 坏目标正确隔离为 FAILED、不写缓存。
- **ghidra-decompile.sh 同款假成功**：跑 analyzeHeadless 后不校验产物，现在 combined 模式
  校验 decompiled.c 非空、separate 模式校验至少一个 .c 产物，否则非零退出。

### 验证
- 真实坏输入矩阵（空文件/随机二进制/纯文本）均正确返回 12；真实 ELF 仍成功；
  verify 9/9、shellcheck 干净；batch 两坏目标正确 0/2 失败隔离。


## [6.0.5] - 2026-11-05（离线清单精确化 + 凭证防泄露纵深防御）

### Fixed
- **离线包清单混入陈旧文件**：`prepare-offline.sh` 原用通配符 `*.tar.gz/*.tgz/*.zip` 生成 SHA256SUMS，会把目录里残留的旧版本（node-v24.22.0、rea-agents-6.5.0）和跨平台包（windows zip）误纳入清单。改为显式枚举本次构建声明的当前版本/当前平台文件，清单只含 JDK、Node、Ghidra、REA 四个当前产物。

### Security
- **.gitignore 凭证纵深防御**：新增 `.env`、`.credentials*`、`*.pem`、`*.key`、`*.p12`、`id_rsa*`、`*.secret`、`*.token` 等敏感文件忽略规则（精确匹配 `.env`，不影响需入库的 `config/versions.env`）。
- 全量安全审计确认：工作副本、git 全历史、所有远端分支（含 dependabot）均无任何真实密钥；所有 Authorization 仅引用环境变量/GitHub 临时 token，无硬编码；远端已启用 Secret scanning 与 push protection，无自定义 Actions secret。

### 验证
- verify 9/9、shellcheck、versions.env 正常入库不回退。


## [6.0.4] - 2026-11-05（端到端能力真实跑通 + 虚拟化文件系统删除加固）

把此前只做静态/脚本级验证的几条核心链路全部真实端到端跑通，并修复一个构建健壮性问题。

### Fixed
- **run-cases 构建健壮性**：在 hpvs_fs/overlay 虚拟化文件系统上，`rm -rf` 递归删除偶发 "Directory not empty"（目录项元数据同步延迟），一次失败即中断整个流程。新增带重试的 `safe_rm_rf`（最多 3 次、退避 1s），替换 make clean 与导出目录清空；shellcheck 干净。

### 端到端实测（本环境真实跑通，非静态验证）
- **CDP 网站分析**：真实启动 headless Chromium 146 + 9222 调试端口，attach 本地 web-demo，`inspect/bundle/screenshot` 三个 Evidence JSON 全部落盘，截图解出后确认真实页面渲染、中文正常。
- **run-cases**：10 个二进制（5 案例 × 带符号/strip）全部断言通过。
- **ghidra-report**：单个二进制产出 md + 自包含 html + 10 类 JSON 共 12 产物，内容真实。
- **batch-analyze**：3 目标 jobs=2 并行首次 3/3 成功（71s），第二次全量快照缓存命中（0.3s）。

### 验证
- verify 9/9 不回退；shellcheck、死链 0。


## [6.0.3] - 2026-11-05（巡检脚本兼容两段版本号 + Ghidra 12.2 边界文档化）

针对 weekly-audit 上游核对发现的真实缺陷修复，核心功能不回退。

### Fixed
- **漂移脚本正则 bug**：`audit_collect_drift.py` 假设 Ghidra 版本号一定三段（x.y.z），但上游 12.2 的 tag/资产名是两段（`Ghidra_12.2_build`、`ghidra_12.2_PUBLIC_*.zip`），导致版本/日期提取为 None。正则改为兼容两段与三段。
- **REA 白名单约束**：新增检测——REA 6.8.0 仅接受 Ghidra 12.1.x，越线版本（12.2）标 `level=blocked` 并在 note 写明根因，bump 脚本不会自动处理，避免误升级导致 REA 失效。

### Docs
- 中英 `platform-support-matrix` 新增「Ghidra 12.2 暂不可用」边界：实测 Ghidra 12.2 需 JDK 25 且 REA 6.8.0 报 unsupported_version；默认保持 12.1.4+JDK21，待 REA 支持后联动升级。

### 验证
- 带 token 真实跑漂移采集：正确提取 12.2、标 blocked；verify 9/9、shellcheck、mkdocs strict、死链 0 全过。


## [6.0.2] - 2026-11-05（修复 version --raw 开关绑定，Windows e2e 回归）

v6.0.1 全量 CI 的 e2e windows 失败，定位为 PowerShell 参数绑定问题并修复。

### Fixed
- **根因**：入口 `version --raw` 用双连字符（原生命令风格），但 PowerShell 函数开关需单连字符；数组 splat `Get-Version @rest` 按位置绑定，`--raw` 无法命中 `[switch]$Raw`，被静默忽略，导致 CI 版本断言拿到空值而失败。
- Get-Version 改用显式 `param([switch]$Raw,[switch]$Check)`；version 分支显式映射 `--raw/--check` 到开关（`-Raw:($rest -contains '--raw')`），用户入口风格不变。

### 验证
- Linux pwsh 实测 `version --raw` 正确返回版本号、无参/--check 正常；语法解析 0 错误。
- verify 9/9 不回退；其余 8 个 CI 作业在 v6.0.1 已通过，本版重跑全量确认。


## [6.0.1] - 2026-11-05（PowerShell 跨平台健壮性修复）

在 Linux pwsh 上对全部 13 个 ps1 做真实运行测试（此前只做语法解析）发现并修复 4 个问题，bash 侧无改动。

### Fixed
- **主入口参数解析真 bug**：`rea-ghidra.ps1` 只传一个子命令时，`$args[1..0]` 触发 PowerShell 反向范围，返回两个索引而非空数组，把子命令名错误透传成目标脚本的位置参数（如 `export` 被当成 `-Bin export`）。已显式判空修复。
- **平台守卫**：`doctor.ps1`/`verify.ps1`/`uninstall.ps1` 在非 Windows 平台因 `$env:USERPROFILE` 为 null 直接崩溃（CIM/注册表等 Windows API 不可用）；`install.ps1` 真实安装路径同理。四个脚本开头加平台守卫，非 Windows 友好提示改用对应 .sh 脚本（退出码 0）；`install.ps1 -DryRun` 保留跨平台可用。
- **错误呈现**：`batch-analyze.ps1` 无目标、`ghidra-export.ps1` 路径不存在时由红堆栈 `throw` 改为干净的 stderr 提示 + 退出码 2，与 bash 侧用法错误码对齐。

### 验证
- Linux pwsh 7.4.6：13 个 ps1 语法解析 0 错误；守卫/无参/真实参数透传全部复测通过；主入口 run/domains 正常。
- 175 命令基线与 6.8.0 实际 `--help` 逐条对账无缺无多（completions/mcp 两个集成入口如设计单列）；verify 9/9 不回退、死链 0。


## [6.0.0] - 2026-11-05（收官：最终发布验证报告，为 Release 做准备）

v5.2.0→v5.6.0 能力与自动化全部就位后的**收官版本**：新增双语最终发布验证报告，
把本机实测、完整 CI、领域案例、多架构 fixture、MCP 握手的验证结论一次性对齐；
命令基线仍为 **175 个真实命令**（另有 completions / mcp 两个集成入口不计入）。
本版**不改任何功能行为**，只补验证文档并升级版本号；不 push、不打 tag。

### Added
- 新增双语最终发布验证报告 [`docs/release-validation.md`](docs/release-validation.md) / [`docs/release-validation.en.md`](docs/release-validation.en.md)：验证总览（verify.sh 9/9、完整 CI 9/9、domain-cases 16 passed/0 failed/0 skipped、fixture-multiarch 三架构、MCP 握手）；按 10 领域与 5 类可测性的覆盖矩阵摘要；v5.2.0→v5.6.0 改动摘要；风险与已知限制；Release 资产说明。
- `README.md` / `README.en.md` 与 `docs/README.md` / `docs/README.en.md` 加入口指向验证报告。

### 验证（与本报告一致）
- 本机 `bash verify.sh` **9/9 通过**（JDK21 + Ghidra 12.1.4，analyze procs=28 / strings=83）。
- 完整 CI **9 条腿全绿**：lint-build、lint-ps、e2e（linux/macos/windows）、docker、docker-arm64、checksum、fixture-multiarch、domain-cases。
- domain-cases 真实 **16 passed / 0 failed / 0 skipped**；fixture-multiarch 断言 ELF32=`x86:LE:32`、AArch64=`AARCH64:LE:64`、PE32 导入成功；MCP stdio 握手返回 `server=rea 6.8.0`。
- 覆盖矩阵实测：10 领域 20/20/15/28/33/9/15/9/16/10=175；可测性 78 linux-testable / 35 needs-tool / 50 needs-device / 8 needs-macos / 4 needs-jeb=175。
- `shellcheck -x` 0 告警；bash3.2 自定义 grep 无输出（rc=1）；`scripts/check-docs-links.sh` 死链 0；`rea-ghidra version --raw` = 6.0.0 与 `VERSION` 一致。

### 未实测 / 风险项（详见验证报告）
- weekly-audit 的「开 PR→CI 门禁→squash 合并→blocked issue」写路径因无真实漂移且不得制造漂移，未做端到端，仅脚本级 / 静态验证。
- needs-device（50）/ needs-macos（8）/ needs-jeb（4）在本环境无法验证，仅文档化，不冒充实测。
- 合并 patch 升级进 main 不自动发版；Release 仍需人工打 `v*` 标签。

## [5.6.0] - 2026-11-05（Linux CI 领域案例：把可测性命令真正纳入自动化断言）

把能力地图里"✅ 本机可实测 / 🔧 需安装工具"的命令从文档标注升级为 **CI 真实跑通并断言**；本机无 Android 真机 / JEB / macOS / docker，凡前置不可得一律显式 skip 并写明原因，绝不把 needs-device / needs-macos / needs-jeb 写成已测。

### Added
- 新增 [`scripts/build-domain-fixtures.sh`](scripts/build-domain-fixtures.sh)：多格式小样本生成器。产物 `examples/domain-fixtures/`（gitignore）：`sample.pyc`（py_compile）、`sample.db`（stdlib sqlite3 建表插行）、`sample.pcap`（struct 拼 libpcap + 1 个以太/IP/TCP 包）、`add.wasm`/`sub.wasm`（wat2wasm 编译）。源文件入库 `examples/domain-fixtures_src/`（`sample.py`、`add.wat`、`sub.wat`）；ELF 多架构 fixture 复用 `build-fixtures.sh`。
- 新增 [`scripts/run-domain-cases.sh`](scripts/run-domain-cases.sh)：逐条走 `lib/rea-wrap.sh`（统一 `--json`/退出码）对"样本+命令"断言——成功须 exit 0 且 JSON 含预期字段，失败即非 0；工具/样本/运行时版本轮廓缺失计 skip 并打印原因，末尾输出 `passed/failed/skipped` 计数，failed>0 才非 0 退出。
- `ci.yml` 新增 `domain-cases` 作业（仅 schedule/workflow_dispatch，参照 fixture-multiarch 写法）：ubuntu-latest（24.04 自带 Wireshark 4.x）+ Node 24（REA sqlite provider 需 ≥24.15）；apt 装 binutils/gdb/tshark/rizin（单项失败不阻断，靠运行器 skip）；官方 release 拉 WABT 1.0.42 解到 `~/.local/wabt-1.0.42`（REA 钉死版本）；venv 装钉死 pwntools 4.15.0/pyelftools 0.33/unicorn 2.1.2 到 `/opt/rea-pwntools-env`。不依赖 Ghidra/JDK（全部非 d1 命令）。
- 新增双语文档 [`docs/domain-cases.md`](docs/domain-cases.md) / [`docs/domain-cases.en.md`](docs/domain-cases.en.md)：覆盖命令清单、passed/skipped 口径、与能力地图可测性的对应；README(.en) 与 `docs/capability-map/README.md` 加入口。
- `.gitignore` 增加 `examples/domain-fixtures/`。

### 覆盖命令（16 条）
- 离线二进制：`inspect-with-objdump`、`list-objdump-architectures`（binutils）、`inspect-binary-layout`（pwntools 钉死组合）。
- 多格式：`inspect-python-pyc`、`inspect-sqlite-database`、`inspect-wasm-artifact`、`compare-wasm-interfaces`（wabt 1.0.42）、`inspect-pcap-client`/`inspect-pcap-capture`（Wireshark 4.x）。
- 动态：`debug-with-gdb`（pty 作 --inferior-tty）、`execute-rizin-command`/`debug-with-rizin`（rizin 若可装）。
- Evidence/平台自检：`inspect-artifact`、`inspect-byte-entropy`、`inspect-elf-notes`、`capabilities`。

### 验证（本机实测）
- 本机装好 wabt 1.0.42 / gdb / pwntools 钉死 venv 后真实跑 `run-domain-cases.sh`：**passed=11 / failed=0 / skipped=5**（sqlite 因本机 Node 22、pcap 因本机 Wireshark 3.6.2、rizin 未装，均按设计 skip；CI 用 Node 24 + Wireshark 4.x + rizin 安装后转 PASS）。
- `shellcheck -x` 0 告警；bash3.2 `$变量`紧邻非 ASCII 检查 0 命中；`check-docs-links.sh` 死链 0。

### 未实测 / 风险项
- 本机无 rizin、无 Node 24、无 Wireshark 4.x：对应案例在本机为 skip，**其 CI 通过路径待 CI 实跑验证**；作业已对单工具安装失败做非阻断兜底。
- `compare-wasm-interfaces` 的 left/right Evidence 输入结构经 wabt 1.0.42 本机实跑验证为 `{left,right,scope:"exports"}`。

## [5.5.0] - 2026-11-05（每周自动巡检 + 自动升级流水线，GitHub Actions）

新增 `weekly-audit` 工作流：每周一 04:10 UTC 只读探测四路依赖上游漂移，绝不直推 main；patch 级自动开 PR、CI 绿后直接 squash 合并，minor/major 与命令删改等人审，CI 红开「受阻」issue。

### Added
- 新增 [`.github/workflows/weekly-audit.yml`](.github/workflows/weekly-audit.yml)：`schedule`（cron `10 4 * * 1`）+ `push`（paths 兜底续命）+ `workflow_dispatch`（`dry_run` 默认 true / `force_upgrade`）。job 流 `detect → report-issue → open-upgrade-pr → ci-gate → tiered-merge/blocked`；产生副作用的步骤严格 gated on `dry_run=false`，dry-run 只 `console.log`。permissions 最小化 `contents/pull-requests/issues: write` + `actions: write`（派 ci.yml 与轮询所需），不开 `workflows:` 写。
- 新增 [`scripts/audit_collect_drift.py`](scripts/audit_collect_drift.py)：读 `config/versions.env`，实测 npm `rea-agents/latest`、Ghidra `releases/latest`、Adoptium `feature_releases/21/ga`、nodejs dist 同 major 最新 LTS，输出 `drift.json`（每项 `dep/locked/upstream/level/note`），含 engines 变化比对与命令清单 diff；任一路探测失败降级为 `level=unknown`，不崩溃。
- 新增 [`scripts/audit_bump_and_branch.sh`](scripts/audit_bump_and_branch.sh)：仅对 `level=patch` 机械改 `config/versions.env`（ghidra 连带替换 `ci.yml` 里硬编码版本点），建分支 `chore/upgrade-<dep>-<newver>`、跑 `check-versions.sh` 自检不过即走 blocked；默认 dry-run，`--apply` 才改本地，`AUDIT_PUSH=1` 才 push。
- 新增双语文档 [`docs/weekly-audit.md`](docs/weekly-audit.md) / [`docs/weekly-audit.en.md`](docs/weekly-audit.en.md)：流水线总览、触发与兜底、漂移端点、PR/issue 去重命名约定、CI 门禁、分级合并、受阻 issue、命令演进 diff；`README(.en)` FAQ 与 docs 索引加入口。

### Changed / 合并策略（与旧设计的关键差异）
- **不使用 GitHub `enable-auto-merge`**：本仓库规则集「Protect main」只含 deletion + non_fast_forward，无 required status checks、仓库级 `allow_auto_merge=false`。故 patch 级且 CI 绿时，由 `ci-gate` 轮询确认后**直接调合并 API** `PUT /repos/{owner}/{repo}/pulls/{n}/merge`（`merge_method=squash`）——这是「CI 绿后直接合并」，区别于 GitHub auto-merge 机制。
- **显式派发 CI**：`GITHUB_TOKEN` 开的 PR 不触发 `pull_request`（防递归），故开 PR 后 `actions.createWorkflowDispatch(ci.yml)` 显式派到升级分支，再每 20s 轮询该分支最新 run conclusion（超时 60min）当门禁。
- 所有 GitHub 调用带 `GITHUB_TOKEN`（匿名易 403）；lychee 扫 GitHub 外链带 `--github-token`，死链 `continue-on-error` 只报告。
- 命令演进 diff 一律基于已入库的 `config/command-baseline/`（`research/` 已 gitignore，不再作运行时基线）；rea 升级 PR 会把新命令快照写成 `config/command-baseline/rea-<newver>.txt` 随 PR 提交。

### 验证（本机实测）
- `shellcheck -x scripts/audit_bump_and_branch.sh` clean；bash3.2 非 ASCII 紧邻检查 0 命中。
- 真实跑 `audit_collect_drift.py`：rea 6.8.0=npm latest（in-sync）、JDK21 GA=21.0.13+9、Node 同 major v24 最新 LTS=24.22.2；Ghidra 因本机匿名 GitHub API 限流 403 如实降级为 `unknown`（CI 带 token 即可）。真实 `rea-agents@6.8.0 --help` diff 基线：+completions/mcp（已声明不计入 175 的集成入口）、-0 gone。
- `audit_bump_and_branch.sh` 在临时 git clone 里 `--apply` 验证：rea/node/ghidra 三条 patch 分支均正确 bump、`check-versions.sh` 通过、ghidra 分支正确替换 `ci.yml` 全部 5 处硬编码；dry-run 不改工作树。
- `bash scripts/check-docs-links.sh` 死链 0。

### 未实测 / 风险项
- 无真实漂移（四路上游当前与锁定一致），**真实的开 PR / 派 ci.yml / 轮询 / squash 合并端到端路径未在本仓库实跑**（不得制造漂移）；本版仅完成静态校验 + 脚本级真实探测/临时 clone 验证。
- lychee 外链死链扫描、e2e/docker 等 9 条 CI 腿需在 GitHub Actions runner 上由真实 `workflow_dispatch` 触发验证。

## [5.3.0] - 2026-11-05（175 命令全量能力地图，中英双语）

新增覆盖 rea-agents 6.8.0 全部 **175 个命令**的能力地图（中文为主、逐条中英双语），并把命令清单基线入库以支持每周演进 diff。

### Added
- 新增 `docs/capability-map/`：总索引 `README.md`、10 个领域文件（`domain-1-core` … `domain-10-jeb-platform`）、175 行 `coverage-matrix.md`、集成入口附录 `integrations.md`。175 个命令 100% 有条目，每条固定 7 字段（用途/前置/关键参数/Evidence 产出/示例/可测性/来源），命令名与计数和 `research/B_commands_176.json` 逐条对账一致。
- 新增入库命令基线 `config/command-baseline/rea-6.8.0.txt`（175 行、字典序、无表头），供每周巡检 `comm -13/-23` 或 `git diff` 识别新增/移除命令。
- 可测性按 5 类逐条标注并汇总：✅ 本机可实测 78、🔧 需工具 35、📱 需设备 50、🍎 需 macOS 8、💼 需 JEB 4；凡本环境未跑通的条目均保留"未实测/需 XX 前置"，未写成已实现。
- `completions`、`mcp` 两个集成入口（不计入 175）单列于 `integrations.md`。

### Changed
- `scripts/check-docs-links.sh` 的文件收集从 `-maxdepth 2` 改为全目录递归（并排除 `research/`），使 depth≥3 的 `docs/capability-map/` 纳入死链检查；现覆盖 76 个 md、502 个相对链接，死链 0。

## [5.2.0] - 2026-11-05（REA 6.5.0 → 6.8.0 上游适配）

把锁定的 rea-agents 从 6.5.0 升级到 6.8.0（2026-10-25 发布的破坏性版本），现有 analyze/decompile/search 能力零回退。

### Changed
- 上游 **REA 锁定 6.5.0 → 6.8.0**；便携 Node 锁 24.22.0 → **24.22.2**。6.8 engines 抬高为 `^22.23.4 || ^24.22.1 || >=26.12.1`，不再支持 Node 23/25，且安装器不会替用户升级 Node。
- Node 版本门禁（`lib/common.sh` 的 `node_satisfies_rea` / `node_bin_satisfies_rea`、`lib/common.ps1` 的 `Test-NodeVersion`）从 major.minor 判断**收紧到 patch 段**：22.23.2 / 24.22.0 / 26.0.0 这类在旧门槛下被误判通过的版本现在如实拒绝。12 组边界用假 node shim 单测全过（22.23.4 起收、22.23.2 拒；24.22.1 起收、24.22.0 拒；26.12.1 起收、26.12.0 拒；23/25 拒）。
- 全仓库同步 Node 门槛文案到新 engines：README(.en).md、docs/configuration(.en).md、docs/mcp(.en).md、platform-support-matrix(.en).md、platform-linux/macos/windows/chromeos、troubleshooting(.en).md、install.sh / install-macos.sh / install.ps1、doctor(.sh/.ps1)、check-versions.sh、verify.sh / verify-macos.sh、skill/SKILL.md、Dockerfile 注释、ci.yml 注释、mcp-setup(.sh/.ps1) 头部。`scripts/web-analyze.sh` 兜底默认 6.5.0 → 6.8.0。历史条目与 README「版本历史」段中的旧版本号一律保持原样，不改写历史。
- `.gitignore` 新增 `research/`（本地调研工作目录，不入库）。

### 兼容性说明（重要）
- 核心 `analyze` / `decompile` / `search --provider ghidra --format json --snapshot` 命令参数与输出信封实测与 6.5.0 一致：信封仅末尾多一个可选键 `caller_input_path`，`normalized_result` 逐键 diff 无变化（procs=28 / strings=83 / segments=39 两版本相同）。
- 6.8 新增的 environment-serve/build/export/compare 有状态服务是**独立 opt-in 子命令**，本仓库不启用、不调用，现有无状态工作流零影响。
- **旧快照不兼容**：6.6 起 Evidence 快照身份承诺强制含 `relationship_coverage` digest，旧 6.5 生成的 `*.snap` 不迁移、不补默认值。**升级后请删除历史 `*.snap` 重新生成**；本仓库 verify.sh 用 mktemp 临时快照、每次自动重建，不受影响。
- 6.8 MCP 工具输入 schema 默认 compact（如需完整嵌套约束可设 `REA_MCP_INPUT_SCHEMA_PROFILE=full`）；`--format jsonl` 帧格式已变，本仓库全程用 `--format json`，不受影响。

### 验证（本机实测）
- `shellcheck -x *.sh lib/*.sh scripts/*.sh` clean；bash3.2 非 ASCII 紧邻检查通过；`check-docs-links.sh`：59 个 md / 304 个相对链接死链 0。
- `check-versions.sh` 通过：**rea-agents 最新=6.8.0 与锁定一致**（Ghidra 12.2、Node LTS 26.13、GHA action pin 落后为既有 INFO/WARN，不阻断）。
- CLI 自检：install.sh / install-macos.sh `--help` / `--dry-run` / 未知参数（=2）/ `--prefix` / `--mirror` / `--rea-version` 覆盖生效全过；`rea-ghidra version` = 5.2.0；`mcp-setup.sh --list` / `--dry-run --client claude-desktop` 渲染正确（args 已为 rea-agents@6.8.0）。
- **`bash verify.sh` 9/9 通过**（npx rea-agents@6.8.0 + JDK21 + Ghidra 12.1.4）：analyze 识别 ELF / x86_64 / procs=28 / strings=83；decompile `secret_check` 含 0x539、`calc_discount` 含 0x32 均 confidence=observed；stripped 版 procedures=28。
- MCP stdio 原生握手 `bash scripts/mcp-setup.sh --check` 通过：initialize 返回 `server=rea 6.8.0`，`doctor --provider ghidra --format json` 报 available / providerVersion=12.1.4。
- `doctor.sh`：6 通过 / 2 警告 / 1 失败——唯一失败是本机系统 Node v22.23.2 未达 6.8 engines（差一个 patch 至 22.23.4），属收紧后预期行为；npx 仅打 EBADENGINE 警告、命令照常运行。

### 未实测 / 风险项
- Windows（install.ps1 / verify.ps1 / doctor.ps1 / mcp-setup.ps1）与 macOS（install-macos.sh / verify-macos.sh）专有机理无法在本机 Linux 复现，靠 CI runner 回归；本版仅同步其文案与 PowerShell 门禁逻辑。
- 便携 Node 24.22.2 的 npmmirror / 华为云镜像可达性未单独复测（目录命名规则与 24.22.0 一致，按镜像惯例应已同步）。
- `offline/` 内预置 tgz 仍为旧版，按约束本版不重打（后续由 prepare-offline.sh 流程单独刷新）。


## [5.1.1] - 2026-10-18（v5.1.0 体检修复）

全面体检 web-analyze.sh 后补齐文档缺口，无功能改动。

### Fixed
- `skill/SKILL.md` 路由表残留错误命令（`inspect-web-page <URL>`，实际 REA 网页命令需先起调试端口浏览器），改为指向 `web-analyze.sh` 一键流程。
- 补 `docs/web-analysis.en.md`（英文文档此前缺失）；`README.en.md` Capabilities 段补网站分析入口。

### 验证
- web-analyze.sh 五类错误路径退出码实测正确（2/10/12）；CDP attach、inspect deep、bundle、截图端到端复测通过；shellcheck clean。


## [5.1.0] - 2026-10-18（网站/URL 分析一键化）

把 REA 原生的 CDP 网页观察能力封装成一键脚本与文档，补齐"给一个链接怎么分析"的缺口。

### Added
- **`scripts/web-analyze.sh`**：一键 URL/网站逆向观察。`--doctor` 环境检查；`--cdp http://127.0.0.1:9222` attach 已开目标页的 Chrome 做 inspect-web-page（`--deep` 加 DOM 文字/console/JSON body shape/WebSocket/脚本源码/存储键）；`--bundle` 静态解析 JS bundle（不执行代码）；`--screenshot` 视口截图；`--har 文件.har` 离线复盘抓包。产物统一落盘为 Evidence JSON。
- **`docs/web-analysis.md`**：三种模式（实时浏览器观察 / bundle 静态 / HAR 离线）、调试端口起浏览器方法、可拿到的数据清单、webcrack 深度反混淆增强、合规边界。
- **`examples/web-demo/`**：带外部脚本 + fetch + localStorage 键的本地示例页（index.html/app.js/api.json），供端到端验证。
- README 能力覆盖后新增「给一个链接/网站做逆向」入口；skill/SKILL.md 补「拿到一个网址怎么分析」流程，并纠正 REA 网页命令不直接吃 URL、需先起调试端口浏览器的认知。

### 验证（本机实测）
- 本机 Chrome/CDP（127.0.0.1:9222）→ `rea list-browser-targets` 成功返回 Evidence；本地 demo 页端到端跑通：inspect.json 捕获 1 frame + 2 scripts，bundle.json 产出 capture/inferences 结构。
- shellcheck 全 clean、bash -n 通过。


## [5.0.1] - 2026-10-16（四则外部审查修复）

响应外部技术审查的 4 项反馈（逐条核验后修复；其中 Ghidra 镜像一项为误报——项目已有代理池机制）。

### Fixed
- **TMPDIR 点前缀崩溃（实测复现，审查属实）**：`ghidra-export.sh` 的项目目录用 `mktemp -d` 继承 `$TMPDIR`，当 TMPDIR 指向含 `.`/`..`/点开头元素的目录（如 `~/xxx/.tmp`）时，Ghidra `ProjectLocator`/`NamingUtilities` 拒绝该路径，导出 10/10 FAIL。新增 `clean_tmpdir()` 检测点路径元素并改用无点目录（默认 `/tmp`）兜底；`PROJ_DIR`/`STAGE_BIN` 均走该兜底。
- **frida 可选依赖擦（受限网络）**：`rea-agents` 的 frida（可选依赖）prebuild 下载失败会触发 meson 源码编译（极慢）。Dockerfile 的全局安装与三平台安装器提示统一改为 `npm install --global --omit=optional`，并注明需要动态插桩的用户可自行全量安装。
- **skill 静态快照漂移风险（审查属实，方案按本项目定位）**：`skill/SKILL.md` 是豆包 Agent 的静态快照（走 CLI，非 REA 官方 skill）。顶部新增「快照基线」说明：标注验证基线（rea-agents 6.5.0 + Ghidra 12.1.4）、快照会随上游过期、升级后以官方 `rea setup` 与文档为准。不删除快照（豆包场景需要）。

### Docs
- README 镜像章节补准 Ghidra 网络说明：`REA_MIRROR` 只作用于 Node/JDK/npm；Ghidra 走内置「官方直连 + `REA_GITHUB_PROXIES` 代理池」（默认 gh-proxy.com，仍过官方 digest 校验）；另有重试/断点续传与 `--offline-dir` 离线包兜底。审查称“无镜像候选”不准确，但 README 此前未明示，已补文档。

### 验证
- TMPDIR=含点元素目录导出修复后通过（对照修复前 FAIL）；正常 TMPDIR 回归通过。
- shellcheck 全 clean、bash -n 通过；`verify.sh` 9/9 回归通过。

## [5.0.0] - 2026-10-15（收官里程碑）

完成 v4.1→v4.3 迭代周期的收官：全量文档同步、新增里程碑状态页、最终体检。无新功能破坏，为该周期的稳定基线。

### Added
- **文档站里程碑状态页** `docs-site/milestones.md`（+ `.en.md`）并接入 mkdocs nav：记录本周期 v4.1.0/v4.2.0/v4.3.0/v5.0.0 的 tag/commit/CI 9 作业/Release 资产字节数/验证摘要，以及"仍做不到/未实机/未授权"风险清单。

### 最终体检（本周期收尾实跑）
- shellcheck -x 0 告警；bash3.2 非 ASCII 紧邻零匹配；全部脚本 `bash -n` 通过。
- verify.sh 9/9；run-cases 10 二进制 55 断言 0 失败；selftest-batch 4/4；selftest-install-lock 7/7；selfcheck-checksums 通过。
- CI 全量 9 作业全绿（lint-build/lint-ps/fixture-multiarch/checksum/docker/docker-arm64/e2e×3）。
- 死链 0（299 链接）；mkdocs build --strict（zh+en）通过。
- 版本一致性：VERSION=5.0.0，CHANGELOG/README 中英同步。
- 约束合规扫描：版本历史区无"洋洋"（仅 README 维护者行/mkdocs 署名/docs-site 维护者段保留）；无 GHCR/外部注册表推送迹象。

## [4.3.0] - 2026-10-15（路径/编码/供应链加固）

针对特殊字符路径、WSL 性能陷阱、上游版本漂移三类风险做加固与巡检，不盲目升级上游。

### Changed
- **NUL 安全收集（`scripts/batch-analyze.sh`）**：递归收集目标从 `$(find)`（按换行分词）改为 `find -print0 | while IFS= read -r -d ''`（进程替换 `< <(...)` 保持主 shell 计数器不丢）。文件名内嵌换行/特殊字符不再被错误拆成多个目标。本机实测含换行文件名正确计为 1 个目标。
- **WSL `/mnt` 提示（`lib/common.sh` `warn_if_wsl_mnt`）**：WSL 下把 `TOOLS_DIR` 指到 `/mnt/*`（Windows 盘挂载点）时，安装器主动告警——Ghidra/JDK/Node 走 9p/drvfs 跨文件系统 IO 会慢一个数量级，建议改装 `~/tools`。troubleshooting 同步说明。

### Added
- **上游漂移巡检（`scripts/check-versions.sh` 第 4 节）**：新增便携 Node 与 nodejs.org 当前 LTS 比对、CI 中固定的 GHA actions 清单、核心 action（checkout/setup-node/cache/build-push-action）本地 pin vs 上游最新 major 的 best-effort 比对。发现新版本只 WARN/报告，不自动升级（升级需全链路验证门禁 `^22.19||^24.11||>=26`）。本版实测：Ghidra 12.1.4 / rea-agents 6.5.0 / Node 24.22.0 均与上游持平；GHA action 本地 pin（checkout@v4 等）落后上游 major，已列报告待人工评估，未盲目 bump。

### Evaluated（不改动）
- `install.ps1` 已全程 `Join-Path` + `-LiteralPath`，空格/中文路径健壮；Windows 长路径（260 限制）需 OS 级 `LongPathsEnabled`（管理员），不在脚本内强改。
- Dockerfile 构建由 CI `docker`/`docker-arm64` 作业实测（build 后容器内跑 verify.sh）；本机无 docker，不重复。

### Verified
- shellcheck -x 0 告警、bash3.2 非 ASCII 紧邻零匹配。
- selftest-batch 4/4（NUL 收集改动后回归：首次/缓存命中/失败隔离/空产物隔离）。
- check-versions 通过；NUL 收集单测含换行文件名计 1 目标。

## [4.2.0] - 2026-10-15（安装锁 + 半成品自愈 + CI 卫生）

引入安装原子互斥锁与中断自愈，杜绝并发安装互相破坏、以及上次中断后半截目录残留。

### Added
- **安装原子锁（`lib/install-lock.sh`）**：`install.sh` / `install-macos.sh` 解压前用 `mkdir`（POSIX 原子操作）在 `<TOOLS_DIR>/.install.lock` 拿互斥锁，`EXIT` trap 释放。并发安装同一 `TOOLS_DIR` 且持锁进程存活 → 新增 `RC_BUSY=14`（`fatal` 出中文提示 + JSON envelope），提示等它结束或删锁。
- **死锁自愈**：上次安装被 Ctrl-C / kill -9 残留锁文件时，检测到持锁 PID 已不在，告警后自动接管，不阻塞用户。
- **半成品自愈（`self_heal_partial`）**：重装 JDK / Ghidra 前，若发现上次解压到一半、缺标志二进制（`bin/java` / `Contents/Home/bin/java` / `support/analyzeHeadless`）的目录，先删除再干净重下。
- **自检 `scripts/selftest-install-lock.sh`**：覆盖 A 拿锁/释放、B 活锁→14、C 死锁接管、D 半成品清理/完整保留 7 项断言；接入 lint-build。
- **CI 缓存**：e2e / fixture-multiarch 的 `~/tools` 缓存增加 `restore-keys` 前缀兜底（同版本 key 微调仍能部分命中）。

### Verified
- shellcheck -x 0 告警、bash -n 全过、bash3.2 非 ASCII 紧邻零匹配。
- selftest-install-lock 7/7 通过（本机 Linux 实测）。
- 回归：verify 9/9、run-cases 10 二进制、check-docs-links、mkdocs build --strict 均通过（见本版 CI）。

## [4.1.0] - 2026-10-15（退出码体系）

引入命名退出码与机器可读错误输出，统一全部 bash 脚本的错误语义，并接入 CI 断言。

### Added
- **命名退出码（`lib/exitcodes.sh`）**：`RC_OK=0 / RC_USAGE=2 / RC_DEPENDENCY=10 / RC_CHECKSUM=11 / RC_UPSTREAM=12 / RC_DISK=13`。设计约定：用法错误=2；本机缺依赖=10；网络/上游资源问题=12；磁盘=13；校验和=11。`fatal <rc> <msg>` 输出人类可读 `[ERR]` 行 + 非 TTY 时一行机器可读 JSON envelope（`{"error":{"code","name","message","tool"}}`，python3 `json.dumps` 转义）；`die()` 保留为 `fatal 1` 兼容别名（未归类错误）。
- **错误路径迁移**：install.sh / install-macos.sh（缺 curl/unzip/tar→10、架构不支持→12、磁盘不足→13、`fetch_artifact` 校验失败→11 / 下载失败→12、JDK 解压后无 java→12）、scripts/ghidra-export.sh（二进制不存在→12、未找到 Ghidra/JDK21→10）、scripts/batch-analyze.sh（未收集到目标→2，7 个取值参数 `--dir/--pattern/--out/--kind/--jobs/--retries/--snapshot` 缺值守卫→2）、lib/args.sh（全部取值参数缺值/非法→`fatal RC_USAGE`）、lib/common.sh（缺版本文件→10、`install_node_portable` 下载/校验映射 12/11）。
- **文档**：`docs/exit-codes.md`（退出码表 + JSON 格式 + 消费指引）、文档站新页 `docs-site/exit-codes.md` + `.en.md`（mkdocs nav 加「退出码」）、`docs/README.md` 索引。
- **CI 断言**：lint-build 新增「退出码与 JSON 错误断言」步（未知参数→2 + JSON envelope 解析、ghidra-export 无目标→2、缺 Ghidra/JDK→10、batch `--snapshot`/`--jobs` 缺值→2）。

### Fixed
- `batch-analyze.sh` 取值参数缺值原本在 `set -u` 下 `$2: unbound variable` 崩溃退出 1，现统一为 RC_USAGE=2 + 中文提示。
- `lib/args.sh` `--offline-dir` 缺值原无退出（会带错值继续执行），现 `fatal 2`。

### Verified
- 静态：shellcheck 0 告警 / bash -n 全过 / bash3.2 兼容零匹配。
- 退出码实测：未知参数→2、dry-run→0、无目标/双目标/`--out` 缺值→2、缺 Ghidra/JDK→10、二进制不存在→12、缺 curl→10、校验和失败→11（tampered 离线清单）、下载失败→12、batch 7 参数缺值→2；非 TTY 出 JSON（code/name/tool 断言通过），TTY 无 JSON 行。
- 成功路径回归：verify.sh 9/9、selftest-batch 4/4（worker 语义不变）、selftest-export、run-cases 5 案例 10 二进制、selfcheck-checksums、check-versions、check-docs-links（294 链接 0 死链）、make examples、两个 --help、mkdocs build --strict 本地通过。
- 说明：RC_DISK=13 未真实填盘模拟（走通 fatal 公共路径）；架构不支持仅经 install-macos.sh Linux 守卫验证；真实网下大文件破坏未做（以 tampered 离线包单测验证映射逻辑）；doctor.sh 诊断退出码语义保持不变。

## [4.0.5] - 2026-10-15（路径健壮性修复版）

基于上一轮实测定位的 D1–D4 路径健壮性缺陷逐项修复，重点解决含空格/中文路径与文件名。

### Fixed
- **D1 安装器环境块未加引号**：`install.sh` / `install-macos.sh` 写入 rc 文件的 `export JAVA_HOME=` / `GHIDRA_INSTALL_DIR=` / `PATH=` 未加引号，`TOOLS_DIR` 含空格/中文时会被 shell 分词、PATH 在空格处断开。已统一加双引号（`\$PATH` 转义保持原样），并在含空格+中文前缀下实测渲染正确。
- **D2 导出脚本拒绝含空格/中文路径**：`scripts/ghidra-export.sh` 参数原用字符串拼接后 `echo|xargs` 重新分词，含空格路径静默损坏。改为 bash 数组按 argv 原样累加、语义严格单目标（0/多个目标均 exit 2 中文提示）。同时定位并绕行真正的拦路者：Ghidra `analyzeHeadless` 的 `checkValidFilename` 只放行 ASCII 白名单叶子名，中文叶子名会抛 `InvalidInputException`——叶子名不合规时逐字节暂存为 ASCII 临时文件再导入、EXIT trap 清理；目录段含空格/中文不受影响（实测可正常遍历）。
- **D3 批量在含空格/中文目录崩溃**：`scripts/batch-analyze.sh` 目标数统计原用 GNU grep `-z`（NUL 记录）扩展，macOS BSD grep 不支持会恒判“无目标”；改为主 shell 计数器随 `add_target()` 累加，消除平台差异。`xargs -0` 传输本身经实测完好。含空格+中文批量目录下：首次批量 / 快照缓存 / 断点续跑 / 垃圾隔离四场景全部通过。
- **D4 卸载对含空格路径分词**：`uninstall.sh` 原 `echo | xargs -r rm -rf` 按空白分词（`-r` 还是 GNU xargs 扩展，macOS BSD 无）。改为 `delete_targets()` 逐行 `IFS= read -r` 安全删除（`rm --` 防选项注入）；隔离 HOME + 含空格 TOOLS_DIR 实测删除与 rc 块清理正确。

### Verified
- 静态门禁：shellcheck 全量 0 告警；全部 .sh `bash -n` 通过；bash3.2 非 ASCII 紧邻检查零匹配（与 CI lint-build 一致）。
- 功能实测（本机 Linux x86_64，真实 Ghidra 12.1.4 + JDK21）：含空格+中文目录下 `--dry-run` 环境块引号正确；中文叶子名二进制导出成功（functions.json 2262B）；批量 3 目标首次全 success、二次全命中快照 0.2s、`--continue` 续跑正确、混入垃圾文件 failed 且不写快照；卸载隔离测试通过。
- 回归：`verify.sh` 9/9；selftest-batch 4/4；selftest-export（functions=21 strings=83 symbols=102 calls=14 decompiled=18）；run-cases 5 案例 × 带符号/strip 共 10 二进制全过；selfcheck-checksums 三上游校验和通过；check-versions / check-docs-links（294 链接 0 死链）/ make examples 全通过。
- 说明：`install-macos.sh` 的引号修复仅做 shell 层渲染验证，未在真 macOS 跑通（由 CI e2e macos 覆盖）；Windows `.ps1` 不在本次 bash 修复范围；真实全量安装到含空格+中文全新 TOOLS_DIR 未执行（改用现有 `~/tools` 跑通 verify 9/9 与全部回归）。

## [4.0.4] - 2026-10-15（体检修复版）

对 46 项 bash 测试 + 10 项 Ghidra 回归实测后，按真实证据逐项修复安装/批量/离线/入口链路的缺陷。

### Fixed
- **便携 Node 下载污染 `~/.bashrc`（BUG-001）**：`fetch_artifact`/`download` 把 `[下载]`/`[校验]`/`[离线]` 进度日志打到 stdout，被 `NODE_HOME="$(install_node_portable ...)"` 命令替换捕获，导致写入 rc 的环境块混入多行垃圾、PATH 损坏。统一将此类进度/校验日志改打 stderr（`lib/download.sh`、`lib/checksums.sh`），stdout 只承载纯返回路径。
- **batch 空产物误判 SUCCESS（BUG-003）**：worker 原来只看 `ghidra-export.sh` 退出码；Ghidra 对随机垃圾/不可识别二进制“无产出但退出 0”。现退出 0 后必须校验本次 kind 对应产物文件存在且非空（`-s`），否则记 `status=failed`、error 注明“Ghidra 分析未产出结果文件（输入可能不可识别）”，不写快照；批处理失败隔离语义不变。`scripts/selftest-batch.sh` 新增第 ④ 例“随机垃圾文件→failed 且不写快照、好目标照常 success”。
- **离线包版本落后 + 静默回退**：`offline/` 内 node v22.19.0 / rea-agents 6.4.0 落后 `config/versions.env`（24.22.0 / 6.5.0）。已真跑 `scripts/prepare-offline.sh` 刷新到 node v24.22.0（官方 SHASUMS 校验通过）+ rea-agents 6.5.0，重生成 `MANIFEST.txt`/`SHA256SUMS.txt` 并删除旧包；指定 `OFFLINE_DIR` 却缺当前锁定版本包时，改为醒目中文告警“离线包缺少 …，回退联网下载”，不再静默。
- **`--help` 泄露源码行（BUG-005）**：`ghidra-export.sh`/`ghidra-report.sh`/`benchmark.sh`/`batch-analyze.sh`（及同类 `mcp-setup.sh`/`run-cases.sh`）原先按硬编码行号截取注释，注释块增长后会把 `set -euo pipefail`/`SCRIPT_DIR=` 等代码行打进帮助。各脚本注释块末尾加 `# END USAGE` 哨兵，截取改为 `sed -n '2,/^# END USAGE/p'`。
- **install 幂等重跑重复下载 Node（BUG-002）**：`install_node_portable` 先复用 `$TOOLS_DIR` 下已满足 REA 版本要求的便携 Node（新增 `node_bin_satisfies_rea`），第二次跑不再下载、耗时显著下降；安装器 [2/5] 文案改为中性的“准备（已存在则复用）”。
- **batch `summary.json` 累积历史结果（BUG-004）**：非 `--continue` 模式每次运行开始清空本次 out 目录的旧 `.results` 与 `summary.json`；`--continue` 断点续跑保留旧结果的语义不变。
- **`build-fixtures.sh` 普通 x86_64 必然失败 + 旧产物残留（bug#2/#3）**：新增必成的 native x86_64 目标（`gcc fixture.c -o linux_x86_64`），无交叉工具链的普通机器也能 built≥1、exit 0；构建前清空 `examples/fixtures/` 旧产物，保证输出与本次运行一一对应。
- **入口与脚本参数缺口**：`rea-ghidra` 补上 `uninstall`（按平台分发到 uninstall 脚本）与 `detect-env`（调 `scripts/detect-env.sh`）子命令并更新帮助；`verify.sh`/`uninstall.sh` 增加 `--help/-h`（旧行为是用户敲 `--help` 却直接跑 9 项 e2e / 进入交互删除）。

### Verified
- 沙箱（`PATH=/usr/bin:/bin`、独立 `HOME=/tmp/rea-sandbox*`、ghidra/jdk 软链复用）真实安装：`.bashrc` 环境块只含合法 `export PATH=...`、无 `[下载]`/`[校验]` 字样；`source ~/.bashrc && node --version` 输出便携 Node v24.22.0；第二次跑复用 Node、exit 0。
- batch 混入 200 字节随机垃圾：该目标 `failed` 且 error 可读、好目标 `success`、快照不含垃圾条目、第二次仍重新分析且整体不崩；selftest-batch 4/4 PASS。
- 离线目录与 `versions.env` 完全一致，`sha256sum -c offline/SHA256SUMS.txt` 全 OK；真实离线安装全部 `[离线]` 取包、无回退警告。
- 说明：`scripts/selfcheck-checksums.sh` 的 Ghidra 上游校验和一项因匿名 GitHub API 限流返回空（Node/JDK 校验和可获取、Node 下载校验解包 PASS），属网络限流而非回归；离线 `SHA256SUMS.txt` 中 ghidra 校验独立验证为 OK。

## [4.0.3] - 2026-10-15（最终干净收官）

### Changed（Pages 部署卫生）
- `.github/workflows/pages.yml`：去掉 tag 触发（tag 与 main 同 commit、重复触发会并发争抢 GitHub Pages 部署锁导致一次失败）；并发组改为固定 `pages-deploy` 并 `cancel-in-progress`，任何重叠部署只保留一次。
- 结果：main push 只产生一次干净的文档部署，不再出现同 commit 一成功一失败的冗余红运行。

### Verified
- 前序 v4.0.2 全量 CI 9/9 全绿；本次仅改 pages workflow（已校验 YAML），不影响构建/测试链路。

## [4.0.2] - 2026-10-15（全平台全绿收官）

### Fixed（macOS e2e 真实跑通后修复）
- `scripts/run-cases.sh` / `run-cases.ps1`：案例 01 的「调用边出现 strcmp」断言改用归一化集合。Ghidra 的 Mach-O 加载器对**外部导入**保留前导下划线（`_strcmp`），对**内部函数**则去下划线，故原精确匹配在 macOS 失败；归一化后同时通过。
- 经 v4.0.1 全量 CI 确认：案例 05 与内部函数调用已正常，仅余案例 01 外部 strcmp，本补丁修复。

### Verified
- Linux 本机 run-cases 复跑 10/10；ps1 解析、shellcheck、门禁全通过。

## [4.0.1] - 2026-10-15（首个全绿收官补丁）

### Fixed（全量 CI 真实跑通后修复）
- `scripts/run-cases.ps1`：两处 PowerShell 解析错误（`$stem:` 被当成作用域分隔符，改为 `${stem}:`）；此前该文件未经 pwsh 解析验证。
- `scripts/run-cases.sh` / `run-cases.ps1`：案例 05 的 libc 导入断言改为**跨平台**——Mach-O（macOS）给 C 符号加前导下划线（`_printf`），归一化（去命名空间末段 + 去前导下划线）后比较。修复 macOS e2e 案例 05 断言失败。
- `.github/workflows/pages.yml`：移除 `setup-python` 的 `cache: pip`（无 requirements/lockfile，缓存找不到文件会失败）。
- GitHub Pages 已通过 API 启用（build_type=workflow），无需手动在 Settings 切换。

### Verified（本机 + CI）
- 本机装便携 pwsh 7.5.2：12 个 .ps1 全部解析通过、PSScriptAnalyzer 0 Error（Warning 为既有样式、非阻塞）；bash 版 run-cases 复跑 10/10 通过。
- 全量 CI（workflow_dispatch）：lint-build、e2e linux/windows、docker、docker-arm64、fixture-multiarch、checksum 均通过；v4.0.0 上失败的 lint-ps 与 e2e macos 由本补丁修复。

### Notes
- PowerShell 脚本仅支持 Windows（JDK 检测按 `bin\java.exe`）；Linux/macOS 用 bash 脚本，不在 Linux 上跑 ps1。

## [4.0.0] - 2026-10-15（收官版本 / first complete release）

> 里程碑：在 v3.2 基础上，经多轮全球检索与真实端到端验证，补齐合规署名、报告生成、案例库、
> 容器加固、双语文档站与分发渠道，达到"当前无明确优化空间"的完整形态。

### Added（分发渠道）
- `packaging/`：Homebrew 个人 tap formula（`packaging/homebrew/rea-ghidra.rb`）、Scoop 个人 bucket manifest（`packaging/scoop/rea-ghidra.json`），以及中英 `packaging/README.md`（含发布步骤、sha256 计算命令、"需新建独立 tap/bucket 仓库、未擅自创建"的诚实说明，以及不做 npm 包装器的理由）。
- README（中英）顶部 30 秒快速开始新增单行命令：`curl -fsSL .../install.sh | bash` 与 `irm .../install.ps1 | iex`，并附审阅提示与 packaging 链接。

### Changed（支持矩阵）
- `docs/platform-support-matrix.md`：零节新增 v3.4–v4.0 能力清单（报告/案例/benchmark/非 root/自愈/文档站/分发）；CI 覆盖表补全 lint-build 案例编译、lint-ps 仅 Error 判失败、e2e 加 run-cases/report，并新增 checksum / fixture-multiarch / pages 三行。

### 收官全链路检查（本机实测）
- ShellCheck 全量、bash3.2 非 ASCII 紧邻、`mkdocs build --strict`（0 警告）、文档死链（48 md / 292 相对链接 + 48 个绝对 blob 链接全有效）、workflow YAML 解析、版本一致性、旧版本残留 grep 均通过。
- CLI 自检：`version`/`help` 正常、未知子命令退出码 2；报告管线在 `examples/demo` 复跑成功（12 产物，captures secret_check 1337/0x539、9000/0x2328、calc_discount 50/0x32）。
- 真实案例 10/10 二进制（5 案例 × 带符号/strip）断言全过。

### 仍做不到 / 需维护者操作（诚实列出）
- 发布 Homebrew tap / Scoop bucket 需在主仓库外新建两个独立仓库，受"未授权不动其他仓库"约束未创建，资产已就绪。
- 首次 GitHub Pages 需在 Settings → Pages → Source 选 GitHub Actions。
- Windows/macOS/Docker e2e 仅 GitHub Actions 可跑（本机无 docker/pwsh）；Ghidra headless 不解析 GNU_STACK/RELRO，报告已注明需 readelf 复核。

## [3.6.0] - 2026-10-15

### Added（双语文档站）
- `docs-site/`：基于 mkdocs-material 的双语（中/英）文档站，7 个内容页 ×2 语言 = 14 页 + 404，含开始/安装/使用/案例/报告/支持矩阵/FAQ；带导航 tabs、明暗主题、语言切换、代码复制、搜索（中英）。
- `mkdocs.yml`：独立 `docs_dir: docs-site`（与仓库原有 `docs/` 隔离）；用 `mkdocs-static-i18n` 1.3.x 的 `docs_structure: suffix` + `reconfigure_material/search` 配置（本机构建按真实插件版本校准，非旧键）；页脚 `copyright` 含署名与 NOTICE/TRADEMARKS 链接及无隶属声明。
- `.github/workflows/pages.yml`：用官方 Pages 动作（configure-pages@v5 / upload-pages-artifact@v4 / deploy-pages@v4）部署，仅 main / v* tag / 手动触发，PR 不部署；构建走 `mkdocs build --strict`。

### Fixed（文档站内容对齐）
- 修正 Docker 快捷命令（镜像 ENTRYPOINT 为 `rea`，须 `--entrypoint bash .../verify.sh`）：docs-site 首页/安装页中英共 4 处；compose 改为 `run` 而非 `up`。
- 案例页与报告页对齐真实脚本：`run-cases.sh`、`ghidra-report.sh <bin> --out --format`，并补齐 5 个案例的真实常量与断言原理；校验全部 48 个 `blob/main` 绝对链接均指向现有文件。

### 前置条件（需手动）
- 首次部署需在仓库 Settings → Pages → Source 选择 **GitHub Actions**；之后推 main 即自动发布到 `https://yyds8170-ctrl.github.io/rea-ghidra-setup/`。

### 本机实测
- `mkdocs build --strict` 干净（0 WARNING/ERROR，MkDocs 2.0 横幅为上游预告非错误）；首页经无头浏览器截图检查；docs-site 未引入新的相对死链（外链为绝对 GitHub URL）。

## [3.5.0] - 2026-10-15

### Security（容器加固）
- `Dockerfile` 改为以**非 root 用户**运行（固定 uid/gid 1001，可写 HOME=/home/rea、工作目录 /workspace）；仓库副本 `/opt/rea-ghidra-setup` chown 给 1001，使容器内自检可在其中编译 examples。
- 新增关键文件存在性 `HEALTHCHECK`（命令行工具、无端口，故不伪装 HTTP 探针）；新增 OCI 标准标签（title/description/url/source/licenses=PolyForm-Noncommercial-1.0.0/vendor）。
- 构建期自检确认 analyzeHeadless、rea 与对应架构 native decompiler 就位。

### Added（路径健壮性 / 自愈）
- `ghidra-report.sh`：实测发现 Ghidra headless `checkValidFilename` 拒绝**非 ASCII 文件名**（空格与非 ASCII 目录均正常）。新增自愈——文件名含非 ASCII 时自动复制为 ASCII 临时名导入，报告仍记录原始路径；分别用「纯空格路径 / 非 ASCII 目录 / 非 ASCII 文件名」三类真实路径验证。

### Added（性能基准）
- `scripts/benchmark.sh`：对同一目标重复运行报告管线（默认 3 次），测量墙钟耗时并解析 Ghidra 分析阶段 `Total Time`，输出 min/median/max 到 `benchmark.md`/`benchmark.json`。本机实测 examples/demo：墙钟 min/median/max=24.99/25.23/25.43s，分析阶段稳定 4s。

### Changed（文档）
- `docs/platform-docker.md`：新增「非 root 安全加固与挂载卷权限」（`--user $(id -u):$(id -g)` 解决挂载目录写权限、只读 rootfs 处理、HEALTHCHECK 说明）；`docker-compose.yml` 补充 PUID/PGID 映射的可选配置。

### 核实与说明
- 核对 Ghidra 12.1.4 的 `analyzeHeadless`/`launch.sh`：`GHIDRA_HEADLESS_MAXMEM` 为脚本原生支持的堆变量（默认 2G），无需额外映射。
- 容器非 root 行为需在 docker CI（`docker`/`docker-arm64` 作业）真实跑 `verify.sh` 确认；本机无 docker，依赖 GitHub Actions。

### 本机实测
- shellcheck -x 0（含 benchmark）、bash -n；三类特殊路径报告/导出真实跑通；benchmark 3 次数据一致；Dockerfile 语法与变量经逐行审查（镜像构建在 GHA 验证）。

## [3.4.0] - 2026-10-15

### Added（结构化逆向报告生成器）
- `scripts/ghidra/ExportReport.java`：单次 headless 自动分析后，一次性产出 `meta/functions/strings/symbols/calls/decompiled` + `imports/exports/constants/xrefs` 共 10 类 JSON，并汇总 `report.md`（10 节）与自包含 `report.html`（内联 CSS、无 CDN/JS，可离线分发）。
- `scripts/ghidra-report.sh`：定位 Ghidra/JDK（可用 `GHIDRA_INSTALL_DIR`/`JAVA_HOME` 覆盖），传 outDir/目标路径，不依赖 REA/Node；支持 `--format md|html|both|json`，结束前校验报告完整性。

### Added（端到端真实案例库）
- `examples/cases/`：5 个难度递进的真实案例，每个含 C 源码、Makefile 与中英 README（业务背景、预期常量、断言原理）：
  - 01-crackme-password（strcmp 口令 `S3cr3t-2026`、`ACCESS GRANTED`）
  - 02-license-key（异或 `0x5A`、求和目标 `0x1B7`=439，正确 key `A6868`）
  - 03-tiered-pricing（阈值 100/10、满减常量 `0x32`=50）
  - 04-switch-dispatch（jumptable，do_login/do_buy/do_about/do_exit）
  - 05-export-flow（完整导出管线，libc 导入 printf/strlen/strcmp/snprintf）
- `scripts/run-cases.sh` / `scripts/run-cases.ps1`：编译 5 案例（带符号 + stripped 共 10 二进制），对每个跑真实 Ghidra 导出并用 python 逐项断言【字符串/函数名/调用边/反编译常量】，任一失败退出非 0。

### Changed（CI）
- `lint-build`：新增「编译端到端案例库」；`e2e` Linux 新增 `run-cases.sh` 全量断言与 `ghidra-report.sh` 报告断言（校验 md/html/JSON 齐全且关键字符串命中）；`e2e` macOS 同样真实跑 `run-cases.sh`，验证跨平台 Ghidra 行为。

### Fixed（真实编译驱动，未凭记忆）
- 首次真实编译抓到并修复 3 处 API 误用：`getExternalLocations(lib)` 返回 `ExternalLocationIterator`（改为 hasNext/next 循环）；`ExternalLocation` 无 `getOrdinal()`（移除该字段，地址列替代）；`Instruction` 无 `getScalarLengths()`（改用 `getNumOperands/getOperandType + OperandType.isScalar + getScalar()`）。

### 本机实测
- 报告生成器在 `examples/demo` 真跑通：constants 捕获 secret_check 1337/0x539、9000/0x2328，calc_discount 50/0x32；HTML 经无头浏览器截图检查、标签平衡、无外链。案例库独立干净重跑 10/10 二进制全部 PASS、exit 0。shellcheck -x 0、bash -n、bash3.2 非 ASCII 红线 0；全部 workflow YAML 解析过。

## [3.3.0] - 2026-10-15

### Fixed（合规）
- 修复 `LICENSE` 中 PolyForm Noncommercial 的模板占位符「Copyright Yoyodyne, Inc. (http://example.com)」，替换为本项目真实版权人；文末新增 Licensor 节与规范 Required Notice：`Copyright (c) 2026 真实版权人（见 LICENSE）`。已全文检索确认无 Yoyodyne / example.com 等占位残留。

### Added（归属与商标）
- `NOTICE`：声明本项目为独立第三方部署/编排工具，**不分发、不内嵌、不修改** Ghidra/REA，仅运行时下载；完整保留 Ghidra（NSA，Apache-2.0）、rea-agents（morluto，MIT）、JDK、Node 的版权与许可；附中文说明。
- `TRADEMARKS.md`：中英商标声明（no affiliation / no endorsement / names belong to owners），名称使用为指示性合理使用（nominative use）。
- `CITATION.cff`：CFF 1.2.0，license=PolyForm-Noncommercial-1.0.0，含 repository-code（引用元数据见文件）。

### Added（社区健康）
- `CODE_OF_CONDUCT.md`：Contributor Covenant 2.1（联系方式改为维护者 GitHub）。
- `.github/ISSUE_TEMPLATE/`：bug_report / feature_request / config.yml（讨论与私密安全报告入口）。
- `.github/pull_request_template.md`、`.github/CODEOWNERS`（`* @yyds8170-ctrl`）、`.github/FUNDING.yml`（暂注释）。
- `README.md` / `README.en.md`：新增 Maintainer 行与独立第三方声明；目录树补全新文件；版本历史补 v3.3。

- 合规与署名信息详见 [LICENSE](LICENSE) / [NOTICE](NOTICE) / [CITATION.cff](CITATION.cff)。

### 本机实测
- shellcheck 0、bash -n 过、bash3.2 红线 0；全部 ps1 PSSA Error 0；`check-docs-links.sh` 0 死链（新 md 已计入）；`check-versions.sh` 过；CI lint 静态自检通过。版本号一致性 VERSION/CHANGELOG/CI 断言/CFF。

## [3.2.0] - 2026-10-15

### Added（国际化，纯文档）
- 完整英文 `README.en.md`（徽章/TOC/Quick Start/mermaid 决策树与架构图/真实数字/FAQ/版本历史 v1.0→v3.2）。
- 英文文档索引 `docs/README.en.md`（按 Getting started/Platforms/Usage/Configuration & supply chain/Operations 分组）。
- 8 篇关键文档英译对照：entry/mcp/export/batch/mirrors/configuration/troubleshooting/platform-support-matrix（`docs/*.en.md`）；每篇顶部中英互链；无英文版的 platform/offline 页在英文索引标注 (Chinese only)。
- 中英 README 与 docs 顶部语言切换行；支持矩阵新增“锁定版本与统一能力”节。

### Changed
- 刷新文档与脚本注释里的旧版本表述（安装器实际便携 Node 统一为 24.22.0、实测能力 rea-agents 6.5.0），覆盖 README、平台/故障文档、install*.sh/.ps1、doctor、prepare-offline、SKILL、Dockerfile 注释、mcp-setup 与 verify 示例；版本门禁 `^22.19 || ^24.11 || >=26` 与 CHANGELOG/版本历史中的历史快照保持不变。`check-docs-links.sh` 增加剔除行内 code span 以正确处理文档示例语法。

### 本机实测
- `bash scripts/check-docs-links.sh`：30 个 md、190 个相对链接、0 死链；临时死链负向测试正确非 0。
- shellcheck 0、bash -n 过、bash3.2 红线 0、全部 ps1 PSSA Error 0、ci.yml/release.yml yaml 过；`./rea-ghidra verify` 仍 9/9。

## [3.1.0] - 2026-10-15

### Changed（文档美化，不改功能）
- README 重构：顶部 8 个 shields 徽章（CI/release/license/platform/Ghidra 12.1.4/JDK 21/rea 6.5.0/Node 24.22.0）、目录 TOC、30 秒快速开始（统一入口三平台）、mermaid 环境决策树（flowchart TD）与架构示意图（flowchart LR）、常见问题 FAQ 8 条；目录树校正（Docker 注释 Node22→便携 Node 24.22.0）。
- docs/README.md 索引补全：按快速开始/使用/配置与供应链/运维分组，补全 entry/mcp/export/batch/mirrors/offline 链接。

### Added
- `scripts/check-docs-links.sh`：文档相对链接死链检查器（bash3.2 兼容，解析 `[文本](相对路径[#锚点])`，跳过外部/锚点/占位，断言目标存在）；接入 CI lint-build。本机实测 20 个 md、120 个相对链接、0 死链；临时死链负向测试正确以非 1 退出。

### 本机实测
- shellcheck 0、bash -n 过、bash3.2 红线 0、全部 ps1 PSSA Error 0、ci.yml/release.yml yaml 过；`./rea-ghidra verify` 仍 9/9。

## [3.0.0] - 2026-10-15

### Added（一体化体验，major）
- 统一入口：仓库根 `rea-ghidra`（bash）与 `rea-ghidra.ps1`（PS5.1/7 兼容）。极薄分发层，子命令 `install/doctor/verify/mcp/export/batch/fixtures/walkthrough/version/self-update/current/rollback/help`，全部透传参数到既有脚本并保留退出码，不复制逻辑。
- `version [--check]`：打印 VERSION，可选联网查 GitHub 最新 release（离线/失败优雅降级）。
- 多版本 `current`：安装器在 `~/tools` 原子维护 `current-ghidra`/`current-jdk` 软链；发现逻辑优先读 current 再回退版本化目录枚举（ghidra-export.sh 已接入）。`rea-ghidra current` 列出版本与链接；`rea-ghidra rollback` 在并存多版本时切回上一个，单版本时明确告知无可回滚。

### Changed
- install.sh 安装后 `ln -sfn` 原子刷新 current 软链；rc 环境块仍写版本化目录路径（向后兼容）。

### Security
- self-update 安全校验：git 副本只 `git pull --ff-only`（拒绝 merge/force；工作区有未提交改动先提示、不 stash/覆盖）；非 git（tarball）副本下载最新 tar.gz **与同名 checksums.txt 强校验 sha256**，不一致/取不到 checksums 即拒绝退出。`--check`/`--dry-run` 只报告不写盘。CI 只允许跑 `self-update --check`。

### 本机实测（2026-10-15，Ghidra 12.1.4/JDK21）
- `./rea-ghidra version`→3.0.0；`--help` 中文用法；`doctor` 0 失败；`verify` 9/9；`mcp --check` `server=rea 6.5.0`；`current` 正确显示软链；`rollback` 单版本提示无可回滚、双版本（伪造第二目录）双向切换正确；self-update git 分支 `--check` 落后 0 不写盘；tarball 分支坏 sha256 负向测试被拒绝。

## [2.9.0] - 2026-10-15

### Changed（上游跟进，先验证后改锁）
- 便携 Node 锁 `22.19.0 → 24.22.0`（LTS Krypton），REA 锁 `6.4.0 → 6.5.0`；Ghidra 12.1.4 / JDK21 不变。REA 引擎范围 `^22.19||^24.11||>=26` 仍适用，未改。
- 改锁前本机全链路验证：node v24.22.0 linux-x64 真实下载并通过官方 SHASUMS256（`28ea0a43…4228c`）；`rea-agents@6.5.0 --version=6.5.0`、`doctor --provider ghidra --format json` 报 `available=true providerVersion=12.1.4`；MCP stdio 握手 `server=rea 6.5.0`；`REA_VERSION=6.5.0 REA_NODE_VERSION=24.22.0 bash verify.sh` 9/9。

### Security / 供应链
- Release 新增 `checksums.txt`（对源码 tar.gz 计算 sha256）与 SBOM（`anchore/sbom-action@v0.17.4` 固定 tag，spdx-json，空组件不阻断；失败时兜底手写最小 SPDX 2.3）。
- 镜像复核：node v24.22.0 上 npmmirror（302→CDN）、华为云（200, Content-Length 与官方一致）可达；TUNA nodejs-release 对该版本 404，继续排除。

### Added
- 多架构 fixture 回归：`examples/fixtures_src/fixture.c` + `scripts/build-fixtures.sh`（`i686-linux-gnu` 交叉 ELF32、aarch64-linux-gnu AArch64 ELF、mingw i686 PE32；产物 gitignore）；CI 新增 `fixture-multiarch` 作业，Ghidra 跨架构导入并断言 `x86:LE:32` / `AARCH64:LE:64`。
- `examples/walkthrough.sh`：端到端中文引导（doctor→verify 9/9→ghidra-export→batch+快照缓存→mcp --list/--dry-run），幂等只读、不写用户 MCP 配置。

### Fixed（发布前复核）
- `release.yml`：移除 checksums 步骤里一行无效的 `cd <tar.gz 文件>`（报错被 `|| true` 吞掉，靠工作目录侥幸正确）；修正 SBOM 兜底 JSON 里重复的 `SPDXID` 键，改为字段完整、命名空间指向真实仓库的最小 SPDX 2.3 文档（已用等价脚本在本机生成并通过 JSON/字段校验）。
- `release.yml`（v2.9 首次真实发布后核验发现）：anchore/sbom-action 的 `upload-artifact`/`upload-release-assets` **默认都是 true**，会忽略 `output-file` 把 SBOM 写到临时目录，softprops 因而找不到 spdx.json（仅传了 tar.gz/checksums）。显式置 `false` 并用绝对 `output-file` 落到工作区，兜底步骤改为“文件缺失/为空才写最小 SPDX 且校验 JSON”，softprops 加 `overwrite_files: true`；确保 Release 必含 tar.gz + checksums.txt + spdx.json 三件资产。
- `examples/walkthrough.sh`：批量步骤里 `$B2` 在赋值前被引用（`set -u` 报 unbound），并改用两个 sha256 不同的目标（demo / demo_stripped）避免相同 sha 去重；shellcheck 不报（同脚本后文有赋值），靠实跑发现。
- `fixture-multiarch` 在 Ubuntu 24.04（ubuntu-latest）上装 `gcc-multilib` 报 “held broken packages”（与原生 gcc 版本冲突）。ELF32 改用跨目标 `gcc-i686-linux-gnu`（与 aarch64/mingw 交叉编译器共存、不触碰原生工具链），CI 与 `build-fixtures.sh` 同步去掉 gcc-multilib；`build-fixtures.sh` 保留 `gcc -m32` 作为缺交叉编译器时的回退。

### 本机实测（2026-10-15）
- build-fixtures 三类产物：ELF 32-bit x86、ELF 64-bit ARM aarch64、PE32（Intel 80386）；Ghidra 导入日志 `x86:LE:32:default:gcc`（23 funcs）、`AARCH64:LE:64:v8A:default`（24 funcs）。
- `check-versions`：rea-agents 最新=6.5.0 与锁定一致；`mcp-setup --check` 握手 `server=rea 6.5.0`。

## [2.8.0] - 2026-10-15

### Added
- 批量并行分析编排（在 v2.7 单目标导出之上，不依赖 REA/Node）：
  - `scripts/batch-analyze.sh` 与 `scripts/batch-analyze.ps1`（PS5.1/7 兼容）：一个或多个二进制/`--dir`（`--recurse`/`--pattern`）；`--jobs N`（默认 `nproc`/`sysctl hw.ncpu`，封顶 4）；`--retries M`；`--snapshot DIR` 快照缓存；`--continue` 断点续跑。
  - 并行：bash `xargs -0 -P $JOBS`（不依赖 GNU parallel），每个目标子进程调 `ghidra-export.sh`、结果写各自 `.results/<sha12>.json`（不并行写同一文件）；PS 用 `Start-Job` + 节流（一个代码路径通吃 5.1/7）。
  - 失败隔离：单目标失败不影响其它，按 retries 只重跑该目标；全部跑完才写 `summary.json`（每目标 input/sha256/status/elapsed/retries/out_dir/error/cached）；全成功退出 0、有失败退出 1。
  - 快照缓存：键 = `sha256_kind_v<EXPORT_SCHEMA_VERSION>`；命中跳过 analyzeHeadless 还原缓存产物并标记 `cached:true`；内容/kind/schema 变化自动失效。
  - `scripts/selftest-batch.sh`；e2e Linux 接入；新增 [docs/batch.md](docs/batch.md)。

### Fixed
- 修复 v2.7 遗留：`ghidra-export.sh` 末尾产物打印 `[ -f "$p" ] && printf ...` 在 `--kind` 单类（非 all）导出时，缺失产物使整条 `&&` 返回非 0，`set -e` 下脚本误退出 1（v2.7 selftest 跑 all 未暴露，批量单类时才触发）。改为 `if [ -f ... ]; then ...; fi`。

### 本机实测（2026-10-15，Ghidra 12.1.4 / JDK21）
- 3 个小目标 `--jobs 3 --kind functions --snapshot`：首次全部 success、约 48s、退出 0；第二次同 snapshot **1s、cached 3/3**。
- 失败隔离：worker 在无效 Ghidra 环境下正确写 `status=failed` 且 worker 退出 0（不传染主进程）。
- shellcheck 零告警；bash -n 全过；bash3.2 `$var紧跟中文` grep 零命中；ci.yml 经 python yaml 解析；PS parse + PSScriptAnalyzer 无 Error；`verify.sh` 仍 9/9。

## [2.7.0] - 2026-10-15

### Added
- 新增 Ghidra 静态分析导出能力（纯 analyzeHeadless，不依赖 REA/Node）：
  - `scripts/ghidra/` 6 个原创 GhidraScript：`ExportFunctions`（函数清单）、`ExportStrings`（字符串）、`ExportSymbols`（符号/导入导出）、`ExportCalls`（caller→callee 调用边）、`ExportDecompiled`（逐函数伪代码）、`ExportAll`（一次导出全部）。JSON 手写转义，产物可被 python3 `json.load` 解析。
  - 包装器 `scripts/ghidra-export.sh` 与 `scripts/ghidra-export.ps1`（PS 5.1/7 兼容）：参数 `<二进制> --out DIR --kind functions|strings|symbols|calls|decompiled|all`，自动定位 GHIDRA_INSTALL_DIR/JAVA_HOME，独立临时工程 + trap 清理，跨平台超时（timeout/gtimeout/裸跑，`REA_EXPORT_TIMEOUT` 可覆盖）。
  - `scripts/selftest-export.sh`：对 `examples/demo` 跑 `--kind all` 并断言 JSON 合法、函数≥1、main 存在、字符串/符号/调用边/伪代码非空。
  - e2e 三平台接入导出回归（Windows 对 `examples/bin/windows-x64/demo.exe` 跑 functions）；新增 [docs/export.md](docs/export.md)。

### Changed
- 旧 `scripts/DecompileAll.java` + `scripts/ghidra-decompile.sh`（v2.2）保留为向后兼容入口，新 `--kind decompiled` 是其超集，未静默删除。
- 修复 CI lint-ps 的 PSScriptAnalyzer 步骤空跑：原 `Invoke-ScriptAnalyzer -IncludeRule *.ps1` 把文件通配符误当规则名（`-IncludeRule` 是按规则名过滤），导致永不命中。改为 `-Recurse` 后按 `Severity -eq Error` 判失败（Warning 仅计数不阻断，仓库既有 best-effort 空 catch/命名风格属 Warning 基线）。

### 本机实测（2026-10-15，Ghidra 12.1.4 / JDK21）
- 对 `examples/demo` 一次 `--kind all`：functions=21（含 main）、strings=83、symbols=102、calls=14、decompiled=18（含 main 伪代码），全部 JSON 解析通过；selftest 6 项断言全 PASS。
- 踩坑修正：Ghidra headless 对带 Ghidra 依赖的兄弟辅助类运行时类加载不稳定（`runScript`/辅助类 `NoClassDefFoundError`），最终改为每个脚本自包含、ExportAll 内联全部 5 类逻辑；`SymbolType` 无 `name()/getName()`，用 `toString()`。
- shellcheck 零告警；bash -n 全过；ci.yml 经 python yaml 解析；PS parse + PSScriptAnalyzer 零告警；`verify.sh` 仍 9/9。
- **Windows JDK17 注入修复**：GitHub Windows runner 默认注入 `JAVA_HOME=JDK17`，`analyzeHeadless.bat` 报 `unsupported java version / Failed to find a supported JDK` 拒绝启动。`ghidra-export.ps1` 改为 dot-source `lib/common.ps1` 复用 `Get-JdkMajor`：现有 `JAVA_HOME` major<21 时从 `$ToolsDir`（`TOOLS_DIR` 优先，否则 `%USERPROFILE%\tools`）找 `jdk-21*` 并**强制**写回本进程；Ghidra 发现同步改用 `$ToolsDir`；调用 analyzeHeadless 前 PS7 临时关 `PSNativeCommandUseErrorActionPreference`（stderr WARNING 不被 EAP=Stop 当终止错误）。bash 端 `ghidra-export.sh` 同步加 `jdk_major` 校验：现有 `JAVA_HOME` major<21/为空时回退 `$TOOLS_DIR/jdk-21*`。本机实测 `JAVA_HOME=/tmp/fakejdk` 跑 functions 自动回退 tools JDK21 并成功导出 21 函数。

## [2.6.0] - 2026-10-15

### Added
- 新增 `scripts/mcp-setup.sh` 与 `scripts/mcp-setup.ps1`（PS 5.1/7 兼容）：把 rea-agents MCP server 一键注册进主流客户端并做连接自检。
  - `--list`：检测 Claude Desktop / Cursor / VS Code / Claude Code 配置是否存在与目标路径，不改。
  - `--dry-run`：渲染将写入的标准 stdio JSON（`command` 为 npx 绝对路径，args 含 `--mcp`，env 带 JAVA_HOME/GHIDRA_INSTALL_DIR/REA_MIRROR），不写盘。
  - `--client <名> --yes`：写盘前备份 `.bak`，只合并/更新 `mcpServers.rea`，不删其它条目，幂等；默认不加 `--yes` 不写。
  - `--check`：① 原生 MCP stdio（实测为换行分隔 JSONL）发 JSON-RPC `initialize` 握手，读到合法 `result` 即过；② 有 Ghidra/JDK 时跑 `rea doctor --provider ghidra --json` 断言 `providerInspections[].ghidra.available`，无 Ghidra 优雅跳过②。
- 安装器结尾只**打印** MCP 注册提示命令（不在安装时静默改客户端配置）。
- CI：lint-build 加 mcp-setup `--list/--dry-run/--check`；lint-ps 加 `mcp-setup.ps1 -List/-DryRun`；e2e 三平台跑 `--check` 并用临时 HOME 真实注册一个客户端、断言注册 JSON 含 `--mcp`（不污染 runner 默认配置）。
- 新增 [docs/mcp.md](docs/mcp.md)。

### Changed
- 基于实测的 rea-agents@6.4.0 能力：`rea setup --client/--yes/--dry-run`、`rea mcp add --agent`、`rea mcp doctor --json`；本脚本自己写最小 stdio JSON（比 `rea setup` 更少副作用、便于自动化），官方向导仍可手动用。
- 修复 `mcp-setup.sh` 在 `set -u` 下未设置 `JAVA_HOME/GHIDRA_INSTALL_DIR`（如 CI lint 无 Ghidra 环境）时 dry-run 直接崩溃：env 构建改用 `${VAR:-}`，无环境时输出 `"env": {}`，`--check` 仅跑握手并优雅跳过 Ghidra 体检。
- 修复 macOS 兼容：macOS（BSD）默认无 GNU `timeout` 命令（握手步骤直接报 `command not found` 127）。新增跨平台 `timeout_run`（`timeout`→`gtimeout`→`perl alarm/exec`→直跑），握手与 doctor 体检均走它，Linux/macOS 均可用。
- 修复 macOS 自带 bash 3.2 的变量名解析：`set -u` 下 `"$ver）"`（`$变量` 紧跟全角中文标点）会把多字节字符的首字节误并入变量名，导致 `unbound variable`。已把 `mcp-setup.sh`/`args.sh`/`download.sh`/`selftest-download.sh` 中所有 `$变量<非 ASCII>` 改为 `${变量}`；CI lint-build 新增 bash3.2 非 ASCII 紧邻检查（Linux 即可拦截，无需等 macOS e2e）。

### 本机实测（2026-10-15，Ubuntu 22.04 x86_64，pwsh 7.6.7）
- `shellcheck -x` 零告警；`bash -n` 全过；ci.yml 经 python yaml 解析；`scripts/check-versions.sh` 通过；PS 7 文件 parse + PSScriptAnalyzer 无 Error/Warning。
- `mcp-setup.sh --list/--dry-run` 正常；`--check` 握手 `server=rea 6.4.0`、Ghidra provider `12.1.4` 可用；临时 HOME 注册后 JSON 含 rea 绝对命令、`other-server` 保留、二次幂等、`.bak` 存在。
- PS：`mcp-setup.ps1 -List/-DryRun/-Check` 均通过（修了两个坑：common.ps1 的 `$OutputEncoding=UTF8 带BOM` 会让 stdin 多 BOM、EAP=Stop 下 npx stderr 触发终止错误——握手块内临时重置）。

## [2.5.0] - 2026-10-15

### Added
- 三平台安装器统一非交互命令行参数（bash 新增共享解析器 `lib/args.sh`，由 `common.sh` 引入，install.sh/install-macos.sh 复用；PowerShell 在 install.ps1/uninstall.ps1 用 `param()` 等价实现）：
  `--help/-h`、`--dry-run`、`--yes/-y/--non-interactive`、`--prefix/--tools-dir`、`--mirror auto|cn|global`、`--skip-node`、`--no-native`、`--provider`、`--offline-dir`、`--ghidra-version/--node-version/--rea-version`。
- `--dry-run`：解析并打印「将要执行的安装计划」（平台/环境/架构、有效镜像模式、TOOLS_DIR、各组件版本、provider、是否离线、是否跳过 Node/native、预计磁盘、步骤预览），**不做任何下载/解压/写 rc/构建**，退出 0。
- 参数解析在 `load_versions` 与任何平台专属/下载动作之前：`--help/--dry-run` 在 CI 的 ubuntu 上跑 install-macos.sh、或在任意机器跑 install.ps1 都能提前退出，不触碰 Darwin/Windows 专属命令。
- 新增 `SKIP_NATIVE` 开关（`--no-native`），跳过 native decompiler 自动源码构建；install 结尾按平台给出「下一步」（source rc / verify / doctor / cn 镜像提示）。
- CI：lint-build 加 CLI 参数自检（help/dry-run 字段、未知参数退出 2、覆盖值出现在 dry-run）；lint-ps 加 pwsh `-DryRun/-Help/未知参数` 自检。

### Changed
- 默认（不带参数）行为与历史完全一致；环境变量覆盖（TOOLS_DIR/SKIP_NODE/GHIDRA_VERSION 等）仍优先、继续可用。
- 修复：`install.ps1 -DryRun`/`-Help` 在 CI 的 ubuntu pwsh 下因 `$env:PROCESSOR_ARCHITECTURE`/`$env:USERPROFILE` 为空而崩溃——`Get-WindowsArch` 回退 `RuntimeInformation.OSArchitecture`，默认 ToolsDir 回退 `$HOME`/`GetFolderPath('UserProfile')`，保证 DryRun 跨平台安全且真实 Windows 路径行为不变。
- `install.ps1`/`uninstall.ps1` 的 `param()` 加 `[CmdletBinding()]`：未知命令行参数（如 `-NoSuchFlag`）会被参数绑定**直接拒绝（退出 1）且不执行安装体**，而非被普通脚本静默吞进 `$args` 继续执行。
- 修复 macOS e2e 回归：安装器结尾的镜像提示行原为 `[ "$(rea_mode)" = "cn" ] && echo …`，在 `global` 模式下条件为假、`&&` 短路返回 1，而它恰是 `install-macos.sh` 的最后一条语句，导致整个安装脚本退出码为 1（安装其实已成功）。改为 `if …; then echo …; fi`（条件为假时 `if` 返回 0），`install.sh` 同步加固。

### 本机实测（2026-10-15，Ubuntu 22.04 x86_64）
- `shellcheck -x` 零告警；`bash -n` 全部通过；ci.yml 经 python yaml 解析；`scripts/check-versions.sh` 通过。
- `bash install.sh --help`/`--dry-run` 退出 0；`--dry-run --prefix /tmp/x --mirror cn --rea-version 9.9.9 --skip-node --no-native --provider ghidra` 正确打印覆盖值；`bash install.sh --no-such-flag` 退出 2；`bash install-macos.sh --dry-run` 在 ubuntu 上正常退出。
- `bash install.sh --yes` 幂等（本机已装组件全部「已存在/跳过」）；随后 verify.sh 仍 9/9。
- PS 路径在本机便携 pwsh 7.6 下实跑：`install.ps1 -Help/-DryRun` 退出 0、`uninstall.ps1 -Help` 退出 0、`-NoSuchFlag` 被参数绑定拒绝（退出 1）且不执行安装体；7 个 `.ps1` 语法解析通过、PSScriptAnalyzer 无 Error/Warning；并由 CI lint-ps 步骤再次把关。

## [2.4.0] - 2026-10-15

### Added
- 新增镜像模式开关 `REA_MIRROR=auto|cn|global`（bash `lib/mirrors.sh` + PowerShell `lib/common.ps1` 等价）：
  `global` 仅官方；`cn` 镜像优先、官方兜底；`auto`（默认）对官方 nodejs.org 做约 5s 短连接探测，
  可达→官方优先，超时→镜像，保证 GitHub Actions 海外不劣化。
- Node 镜像（cn 模式）：npmmirror（`registry.npmmirror.com/-/binary/node/v<ver>/`，同目录带 SHASUMS256.txt）
  + 华为云（`repo.huaweicloud.com/nodejs/v<ver>/`），接入 v2.3 多源 `download`/`Save-RemoteFile` 候选列表。
- JDK（Temurin）镜像：先从 Adoptium assets JSON 取 `package.link/name/checksum/size`，
  TUNA（`mirrors.tuna.tsinghua.edu.cn/Adoptium/21/jdk/<arch>/<os>/<文件名>`）在前、GitHub release 官方兜底；
  PS 等价 `Get-JdkAssetInfo`/`Get-JdkMirrorUrls`。
- npm 镜像：cn 模式下 npx/全局安装经 `npm_config_registry=https://registry.npmmirror.com` 拉取 rea-agents，
  仅本次进程生效，不改用户全局 `.npmrc`；install/verify 共用统一逻辑。
- 新增 `scripts/check-mirrors.sh`（各源 Range 探测 OK/FAIL，镜像可选源不可达不阻断）；
  `doctor.sh` 增加镜像模式提示（cn 为 WARN，不阻断）；新增 `docs/mirrors.md`。

### Changed
- `fetch_artifact`（bash）与 `Get-VerifiedArtifact`（PS）对 node/jdk 按镜像模式排候选 URL；
  **校验和逻辑不变，仍在多源下载之后强校验**（Node 官方 SHASUMS256 / Adoptium JSON / GitHub digest）。
- 镜像只是候选，官方源始终保留为最终回退；不硬编码代理。

### 本机实测（2026-10-15，Ubuntu 22.04 x86_64）
- `shellcheck -x` 零告警；`bash -n` 全部通过；`scripts/check-versions.sh` 通过。
- cn 模式经 npmmirror 真实下载 Node 22.19.0 并对官方 SHASUMS256 校验一致（tarball 可解包）；
  JDK TUNA Range 206 且 Content-Length（207473347）== Adoptium `package.size`。
- `scripts/check-mirrors.sh` 全源 OK；`REA_MIRROR=cn verify.sh` 与 `REA_MIRROR=global verify.sh` 均 9/9。
- 残留：TUNA nodejs-release 未镜像 v22.19.0（404，未写入）；华为云 adoptium JDK 路径当前不可用（JDK 镜像用 TUNA）。

## [2.3.0] - 2026-10-15

### Added
- 新增统一、健壮的「下载」内核：bash `lib/download.sh`（`download` / `github_proxy_urls`）与 PowerShell `lib/common.ps1`（`Save-RemoteFile` / `Get-GithubProxyUrls`）等价实现：
  - 指数退避重试（默认 5 次，`REA_DL_RETRIES` 可配）；连接超时（`REA_DL_CONNECT_TIMEOUT`，默认 15s）与总超时（`REA_DL_MAX_TIME`，默认 1800s，大文件可放宽）。
  - 断点续传：bash 优先 `curl -fL -C -`，无 curl 回退 `wget -c`；PowerShell 优先显式 `curl.exe -fL -C -`（PS 5.1 中 `curl` 是 `Invoke-WebRequest` 别名，必须写 `curl.exe`），回退 `Start-BitsTransfer`（自带续传/后台重试），再回退 `Invoke-WebRequest`。对「本地临时文件其实已下完」触发的 HTTP 416（`--fail` 下 curl 退出码 22）通过 Range 探测比对远端字节数判定为成功。
  - 先下载到 `<目标>.part`，完成后原子 `mv` 到目标，避免半截文件被当成成功；多源 failover，前一个源连接失败/非 2xx 才换下一个。
  - bash 兼容 macOS 自带 bash 3.2（仅普通索引数组，无关联数组/mapfile/`|&`）；`--retry-connrefused`（curl 7.52+）、`--retry-all-errors`（7.71+）先用 `curl --help all` 探测，老 curl 不支持就不加。
  - 规范透传代理：不硬编码；自动把大写 `HTTP_PROXY/HTTPS_PROXY/NO_PROXY` 补成小写 `http_proxy/https_proxy/no_proxy`（curl 默认只认小写）。
- Ghidra 大文件（约 400MB）走「GitHub 官方直连 + 代理池」多源回退：内置 `https://gh-proxy.com/` 前缀形式 `<代理><原始 github url>`；可用环境变量 `REA_GITHUB_PROXIES` 追加/覆盖（逗号/分号/空格分隔），设为 `none` 或空则只走官方。代理只用于公开 release，且产物仍必须通过来自 GitHub API 的 SHA-256 digest 强校验。
- 新增 `scripts/selftest-download.sh`：本地 Range 感知 http 服务，离线验证下载内核三场景（主源坏→第二源成功且哈希正确；全坏源→非零退出且无半截文件；预置等大 `.part`→416 当成功落地）。

### Changed
- 所有交付物下载改用新内核：`lib/checksums.sh` 的 `fetch_artifact`、`lib/common.sh` 的 `install_node_portable`、`scripts/prepare-offline.sh`、以及 PowerShell `lib/checksums.ps1` 的 `Get-VerifiedArtifact`、`scripts/prepare-offline.ps1`，替换原先的裸 `curl`。
- **校验和逻辑保持不变，且在多源下载之后强校验**：任何来源（含代理）拿到的文件都要过 SHA-256（Node 官方 SHASUMS256 / Adoptium `package.checksum` / GitHub release digest），不匹配即删除并失败。
- Node / JDK 本版仍只走官方源（国内镜像在后续版本，本版不提前做）。

### Fixed
- 避免下载中断时在目标路径留下半截文件被当作成功安装。

### 本机实测（2026-10-15，Ubuntu 22.04 x86_64）
- `shellcheck -x *.sh lib/*.sh scripts/*.sh` 零告警；全部 bash `bash -n` 通过；`scripts/check-versions.sh` 通过。
- `scripts/selftest-download.sh` 三场景全部 PASS。
- 真实下载 Node 22.19.0 tarball 并通过官方 SHASUMS256 强校验；`scripts/selfcheck-checksums.sh` 通过。
- Ghidra 候选 URL 生成正确；官方直连 Range 探测返回 206，代理前缀不可达时优雅回退官方。
- `verify.sh` 仍 **9/9**（断言强度未改）。

## [2.2.0] - 2026-10-14
- **Added** 下载物 SHA-256 校验：`lib/checksums.sh` / `lib/checksums.ps1`，三平台对 JDK（Adoptium JSON）、Node（SHASUMS256）、Ghidra（GitHub release digest）逐一强校验，不匹配即删除中止。
- **Added** 离线安装：`scripts/prepare-offline.sh` / `.ps1` 在有网机器生成已校验离线包（JDK+Node+Ghidra+rea-agents.tgz+`SHA256SUMS.txt`），目标机 `OFFLINE_DIR=` 离线安装。
- **Added** `docs/offline.md`、`docs/troubleshooting.md`；`.github/workflows/release.yml` 标签发版。

## [2.1.0] - 2026-10-14
- **Added** 跨平台只读诊断 `scripts/doctor.sh` / `doctor.ps1`（Node 门禁、JDK21、analyzeHeadless、对应架构 native、macOS Gatekeeper、`!`/`^` 路径禁忌、磁盘/堆内存）。
- **Added** `docs/configuration.md`（环境变量、MCP 接入、代理与镜像）；CI 新增 doctor 步骤。

## [2.0.0] - 2026-10-14
- **Changed** `docs/platform-support-matrix.md` 由「规划」定稿为实测状态；Docker arm64 由受限升级为支持（原生 arm runner 构建 native 并容器内 verify 9/9）。
- **Added** README「我该用哪个？」快速选择决策表 + `scripts/detect-env.sh`。

## [1.9.0] - 2026-10-14
- **Added** Docker 多架构（buildx `TARGETARCH` 选 JDK/Node，arm64 镜像内自动 `make ghidra_opt` 构建 `linux_arm_64` native）；`docker-compose.yml`；`docs/platform-docker.md`；CI `docker-arm64` 作业。

## [1.8.0] - 2026-10-14
- **Changed** 跨平台 CI 合并为 matrix（linux/macos/windows，`fail-fast:false`）；抽出 `scripts/verify-check.js` 统一三端 analyze/decompile/count 断言；三端反编译前用 `rea search --kind procedures` 解析真实函数名。三端 verify 均 9/9。

## [1.7.0] - 2026-10-14
- **Added** ChromeOS 文档化支持（仅 Crostini）；`scripts/detect-env.sh`；`lib/common.sh` 运行环境识别（`is_docker`/`env_token`/`env_label`）。

## [1.6.0] - 2026-10-14
- **Added** Windows 支持（PowerShell）：`install.ps1`/`verify.ps1`/`uninstall.ps1` + `lib/common.ps1`，全程用户态免管理员；仓库自带预编译 PE fixture；CI `lint-ps`（PSScriptAnalyzer）与 `e2e-windows`。
- **Fixed** macOS bash 3.2 多字节 unbound：变量后紧跟中文一律加花括号。

## [1.5.0] - 2026-10-14
- **Added** macOS 支持：`install-macos.sh`/`verify-macos.sh`/`uninstall-macos.sh`（Intel + Apple Silicon）；适配 Temurin JDK 布局、`xattr` 解除 Gatekeeper、自动构建缺失 native；CI `e2e-macos`。

## [1.4.0] - 2026-10-14
- **Added** Linux 安装加固：启动识别 OS/运行环境/架构；支持 arm64（自动构建 `linux_arm_64` native）；便携 Node 22（版本门禁 `^22.19||^24.11||>=26`，`SKIP_NODE=1` 跳过）；`docs/platform-linux.md`。

## [1.3.0] - 2026-10-14
- **Added** 版本号单一事实源 `config/versions.env`；`lib/common.sh` 共用函数；`scripts/check-versions.sh`；`Dockerfile` 改读 versions.env；`docs/` 文档目录与 `VERSION` 文件。

## [1.2.0] - 2026-10-14
- **Added** Docker 支持（`Dockerfile` + `.dockerignore`）；原生 Ghidra 批量反编译 `scripts/DecompileAll.java` + `ghidra-decompile.sh`；`verify.sh` 增加 `calc_discount` 断言；`CONTRIBUTING.md`/`SECURITY.md`；Dependabot。

## [1.1.0] - 2026-10-14
- **Added** `verify.sh` 端到端自检；`uninstall.sh`；`examples/Makefile`；GitHub Actions CI（ShellCheck+编译每次，完整 e2e 每周/手动）；安装磁盘空间检查与 GITHUB_ENV/PATH 适配。

## [1.0.0] - 2026-10
- 首次发布：云电脑一键部署 Temurin JDK21 + Ghidra 12.1.4，含逆向工程技能与实测。
