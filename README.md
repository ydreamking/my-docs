# my-docs

本项目是《开源软件开发》课程实验七的实践成果，使用 MkDocs（Material 主题）编写静态技术文档，并通过 GitHub Actions 工作流自动构建、部署到 GitHub Pages。

## 网站地址

https://ydreamking.github.io/my-docs/

## 项目结构

- `docs/`：Markdown 文档源文件（首页、关于、指南、API 参考）
- `mkdocs.yml`：MkDocs 站点配置（站点名称、主题、导航）
- `.github/workflows/deploy.yml`：自动构建与部署工作流

## 本地运行

```bash
python -m pip install mkdocs-material
mkdocs serve
mkdocs build
```
