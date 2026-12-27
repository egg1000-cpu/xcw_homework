# 实践课 4　Pi Agent 模型调用与运行流程

肖楚惟（egg1000-cpu）｜第 23 组｜[小组代码仓库](https://github.com/liushuchang1/pi-hunnu-2026)

同样是输入一句话，解释 Git 分支只用了一轮模型调用，读出本地文件里的代号却用了两轮。为了弄清多出的一轮发生在哪里，我在 Agent 循环中增加了两处日志，并对照终端输出和 Pi 保存的会话记录分析执行过程。

## 1. 在 Agent 循环中增加两处日志

修改文件为 `packages/agent/src/agent-loop.ts`。下列代码差异以 [main 分支的实验版本](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/agent/src/agent-loop.ts) 为基准，行号指修改前的位置。

### 1.1 记录模型请求（S1）

在原第 412 行的 `streamFunction` 调用前插入日志。每出现一条这样的记录，就表示 Agent 到达了一次准备请求模型的位置。是否成功获得回复，还要结合后续消息判断。

```diff
+ console.error("[P4] Agent 即将请求模型"); // 新增
  const response = await streamFunction(config.model, llmContext, {
```

![S1 在调用 streamFunction 前打印日志](images/s1-model.png)

### 1.2 记录工具结果写入上下文（S2）

在原第 284 行的 `currentContext.messages.push(result)` 后面增加第二条日志。日志放在循环内部，每写入一条工具结果就打印一次。一次模型请求可能触发多个工具，因此不能用工具结果条数代替模型调用轮数。

```diff
  for (const result of toolResults) {
      currentContext.messages.push(result);
+     console.error("[P4] 工具结果已加入上下文"); // 新增
      newMessages.push(result);
  }
```

![S2 日志位于写入上下文之后，仍在 for 循环内部](images/s2-context.png)

## 2. 重新编译并启动

### 2.1 处理构建时的网络错误（S3）

我在实践课 3 使用的小组仓库根目录执行 `npm run build`。构建进行到 `packages/ai` 时，生成模型目录的脚本连接 `radius.pi.dev:443`，在建立 TLS 连接前断开，报错 `ECONNRESET`。这次构建以错误码 1 中断。

![S3a 在项目根目录执行 npm run build](images/s3-build.png)

![S3b generate-models 获取 Radius 目录失败](images/s3-error.png)

实践课 3 已经生成了模型目录，因此我复用已有数据重新构建。离线构建只省去了重新获取模型目录的步骤，后续与 DeepSeek 对话仍需联网。

```powershell
npm run build:offline
$LASTEXITCODE
```

![S3c 构建生成 84 个文件，PowerShell 显示退出码 0](images/s3-success.png)

构建结束时，终端显示打包产物共 84 个文件、9.4 MiB，退出码为 `0`。调试时我还发现，首次问答虽然有回复，界面上却没有新增日志。当时磁盘上的源码与编译产物中都查不到 `[P4]`。重新保存源码并编译后，两处日志才出现在 `packages/agent/dist/agent-loop.js` 中。由此可见，检查构建退出码和确认改动已进入产物是两个不同的步骤。

### 2.2 启动本地编译产物（S4）

```powershell
node .\packages\coding-agent\dist\cli.js
```

![S4 Pi 1.5.2 启动界面、当前目录、模型与思考级别](images/s4-start.png)

Pi 界面显示版本为 `1.5.2`，工作目录是本地 `pi-hunnu-2026` 仓库。两次提问均使用 `deepseek-v4-pro`，思考级别为 `high`。

## 3. 两次提问的运行记录

下文分别列出截图保留的日志和会话记录可核对的调用过程。

### 3.1 实验 A：直接问答（S5）

**输入**

> 请直接用一句话解释什么是 Git 分支。

**截图中的日志**

```text
[P4] Agent 即将请求模型
```

**最终回复**

> Git 分支是仓库中一条可独立演进、最终可合并回主线的开发线，让你在不影响主干代码的前提下并行尝试和修改。

![S5 解释 Git 分支，界面保留一条模型请求日志](images/s5-direct.png)

从提问到最终回复，Pi 的会话记录中只有一条模型消息，没有工具调用或工具结果。本次共进入 **1 轮模型调用**。

### 3.2 实验 B：读取本地文件（S6）

项目根目录的 `practice4.txt` 只有一行，内容为 `XCW-P4-38F167A2`。我只在指令中提供文件名，让 Pi 自行取回内容。

**输入**

> 请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。

**截图中可见的日志，按显示顺序抄录**

```text
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

**最终回复**

> 文件中的实验代号是 `XCW-P4-38F167A2`。

![S6 读取一个文件，返回代号并显示工具结果写入和后续模型请求](images/s6-read.png)

截图中工具记录折叠为 `Read 1 file`，只保留了循环后半段的两条日志。为了核对第一次请求和具体文件，我对照了 Pi 保存的会话记录。以下按消息顺序摘录关键字段，时间为 UTC。

| 时间 | 消息类型 | 观察结果 |
| --- | --- | --- |
| 15:49:22 | 用户输入 | 指定文件名，没有给出代号 |
| 15:49:25 | 第 1 轮模型回复 | `stopReason=toolUse`，请求调用 `read`，参数为 `practice4.txt` |
| 15:49:25 | 工具结果 | `toolResult` 返回 `XCW-P4-38F167A2` |
| 15:49:26 | 第 2 轮模型回复 | `stopReason=stop`，给出与文件一致的代号 |

因此，B 共进入 **2 轮模型调用**，中间执行了 **1 次文件读取**。截图里的“工具结果已加入上下文”排在“Agent 即将请求模型”之前，对应工具返回后发起第二轮请求的过程。

## 4. 对比与运行流程

| 对比项 | A：解释 Git 分支 | B：读取实验代号 |
| --- | --- | --- |
| 回答所需信息 | Git 概念 | 本地文件中的具体内容 |
| 模型调用轮数 | 1 | 2 |
| 工具调用 | 无 | 1 次 `read` |
| 第一轮模型输出 | 最终回答 | 读取文件的请求 |
| 最终结果 | 一句话解释分支 | 返回与文件一致的实验代号 |

### 4.1 谁实际读取了文件？

远程模型提出要调用 `read`，并给出文件路径。`agent` 调度工具，实际访问本地文件系统的是 `coding-agent` 提供的 [read 工具](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/src/core/tools/read.ts)。在 B 的记录中，代号首次出现在工具返回的消息里。

### 4.2 第二轮模型请求多带了什么？

相对于第一轮，第二轮的上下文增加了模型提出的工具调用请求，以及与之对应的工具结果。前者说明要读哪个文件，后者带回实际的代号。`agent` 将工具结果写入消息列表后，再通过模型接口发送更新过的上下文。模型这时才有足够的信息给出代号。

### 4.3 两条执行路径

```mermaid
sequenceDiagram
    participant C as coding-agent（界面与本地工具）
    participant A as agent（循环与上下文）
    participant I as ai（模型接口）
    participant M as 远程模型服务
    C->>A: 提交用户输入
    A->>I: 第一轮请求
    I->>M: 发送上下文
    alt A 直接问答
        M-->>I: 返回 Git 分支的解释
        I-->>A: 最终回答
        A-->>C: 显示回答
    else B 读取文件
        M-->>I: 请求 read 读取 practice4.txt
        I-->>A: 传回工具调用请求
        A->>C: 调度本地 read 工具
        C-->>A: 返回文件中的实验代号
        Note over A: 工具结果加入上下文
        A->>I: 第二轮请求
        I->>M: 附上工具调用请求和读取结果
        M-->>I: 返回实验代号
        I-->>A: 最终回答
        A-->>C: 显示回答
    end
```

这次对比中，用户两次都只发出一条指令，但 B 的第一次模型回复用来请求文件，第二次才给出答案。判断模型调用轮数时，需要把模型消息、工具结果和最终回复按顺序对应起来。
