# 使用指南

1. 修改 docs 目录中的 Markdown 文件。
2. 在本地预览并检查页面及链接。
3. 提交修改并推送到 main 分支。
4. 在 Actions 页面查看构建与部署状态。
5. 打开网站检查内容是否更新。

## 常用命令

- `python -m mkdocs serve`：本地预览，默认地址 http://127.0.0.1:8000/。
- `python -m mkdocs build --strict`：构建网站并严格检查警告，有任何警告都会失败。
- `python -m venv .venv`：创建独立的 Python 虚拟环境。

## 我的检查清单

每次改完文档，我会按这个顺序核对：

| 检查项 | 目的 |
| --- | --- |
| 四页标题和正文是否完整 | 避免空页面 |
| 导航链接是否能互相跳转 | 验证 nav 配置 |
| 表格和代码块是否渲染正常 | 验证 Markdown 语法 |
| Actions 的 build 和 deploy 是否成功 | 确认自动部署完成 |
| 网站是否出现最新修改 | 验证自动更新生效 |

如果构建失败，先在本地执行 `python -m mkdocs build --strict`，根据报错定位缺失文件或链接问题。回到[首页](index.md)。
