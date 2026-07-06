# Changelog

本项目的所有重要变更记录。格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/) 规范。

---

## [v1.0.0] — 2026-07-06

### 🚀 新增

- **CI/CD 流水线就绪**：GitHub Actions 自动运行 Pytest → 生成 Allure/HTML 报告 → 发布到 GitHub Pages
- **.gitignore 规范**：排除 `reports/`、`logs/`、`__pycache__/`、`api-tests/` 等动态产物
- **项目记忆文件 (CLAUDE.md)**：14 节完整项目文档，含进度总览、踩坑记录、决策记录

### 🔧 变更

- 项目重命名为"精品零售Web系统E2E自动化测试与回归体系建设"
- `api-tests/` 从版本控制移除（Apifox 学习模块，不上传）

### 🐛 修复

- 修复 CI/CD 流水线 gh-pages 部署冲突与缺失凭证容错
- 修复质量门禁除零错误（0 条用例时跳过判定）
- 修复 Node 20 弃用警告
- 修复 `.gitignore` 文件名错误（`.gitignore.txt` → `.gitignore`，Git 此前未生效）
- 清理仓库中 84 个被误追踪的测试产物（截图/报告/日志/字节码）

---

## [v0.1.0] — 2026-06-21

### 🚀 新增

- 初始化 SwagLabs 自动化测试项目
- Pytest + Selenium 测试框架搭建
- 3 个测试模块：Login / Inventory / Checkout
- Page Object 模式 + YAML 配置驱动
- 禅道 REST API Bug 批量提交脚本
- Excel 测试资产企业级重构（83 条用例 / 13 条缺陷 / 4 Sheet）
- F12 Network 抓包方法论沉淀

---

## 版本规范

本项目遵循 [语义化版本](https://semver.org/lang/zh-CN/)：
- **主版本号**：项目架构级重构
- **次版本号**：新增测试模块或 CI/CD 能力
- **修订号**：Bug 修复、配置调整
