# xcw_homework

这是我的开源软件课程实践项目 2：使用 MkDocs Material 编写四页文档，并通过 GitHub Actions 自动部署到 GitHub Pages。

- 个人实验报告：[report/README.md](report/README.md)
- 最终网站：https://egg1000-cpu.github.io/xcw_homework/
- 源码仓库：https://github.com/egg1000-cpu/xcw_homework

## 目录说明

- `docs/`：网站源码，四页 Markdown 文档。
- `mkdocs.yml`：站点名称、导航和主题配置。
- `requirements.txt`：Python 依赖版本范围。
- `.github/workflows/deploy.yml`：自动构建与部署工作流。
- `report/`：个人实验报告和关键步骤截图。
- `site/`：构建产物，由 MkDocs 自动生成，已加入 .gitignore，不提交。

## 本地预览

```bash
python -m venv .venv
source .venv/Scripts/activate    # Windows Git Bash；PowerShell 用 .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m mkdocs serve
```

浏览器打开 http://127.0.0.1:8000/ 即可预览，按 Ctrl+C 停止。
