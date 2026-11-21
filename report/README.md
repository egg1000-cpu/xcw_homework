# 实践项目2：个人实验报告

## 1. 基本信息

* **GitHub 登录名：** egg1000-cpu
* **个人仓库地址：** https://github.com/egg1000-cpu/xcw_homework
* **最终网站地址：** https://egg1000-cpu.github.io/xcw_homework/

## 2. 实践过程与关键截图

### 2.1 仓库创建

登录 GitHub，创建名为 `xcw_homework` 的公开仓库，默认分支为 `main`，用于保存项目文件和实验报告。

![个人仓库](images/1.png)

### 2.2 项目结构与 MkDocs 配置

在项目中创建 `docs` 文件夹，编写首页、关于、使用指南和 API 参考四个 Markdown 页面。

使用 `mkdocs.yml` 配置网站名称、Material 主题及页面导航，并通过 `requirements.txt` 管理依赖。

![项目结构与配置](images/2-1.png)![项目结构与配置](images/2-2.png)

### 2.3 本地构建或预览

在终端安装依赖并运行 MkDocs：

```bash
python -m pip install -r requirements.txt
python -m mkdocs build --strict
python -m mkdocs serve
```

通过浏览器访问 `http://127.0.0.1:8000/`，检查网站内容和导航是否正常。

![本地预览](images/3.png)

### 2.4 Pages 设置

进入仓库的 **Settings → Pages**，将 Build and deployment 中的 Source 设置为 **GitHub Actions**，用于自动发布网站。

![Pages设置](images/4.png)

### 2.5 Actions 首次构建和部署

在 `.github/workflows/deploy.yml` 中配置自动部署流程。

工作流分为 `build` 和 `deploy` 两个任务，分别负责构建网站和发布网站。

第一次运行失败，修改 Pages 设置后重新运行，最终部署成功。

![Actions部署成功](images/5.png)

### 2.6 网站访问与四页导航检查

部署完成后，访问：

https://egg1000-cpu.github.io/xcw_homework/

网站能够正常打开，首页、关于、使用指南、API 参考四个页面均可通过导航访问。

![网站访问](images/6-1.png)![网站访问](images/6-2.png)![网站访问](images/6-3.png)![网站访问](images/6-4.png)

### 2.7 第二次推送与自动更新验证

修改 `docs/index.md`，增加“自动部署验证”内容，然后提交并推送到 `main` 分支。

推送后，GitHub Actions 自动触发并成功部署。刷新网站后，可以看到新增的内容，说明自动更新成功。

* **对应提交链接：** https://github.com/egg1000-cpu/xcw_homework/commit/276c0868456eb28be5d50a3d9dcc3fd6430f659b
* **对应 Actions 运行链接：** https://github.com/egg1000-cpu/xcw_homework/actions/runs/44895987315

![第二次自动部署](images/7-1.png)![第二次自动部署](images/7-2.png)

![网站更新结果](images/7-3.png)

## 3. 问题与解决

**问题现象：** 第一次运行 GitHub Actions 时，出现红色错误标识，网站部署失败。

**关键日志：**

```text
Get Pages site failed.
Please verify that the repository has Pages
enabled and configured to build using GitHub Actions.
```

**问题原因：** GitHub Pages 的部署来源没有正确配置。

**解决方法：** 进入 Settings → Pages，将 Source 设置为 GitHub Actions，然后重新运行工作流，最终部署成功。

通过这次问题排查，我学会了查看 Actions 错误日志并根据提示修改配置。


## 4. 原理理解

### 4.1 docs/ 和 site/ 各保存什么？为什么不用手工修改 site/？

`docs/` 保存 Markdown 源文件，`site/` 保存 MkDocs 自动生成的静态网页文件。

因为每次构建都会重新生成 `site/`，所以只需要修改 `docs/` 中的文件。

### 4.2 本次工作流在什么情况下自动运行？

当修改 `docs/`、`mkdocs.yml` 等指定文件并推送到 `main` 分支时，GitHub Actions 会自动运行。此外，也可以手动触发。

### 4.3 build 与 deploy 两个任务有什么区别？

`build` 负责安装依赖、生成静态网站并上传构建产物。

`deploy` 负责将构建产物发布到 GitHub Pages。

### 4.4 只修改 report/README.md 会触发部署吗？为什么？

不会。因为工作流设置了 `paths` 路径过滤，`report/README.md` 不在自动触发的文件范围内。

### 4.5 本次方案为何无需创建 gh-pages 分支？

因为本次使用 GitHub Actions 部署，通过 `upload-pages-artifact` 和 `deploy-pages` 直接发布网站，不需要额外创建 `gh-pages` 分支。
