# 实践课 3　Pi Agent 源码安装与编译

肖楚惟（egg1000-cpu）｜第 23 组

实践课 1 中，我直接输入 `pi` 使用已安装的客户端。这次我从小组仓库获取源码，在本地安装依赖、编译项目，再分别验证编译产物和源码入口，最后用源码版 Pi 完成一次模型对话。

## 1. 检查开发环境（S1）

我在 Windows PowerShell 5.1 中检查了三个开发工具的版本。

| 命令 | 实际输出 | 本次用途 |
| --- | --- | --- |
| `node --version` | `v24.18.0` | 运行项目脚本和编译后的 JavaScript |
| `npm --version` | `11.16.0` | 安装工作区依赖、执行各包的构建脚本 |
| `git --version` | `git version 2.55.0.windows.1` | 获取源码并核对分支和提交版本 |

![S1 在 PowerShell 中检查三个工具的实际版本](images/s1-versions.png)

## 2. 获取并核对源码（S2）

本次使用[第 23 组的 Pi 仓库](https://github.com/liushuchang1/pi-hunnu-2026)，本地目录为 `D:\c2026.3.27\desk\bangong\class\git\pi-hunnu-2026`。

```powershell
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

![S2 工作目录、远端地址、当前分支和提交编号](images/s2-repository.png)

我检查了 `origin` 的拉取和推送地址，两者均指向 `https://github.com/liushuchang1/pi-hunnu-2026.git`。当前分支是 `main`，对应的[完整提交编号](https://github.com/liushuchang1/pi-hunnu-2026/commit/21a1e200d1eba9d89cda287fc4119bac62904acb)为 `21a1e200d1eba9d89cda287fc4119bac62904acb`。记录这个编号后，即使小组继续更新主分支，也可以定位到本次实验使用的代码。

## 3. 阅读配置，确定构建方式（S3）

### 3.1 Node.js 的版本要求

仓库根目录的 [package.json](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/package.json#L69-L71) 在 `engines.node` 中声明了 `>=22.19.0`。本机使用的 Node.js 24.18.0 满足这个要求。

![S3a 根配置中的 engines.node](images/s3-node.png)

### 3.2 npm 如何确定构建命令

在根目录执行 `npm run build` 时，npm 读取 [scripts.build](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/package.json#L15)。脚本先进入 `packages/telemetry` 执行该包的构建命令，成功后再进入 `schema`。命令之间的 `&&` 表示只有前一步成功才继续。

![S3b 根配置中 scripts.build 的起始部分](images/s3-build.png)

同一个命令在不同目录中会执行不同任务。例如，根目录的脚本安排多个子包的构建顺序，`telemetry` 包则调用 TypeScript 编译器。第 5 节的终端截图展示了根脚本的完整命令和第一个子包的实际输出。

## 4. 在根目录安装依赖（S4）

项目通过 npm workspaces 管理多个子包。我在仓库根目录统一执行了以下命令。

```powershell
npm install --ignore-scripts
```

npm 根据 `package.json` 和 `package-lock.json` 解析依赖，将所需的库和开发工具安装到项目的 `node_modules` 等目录，并关联工作区中的本地包。`--ignore-scripts` 跳过安装时自动触发的生命周期脚本，例如 `postinstall`，后续仍可主动执行构建命令。

![S4 npm 安装汇总、配置警告、弃用提示和审计结果](images/s4-install.png)

本次安装用时约 1 分钟，新增 334 个包，审计了 358 个包。终端同时显示了以下提示。

| 输出 | 我的判断与处理 |
| --- | --- |
| `Unknown project config "min-release-age-exclude"` | 当前 npm 未识别这一项目配置。我保留警告记录，继续检查后续构建是否能完成。 |
| `deprecated` | npm 提示 `prebuild-install@7.1.3` 和 `node-domexception@1.0.0` 已弃用。需要关注依赖维护情况。 |
| `19 vulnerabilities` | 审计报告列出 5 项中危、8 项高危、6 项严重问题。后续构建成功只能证明程序能构建和启动，这些风险仍需另行评估。 |

## 5. 编译源码并验证构建产物（S5）

### 5.1 从根脚本到子包编译

我在同一目录执行 `npm run build`。下图中，根脚本先打印了 11 个子包的构建顺序，随后 `telemetry` 执行 `tsc -p tsconfig.build.json`，再进入 `schema`。这与第 3 节读到的配置一致。

![S5a 根构建命令及前两个子包的输出](images/s5-start.png)

### 5.2 判断构建是否生成了可用文件

构建过程中反复出现 npm 配置警告。为了确认构建实际进行到了哪一步，我查看了最后一个子包 `coding-agent` 的日志。它完成了 TypeScript 编译、主题和模板等资源的复制，最终输出 `Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)`。

![S5b coding-agent 复制资源并生成包含 84 个文件的 bundle](images/s5-bundle.png)

接着我根据 [coding-agent 的 bin.pi 配置](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/packages/coding-agent/package.json) 检查入口文件，并让 Node.js 直接运行它。

```powershell
Test-Path .\packages\coding-agent\dist\bundle\cli.js
node .\packages\coding-agent\dist\bundle\cli.js --version
```

![S5c 打包完成，入口文件存在，运行本地构建产物显示版本 1.5.2](images/s5-version.png)

第一条命令返回 `True`，说明入口文件存在。第二条命令输出 `1.5.2`，说明 Node.js 能加载该文件并执行版本查询。两项检查分别验证了文件是否生成、生成的入口能否运行。

## 6. 启动本地源码版并完成对话（S6）

我先在仓库根目录检查源码版的版本，再启动交互界面。

```powershell
.\pi-test.bat --version
.\pi-test.bat
```

![S6a 从仓库根目录运行 pi-test.bat，显示 Pi 1.5.2](images/s6-launch.png)

两个入口都显示 `1.5.2`。为了确定运行的是哪一份代码，我还核对了启动路径。

| 入口 | 实际运行内容 | 适用场景 |
| --- | --- | --- |
| `.\pi-test.bat` | 经 [pi-test.ps1](https://github.com/liushuchang1/pi-hunnu-2026/blob/21a1e200d1eba9d89cda287fc4119bac62904acb/pi-test.ps1) 加载源码解析器，运行 `packages/coding-agent/src/cli.ts` | 修改源码后调试程序 |
| `node .\packages\coding-agent\dist\bundle\cli.js` | 运行打包生成的 JavaScript 文件 | 检查编译和打包结果能否启动 |

直接输入 `pi` 时，系统可能找到实践课 1 安装的全局客户端。这次使用带有 `.\` 的本地脚本，并核对脚本指向的源码路径，避免混淆两个版本。

进入交互界面后，我向模型提问：

> 请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。

![S6b 本地 main 分支下的提问、DeepSeek 模型信息与实际回复](images/s6-chat.png)

界面右下角显示模型为 `deepseek-v4-pro`。模型回复：

> 源码是程序员编写、人类可读的原始代码；编译产物是由编译器将源码转换生成、机器可直接执行的二进制或中间文件。

结合本次实验，我对这句话的理解更具体了。Pi 的源码入口是 TypeScript 文件 `src/cli.ts`，本次验证的构建产物是由 Node.js 运行的 JavaScript 文件 `dist/bundle/cli.js`，并不需要生成独立的 Windows 可执行文件。后续修改应在 `src` 中进行，直接改动 `dist` 可能会在下一次构建时被覆盖。
