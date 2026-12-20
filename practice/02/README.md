# 实践课 2　组织建仓与 Pi Agent 源码分析

肖楚惟（egg1000-cpu）｜第 23 组

实践课 1 中，我用 `@hello.py` 提问后，看到了 `read hello.py` 和模型给出的结果。这次我重点阅读 **coding-agent、agent、ai** 三个模块，分析文件读取、工具调用和模型请求分别由哪部分代码负责。

## 1. 获取源码并核对版本

组长已在第 23 组的组织下建立 [小组仓库](https://github.com/liushuchang1/pi-hunnu-2026)。我从小组仓库获取源码，实际克隆地址为 https://github.com/liushuchang1/pi-hunnu-2026.git 。

![小组组织下的 Pi 仓库](images/group.png)

我在本地仓库中查看工作目录、远端和分支，并用 `git rev-parse HEAD` 记录完整提交号。下图和目录图来自本地 PowerShell 命令的输出记录。

![S1 本地目录、远端地址、分支与提交号](images/repository.png)

截图时已切换到小组开发分支 `feat/report`。当时它和本地 `main` 指向同一提交。我用 `git rev-parse main` 复核了完整编号，以下分析均以[这个版本](https://github.com/liushuchang1/pi-hunnu-2026/tree/593549132864d67b5e87a76234ead19af522ab1a)为准。

```text
593549132864d67b5e87a76234ead19af522ab1a
```

![项目根目录和 packages 下的子目录](images/tree.png)

## 2. 从根构建脚本确定分析范围

我在 [根目录 package.json](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/package.json) 中按顺序读取 `scripts.build` 的每一次目录切换，得到以下 11 个模块。

`telemetry` → `schema` → `chord` → `tui` → `codemode` → `mcp` → `ai` → `durable` → `env` → `agent` → `coding-agent`

目录中还能看到 `packages/evals`，但该版本的根构建脚本没有进入它执行构建，所以表中只列出另外 11 个目录。

## 3. 模块功能、构建产物和直接依赖

下表按构建顺序排列。表中的“常规编译”指运行 `tsc -p tsconfig.build.json`，在各包的 `dist/` 下生成 JavaScript 和类型声明。每行的配置链接可核对构建命令与依赖，源码链接可查看具体实现。

| 模块 | 主要功能 | 构建过程与产物 | 直接依赖的内部模块 | 依据 |
|---|---|---|---|---|
| `telemetry` | 为各包提供遥测事件与类型约束 | 常规编译 | 无 | [配置](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/packages/telemetry/package.json) · [源码](https://github.com/liushuchang1/pi-hunnu-2026/tree/593549132864d67b5e87a76234ead19af522ab1a/packages/telemetry/src) |
| `schema` | 把 JSON Schema 编译成校验函数 | 常规编译 | 无 | [配置](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/packages/schema/package.json) · [源码](https://github.com/liushuchang1/pi-hunnu-2026/tree/593549132864d67b5e87a76234ead19af522ab1a/packages/schema/src) |
| `chord` | 管理跨进程对象、存储与插件 | 常规编译 | telemetry、schema | [配置](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/packages/chord/package.json) · [源码](https://github.com/liushuchang1/pi-hunnu-2026/tree/593549132864d67b5e87a76234ead19af522ab1a/packages/chord/src) |
| `tui` | 差量渲染终端界面 | 常规编译 | 无 | [配置](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/packages/tui/package.json) · [源码](https://github.com/liushuchang1/pi-hunnu-2026/tree/593549132864d67b5e87a76234ead19af522ab1a/packages/tui/src) |
| `codemode` | 在沙箱内运行仅能调用指定工具的 JS | 常规编译 | 无 | [配置](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/packages/codemode/package.json) · [源码](https://github.com/liushuchang1/pi-hunnu-2026/tree/593549132864d67b5e87a76234ead19af522ab1a/packages/codemode/src) |
| `mcp` | 连接 MCP 服务并调用工具 | 常规编译 | 无 | [配置](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/packages/mcp/package.json) · [源码](https://github.com/liushuchang1/pi-hunnu-2026/tree/593549132864d67b5e87a76234ead19af522ab1a/packages/mcp/src) |
| `ai` | 统一模型目录、供应商与推理接口 | 生成并校验模型数据，编译并复制供应商数据 | telemetry、schema | [配置](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/packages/ai/package.json) · [源码](https://github.com/liushuchang1/pi-hunnu-2026/tree/593549132864d67b5e87a76234ead19af522ab1a/packages/ai/src) |
| `durable` | 持久化会话、任务和文档 | 常规编译 | telemetry、schema、chord、codemode、ai | [配置](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/packages/durable/package.json) · [源码](https://github.com/liushuchang1/pi-hunnu-2026/tree/593549132864d67b5e87a76234ead19af522ab1a/packages/durable/src) |
| `env` | 通过 SSH 连接远端执行环境 | 常规编译 | chord、durable | [配置](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/packages/env/package.json) · [源码](https://github.com/liushuchang1/pi-hunnu-2026/tree/593549132864d67b5e87a76234ead19af522ab1a/packages/env/src) |
| `agent` | 组织模型请求、工具调用及状态更新 | 常规编译 | schema、ai | [配置](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/packages/agent/package.json) · [源码](https://github.com/liushuchang1/pi-hunnu-2026/tree/593549132864d67b5e87a76234ead19af522ab1a/packages/agent/src) |
| `coding-agent` | 提供 CLI、交互模式、代码工具与会话管理 | 编译、复制主题和导出模板，再打包 dist/bundle/cli.js | tui、codemode、mcp、ai、agent | [配置](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/packages/coding-agent/package.json) · [源码](https://github.com/liushuchang1/pi-hunnu-2026/tree/593549132864d67b5e87a76234ead19af522ab1a/packages/coding-agent/src) |

## 4. 模块层级与依赖图

我用包名匹配每个模块 `package.json` 中的 `dependencies`，只画直接声明的内部运行依赖，排除开发依赖、可选依赖和外部库。箭头从使用方指向被依赖方。

层级按最长依赖路径划分。没有内部依赖的包处在基础层，每增加一层，就至少需要一个下层模块。例如，沿着 `coding-agent → agent → ai → schema` 向下追踪，依次经过应用入口、执行循环、模型接口和校验工具。另一条路径 `env → durable → chord → telemetry` 则体现了远程环境与持久化模块的关系。

[下载可编辑的 Mermaid 图源](modules.mmd)

```mermaid
flowchart LR
  P0["telemetry"]
  P1["schema"]
  P2["chord"]
  P3["tui"]
  P4["codemode"]
  P5["mcp"]
  P6["ai"]
  P7["durable"]
  P8["env"]
  P9["agent"]
  P10["coding-agent"]
  P2 --> P0
  P2 --> P1
  P6 --> P0
  P6 --> P1
  P7 --> P0
  P7 --> P1
  P7 --> P2
  P7 --> P4
  P7 --> P6
  P8 --> P2
  P8 --> P7
  P9 --> P1
  P9 --> P6
  P10 --> P3
  P10 --> P4
  P10 --> P5
  P10 --> P6
  P10 --> P9
```

## 5. 三个源码阅读问题

### 5.1 根目录和子模块的 npm run build 分别做什么？

在根目录运行时，npm 读取根目录的 `package.json`，依次进入各包运行同名脚本。根脚本用 `&&` 连接命令，前一项报错后，后面的构建就会停止。

进入子目录后，npm 读取该包自己的配置。例如 [ai 的构建脚本](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/packages/ai/package.json) 先通过 `generate-models` 生成模型目录，再执行 `build:offline`，校验模型数据、编译 TypeScript 并复制供应商数据。相比之下，[coding-agent](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/packages/coding-agent/package.json) 在非打包构建完成后，还会调用 [打包脚本](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/scripts/build-coding-agent-bundle.mjs) 生成命令行入口。

### 5.2 构建顺序与依赖有什么关系？

我把图中的每条边与根脚本的顺序逐一对照。这个版本中，每个内部依赖都排在使用方前面。例如，`ai` 依赖 `schema`，所以先构建 `schema`，再构建 `ai`。读依赖图时，箭头指向的包反而先构建。

相邻的模块不一定有依赖关系。例如，根脚本在 `chord` 之后立即构建 `tui`，但两者都没有在各自的运行依赖中声明对方。因此判断直接依赖要查包配置，单看构建顺序不够。

### 5.3 以读取 hello.py 为例，三个模块怎样分工？

1. **coding-agent 提供命令行和文件工具。** [cli.ts](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/packages/coding-agent/src/cli.ts#L6) 把命令行参数交给主程序。[read.ts](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/packages/coding-agent/src/core/tools/read.ts#L237) 定义了名为 `read` 的工具，负责实际读取本地文件。
2. **agent 组织多轮交互。** 在 [agent-loop.ts](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/packages/agent/src/agent-loop.ts#L279) 中可以看到工具调用的处理逻辑。模型请求读取文件后，循环调度工具，把返回的内容加入上下文，再继续请求模型。这样下一轮就有了代码正文。
3. **ai 提供模型接口和消息类型。** [ai 的公共入口](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/packages/ai/src/index.ts) 导出模型接口和相关类型。[agent 中的流式调用配置](https://github.com/liushuchang1/pi-hunnu-2026/blob/593549132864d67b5e87a76234ead19af522ab1a/packages/agent/src/stream-fn.ts) 允许宿主提供具体调用函数，因此循环可以处理模型回复，而无需在循环中写死某个服务商。

回看实践课 1，`read hello.py` 表明 Pi 调用了文件工具。模型拿到代码后，能根据 `add(2, 3)` 推断打印结果为 5。这个过程不需要运行 Python 解释器。图里还保留了 `coding-agent → ai`，因为应用包本身也直接声明了对 `ai` 的依赖。
