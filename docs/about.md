# 关于本项目

本项目使用 MkDocs 生成技术文档，并通过 GitHub Actions 自动部署到 GitHub Pages。

本网站用于记录开源软件开发课程实验过程和个人学习成果。项目源代码（Markdown 文档、`mkdocs.yml` 配置和 `.github/workflows/deploy.yml` 工作流）保存在 `main` 分支，构建生成的 HTML 静态文件由工作流自动推送到 `gh-pages` 分支，再由 GitHub Pages 对外发布。

## 项目目标

- 掌握 Markdown 文档的组织与编写方法；
- 掌握 MkDocs 站点配置与 Material 主题的使用；
- 理解 CI/CD 中「构建」与「部署」两个阶段的划分；
- 掌握 GitHub Actions 工作流触发条件、权限与部署 Action 的配置。

## 技术栈

| 组件 | 作用 |
| --- | --- |
| MkDocs | 将 Markdown 转换为静态网站 |
| mkdocs-material | 提供 Material 风格的页面主题 |
| GitHub Actions | 自动执行构建与部署任务 |
| GitHub Pages | 托管构建后的静态网站 |

## 个人信息

- 班级：2024级计算机科学与技术8班
- 姓名：付潇凯
- 学号：202403050806
