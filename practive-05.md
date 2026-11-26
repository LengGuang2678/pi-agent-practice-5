# 实践 05｜Pi Agent 源码泛读与功能定位

## A. 单轮交互与工具调用

在项目目录中，`handoff.txt` 内容为：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile SAD-OpenLab-1126
```

输入“请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。”后，这是一轮用户交互，但包括多次模型请求：第一次请求产生 `read` 工具调用，工具读取文件并把结果加入上下文；随后 Agent 再次请求模型，模型根据工具结果生成最终答复。源码中 `read` 工具通过 `readLocalFileChunks` 创建文件流，再由 `handle.createReadStream()` 流式读取。最终回复通过 Agent 事件、会话订阅及 `message_update` / `message_end` 处理显示在终端。

#### 操作截图

下图展示了读取 `handoff.txt` 的实际操作：Pi 调用了一次 `read` 工具，并根据文件内容原样返回了待办和启动命令。

![A 阶段：读取 handoff.txt 的实际操作](./A.png)

### 图 1：单轮工具调用时序图

```mermaid
sequenceDiagram
    autonumber
    actor User as 用户
    participant UI as 交互与会话层<br/>interactive-mode.ts / agent-session.ts
    participant Agent as Agent 执行层<br/>agent.ts / agent-loop.ts
    participant Model as 模型请求层<br/>ModelRuntime / Provider
    participant Read as read 工具<br/>tools/read.ts

    User->>UI: 提交读取 handoff.txt 的请求
    UI->>UI: _preparePrompt() 后启动会话运行
    UI->>Agent: session.prompt() → agent.prompt(messages)
    Agent->>Agent: runPromptMessages() → runAgentLoop()
    Agent->>Model: 第一次流式模型请求
    Model-->>Agent: 返回 toolCall(name="read", path="handoff.txt")

    Agent->>Read: executeToolCalls() → tool.execute()
    Note over Agent,Read: read 工具解析路径并流式读取文件
    Read-->>Agent: 返回 handoff.txt 的 ToolResult
    Agent->>Agent: 工具结果加入 currentContext.messages
    Agent->>Model: 第二次流式模型请求，携带工具结果
    Model-->>Agent: 返回根据文件内容生成的最终文本

    Agent-->>UI: 推送 message_update / message_end 事件
    UI-->>User: 终端显示最终回复
    Note over User,Read: 一轮交互包含一次 read 调用、两次模型请求。
```

## B. 恢复会话与新建会话

恢复会话的截图中，回答使用了交接单里的完整命令 `npm run demo -- --profile SAD-OpenLab-1126`，并起草了 README 启动说明；截图未见本轮再次读取文件的工具事件。对应源码路径为 `-c` / `--continue` 参数解析、`createSessionManager()` 调用 `SessionManager.continueRecent()`，以及会话文件条目加载和历史上下文重建。

新建会话的截图中，回答表示当前会话没有交接单内容或启动命令记录，并要求用户补充命令；截图未显示工具调用。`/new` 由交互层处理并调用 `runtimeHost.newSession()`，创建新的、历史消息为空的会话。两种情况下，本轮提问都会进入模型请求；区别在于恢复会话会携带原会话历史，而新会话不包含 A 阶段的聊天消息。模型请求还会包括系统提示等非聊天历史内容。

#### 操作截图与对比

下图展示恢复旧会话后的回答。回答使用了已恢复会话中的完整启动命令，并给出了 README 起草内容；截图中未再次出现读取 `handoff.txt` 的工具调用。

![B1：恢复旧会话并继续起草 README](./B1.png)

下图展示新建会话后的回答。由于新会话没有恢复 A 阶段的历史消息，Pi 回答说当前会话没有交接单或启动命令，并要求用户补充；截图中同样未调用工具。

![B2：新建空会话并提交相同提问](./B2.png)

### 图 2：恢复旧会话与新建会话的对照

```mermaid
flowchart LR
    done["A 阶段结束<br/>已读取 handoff.txt 并得到启动命令"]

    subgraph resume["恢复旧会话（-c）"]
        direction TB
        r_start["退出并重新启动<br/>node ... cli.js -c"]
        r_parse["解析 --continue<br/>创建 SessionManager"]
        r_restore["continueRecent() 加载最近会话的 JSONL<br/>恢复 A 阶段历史消息与工具结果"]
        r_prompt["提交 README 启动说明提问"]
        r_request["模型请求：恢复的历史消息 + 本轮提问"]
        r_answer["回答包含完整启动命令<br/>未再次调用 read 工具"]

        r_start --> r_parse --> r_restore --> r_prompt --> r_request --> r_answer
    end

    subgraph fresh["新建会话（/new）"]
        direction TB
        n_start["输入 /new"]
        n_route["interactive-mode.ts 调用 runtimeHost.newSession()"]
        n_empty["创建新 SessionManager<br/>历史消息为空"]
        n_prompt["提交相同 README 启动说明提问"]
        n_request["模型请求：只有本轮提问"]
        n_answer["说明不知道交接单内容<br/>要求用户补充启动命令；未调用工具"]

        n_start --> n_route --> n_empty --> n_prompt --> n_request --> n_answer
    end

    done --> r_start
    done --> n_start
    r_request -.-> common["共同点：本轮提问都会进入模型请求；<br/>恢复会话带历史，新会话不带历史。"]
    n_request -.-> common
```
