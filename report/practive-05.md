# 实践课5：Pi Agent 工具调用与会话恢复

**姓名：** ChenLi
**小组仓库：** https://github.com/aaa-course-project/pi-hunnu-2026
**课程仓库：** https://github.com/hunnuOpenSourceSoftware2026/assignments
**完成日期：** 2026-11-26

> 本实验基于实践课4 加了 `[P4]` 日志并重新编译的 Pi 产物（`packages/coding-agent/dist/bundle/cli.js`，版本 1.5.2，模型 deepseek-v4-pro）。从真实 Pi 操作回到源码，弄清功能入口、调用路径和适合修改的位置；并用"恢复旧会话"与"新建会话"的对照，观察 Pi 把哪些聊天消息发给模型。
>
> 实验代号：`cl-4821`（本组随机生成，替代任务文档中的 `river-731`）。

---

## A. 单轮交互与工具调用

### 1. 运行记录

在工作目录 `D:\AAAAshixun\pi-hunnu-2026` 创建 `handoff.txt`，内容两行：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile cl-4821
```

启动本地构建的 Pi（`node .\packages\coding-agent\dist\bundle\cli.js`，新会话），输入（提问中不透露命令，只让 Pi 读文件）：

> 请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。

**实际观察到的 [P4] 日志（按出现顺序）：**

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

- 一次用户输入 = 一轮交互，其中发生了 **2 次模型调用**、**1 次 read 工具执行**
- Pi 最终回复（原样读出文件两行）：
  ```
  待办：补充 README 的启动说明

  启动命令：npm run demo -- --profile cl-4821
  ```

![A 阶段运行（--print 等效，真实模型调用）](images/A5-p4-run.png)

> **说明：** 本环境（DSH harness 子进程）无真实 console，无法自动操作 pi TUI（AttachConsole 被拒），故用 `cli.js --print "指令"` 等效运行新会话：加载的是同一本地构建产物、同一 deepseek 模型，`[P4]` 日志顺序与交互模式一致。交互模式下用户输入由 `interactive-mode.ts` 的编辑器 `onSubmit` 触发（见下），print 模式由 `main.ts` 直接 `session.prompt(...)`，之后进入同一 agent 循环。

### 2. 源码定位（图 1 各生命线的依据）

| 交互与会话层 | `packages/coding-agent/src/modes/interactive/interactive-mode.ts` | 输入入口：`this.defaultEditor.onSubmit`（L3325）→ `this.session.prompt(text)`（L3494）；显示回复：会话事件 `case "message_update"`（L3649，`streamingComponent.updateContent(...)` 流式渲染，toolCall 分支建 `ToolExecutionComponent`）/ `case "message_end"`（L3685，最终消息定稿） |
| Agent 执行层 | `packages/coding-agent/src/core/agent-session.ts` + `packages/agent/src/agent.ts` + `packages/agent/src/agent-loop.ts` | `AgentSession.prompt` → `Agent.prompt(input)`（agent.ts L382，`normalizePromptInput` → `runPromptMessages`）→ `runAgentLoop`（agent-loop.ts）内 `streamAgent`（`[P4] Agent 即将请求模型`，原 L412 上方）；tool_calls 经 `executeToolCalls`（L520）→ `executeToolCallsSequential`（L542，`emit({type:"tool_execution_start"})` 后调工具 `execute`）→ 结果回写 `currentContext.messages.push(result)`（`[P4] 工具结果已加入上下文`，原 L284 下方） |
| 模型请求层 | `packages/ai/src/providers/deepseek.ts` + `packages/ai/src/api/openai-completions.ts` | `deepseekProvider()`（id `deepseek`，baseUrl `https://api.deepseek.com`）适配到 `openai-completions` API；请求/响应经模型适配层与远端模型服务之间的 HTTPS 边界 |
| read 工具 | `packages/coding-agent/src/core/tools/read.ts` | `createReadTool`（L232，`name:"read"`）；`execute`（L245）：`resolveReadPathAsync` → `ops.access`（L270）→ 文本文件走 `ops.createReadStream && isStreamableRange(offset, limit)`（L301）分支——本次 offset/limit 均未指定，`isStreamableRange` 为真，**实际走流式读取** `readLocalFileChunks`（L81，`fsOpen(path,"r")` + `handle.createReadStream({end})` 分块异步读，只保留要显示的行）；offset/limit 非整数字时才回退 `ops.readFile` 缓冲区整文件读取（L308） |

### 3. 图 1：单轮工具调用的代码级时序图

以实际读取 `handoff.txt` 的那一轮为例。五条生命线：用户、交互与会话层、Agent 执行层、模型请求层、`read` 工具。箭头标注真实函数或语句；`[P4]` 为本实验加在 agent-loop.ts 的日志。

![图1 单轮工具调用的代码级时序图](images/fig1-sequence.png)

```
用户        交互与会话层                Agent 执行层              模型请求层              read 工具
 │             (interactive-mode.ts)    (agent-session/agent.ts   (ai: deepseek.ts       (read.ts)
 │                                        + agent-loop.ts)          + openai-completions)
 │ 1.输入 read handoff.txt
 │──────────▶ 2.onSubmit(text) L3325
 │             3.session.prompt(text) L3494
 │                                  │ 4.Agent.prompt L382
 │                                  │   →runPromptMessages→runAgentLoop
 │                                  │ 5.[P4] Agent 即将请求模型
 │                                  │──▶ 6.streamAgent L412
 │                                  │     streamFunction(config.model, llmContext)
 │                                  │       7.deepseekProvider → openai-completions
 │                                  │         HTTP POST api.deepseek.com（模型↔远端边界）
 │                                  │◀── 8.assistant: toolCall read(handoff.txt)
 │                                  │ 9.executeToolCalls L520 → executeToolCallsSequential L542
 │                                  │ 10.emit tool_execution_start（事件 → 交互层 UI）
 │                                  │──▶ 11.execute L245: resolveReadPathAsync → ops.access(L270)
 │                                  │     createReadStream L301（isStreamableRange 真 → 流式）
 │                                  │       12.readLocalFileChunks L81: fsOpen + createReadStream 分块读
 │                                  │◀── 13.文本内容：待办 + 启动命令(cl-4821)
 │                                  │ 14.[P4] 工具结果已加入上下文
 │                                  │    currentContext.messages.push L284 下方
 │                                  │ 15.[P4] Agent 即将请求模型（第二轮）
 │                                  │──▶ 16.streamFunction（上下文 + tool_result）
 │                                  │       17.HTTP POST api.deepseek.com
 │                                  │◀── 18.assistant 文本（原样两行，无 toolCall）
 │                                  │ 19.message_update L3649 / message_end L3685 → updateContent
 │◀────────── (事件 → UI)
 │   20.用户看到回复：待办 + 启动命令
```

**读图说明：**

- **同一用户输入 = 1 轮交互，2 次模型调用。** 第 1 次（6→8）模型只看 user 消息，决定调用 read；第 2 次（15→17）模型看到 user + tool_result（文件内容），给出最终文本。两次调用之间隔着一次真实文件读取（11→12）。
- **模型与文件的边界：** 模型请求层与远端模型（api.deepseek.com）之间是 HTTPS 请求/响应（7/8、16/17）；文件系统调用只发生在 `read` 工具生命线（11→12），且**本次实际走流式读取**（`createReadStream`/`readLocalFileChunks`，分块异步读，只保留要显示的行），不是 `fs.readFile` 缓冲区整文件读——因为 offset/limit 未指定时 `isStreamableRange` 返回真。
- **用户看到回复的位置：** 模型请求层返回后，Agent 执行层 `emit({type:"message_update"})`（流式增量）与 `message_end`（最终定稿），interactive-mode.ts 的会话事件分支 `case "message_update"`（L3649）里 `streamingComponent.updateContent(...)` 把 assistant 文本渲染进聊天容器，用户即看到回复。
- **跨文件调用（自调用/注释）：** Agent 执行层内 `AgentSession.prompt`（agent-session.ts）→ `Agent.prompt`（agent.ts）→ `runAgentLoop`（agent-loop.ts）是跨文件调用；`streamAgent` 调 `streamFunction`（注入的 ai 层实现）也是跨层边界。`[P4]` 日志即插在这两处的相邻语句上。

---

## B. 恢复上次会话，继续写 README

A 阶段 Pi 已读到启动命令 `npm run demo -- --profile cl-4821` 并回复。退出 Pi 后，在同一项目目录、同一模型下做两种对照，输入**完全相同**的话：

> 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

### 1. 分支 1：恢复旧会话（`-c`）

```powershell
node .\packages\coding-agent\dist\bundle\cli.js -c
```

- **源码路径：** `args.ts` L111 解析 `-c`/`--continue` → `main.ts` L479-480 `parsed.continue` 为真 → `SessionManager.continueRecent(cwd, sessionDir)`（session-manager.ts L1811）→ `findMostRecentSession(dir)` 找到 A 阶段保存的会话文件（`~/.pi/agent/sessions/<encoded-cwd>/` 下最近一个 jsonl）→ 打开该文件恢复历史消息
- **[P4] 日志：**
  ```
  [P4] Agent 即将请求模型
  ```
  仅 **1 条**"即将请求模型"，**0 条**"工具结果已加入上下文"——模型调用 1 次，**没有调用 read**
- **回答：** 直接给出完整启动命令，未重新读文件：
  > 启动说明草稿（可用在 README）：`## 启动` 运行演示：`npm run demo -- --profile cl-4821`
  > 说明：本次会话仅从 handoff.txt 获取到命令 `npm run demo -- --profile cl-4821` 和待办「补充 README 的启动说明」。缺少的信息：具体是哪个 README 文件、命令用途、运行前置条件……

**结论：** 回答包含 A 的完整命令且没有重新读文件——证据支持它使用了**已恢复的会话历史**（A 阶段的 user 消息 + read tool_call + tool_result + assistant 回复都在恢复出的上下文里，模型据此"记得"命令）。

![B1 恢复会话运行](images/B1-p4-continue.png)

### 2. 分支 2：新建会话（`/new`）

用 `/new` 开始新会话（同一项目目录、同一模型），输入完全相同的话。

- **源码路径：** `interactive-mode.ts` 的 `/new` 命令 → 新建空 `SessionManager`（`SessionManager.create`，无历史消息）→ 只有本条 user 消息进入上下文
- **[P4] 日志：**
  ```
  [P4] Agent 即将请求模型
  ```
  仅 **1 条**"即将请求模型"，**0 条**"工具结果已加入上下文"——模型调用 1 次，**没有调用 read**（被要求"不要调用工具"，且新会话里也没有 A 的历史可借）
- **回答：** 如实说明缺少信息，**没有**命令：
  > 我没有交接单的内容。本次会话里没有"上次的待办"或交接单中的启动命令，因此无法从现有信息起草 README 启动说明，也不会凭空编造命令。请把交接单中的启动命令贴出来，我再据此起草。

**结论：** 新会话的聊天历史里没有 A 阶段读到的启动命令，模型只凭这条提问无法知道命令，于是拒绝编造。

![B2 新会话运行](images/B2-p4-new.png)

### 3. 对照表

| | 分支 1：恢复旧会话（`-c`） | 分支 2：新建会话（`/new`） |
|---|---|---|
| 启动方式 | `cli.js -c` | `/new`（新空会话） |
| 会话文件 | `SessionManager.continueRecent` 打开 A 的 jsonl，恢复历史 | `SessionManager.create` 新建，历史为空 |
| 发给模型的消息 | A 的历史（user + read tool_call + tool_result + assistant 回复）+ 本条提问 | 仅本条提问 |
| [P4] 日志 | 即将请求模型 ×1，工具结果 ×0 | 即将请求模型 ×1，工具结果 ×0 |
| 是否调用工具 | 否 | 否 |
| 回答 | 含完整命令 `npm run demo -- --profile cl-4821` | 说明"没有交接单内容"，无命令 |
| 证据 | 未重读文件却答出命令 → 用了恢复的会话历史 | 无历史 → 不知道命令 |

### 4. 图 2：恢复旧会话和新建会话的对照图

两条分支都从"A 阶段已结束，Pi 已读到并回答了启动命令"开始。

![图2 恢复旧会话 vs 新建会话对照](images/fig2-continue-vs-new.png)

```
                     A 阶段结束：Pi 已读到 handoff.txt 并回答启动命令
                     会话文件已保存：~/.pi/agent/sessions/<encoded-cwd>/<ts>_<uuid>.jsonl
                                        │
            ┌───────────────────────────┴───────────────────────────┐
            │                                                       │
  【左】恢复旧会话                                          【右】新建会话
  node cli.js -c                                            交互界面输入 /new
            │                                                       │
  args.ts L111 解析 -c → continue=true                      interactive-mode.ts /new 分支
            │                                                       │
  main.ts L479 → SessionManager.continueRecent             → SessionManager.create(cwd, dir)
  (session-manager.ts L1811)                                新会话：聊天历史为空
            │                                                       │
  findMostRecentSession(dir) 找到 A 的会话文件                无历史消息
            │                                                       │
  打开 jsonl → 恢复 A 的历史消息                               │
  (user: "请读 handoff.txt…"                                 用户输入完全相同的话
   tool_call: read(handoff.txt)
   tool_result: 待办+启动命令(cl-4821)
   assistant: "待办…启动命令…")
            │                                                       │
            └────────────────┬──────────────────────────────────────┘
                             │
              用户输入："接着上次的待办，给 README 起草一条启动说明，
                       写出交接单里的完整启动命令。只用这次会话已有的信息。
                       不要调用工具。如果缺少命令，请直接说明。"
                             │
            ┌────────────────┴──────────────────────────────────────┐
            │                                                       │
  模型请求携带：A 的历史消息 + 本条提问                模型请求携带：仅本条提问
            │                                                       │
  [P4] 即将请求模型 ×1（0 条工具结果）                    [P4] 即将请求模型 ×1（0 条工具结果）
            │                                                       │
  回答：直接写出 npm run demo -- --profile cl-4821          回答："我没有交接单的内容…
        （未重新 read 文件）                                   无法起草，不会编造命令"
```

**读图说明：** 两种情况用户输入完全相同，差别只在**模型请求里携带了哪些历史消息**。左分支从 A 的会话文件恢复历史，模型在上下文里已经看到 tool_result（文件内容含命令），所以不读文件也能答出完整命令；右分支新会话历史为空，模型只看到这条提问，不知道命令，于是如实说明缺失。`[P4]` 日志佐证了这一点：两个分支都只有 1 条"即将请求模型"、0 条"工具结果已加入上下文"，说明都没有触发 read 工具——左分支能答对靠的是恢复的历史，而不是重新读文件。

---

## C. 功能入口、调用路径与适合修改的位置

| 想改什么 | 改哪里 | 理由 |
|---|---|---|
| 用户输入到模型的入口行为（如输入预处理、命令分流） | `interactive-mode.ts` `onSubmit`（L3325） | 所有交互模式输入都经此进入，`/命令` 分流与 `session.prompt` 调用都在这里 |
| Agent 循环的"何时请求模型 / 工具结果何时入上下文" | `agent-loop.ts` `streamAgent`（L412 上方）与 tool_result 回写处（L284 下方） | 即本实验加 `[P4]` 日志的两处，是循环的两个关键边界 |
| 工具调用调度（串行/并行、中断、emit 事件） | `agent-loop.ts` `executeToolCalls`（L520）/ `executeToolCallsSequential`（L542） | tool_calls 的执行策略与事件发出点 |
| read 工具的读取方式（流式 vs 缓冲区、截断、图片） | `read.ts` `createReadTool`（L232）/ `execute`（L245） | 文件系统调用与输出格式都在此；`defaultReadOperations`（L68）可注入自定义 ops |
| 某 provider 的 API 协议 / 思考模式格式 | `packages/ai/src/providers/<name>.ts` + `api/openai-completions.ts` | provider 适配层与统一 completions 实现的边界 |
| 会话持久化 / 恢复 / 新建 | `session-manager.ts` `continueRecent`（L1811）/ `create` / `open` | `-c`、`/new`、`-r` 的最终落点，决定模型请求携带哪些历史 |
| 回复如何渲染到 TUI | `interactive-mode.ts` `case "message_update"`（L3649）/ `case "message_end"`（L3685） | 流式增量与最终定稿的显示位置，toolCall 的 `ToolExecutionComponent` 也在此建 |

---

## D. 问题与解决

| 问题 | 原因 | 解决 |
|---|---|---|
| 无法自动操作 pi TUI 截图 | DSH harness 子进程无 console，`AttachConsole` 被拒（error 5）；`AllocateConsole` 在受限 python 运行时不存在 | 用 `cli.js --print` 等效运行（同一本地产物 + 同一模型，`[P4]` 日志写 stderr），截图为运行输出；源码定位截图用编辑器视图渲染 |
| read 工具流式/缓冲区不确定 | `execute` 里按 `isStreamableRange(offset, limit)` 分支 | 核对源码：offset/limit 未指定 → `isStreamableRange` 真 → 走 `createReadStream`（流式，`readLocalFileChunks` 分块读）；本次 A 阶段即此路径 |
| `-c` 实际打开哪个会话 | 需确认恢复的是 A 的会话文件 | 核对 `SessionManager.continueRecent` → `findMostRecentSession`，A 阶段 `--print` 运行已保存 jsonl 到 `~/.pi/agent/sessions/<encoded-cwd>/`，`-c` 打开最近一个（即 A） |

---

## E. 参考文件

| 文件 | 用途 |
|---|---|
| `packages/coding-agent/src/modes/interactive/interactive-mode.ts` | 输入入口 `onSubmit`（L3325/L3494）、显示 `message_update`/`message_end`（L3649/L3685）、`/new` 命令 |
| `packages/agent/src/agent.ts` | `Agent.prompt`（L382）、`normalizePromptInput`、`runPromptMessages` |
| `packages/agent/src/agent-loop.ts` | `runAgentLoop`、`streamAgent`（`[P4]` 日志 L412 上方）、tool_result 回写（L284 下方）、`executeToolCalls`（L520） |
| `packages/coding-agent/src/core/agent-session.ts` | `AgentSession.prompt`、会话事件订阅、`message_end` 持久化 |
| `packages/coding-agent/src/core/tools/read.ts` | read 工具 `execute`（L245）、流式/缓冲区分支（L301）、`readLocalFileChunks`（L81） |
| `packages/ai/src/providers/deepseek.ts` | deepseek provider（baseUrl、openai-completions 适配） |
| `packages/ai/src/api/openai-completions.ts` | 统一 completions 请求/流式解析（模型与远端边界） |
| `packages/coding-agent/src/core/session-manager.ts` | `continueRecent`（L1811）、`create`、会话文件读写 |
| `packages/coding-agent/src/cli/args.ts` | `-c`/`--continue` 解析（L111） |
| `handoff.txt` | 实验交接单（代号 `cl-4821`） |
