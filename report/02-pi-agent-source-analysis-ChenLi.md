# 实践课2：组织建仓与源码分析

**姓名：** ChenLi
**小组仓库：** https://github.com/aaa-course-project/pi-hunnu-2026
**课程仓库：** https://github.com/hunnuOpenSourceSoftware2026/pi-hunnu-2026
**完成日期：** 2026-11-22

---

## 一、源码获取

### 1. 小组仓库信息

- **Owner：** `aaa-course-project`（小组 Organization）
- **仓库名：** `pi-hunnu-2026`
- **来源：** fork 自课程仓库 `hunnuOpenSourceSoftware2026/pi-hunnu-2026`
- **上游：** `earendil-works/pi`（原始开源项目）

### 2. Clone 后的仓库信息

| 项目 | 值 |
|---|---|
| 本地路径 | `C:\Users\cl051\Desktop\deep\pi-hunnu-2026` |
| 远端 origin | `https://github.com/aaa-course-project/pi-hunnu-2026.git` |
| 当前分支 | `main` |
| 完整提交编号 | `c3cc91632d0a1950fb122605b190233f2aa0006e` |

> **说明：** 本机直连 GitHub 的 `git clone` 反复出现 `curl 56 Recv failure`（国内网络传输大包不稳定），最终通过 GitHub 网页的 **Download ZIP** 获取源码并解压到 `C:\Users\cl051\Desktop\deep\pi-hunnu-2026`。解压后的代码与 `main` 分支 HEAD 提交 `c3cc91632d0a1950fb122605b190233f2aa0006e` 一致。提交编号通过 GitHub API `repos/aaa-course-project/pi-hunnu-2026` 接口的 `pushed_at` 与仓库 commit 页核对确认。

### 3. S1 截图

下图显示当前目录、远端地址、分支和提交编号（验证命令输出）：

![S1 源码验证](images/S1.png)

---

## 二、模块分析

### 1. 构建顺序

根目录 `package.json` 的 `build` 脚本按以下顺序逐个构建子模块：

```
telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent
```

该顺序由 `package.json:15` 的 `build` script 定义：

```json
"build": "cd packages/telemetry && npm run build && cd ../schema && npm run build && ..."
```

### 2. 模块分析表

| 子文件夹 | 代码主要实现什么功能 | 本模块 build 执行什么、生成什么 | 直接依赖哪些内部模块 | 依据文件或代码位置 |
|---|---|---|---|---|
| `telemetry` | 厂商中立的遥测契约与类型化 schema 工具：定义 `TelemetryContext`、`Span`、`StoredSpan`、`StoredTrace`、`TelemetryPropagation` 等接口，以及 `createTypedMetrics` 等指标工具，为其他模块提供统一的追踪/指标抽象 | `tsc -p tsconfig.build.json`，将 `src/*.ts` 编译为 `dist/*.js` + `dist/*.d.ts` | 无内部依赖（最底层） | `src/index.ts:1-57` 导出 Span/Trace 类型；`package.json:31` build 脚本 |
| `schema` | 无 eval 的 JSON Schema 校验：`compile()` 将 draft 2020-12 和 7 的 schema 编译为纯闭包校验器；`str/int/obj/arr/union` 等 builder 构造类型化 schema 对象 | `tsc -p tsconfig.build.json`，生成 `dist/*.js` + `dist/*.d.ts` | 无内部依赖（最底层） | `src/index.ts:1-36` 导出 builders + `compile`/`Validator`；`package.json:29` build 脚本 |
| `chord` | 跨进程对象运行时：contracts（`local`/`remote`/`evolve` 声明对象类型）、documents（文档存储引擎）、store（SQLite 后端）、links、plugins（热加载）、HTTP/workers/web/TUI 客户端入口 | `tsc -p tsconfig.build.json`，生成 `dist/` 多子路径（`/context`、`/delta`、`/sqlite`、`/http`、`/workers`、`/web`、`/tui` 等 20+ 子路径） | `pi-schema`、`pi-telemetry`（production）；`react`/`ws`/`esbuild`（peer，可选） | `package.json:172-175` dependencies；`src/index.ts:1-54` 导出 contracts/store/documents |
| `tui` | 终端 UI 库：差分渲染引擎（`Tui` 类）、组件（`Box`、`Text`、`Input` 等）、ANSI 颜色（`rgbColor`/`okhslColor`）、自动补全、Markdown 渲染（re-export `marked`） | `tsc -p tsconfig.build.json`，生成 `dist/*.js` + `dist/*.d.ts`；另有 `build:native:win32/darwin/linux` 编译 NAPI 原生剪贴板模块 | 无内部依赖（最底层）；外部依赖 `marked`、`get-east-asian-width` | `package.json:54-57` dependencies；`src/index.ts:1-40` 导出 Box/Colors/Autocomplete |
| `codemode` | 沙箱化 JavaScript 执行：QuickJS WASM 虚拟机，唯一能力是调用注入的工具；支持 `InlineCodemodeSandbox`（调用线程）和 `RemoteCodemodeSandbox`（远程 worker）；interrupt budget 防死循环 | `tsc -p tsconfig.build.json`，生成 `dist/*.js` + `dist/*.d.ts`（子路径 `/declarations`、`/source`、`/portable`、`/cloudflare`、`/worker`） | 无内部依赖（最底层）；外部依赖 `quickjs-wasi` | `package.json:69-70` dependencies；`src/runtime/inline.ts:1-40` 中断预算说明 |
| `mcp` | 独立 Model Context Protocol 客户端：`McpClient` 类（JSON-RPC 协议）、stdio/HTTP 传输、OAuth 认证、工具发现与调用、内容限制 | `tsc -p tsconfig.build.json`，生成 `dist/*.js` + `dist/*.d.ts`（子路径 `/oauth`、`/testing`） | 无内部依赖（最底层）；外部依赖 `cross-spawn` | `package.json:53-54` dependencies；`src/index.ts:1-40` 导出 McpClient/protocol |
| `ai` | 统一 LLM API：自动模型发现（`catalog/` 生成 `models.generated.ts`）、多 provider 适配（OpenAI/Anthropic/Google/Bedrock/Mistral/Azure）、流式响应、OAuth 登录、缓存预热、图像兼容 | `npm run generate-models && npm run build:offline`：先生成模型目录，再 `tsc -p tsconfig.build.json` + 拷贝 `src/providers/data` 到 dist；生成 `dist/*.js` + `dist/*.d.ts`（子路径 `/models`、`/providers/*`、`/api/*`、`/utils/*`、`/compat` 等）+ `bin: pi-ai` CLI | `pi-schema`、`pi-telemetry`（production） | `package.json:81-91` dependencies；`src/index.ts:1-48` 导出 providers/auth/models |
| `durable` | 持久化对话/任务/文档运行时：`Harness` 类（agent 生命周期管理）、`defineDoc`/`defineDocFamily`（文档定义）、entries（User/Assistant/ToolResult 等）、compaction（上下文压缩）、storage（memory/jsonl/sqlite/indexeddb）、images（图像适配 fitImage）、codemode 集成 | `tsc -p tsconfig.build.json`，生成 `dist/*.js` + `dist/*.d.ts`（子路径 `/env`、`/codemode`、`/tools`、`/images`、`/storage/*`、`/testing` 等 15+ 子路径） | `chord`、`pi-ai`、`pi-codemode`、`pi-schema`、`pi-telemetry`（production）；外部 `diff`、`@silvia-odwyer/photon` | `package.json:166-173` dependencies；`src/index.ts:1-50` 导出 Harness/defineDoc/entries |
| `env` | 远程执行环境：SSH 连接（`connectSsh`/`deployDaemon`）、远程进程（`RemoteProcess`）、远程终端（`RemoteTerminal`）、文件监听（`RemoteWatcher`）、本地执行环境（`LocalExecutionEnv`）；daemon 用 Rust 编写（`build:daemon` cargo） | `tsc -p tsconfig.build.json`，生成 `dist/*.js` + `dist/*.d.ts`；另有 `build:daemon` 用 cargo 编译 Rust daemon | `chord`、`pi-durable`（production） | `package.json:47-49` dependencies；`src/index.ts:1-33` 导出 Connection/RemoteExecutionEnv/ssh |
| `agent` | 通用 Agent 核心：`Agent` 类（传输抽象、状态管理、附件支持）、`runAgentLoop`/`runAgentLoopContinue`（agent 循环）、`proxy`（代理）、stream-fn（流式函数） | `tsc -p tsconfig.build.json`，生成 `dist/*.js` + `dist/*.d.ts` | `pi-ai`、`pi-schema`（production） | `package.json:25-27` dependencies；`src/agent.ts:1-35` 导入 pi-ai 类型；`src/agent-loop.ts:1-33` agent 循环 |
| `coding-agent` | 编码 Agent CLI（`pi` 命令）：`AgentSession`（会话管理，4580 行）、read/bash/edit/write 工具、交互式/print/RPC 三种运行模式、compaction、MCP 集成、codemode 扩展、TUI 交互界面 | `npm run build:unbundled && node scripts/build-coding-agent-bundle.mjs`：先 `tsc -p tsconfig.build.json` + 拷贝资产（theme/assets/export-html），再用 esbuild 打包 `dist/bundle/cli.js`（单文件 CLI）；`bin: pi` | `pi-agent-core`、`pi-ai`、`pi-codemode`、`pi-mcp`、`pi-tui`（production）；外部 15+ 个 | `package.json:43-65` dependencies；`src/index.ts:1-60` 导出 AgentSession/parseArgs |

### 3. 依赖关系图

箭头方向：**使用方 → 被依赖方**（即 A → B 表示 A 依赖 B）。

```mermaid
graph TD
    subgraph 应用层
        CA[coding-agent]
    end
    subgraph 运行时层
        AG[agent]
        DU[durable]
        EN[env]
    end
    subgraph 能力层
        CH[chord]
        AI[ai]
        CM[codemode]
        MCP[mcp]
        TUI[tui]
    end
    subgraph 基础层
        SC[schema]
        TEL[telemetry]
    end

    CA --> AG
    CA --> AI
    CA --> CM
    CA --> MCP
    CA --> TUI

    AG --> AI
    AG --> SC

    DU --> CH
    DU --> AI
    DU --> CM
    DU --> SC
    DU --> TEL

    EN --> CH
    EN --> DU

    CH --> SC
    CH --> TEL

    AI --> SC
    AI --> TEL

    style CA fill:#e74c3c,color:#fff
    style AG fill:#e67e22,color:#fff
    style DU fill:#e67e22,color:#fff
    style EN fill:#e67e22,color:#fff
    style CH fill:#f1c40f
    style AI fill:#f1c40f
    style CM fill:#f1c40f
    style MCP fill:#f1c40f
    style TUI fill:#f1c40f
    style SC fill:#2ecc71,color:#fff
    style TEL fill:#2ecc71,color:#fff
```

![依赖关系图](images/dependency-graph.png)

**层级划分依据：**

| 层级 | 模块 | 划分理由 |
|---|---|---|
| 基础层 | `telemetry`、`schema` | 无任何内部依赖，是其他所有模块的底层抽象（遥测契约 + JSON Schema 校验） |
| 能力层 | `chord`、`ai`、`codemode`、`mcp`、`tui` | 依赖基础层，提供独立能力：对象运行时 / LLM API / JS 沙箱 / MCP 客户端 / 终端 UI |
| 运行时层 | `durable`、`env`、`agent` | 依赖能力层，组合多个能力模块：持久化对话 / 远程执行 / Agent 核心循环 |
| 应用层 | `coding-agent` | 依赖运行时层 + 能力层，是最终 CLI 应用，组合所有模块 |

**依赖边来源说明：** 图中所有箭头均来自各模块 `package.json` 的 `dependencies` 字段（production 依赖）。`chord` 的 `react`/`ws`/`esbuild` 为 `peerDependencies`（可选），未画入图中。

### 4. 三个问题的回答

**问题 1：根目录与子模块中的 `npm run build` 分别读取什么配置、执行什么工作？**

- **根目录 `npm run build`**（`package.json:15`）：不直接编译代码，而是一个**串行调度脚本**，用 `cd packages/xxx && npm run build` 依次进入 11 个子模块目录，调用各自的 `build` script。构建顺序：`telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent`。
- **子模块 `npm run build`**：绝大多数模块（telemetry/schema/chord/tui/codemode/mcp/durable/env/agent）的 build script 是 `tsc -p tsconfig.build.json`，读取各自目录下的 `tsconfig.build.json`（继承根 `tsconfig.base.json`），将 `src/*.ts` 编译为 `dist/*.js` + `dist/*.d.ts`。特殊模块：
  - `ai`：`npm run generate-models && npm run build:offline`，先用 `catalog/generate.ts` 生成模型目录数据，再 tsc 编译 + 拷贝 `providers/data`。
  - `coding-agent`：`npm run build:unbundled && node scripts/build-coding-agent-bundle.mjs`，先 tsc 编译 + 拷贝资产（theme/assets/export-html），再用 esbuild 打包为单文件 CLI `dist/bundle/cli.js`。

**问题 2：构建顺序和模块依赖有什么关系？相邻构建的模块是否一定互相依赖？**

构建顺序**整体遵循依赖方向**（被依赖的先构建），但不是严格按拓扑序排列。具体：
- `telemetry` 和 `schema` 最先构建（无内部依赖，是基础）。
- `chord` 在 `schema`/`telemetry` 之后（依赖它们）。
- `ai` 在 `schema`/`telemetry` 之后（依赖它们）。
- `durable` 在 `chord`/`ai`/`codemode` 之后（依赖它们）。
- `env` 在 `chord`/`durable` 之后（依赖它们）。
- `agent` 在 `ai`/`schema` 之后（依赖它们）。
- `coding-agent` 最后（依赖 `agent`/`ai`/`codemode`/`mcp`/`tui`）。

**相邻构建的模块不一定互相依赖。** 例如：
- `tui` 构建在 `chord` 之后，但 `tui` 不依赖 `chord`（tui 无内部依赖）。
- `codemode` 构建在 `tui` 之后，但 `codemode` 不依赖 `tui`。
- `mcp` 构建在 `codemode` 之后，但 `mcp` 不依赖 `codemode`。
- 这三者（tui/codemode/mcp）之间没有内部依赖关系，它们的相邻顺序只是人为约定的构建批次，不影响正确性。

实际上，只要保证"被依赖模块在依赖模块之前构建"即可，同层无依赖关系的模块（如 tui、codemode、mcp 三个互不依赖的能力层模块）可以任意顺序或并行构建。

**问题 3：选择一条涉及至少三个模块的依赖路径，说明这些模块如何分工。**

**路径：`coding-agent` → `agent` → `ai`（三层）**

1. **`coding-agent`（应用层，CLI 入口）**
   - 负责：用户交互界面（TUI 模式）、会话生命周期管理（`AgentSession` 类，4580 行）、工具实现（read/bash/edit/write）、上下文压缩（compaction）、MCP 服务器集成、codemode 扩展加载。
   - 分工：不直接调用 LLM，而是把"用户输入 + 工具定义 + 系统提示"打包成 `AgentMessage`，交给 `agent` 模块的 `Agent` 类执行。`coding-agent` 关注"编码场景的特有逻辑"（文件操作、git、shell）。

2. **`agent`（运行时层，Agent 核心循环）**
   - 负责：`runAgentLoop`（agent 循环：调 LLM → 解析工具调用 → 执行工具 → 回填结果 → 再调 LLM，直到结束）、传输抽象（`Transport` 接口）、状态管理（`AgentState`）、附件支持。
   - 分工：不关心 LLM 是哪家（OpenAI/Anthropic/Google），只通过 `ai` 模块的 `StreamFn` 接口发送请求。也不关心工具具体做什么（read/bash/edit），只负责"调度"——把 `ai` 返回的 tool_call 派发给注册的 `AgentTool` 执行。`agent` 关注"通用 agent 循环逻辑"。

3. **`ai`（能力层，统一 LLM API）**
   - 负责：多 provider 适配（OpenAI/Anthropic/Google/Bedrock/Mistral/Azure 各有独立 API 实现）、模型发现（`catalog/` 生成 `models.generated.ts`，自动识别可用模型 + 能力）、流式响应解析、OAuth 认证、缓存预热。
   - 分工：把不同 LLM provider 的 API 差异（请求格式、流式协议、工具调用语法、思考模式）统一抽象为 `Message`/`StreamFn`/`Model` 接口，对上层（`agent`）透明。`ai` 关注"如何跟 LLM 通信"。

**三者协作流程（一次 agent turn）：**
```
用户输入
  → coding-agent.AgentSession 组装 AgentMessage + 系统提示 + 工具列表
  → agent.runAgentLoop 调用 ai.StreamFn 发送请求
  → ai 根据 model.provider 路由到对应 API 实现（如 openai-responses.ts）
  → ai 流式返回 assistant 消息（含 tool_calls）
  → agent 解析 tool_calls，派发给 coding-agent 注册的工具（read/bash/edit）
  → 工具执行结果回填为 ToolResultMessage
  → agent 再次调用 ai.StreamFn（带工具结果）
  → ai 返回最终 assistant 文本（无 tool_calls）
  → agent 循环结束
  → coding-agent 把结果渲染到 TUI
```

---

## 三、本人重点分析模块

本人重点分析了 **`agent`** 和 **`coding-agent`** 两个模块：

- `agent`：通读了 `src/agent.ts`（623 行）和 `src/agent-loop.ts`（952 行），理解了 agent 循环的"请求 → 工具调用 → 回填 → 再请求"迭代逻辑，以及 `Transport` 抽象如何解耦 agent 核心与具体 LLM provider。
- `coding-agent`：通读了 `src/index.ts`（502 行）的导出结构和 `src/core/agent-session.ts`（4580 行）的前 50 行（类注释 + 导入），理解了 `AgentSession` 作为"三种运行模式（interactive/print/rpc）共享核心"的定位，以及它如何组合 `agent`/`ai`/`codemode`/`mcp`/`tui` 五个能力模块。

---

## 四、参考文件

| 文件 | 用途 |
|---|---|
| `package.json`（根） | 构建顺序（build script）、workspace 定义 |
| `packages/*/package.json`（11 个） | 各模块 name/description/build script/dependencies |
| `packages/*/src/index.ts`（11 个） | 各模块导出结构（功能判断依据） |
| `packages/agent/src/agent.ts` + `agent-loop.ts` | agent 循环实现 |
| `packages/coding-agent/src/core/agent-session.ts` | 会话管理实现 |
| `packages/ai/src/index.ts` + `types.ts` | LLM API 统一接口 |
| `packages/durable/src/index.ts` + `harness/harness.ts` | 持久化运行时 |
| `packages/chord/src/index.ts` + `contracts/index.ts` | 对象运行时契约 |
| `packages/codemode/src/runtime/inline.ts` | QuickJS 沙箱中断预算 |
| `packages/env/src/index.ts` + `ssh.ts` | SSH 远程执行 |
| `packages/mcp/src/index.ts` + `client.ts` | MCP 客户端 |
| `packages/schema/src/index.ts` | JSON Schema 校验 |
| `packages/telemetry/src/index.ts` | 遥测契约 |
| `packages/tui/src/index.ts` + `components/box.ts` | 终端 UI 组件 |
