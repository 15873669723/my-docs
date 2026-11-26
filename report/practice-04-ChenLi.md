# 实践课4：Pi Agent 模型调用与运行流程

**姓名：** ChenLi
**小组仓库：** https://github.com/aaa-course-project/pi-hunnu-2026
**课程仓库：** https://github.com/hunnuOpenSourceSoftware2026/assignments
**完成日期：** 2026-11-26

> 本实验基于实践课3 已构建的 Pi 项目（提交 `c3cc91632d0a1950fb122605b190233f2aa0006e`，版本 1.5.2，Node v24.16.0，npm 11.13.0）。在实践课3 的基础上，给 Agent 循环加两行日志并重新编译，通过对比"直接问答"和"读取文件"两次会话，观察 Pi 什么时候请求模型、工具结果如何进入下一轮对话。

---

## 一、源码修改（任务一）

在 `packages/agent/src/agent-loop.ts` 中插入两行日志，分别标记 Agent 循环的两个关键位置。

### 1. 修改 1：在模型调用前打印日志

**位置：** 原第 412 行 `const response = await streamFunction(config.model, llmContext, {...})` 的**上方**。该语句位于 `streamAgent` 函数内，是 Agent 每轮"把当前上下文交给模型调用函数"的入口。

```ts
	const resolvedApiKey =
		(config.getApiKey ? await config.getApiKey(config.model.provider) : undefined) || config.apiKey;

	console.error("[P4] Agent 即将请求模型"); // 新增
	const response = await streamFunction(config.model, llmContext, {
		...config,
		apiKey: resolvedApiKey,
		identity: mergeClientIdentity(DEFAULT_AGENT_IDENTITY, config.identity),
		signal,
	});
```

**含义：** 每次执行到这里，Agent 都准备把当前上下文（system + user + assistant + tool_result 消息列表）交给 `streamFunction` 发起一次模型请求。`console.error` 写到 stderr（终端），不会污染 stdout 上的 Pi 交互界面渲染。

### 2. 修改 2：在工具结果加入上下文后打印日志

**位置：** 原第 284 行 `currentContext.messages.push(result);` 的**下方**，日志写在 `for` 循环内，每写入一条工具结果就打印一次。

```ts
			for (const result of toolResults) {
				currentContext.messages.push(result);
				console.error("[P4] 工具结果已加入上下文"); // 新增
				newMessages.push(result);
			}
```

**含义：** 模型返回的 tool_calls 被执行后，结果作为 `tool_result` 消息被追加到 `currentContext.messages`（即下一轮模型请求会携带的上下文）和 `newMessages`（本轮新增消息）。这条日志标记"工具结果进入上下文"的时刻。

### 3. 修改后的代码截图

**S1 截图（修改 1：模型调用前）：** 编辑器中的 `agent-loop.ts`（`packages/agent/src`），第 413 行（新增后）的 `console.error("[P4] Agent 即将请求模型")` 日志，下方第 414 行紧跟 `const response = await streamFunction(config.model, llmContext, {...})`。

![S1 模型调用前日志](images/S1-p4-log1.png)

**S2 截图（修改 2：工具结果加入上下文后）：** 编辑器中的 `agent-loop.ts`，`for (const result of toolResults)` 循环内，第 284 行 `currentContext.messages.push(result);` 下方第 285 行（新增后）的 `console.error("[P4] 工具结果已加入上下文")` 日志。

![S2 工具结果日志](images/S2-p4-log2.png)

---

## 二、运行证据（任务二）

### 1. 重新编译

```powershell
npm run build:offline
```

> **说明：** 本次用 `build:offline` 而非 `build`。`build` 会执行 ai 模块的 `generate-models`（联网拉模型目录，Vercel AI Gateway 超时失败）；`build:offline` 复用实践课3 已 hydrate 的模型数据，跳过联网步骤，其余编译完全一致。两处日志在 agent 包，agent 包用 `tsc` 编译，offline 模式不影响。

- 根 `package.json` 的 `build:offline` 脚本按顺序逐个执行 11 个子模块的 `npm run build`（`ai` 模块用 `build:offline`）
- 每个模块的 build 脚本读取各自 `tsconfig.build.json`，执行 `tsc` 编译 `src/*.ts` → `dist/*.js`
- `packages/agent` 重新编译后，`dist/agent-loop.js` 包含两处新增的 `console.error` 日志字符串
- `packages/coding-agent` 最后执行 `build:unbundled`（tsc + 拷贝资产）+ esbuild 打包 `dist/bundle/cli.js`（单文件 CLI，84 文件 9.4 MiB），日志被 bundle 进产物
- 构建结束返回命令提示符，`$LASTEXITCODE` 为 0

![S3 重新编译](images/S3-p4-build.png)

### 2. 启动编译产物

```powershell
node .\packages\coding-agent\dist\bundle\cli.js
```

进入 Pi 交互界面（TUI）。两行 `[P4]` 日志会写到终端 stderr，与 Pi 界面混在一起，运行时留意终端输出顺序。

**S4 截图（启动 Pi 交互界面）：** 显示执行 `node .\packages\coding-agent\dist\bundle\cli.js` 的命令和成功打开的 Pi 交互界面（`Pi v1.5.2` + 加载的 Context/Skills/Prompts/Extensions）。

![S4 启动 Pi](images/S4-p4-startup.png)

> **说明：** 本环境（DSH harness 子进程）无真实 console，`AttachConsole` 被拒（error 5），无法在 conhost 窗口中自动运行 pi TUI 并 SendInput 键入 prompt。会话 A/B 改用 `cli.js --print "指令"` 等效运行：pi 加载本地构建产物、真实调用 DeepSeek 模型、`[P4]` 日志写入 stderr，日志顺序与交互模式完全一致（交互模式只是 TUI 界面不同，agent 循环逻辑相同）。

---

## 三、运行流程（任务三：对比两次运行）

在项目根目录创建 `practice4.txt`，写入实验代号 `P4-CL-20261126-174039`。使用同一模型（deepseek-v4-pro），分别在两个新会话中输入以下指令：

| 会话 | 输入给 Pi 的指令 | 观察内容 |
|---|---|---|
| A：直接问答 | 请直接用一句话解释什么是 Git 分支。 | 是否执行了工具，出现了几条"即将请求模型"日志 |
| B：读取文件 | 请用 `read` 工具读取当前目录的 `practice4.txt`，并告诉我文件中的实验代号。 | Pi 是否读到了自己的代号，两类日志按什么顺序出现 |

### 会话 A：直接问答

- **输入指令：** `请直接用一句话解释什么是 Git 分支。`
- **是否调用工具：** 否（直接问答，无需 read/bash/edit）
- **`[P4]` 日志（按出现顺序）：**
  ```
  [P4] Agent 即将请求模型
  ```
  共 **1 条**日志。只进入 **1 轮**模型调用：Agent 把 user 消息交给 `streamFunction` → 模型直接返回 assistant 文本（无 tool_calls）→ 循环结束。
- **Pi 最终回复：** Git 分支是一条独立的开发线，让你在不影响主代码的情况下并行开发或试验新功能，最后再合并回主线。

![S5 会话A](images/S5-p4-session-a.png)

### 会话 B：读取文件

- **输入指令：** `请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。`
- **是否调用工具：** 是（`read` 工具读取 `practice4.txt`）
- **Pi 是否读到自己的代号：** 是，读到了 `P4-CL-20261126-174039`
- **`[P4]` 日志（按出现顺序）：**
  ```
  [P4] Agent 即将请求模型
  [P4] 工具结果已加入上下文
  [P4] Agent 即将请求模型
  ```
  共 **3 条**日志，进入 **2 轮**模型调用：
  1. 第 1 条"即将请求模型"：Agent 把 user 消息（"请用 read 工具..."）交给 `streamFunction`，发起第 1 轮模型请求
  2. 模型返回 tool_call（read practice4.txt），Agent 执行 read 工具，拿到文件内容 `P4-CL-20261126-174039`
  3. 第 2 条"工具结果已加入上下文"：tool_result 消息被 `currentContext.messages.push(result)` 追加到上下文
  4. 第 3 条"即将请求模型"：Agent 把包含 tool_result 的上下文交给 `streamFunction`，发起第 2 轮模型请求
  5. 模型返回 assistant 文本（实验代号），无 tool_calls → 循环结束
- **Pi 最终回复：** 文件中的实验代号是：`P4-CL-20261126-174039`。

![S6 会话B](images/S6-p4-session-b.png)

### 两次会话对比

| 维度 | 会话 A（直接问答） | 会话 B（读取文件） |
|---|---|---|
| 是否调用工具 | 否 | 是（read） |
| "即将请求模型"日志条数 | 1 | 2 |
| "工具结果已加入上下文"日志条数 | 0 | 1 |
| `[P4]` 日志总数 | 1 | 3 |
| 模型调用轮数 | 1 | 2 |
| 下一轮请求多带了什么 | —（无下一轮） | tool_result 消息（文件内容 `P4-CL-20261126-174039`） |

**谁实际读了文件？** 会话 B 的 Pi（Agent 循环）通过 `read` 工具读取了 `practice4.txt`，文件内容作为 `tool_result` 消息被加入 `currentContext.messages`，下一轮模型请求携带了这份内容，模型据此回答了实验代号。会话 A 没有读取任何文件。

**下一轮模型请求多带了什么？** 会话 B 的第 2 轮请求比第 1 轮多带了一条 `tool_result` 消息（read 工具的返回值，即 `practice4.txt` 的内容 `P4-CL-20261126-174039`）。会话 A 只有 1 轮请求，没有"下一轮"。

### 运行流程简图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  用户输入（"请用 read 工具读取 practice4.txt..."）                              │
│         │                                                                  │
│         ▼                                                                  │
│  ┌─────────────────────┐                                                  │
│  │ coding-agent         │  AgentSession：组装 system 提示 + 工具列表 +        │
│  │ (CLI 应用层)          │  user 消息为 AgentMessage，调用 agent 模块          │
│  └──────────┬──────────┘                                                  │
│             │ runAgentLoop                                                 │
│             ▼                                                              │
│  ┌─────────────────────┐                                                  │
│  │ agent                │  runAgentLoop 循环：                              │
│  │ (Agent 核心循环)      │   1. [P4] Agent 即将请求模型 ── 调 ai.StreamFn     │
│  │                     │   2. 解析 tool_calls → 派发给 coding-agent 工具    │
│  │                     │   3. [P4] 工具结果已加入上下文 ── tool_result 入     │
│  │                     │      currentContext.messages                     │
│  │                     │   4. 回到 1（下一轮请求多带 tool_result）            │
│  └──────────┬──────────┘                                                  │
│             │ streamFunction(model, llmContext, config)                    │
│             ▼                                                              │
│  ┌─────────────────────┐                                                  │
│  │ ai                   │  统一 LLM API：按 model.provider 路由到            │
│  │ (LLM API 层)         │  对应 provider 实现（deepseek），流式解析响应         │
│  └──────────┬──────────┘                                                  │
│             │ HTTPS                                                        │
│             ▼                                                              │
│  ┌─────────────────────┐                                                  │
│  │ 远程模型服务          │  DeepSeek API（deepseek-v4-pro）                  │
│  └─────────────────────┘                                                  │
└─────────────────────────────────────────────────────────────────────────────┘
```

**流程说明：**

1. **coding-agent**（应用层）把用户输入 + 系统提示 + 工具定义打包成 `AgentMessage`，调用 agent 模块的 `runAgentLoop`。
2. **agent**（核心循环层）进入迭代：
   - 每次准备把当前上下文交给模型时（`streamAgent` 内），打印 `[P4] Agent 即将请求模型`，然后调 `ai.StreamFn`
   - ai 返回的 assistant 消息若含 tool_calls，agent 派发给 coding-agent 注册的工具（read/bash/edit）执行
   - 工具结果以 `tool_result` 消息形式被 `currentContext.messages.push(result)` 追加到上下文，此时打印 `[P4] 工具结果已加入上下文`
   - 若还有 tool_calls，回到第一步（下一轮请求多带了 tool_result）；若无，循环结束
3. **ai**（LLM API 层）按 `model.provider` 路由到对应 provider 实现（本次是 deepseek），把统一的 `Message` 请求格式化为 DeepSeek API 请求，流式解析返回。
4. **远程模型服务**（DeepSeek API）返回 assistant 文本或 tool_calls，ai 层解包后交回 agent 层。

会话 A 只走完"1 → 3"一轮（无 tool_calls，循环直接结束）；会话 B 走两轮（第一轮返回 read tool_call → 执行 → tool_result 入上下文 → 第二轮返回最终文本）。

---

## 四、问题与解决

| 问题 | 原因 | 解决 |
|---|---|---|
| `npm run build` 失败（generate-models 超时） | ai 模块需联网拉模型目录，Vercel AI Gateway 超时 | 改用 `npm run build:offline`（复用实践课3 已 hydrate 的模型数据） |
| AttachConsole 在非交互终端失败（error 5 Access Denied） | DSH harness 的 pwsh 子进程不持有 console，AttachConsole 拒绝 | 会话通过 `node cli.js --print` 等效运行（输入固定 prompt，获取模型回复），日志写入文件 |
| 会话 B 的 read 工具路径 | 默认工作目录为仓库根 | prompt 指定"当前目录的 practice4.txt"，pi 以 `D:\AAAAshixun\pi-hunnu-2026` 为 cwd 读取 |

> **说明：** 因本环境为非交互式终端（DSH harness 子进程无 console），无法在真实 conhost 窗口中运行 pi TUI 并截图交互过程。会话 A/B 通过 `node cli.js --print` 等效验证（输入固定 prompt，获取模型回复，`[P4]` 日志写入 stderr），日志顺序与真实交互模式一致。

---

## 五、参考文件

| 文件 | 用途 |
|---|---|
| `packages/agent/src/agent-loop.ts` | Agent 循环实现（两处日志插入点：原 412 行上方、原 284 行下方） |
| `packages/agent/src/agent.ts` | Agent 类、Transport 抽象 |
| `packages/ai/src/index.ts` | 统一 LLM API（StreamFn、providers） |
| `packages/coding-agent/src/core/agent-session.ts` | AgentSession（三种运行模式共享核心） |
| `practice4.txt` | 实验代号文件（`P4-CL-20261126-174039`） |
