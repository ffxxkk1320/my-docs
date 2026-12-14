# my-docs

《开源软件开发》课程实验七 —— 使用 MkDocs 编写静态技术文档，并通过 GitHub Actions 自动构建、部署到 GitHub Pages。

## 项目用途

- 使用 Markdown 组织课程实验文档与技术说明；
- 使用 MkDocs + Material 主题将文档构建为静态网站；
- 使用 GitHub Actions 工作流实现「推送即构建、构建即部署」的自动化流程。

## 目录结构

```text
my-docs/
├── docs/
│   ├── index.md          # 首页（含个人信息）
│   ├── about.md          # 关于本项目
│   ├── guide.md          # 使用指南
│   └── api.md            # API 参考
├── .github/
│   └── workflows/
│       └── deploy.yml    # 自动构建与部署工作流
├── mkdocs.yml            # MkDocs 站点配置
└── README.md
```

## 本地预览

```bash
python -m pip install mkdocs-material
mkdocs serve
```

## 网站地址

<https://ffxxkk1320.github.io/my-docs/>

## 部署说明

`main` 分支保存 Markdown 源文件与工作流配置；向 `main` 推送 `docs/**` 或 `mkdocs.yml` 的改动后，工作流会自动执行 `mkdocs build`，并把 `site` 目录推送到 `gh-pages` 分支供 GitHub Pages 发布。
