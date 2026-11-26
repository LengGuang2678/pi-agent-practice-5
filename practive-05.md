# 实践 05｜Pi Agent 源码泛读与功能定位

## A. 单轮交互与工具调用

在项目目录中，`handoff.txt` 内容为：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile SAD-OpenLab-1126
```

输入“请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。”后，这是一轮用户交互，但包括多次模型请求：第一次请求产生 `read` 工具调用，工具读取文件并把结果加入上下文；随后 Agent 再次请求模型，模型根据工具结果生成最终答复。源码中 `read` 工具通过 `readLocalFileChunks` 创建文件流，再由 `handle.createReadStream()` 流式读取。最终回复通过 Agent 事件、会话订阅及 `message_update` / `message_end` 处理显示在终端。

### 图 1：单轮工具调用的代码级时序图

```mermaid
sequenceDiagram
    autonumber
    actor User as 用户
    participant UI as 交互与会话层<br/>interactive-mode.ts / agent-session.ts
    participant Agent as Agent 执行层<br/>agent.ts / agent-loop.ts
    participant Model as 模型请求层<br/>ModelRuntime / Provider adapter / 远端模型
    participant Read as read 工具<br/>tools/read.ts

    User->>UI: 输入“读取当前目录 handoff.txt 并原样回复”
    Note over UI: setupEditorSubmitHandler() 绑定 defaultEditor.onSubmit<br/>getUserInput() 的 onInputCallback 收到提交文本并 resolve
    UI->>UI: 主交互循环 await getUserInput() 后执行 session.prompt(userInput)
    UI->>UI: AgentSession.prompt() → _preparePrompt() → _startRun()
    UI->>Agent: this.agent.prompt(messages)
    Note over UI,Agent: 跨文件调用：interactive-mode.ts → agent-session.ts → packages/agent/src/agent.ts

    Agent->>Agent: Agent.prompt() → runPromptMessages() → runAgentLoop()
    Agent->>Model: streamAssistantResponse() 转换上下文后调用 streamFunction(model, llmContext, options)
    Note over Agent,Model: 跨文件调用：agent-loop.ts → ModelRuntime.streamSimple() → prepareRequest() → provider.streamSimple()
    Model->>Model: 适配器编码对话及 read 工具声明，发起流式模型请求
    Model->>Model: 远端模型返回流；适配器解析 tool_call 增量为 toolcall_* 事件
    Model-->>Agent: AssistantMessage 流包含 toolCall(name="read", path="handoff.txt")

    Agent->>Agent: emit message_start/message_update/message_end；runLoop 检查 toolCalls
    Agent->>Read: executeToolCalls() → prepareToolCall() → executePreparedToolCall() → tool.execute()
    Note over Agent,Read: wrapToolDefinition() 将 AgentTool.execute 转给 read 定义的 execute()
    Read->>Read: resolveReadPathAsync() → ops.access() → selectLinesFromStream()
    Read->>Read: 默认 ops.createReadStream = readLocalFileChunks；fsOpen() 后 handle.createReadStream()
    Read-->>Agent: 读取 handoff.txt 文本并返回 ToolResult
    Agent->>Agent: emitToolResultMessage()；工具结果加入 currentContext.messages

    Agent->>Model: runLoop 下一轮调用 streamAssistantResponse()，携带 toolResult 再请求模型
    Model->>Model: Provider adapter 流式请求远端模型并解析最终文本响应
    Model-->>Agent: AssistantMessage（根据文件内容作答）
    Agent-->>UI: processEvents() → AgentSession._handleAgentEvent() → _emit(message_update/message_end)
    Note over Agent,UI: UI 通过 subscribeToAgent() 订阅；事件处理跨文件回到 interactive-mode.ts 的 handleEvent()
    UI->>UI: message_update：streamingComponent.updateContent(..., true)，requestRender()
    UI->>UI: message_end：streamingComponent.updateContent(..., false)，requestRender()
    UI-->>User: 终端显示助手对 handoff.txt 两行内容的回复

    Note over User,Read: 本次提供的终端记录可见一次 read handoff.txt:1；这是一个用户轮次，含工具调用前后两次模型请求。
```

## B. 恢复会话与新建会话

恢复会话的截图中，回答使用了交接单里的完整命令 `npm run demo -- --profile SAD-OpenLab-1126`，并起草了 README 启动说明；截图未见本轮再次读取文件的工具事件。对应源码路径为 `-c` / `--continue` 参数解析、`createSessionManager()` 调用 `SessionManager.continueRecent()`，以及会话文件条目加载和历史上下文重建。

新建会话的截图中，回答表示当前会话没有交接单内容或启动命令记录，并要求用户补充命令；截图未显示工具调用。`/new` 由交互层处理并调用 `runtimeHost.newSession()`，创建新的、历史消息为空的会话。两种情况下，本轮提问都会进入模型请求；区别在于恢复会话会携带原会话历史，而新会话不包含 A 阶段的聊天消息。模型请求还会包括系统提示等非聊天历史内容。

### 图 2：恢复旧会话与新建会话的对照

```mermaid
flowchart LR
    done["A 阶段结束<br/>Pi 已读到 handoff.txt 并回答了启动命令"]

    subgraph resume["恢复旧会话（-c）"]
        direction TB
        quit["退出 Pi"]
        restart["同一项目目录重新启动<br/><code>node .\\packages\\coding-agent\\dist\\cli.js -c</code>"]
        locate["解析 --continue<br/><code>cli/args.ts</code> → <code>main.ts:createSessionManager()</code>"]
        open["<code>SessionManager.continueRecent()</code><br/>定位最近会话文件"]
        restore["读取 JSONL 并恢复条目<br/><code>_setSessionFile()</code> → <code>_loadEntries()</code>"]
        oldchat["活动历史进入会话上下文<br/>A 阶段用户消息、read 工具调用/结果、助手答复"]
        prompt1["输入本轮提问<br/>“接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。”"]
        request1["模型请求的聊天消息<br/>恢复的历史消息 + 本轮提问<br/><code>buildSessionProjection()</code>"]
        answer1["截图观察：回答包含<br/><code>npm run demo -- --profile SAD-OpenLab-1126</code><br/>并起草 README 启动说明；未见本轮重新读取文件"]

        quit --> restart --> locate --> open --> restore --> oldchat --> prompt1 --> request1 --> answer1
    end

    subgraph fresh["新建会话（/new）"]
        direction TB
        slash["输入 <code>/new</code>"]
        route["<code>interactive-mode.ts</code><br/><code>handleClearCommand()</code> → <code>runtimeHost.newSession()</code>"]
        empty["创建新 SessionManager<br/>历史消息为空；不带入 A 阶段聊天记录"]
        prompt2["输入与左侧完全相同的提问"]
        request2["模型请求的聊天消息<br/>只有本轮提问（新会话历史中没有 A 阶段消息）"]
        answer2["截图观察：说明本会话没有交接单/启动命令，<br/>请用户提供命令；截图未显示工具调用"]

        slash --> route --> empty --> prompt2 --> request2 --> answer2
    end

    done --> quit
    done --> slash
    note["源码说明：新会话的 user 消息仍会随本轮请求发送；模型请求也会包含系统提示等非聊天历史内容。"]
    request1 -.-> note
    request2 -.-> note
```
