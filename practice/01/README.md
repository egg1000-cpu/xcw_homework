# 实践课 1　Pi Agent 安装与使用

肖楚惟（[egg1000-cpu](https://github.com/egg1000-cpu)）　｜　第 23 组

本次实验在 Windows 上使用 Pi v1.6.0。工作目录为 `D:\c2026.3.27\desk\bangong\class\git\pi-test`。我先配置 DeepSeek 完成对话，再用一个 Python 文件和一张桌面图标截图测试 Pi 如何获取上下文，最后安装界面插件和项目级 PPT Skill。

## 1. 安装与首次启动（S1）

我在安装器中选择默认的 `Install Pi`，安装完成后进入 `pi-test` 目录，运行 `pi`。启动界面左上角显示版本号，底部显示当前工作目录。

![S1a 安装器列出 pi.cmd 的安装位置](images/s1-installer.png)

![S1b Pi v1.6.0 在 pi-test 目录启动，提示没有可用模型](images/s1-start.png)

首次启动出现了 `No models available`。这时已经能进入 Pi 的交互界面，但还需要配置模型服务才能获得回复。

## 2. 配置模型并验证对话（S2）

我在登录菜单中选择 `Sign in with an API key`，配置 DeepSeek。Pi 提示已保存配置，并选中了 `deepseek-v4-pro`。

![S2a 选择 API Key 登录方式](images/s2-login.png)

第一次发送 `hello?` 时，服务返回 `402 Insufficient Balance`，表示余额不足。再次发送相同内容后，模型回复了“Hello! How can I help you today?”。从这两次请求可以看出，保存凭据和成功获得模型回复是两个需要分别验证的步骤。

![S2b 同一问题首次请求报错，重试获得实际回复，右下角显示模型名](images/s2-chat.png)

## 3. 切换模型与思考级别（S3）

我分两步切换设置，每次都查看右下角状态栏，确认具体改变了哪一项。

| 操作 | 当前模型 | 思考级别 |
| --- | --- | --- |
| 初次对话 | `deepseek-v4-pro` | `off` |
| 切换模型后 | `deepseek-flash` | `off` |
| 调整思考级别后 | `deepseek-flash` | `low` |

![S3a 模型列表中当前选中 Pro，另一个选项为 Flash](images/s3-models.png)

切换到 Flash 后，我问“请用一句话解释持续集成”。模型用一句话说明了频繁合并代码、自动构建和测试的关系。此时状态栏仍显示 `thinking off`。

![S3b Flash 回答持续集成问题](images/s3-flash.png)

接着我在思考级别菜单中将 `off` 调为 `low`，界面出现 `Thinking level: low`。

![S3c 思考级别菜单显示 off、low、high 和 max](images/s3-levels.png)

![S3d 切换完成后模型仍为 Flash，思考级别变为 low](images/s3-low.png)

一句话解释概念时，我更关注回答是否简洁，选择关闭额外推理。下一步需要根据代码推断输出，我选择了低级别推理。对于涉及多个文件的错误排查，我会考虑提高思考级别，并用运行结果检验判断。

## 4. 引用代码与识别图片

### 4.1 用 @ 引用 Python 文件（S4）

我用 `@hello.py` 指定文件，要求 Pi 解释代码功能和输出，不修改文件。文件内容如下。

```python
def add(a, b):
    return a + b

print(add(2, 3))
```

![S4 提问、read hello.py 工具记录与模型给出的输出](images/s4-code.png)

界面先显示 `read hello.py`，随后模型解释了函数的返回值。对照源码，`add(2, 3)` 返回整数 5，外层的 `print` 将它打印出来，与模型预测一致。截图记录的是读取文件并解释代码的过程。

### 4.2 对照小图片核验识别结果（S5）

我选用一张桌面快捷方式截图。图标下方的名称分成两行，可以用来核对识别结果。

![S5a 原图，DeepSeek Harness 桌面快捷方式](images/s5-original.png)

![S5b Pi 读取 PNG 文件并描述图标、箭头和名称](images/s5-read.png)

这次输入显示为本地 PNG 路径，随后出现了 `read` 记录。回复提到鲸鱼图标、蓝色快捷方式箭头和“DeepSeek Harness”，与原图一致。我尝试从剪贴板粘贴图片时，输入框仍然只显示文件路径，因此本次通过文件路径完成了识别测试。

## 5. 安装和加载 pi-compact-tools（S6）

我从 [Pi Packages](https://pi.dev/packages/pi-compact-tools) 选择了 `pi-compact-tools`。这个插件用于改变工具调用记录的显示方式。我关注的是 Claude 样式，它可以把多次文件读取和搜索记录分组，便于查看 Pi 操作过哪些文件。

![S6a 插件页面列出 Claude、Codex 和 Compact 三种显示样式](images/s6-package.png)

安装命令和核对命令如下。

```powershell
pi install npm:pi-compact-tools
pi list
```

![S6b 输入安装命令](images/s6-command.png)

![S6c 安装成功，用户包列表中出现 pi-compact-tools](images/s6-installed.png)

重新启动 Pi 后，`[Extensions]` 区域列出了 `pi-compact-tools:compact-tools.ts`，说明新会话已经加载该扩展。

![S6d 新会话的扩展列表](images/s6-loaded.png)

![S6e 重新加载扩展后发送问候并收到回复](images/s6-chat.png)

我先发送“你好”，确认新会话能正常对话。接着切换到 Claude 样式，界面提示 `Switched to claude style (saved to global settings).`，表示这项设置已经保存。

![S6f 切换 Claude 样式后，Bash 命令下方缩进显示执行结果](images/s6-claude.png)

为了观察工具调用的显示效果，我问 Pi 当前使用什么模型。Pi 调用了 Bash，命令下方缩进显示了执行结果，其中一行是 `PI_MODEL=deepseek-v4-pro`。其余五行默认折叠，界面提示可以按 `Ctrl+O` 展开。这样可以先看到命令和部分输出，需要时再查看完整结果。右下角的模型名仍然是 `deepseek-v4-pro`，说明 Claude 在这里指工具调用的显示样式。

## 6. 选做实验：安装项目级 PPT Skill

### 6.1 核对安装位置与目录结构（S7）

我让 Pi 从 [anthropics/skills](https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/pptx) 获取 `skills/pptx`，放入当前项目的 `.pi/skills/pptx/`，保留说明、许可证和脚本，并记录来源版本。

![S7a 给出安装要求，Pi 获取指定目录](images/s7-request.png)

![S7b 文件资源管理器中的项目路径与安装文件](images/s7-folder.png)

![S7c 终端显示目录树和 scripts 下的辅助脚本](images/s7-tree.png)

我在文件资源管理器中核对了 `SKILL.md`、`LICENSE.txt`、`scripts/` 和 `SOURCE.md`。其中 `SKILL.md` 描述技能的使用方法，`SOURCE.md` 记录来源和提交版本，脚本目录中可以看到 `slide_text.py` 和 `thumbnail.py` 等文件。

### 6.2 核对技能名称、用途和位置（S8）

在 `pi-test` 项目中，我向 Pi 提问：“请说明这个 Skill 的名称、用途和所在目录。” Pi 给出的名称是 `pptx`，并说明它可以创建、编辑和分析 PowerPoint 演示文稿。

![S8a Pi 返回技能名称、用途和安装目录](images/s8-description.png)

![S8b 提问及详细回复，包含任务、对应脚本和项目内路径](images/s8-details.png)

我把回复中的脚本名与 S7 的目录树逐一对照。用于提取幻灯片内容的 `slide_text.py` 和生成缩略图的 `thumbnail.py` 都能在 `scripts/` 下找到。回复给出的目录也与资源管理器中的 `pi-test\.pi\skills\pptx` 一致。本次记录了提问和回复，截图未包含启动时的技能列表和 `/skill:pptx` 命令。

## 7. 实验小结

这次实验中，我通过状态栏核对模型与思考级别，通过工具记录核对 Pi 读取了哪个文件。比如解释 `hello.py` 时，我能从 `read` 记录确认输入文件，再根据源码检查输出是否为 5。切换插件样式后，Bash 的输出可以折叠，查看较长的工具记录时更容易找到关键结果。
