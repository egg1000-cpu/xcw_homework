# 实践课 5　Pi Agent 工具调用与会话恢复

肖楚惟（egg1000-cpu）｜第 23 组｜[小组源码版本](https://github.com/liushuchang1/pi-hunnu-2026/tree/21a1e200d1eba9d89cda287fc4119bac62904acb)

同样要求 Pi 起草 README 启动说明，并且都禁止调用工具，恢复旧会话时它写出了完整命令，新建会话后却提示缺少信息。我用交接单里的随机标识 `xcw-0987` 核对答案，再从工具调用和会话恢复两条路径分析这个差异。

## 一、实验 A：一次提问如何完成文件读取

### 1. 准备交接单

我在小组源码仓库根目录创建了 `handoff.txt`，写入以下两行。启动命令仅作为交接信息使用，本次没有执行它。

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile xcw-0987
```

![交接文件中的待办与启动命令](images/handoff.png)

我用实践课 4 编译出的入口启动 Pi，版本为 1.5.2。三次提问均在同一项目目录中使用 `deepseek-v4-pro`，思考级别为 `high`。

```powershell
node .\packages\coding-agent\dist\cli.js
```

<details>
<summary>查看本地启动命令和交互界面</summary>

![PowerShell 启动本地编译产物](images/command.png)

![Pi 版本、工作目录及模型设置](images/launch.png)

</details>

### 2. 观察一次输入中的两轮模型调用

我的提问只提供文件名，没有透露启动命令。

> 请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。

![Pi 执行 Read(handoff.txt)，读出两行内容并返回完整命令](images/read.png)

界面显示 `Read(handoff.txt)` 和 `Read 2 lines`。回复中的待办和命令与原文件逐字一致。截图底部保留了两条实践课 4 的日志，顺序如下。

```text
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

这两条日志反映的是工具执行后的过程。结合 Pi 本地保存的会话消息，可以还原一次用户输入对应的完整顺序。下表时间为北京时间。

| 时间 | 会话事件 | 关键信息 |
| --- | --- | --- |
| 11:08:34 | 用户提交问题 | 指定 `handoff.txt` |
| 11:08:36 | 第一次模型回复 | `stopReason=toolUse`，请求调用 `read` |
| 11:08:36 | 本地工具返回 | `toolResult` 包含待办和带有 `xcw-0987` 的命令 |
| 11:08:38 | 第二次模型回复 | `stopReason=stop`，原样返回两行内容 |

本次共 **1 次用户输入、2 轮模型调用、1 次工具执行**。第一次模型回复给出了读取文件的请求，第二次回复才包含交接单的内容。

### 3. 图 1　单轮交互与工具调用的代码级时序图

图中把模型请求层和远端服务分别画出，便于区分网络请求与本地文件访问。蓝色区域为第一轮请求，绿色区域为工具结果写入上下文后的第二轮请求。

[打开高清时序图](images/figure-1.png) · [查看可编辑 Mermaid 图源](figure-1.mmd)

![图 1 从编辑器提交、请求模型、读取文件到显示回复的时序图](images/figure-1.png)

### 4. 从实验现象定位源码

| 要定位的行为 | 源码位置和作用 |
| --- | --- |
| 按回车后如何提交问题 | [interactive-mode.ts 的 onSubmit](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L3325) 处理编辑器输入。普通文本经输入回调交给 [交互循环](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L1293-L1296)，由 `this.session.prompt(userInput)` 提交。 |
| 谁启动 Agent 循环 | [AgentSession.prompt](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/core/agent-session.ts#L2175-L2208) 准备输入，[\_startRun](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/core/agent-session.ts#L1956-L1982) 调用 `this.agent.prompt(messages)`。[Agent.prompt](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/agent/src/agent.ts#L382-L389) 进入 `runPromptMessages`，随后调用 [runAgentLoop](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/agent/src/agent.ts#L445-L446)。 |
| 谁访问远程服务 | [agent-loop.ts](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/agent/src/agent-loop.ts#L391-L417) 在 `streamAssistantResponse` 中调用 `streamFunction`。[DeepSeek 供应商配置](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/ai/src/providers/deepseek.ts) 选择兼容 Chat Completions 的适配器，[请求代码](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/ai/src/api/openai-completions.ts#L385) 通过 `client.chat.completions.create` 向 DeepSeek 发起请求。 |
| 谁读取本地文件 | [工具调度代码](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/agent/src/agent-loop.ts#L835-L843) 调用 `prepared.tool.execute`，由 [read.ts](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/core/tools/read.ts#L244-L268) 在项目目录中解析文件路径。远程模型只提出读取请求。 |
| 文件内容如何进入下一轮 | [Agent 循环](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/agent/src/agent-loop.ts#L275-L288) 用 `currentContext.messages.push(result)` 加入工具结果。下一轮同时带上此前的工具调用请求和返回的两行文本。 |
| 用户在哪里看到回答 | [subscribeToAgent](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L3525-L3532) 通过 `session.subscribe` 订阅事件。[handleEvent](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L3649-L3689) 在 `message_update` 时更新内容并请求重绘，随后处理 `message_end`。 |

**本次采用哪种读取方式？** 会话中记录的原始参数为 `{"path":"handoff.txt","offset":null,"limit":null}`。判断分支时还要看参数校验。Agent 执行前调用 [validateToolArguments](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/ai/src/utils/validation.ts#L45-L64)，校验器对参数副本进行解析。[dropOptionalNulls](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/schema/src/coerce.ts#L112) 会移除不接受空值的可选属性，因而这两个范围参数按未指定处理。

对照 [read.ts 的范围判断](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/core/tools/read.ts#L122-L126) 和 [文本读取分支](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/core/tools/read.ts#L297-L308)，本次默认本地文件操作满足流式读取条件。`selectLinesFromStream` 消费 [readLocalFileChunks](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/core/tools/read.ts#L68-L90) 提供的数据，后者通过 `fsOpen` 打开文件并调用 `handle.createReadStream`。只有没有提供流式操作或范围不满足条件时，文本读取才回退到 `ops.readFile` 和 `selectLinesFromBuffer`。这一判断来自调用参数与源码分支，界面中的“两行”只表示读取结果。

## 二、实验 B：恢复旧会话与新建会话

我保持工作目录、模型、思考级别和提问内容一致，两次都要求模型只使用当前会话的信息。这样可以排除重新读取交接单获得命令的情况。

> 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

### 1. B1 恢复旧会话

在原项目目录中，继续最近会话的启动命令如下。

```powershell
node .\packages\coding-agent\dist\cli.js -c
```

恢复后，终端中仍能看到 A 阶段读取交接单的提问和完整回答。

![恢复后可以看到读取 handoff.txt 的记录和启动命令](images/history.png)

再次提问后，Pi 起草了“启动”小节，给出的命令是 `npm run demo -- --profile xcw-0987`。它还说明会话中没有 README 现有内容，因此未补充其他运行要求。

![B1 恢复后的会话给出完整命令](images/resume.png)

### 2. B2 新建会话

我输入 `/new`，终端提示 `New session started`。项目目录没有变化，交接文件仍保留在原处。

![Pi 显示新会话已启动](images/new.png)

输入与 B1 完全相同的问题后，Pi 表示当前会话没有交接单和启动命令，请我提供相关内容。回复中没有出现 `xcw-0987`。

![B2 新会话提示缺少交接信息](images/fresh.png)

### 3. 对照结果

| 核对项 | B1 恢复旧会话 | B2 新建会话 |
| --- | --- | --- |
| 提问前是否有 A 的问答和工具结果 | 有 | 无 |
| 模型调用次数 | 1 | 1 |
| 本次提问后调用工具的次数 | 0 | 0 |
| 是否写出完整命令 | 是，随机标识完全一致 | 否，明确说明缺少信息 |

我对照了 Pi 保存的两份会话记录。A 和 B1 的消息保存在同一份记录中，B2 使用另一份记录。B1、B2 的用户指令逐字相同，之后都直接得到结束原因为 `stop` 的回复，没有新的工具调用。由此可以判断，B1 能复述命令，是因为恢复的历史中已经包含它。交接文件仍在磁盘上这一点，本身并不能让 B2 获得文件内容。

### 4. 图 2　恢复旧会话和新建会话的对照图

左右两条路径以 A 的结果为共同起点，比较两种操作下模型能看到的聊天历史。实际实验先完成 B1，再用 `/new` 进行 B2。

[打开高清对照图](images/figure-2.png) · [查看可编辑 Mermaid 图源](figure-2.mmd)

![图 2 恢复历史与创建空白会话对模型输入的影响](images/figure-2.png)

### 5. 历史消息从哪里来

- **保存消息。** [agent-session.ts](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/core/agent-session.ts#L1232) 调用 `sessionManager.appendMessage(event.message)`，将消息加入会话记录。
- **恢复会话。** [args.ts](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/cli/args.ts#L111) 识别 `-c` 或 `--continue`。[main.ts](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/main.ts#L480) 调用 [SessionManager.continueRecent](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/core/session-manager.ts#L1811-L1819)，定位当前目录最近的会话。[会话文件加载逻辑](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/core/session-manager.ts#L1037-L1044) 读取记录，[sdk.ts](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/core/sdk.ts#L210) 调用 `buildSessionContext()` 恢复上下文，再把 [existingSession.messages](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/core/sdk.ts#L409) 交给 Agent。
- **新建会话。** [交互层](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L3429-L3433) 识别 `/new` 后，调用 [handleClearCommand](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L7117-L7122)，通过 `runtimeHost.newSession()` 新建会话。项目配置和系统指令仍可加载，但新会话没有继承 A 的聊天消息。

## 三、功能定位结论

如果要改变文件读取范围或截断方式，我会先查看 `read.ts`。如果要调整恢复哪个历史会话，应查看 `session-manager.ts` 中的 `continueRecent` 和 `findMostRecentSession`。如果只是希望在界面上更醒目地显示工具结果，则应查看 `interactive-mode.ts` 的事件处理与渲染逻辑。三处分别处理文件内容、历史选择和终端展示。
