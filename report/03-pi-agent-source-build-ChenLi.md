# 实践课3：源码构建与冒烟测试

**姓名：** ChenLi
**小组仓库：** https://github.com/aaa-course-project/pi-hunnu-2026
**课程仓库：** https://github.com/hunnuOpenSourceSoftware2026/pi-hunnu-2026
**完成日期：** 2026-11-26

---

## 一、环境准备（任务一）

### 1. 环境检查

| 软件 | 作用 | 本机版本 |
|---|---|---|
| Node.js | JavaScript 运行时，执行构建与 pi CLI | v24.16.0（满足 ≥22.19.0，LTS） |
| npm | Node.js 包管理器 | 11.13.0 |
| Git for Windows | 版本控制，clone 源码 | 2.55.0.windows.5 |
| PowerShell | 执行脚本（pi-test.bat 调用） | 5.1 |

Node.js 版本满足 `package.json` 的 `engines.node >= 22.19.0` 要求。

![S1 环境版本检查](images/S1-env.png)

> **S1 说明：** 本机 Node.js 已直接安装 v24.16.0（LTS），满足项目要求，无需通过 fnm 切换版本。`node -v`、`npm -v`、`git --version` 输出如上图所示。

### 2. 版本管理

项目 `package.json` 的 `engines.node` 声明 `>=22.19.0`。本机 Node.js 24.16.0 高于最低要求，可直接使用，无需版本管理工具切换。

---

## 二、源码获取（任务二，复用实践课2）

### 1. Clone 信息

| 项目 | 值 |
|---|---|
| 本地路径 | `D:\AAAAshixun\pi-hunnu-2026` |
| 远端 origin | `https://github.com/aaa-course-project/pi-hunnu-2026.git` |
| 当前分支 | `main` |
| 完整提交编号 | `c3cc91632d0a1950fb122605b190233f2aa0006e` |

> **说明：** 源码在实践课2 已通过 GitHub 网页 Download ZIP 获取并解压到 `D:\AAAAshixun\pi-hunnu-2026`。提交编号 `c3cc91632d0a1950fb122605b190233f2aa0006e` 通过 GitHub API 核对确认，与 `main` 分支 HEAD 一致。

### 2. 源码验证截图

![源码验证](images/S1.png)

> 上图显示本地路径、远端地址（origin 指向小组仓库 `aaa-course-project/pi-hunnu-2026`）、分支 `main` 和完整提交编号。

---

## 三、源码结构分析（任务三）

### 1. 关键文件与用途

| 文件 | 用途 |
|---|---|
| `README.md` | 项目总览、Development 构建说明 |
| `package.json` | `engines`（Node 版本要求）、`workspaces`（monorepo 子包列表）、`scripts.build`（构建顺序）、`devDependencies` |
| `package-lock.json` | 依赖锁定文件，记录所有依赖的精确版本与完整依赖树 |
| `packages/` | 11 个子模块目录（telemetry/schema/chord/tui/codemode/mcp/ai/durable/env/agent/coding-agent） |
| `packages/coding-agent/package.json` | CLI 入口，`bin.pi` 指向 `dist/bundle/cli.js` |

### 2. 构建配置

根 `package.json` 的 `scripts.build`（完整脚本见 S3 截图）：

```json
"build": "cd packages/telemetry && npm run build && cd ../schema && npm run build && ..."
```

- 构建顺序：`telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent`
- 相邻模块不一定互相依赖（如 tui/codemode/mcp 三个能力层模块互不依赖，顺序仅为构建批次约定）
- 被依赖模块先构建（如 telemetry/schema 最先，coding-agent 最后）

`engines.node` 声明 `>=22.19.0`，npm 安装时若当前 Node 版本不满足会输出 `EBADENGINE` 警告（不阻断安装）。

**S3 截图（构建配置）：** 用 node 直接读取根 `package.json`，输出 `engines.node` 与 `scripts.build`、`scripts["build:offline"]` 两条完整构建脚本：

![S3 构建配置](images/S3.png)

---

## 四、安装依赖（任务四）

### 1. 安装命令

```powershell
npm install --ignore-scripts
```

- 读取根 `package.json` 和 `package-lock.json`，按锁定版本安装所有 workspace 子包的依赖
- 生成 `node_modules/` 目录（333 个包）
- `--ignore-scripts` 跳过 `postinstall`/`prepare` 等生命周期脚本（安全考虑，避免执行未审查的安装脚本）

### 2. 安装结果

- `added 333 packages in 29s`
- `npm audit` → `found 0 vulnerabilities`

> **说明：** 本机直连 npm registry 出现 `ECONNRESET` 网络断连，改用淘宝镜像 `--registry=https://registry.npmmirror.com` 后安装成功。

![S4 依赖安装](images/S4.png)

---

## 五、构建 pi（任务五）

### 1. 构建命令

```powershell
npm run build:offline
```

- 按构建顺序逐个执行 11 个子模块的 `npm run build`
- 每个模块的 build 脚本读取各自 `tsconfig.build.json`，执行 `tsc` 编译 `src/*.ts` → `dist/*.js` + `dist/*.d.ts`
- 特殊模块：
  - `ai`：`build:offline` = `check:model-data` + `tsc` + 拷贝 `providers/data`（离线模式，不联网拉模型目录）
  - `coding-agent`：`build:unbundled`（tsc + 拷贝资产）+ esbuild 打包 `dist/bundle/cli.js`（单文件 CLI，84 文件 9.4 MiB）

> **说明：** 首次尝试 `npm run build` 时，`ai` 模块的 `generate-models` 需联网拉取模型目录（Vercel AI Gateway 超时），失败。改用 `npm run build:offline` 跳过联网步骤。离线构建前需先 `npm run hydrate:model-data` 生成模型数据（1695 个模型）。

### 2. 构建产物

- `packages/coding-agent/dist/bundle/cli.js` 存在（True）
- `node cli.js --version` 输出 `1.5.2`（exit 0）
- 全部 11 个模块编译成功，无错误

![S5 构建过程](images/S5.png)

---

## 六、冒烟测试（任务六）

### 1. 版本检查

```powershell
.\pi-test.bat --version
```

输出 `1.5.2`，exit 0。pi-test.bat 内部调用 PowerShell 执行 `pi-test.ps1`，ps1 用 Node.js 直接跑源码 `packages/coding-agent/src/cli.ts`（通过 `--import source-resolver.ts` 解析 TS）。

### 2. 交互测试（真实终端）

```powershell
.\pi-test.bat
```

进入 pi 交互界面（TUI），输入 `你好 Pi`，Pi 调用 DeepSeek 模型（deepseek-v4-pro），回复：**"你好。有什么可以帮你的？"**，exit 0。

![S6 冒烟测试（真实终端交互）](images/S6.png)

> **S6 说明：** 上图为本机 Windows PowerShell 真实运行 `.\pi-test.bat` 进入交互模式的终端截图：`pi-test.bat --version` 输出 `1.5.2`；交互模式下输入"你好 Pi"后模型返回"你好。有什么可以帮你的？"，状态栏显示 `deepseek-v4-pro`、消耗 `15.3k ↓39`、`$0.007`、`0.5%/1.0M (auto)`。API key 使用 DeepSeek（`DEEPSEEK_API_KEY` 环境变量）。

---

## 七、问题与解决

| 问题 | 原因 | 解决 |
|---|---|---|
| `npm install` ECONNRESET | 国内直连 npm registry 不稳定 | 改用淘宝镜像 `--registry=https://registry.npmmirror.com` |
| `npm run build` 失败（generate-models 超时） | ai 模块需联网拉模型目录，Vercel AI Gateway 超时 | 改用 `npm run build:offline`，先 `npm run hydrate:model-data` |
| `build:offline` 失败（model data missing） | zip 解压不含 gitignored 的 `providers/data` | `npm run hydrate:model-data` 生成模型数据后重试 |
| DeepSeek 402 Insufficient Balance | 账户余额不足 | 充值后重试成功 |

---

## 八、参考文件

| 文件 | 用途 |
|---|---|
| `package.json`（根） | engines / workspaces / scripts.build |
| `packages/ai/package.json` | build / build:offline / generate-models / hydrate-model-data |
| `packages/coding-agent/package.json` | bin.pi / build:unbundled / esbuild 打包 |
| `pi-test.bat` + `pi-test.ps1` | 冒烟测试脚本（node 直跑 src/cli.ts） |
| `README.md` | Development 构建说明 |
