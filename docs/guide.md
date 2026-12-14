# 使用指南

本文档说明本项目的完整使用流程，从本地编写文档到网站自动发布。

## 一、本地编写与预览

1. 使用 Markdown 编写文档内容，源文件统一放在 `docs` 目录中；
2. 在项目根目录安装依赖：

    ```bash
    python -m pip install mkdocs-material
    ```

3. 启动本地预览服务：

    ```bash
    mkdocs serve
    ```

4. 浏览器访问 `http://127.0.0.1:8000` 查看效果，修改 Markdown 后页面会自动刷新。

## 二、提交与自动部署

1. 将修改后的文档推送到 GitHub 的 `main` 分支；
2. GitHub Actions 读取 `.github/workflows/deploy.yml`，自动检出代码、配置 Python 环境；
3. 工作流执行 `python -m pip install mkdocs-material` 安装 MkDocs 及主题；
4. 工作流执行 `mkdocs build`，构建结果生成在 `site` 目录中；
5. 部署 Action 将 `site` 目录的内容推送到 `gh-pages` 分支；
6. 通过 GitHub Pages 访问部署后的网站：<https://ffxxkk1320.github.io/my-docs/>。

## 三、常见问题

- **推送后工作流没有运行**：检查本次提交是否修改了 `docs/**` 或 `mkdocs.yml`，因为 `paths` 限定了触发范围。
- **部署步骤提示权限不足**：在仓库 `Settings → Actions → General → Workflow permissions` 中选择 `Read and write permissions`。
- **页面样式缺失**：确认 `mkdocs.yml` 中 `theme.name` 为 `material`，且工作流已安装 `mkdocs-material`。
- **网站打不开**：确认 `gh-pages` 分支中已生成 HTML 文件，并等待 1—2 分钟让 Pages 完成发布。

## 个人信息

- 班级：2024级计算机科学与技术8班
- 姓名：付潇凯
- 学号：202403050806

> 部署触发记录：2026-12-14 18:27:04 修改本文档以验证 GitHub Actions 自动部署流程。
