# 实践项目2：个人实验报告

> 填写说明：把【】里的内容替换成你的实际情况；截图保存到 `report/images/`，并用自己的话改写第 3、4 部分。

## 1. 基本信息

- GitHub 登录名：egg1000-cpu
- 个人仓库地址：https://github.com/egg1000-cpu/xcw_homework
- 最终网站地址：https://egg1000-cpu.github.io/xcw_homework/

## 2. 实践过程与关键截图

### 2.1 仓库创建

在 GitHub 上新建个人公开仓库 `xcw_homework`，所有者为 egg1000-cpu，可见性为 Public，默认分支为 main。创建完成后复制 HTTPS 克隆地址，在本地执行 `git clone`。

![个人仓库](images/01-repository.png)

### 2.2 项目结构与 MkDocs 配置

创建了 docs/、report/、.github/workflows/ 等目录。docs/ 放四页 Markdown；mkdocs.yml 用 nav 定义导航，路径相对于 docs/，所以写 index.md 而不是 docs/index.md。site/ 是构建产物，已写入 .gitignore。

![项目结构与 mkdocs.yml](images/02-structure.png)

### 2.3 本地构建或预览

在虚拟环境中安装 requirements.txt，执行 `python -m mkdocs build --strict`，再执行 `python -m mkdocs serve`，在 http://127.0.0.1:8000/ 逐页检查了导航、表格、代码块和页面间链接。

![本地构建或预览](images/03-local.png)

### 2.4 Pages 设置

在仓库 Settings → Pages → Build and deployment → Source 中选择 GitHub Actions 并保存；在 Settings → Actions → General 确认允许使用工作流。

![Pages 发布来源](images/04-pages-setting.png)

### 2.5 Actions 首次构建和部署

把源码 push 到 main 后，在 Actions 页面打开 Deploy MkDocs to GitHub Pages，确认 build 和 deploy 两个任务均成功。build 负责安装依赖并生成 site/，deploy 负责把产物发布到 Pages。

![首次部署成功](images/05-actions.png)

### 2.6 网站访问与四页导航检查

打开 https://egg1000-cpu.github.io/xcw_homework/ ，逐一访问首页、关于、使用指南、API 参考，确认导航、表格、代码块和返回链接都正常。

![公开网站效果](images/06-website.png)

### 2.7 第二次推送与自动更新验证

在 docs/index.md 增加一句本人编写的话，再次 `git push origin main`，没有点击手动运行。新的 Actions 运行成功后，刷新网站看到新增文字，说明自动更新链路生效。

- 对应提交链接：【粘贴 commit 链接】
- 对应 Actions 运行链接：【粘贴 Actions 运行链接】

![第二次推送与自动更新](images/07-autoupdate.png)

## 3. 问题与解决

【按实际情况填写：现象、关键日志、原因、解决操作；如果没遇到错误，写你核对过哪些日志和配置。】

## 4. 原理理解

1. docs/ 保存手写的 Markdown 源码，site/ 保存 MkDocs 生成的静态网页。site/ 每次构建都会重新生成，手工修改会被覆盖，因此不需要也不应该提交。
2. 当 push 到 main 且改动命中 docs/**、mkdocs.yml、requirements.txt 或工作流文件时自动运行；也可以在 Actions 页面手动触发 workflow_dispatch。
3. build 是准备阶段：取源码、配置 Python、安装依赖、构建并上传 site/；deploy 是发布阶段：等 build 成功后用 Pages 权限把产物发布成公开网站。
4. 不会。工作流的 paths 只包含文档、配置和工作流文件，report/README.md 不在其中，所以只改报告不会触发部署，这是为了避免无关改动浪费构建资源。
5. 因为本方案用官方 upload-pages-artifact + deploy-pages 动作直接上传并发布构建产物，部署权限由工作流中的 pages: write 和 id-token: write 授予，不需要通过 gh-pages 分支中转，也不需要访问令牌。
