# SwagLabs-Pytest-Selenium v1.0.0

> 🎯 精品零售Web系统 E2E 自动化测试与回归体系建设 — 首个正式版本
>
> 📅 2026-07-06 | 🧪 5 个测试函数 × 3 个模块 | 🔄 GitHub Actions CI/CD 就绪

---

## 📦 版本概要

本版本标志着 SwagLabs 自动化测试项目从"本地脚本"升级为具备**持续集成 (CI) / 持续部署 (CD)** 能力的工程化项目。

| 指标 | 数值 |
|------|------|
| 测试用例总数（Excel 资产） | 83 条 (11 模块) |
| Pytest 自动化测试函数 | 5 个 (Login / Inventory / Checkout) |
| 确认 Bug | 13 条 (DEF-001 ~ DEF-013) |
| 测试通过率 | 80.7% (67/83) |
| 禅道已提交 | 13 条 (Bug #73 ~ #97) |
| CI/CD 流水线 | ✅ 就绪 |

---

## 🚀 CI/CD 架构

```
Git Push ──► GitHub Actions
                │
                ├─ 1. Checkout + Python 3.12
                ├─ 2. pip install -r requirements.txt
                ├─ 3. 切换 Chrome Headless (CI 适配)
                ├─ 4. 安装 Allure CLI 2.33.0
                ├─ 5. pytest --reruns=1 --html=... --alluredir=...
                ├─ 6. 生成 Allure HTML 报告
                ├─ 7. 上传产物 (保留 30 天)
                └─ 8. 发布到 GitHub Pages ──► 🌐 在线报告
```

- **测试报告 (GitHub Pages)**: [https://jjc-jj.github.io/SwagLabs-Pytest-Selenium/allure-report/](https://jjc-jj.github.io/SwagLabs-Pytest-Selenium/allure-report/)
- **CI 工作流**: [`.github/workflows/main.yml`](https://github.com/jjc-jj/SwagLabs-Pytest-Selenium/blob/main/.github/workflows/main.yml)
- **触发方式**: Push 到 main / Pull Request / 手动触发

---

## 📁 项目结构

```
SwagLabs-Pytest-Selenium/
├── .github/workflows/main.yml       ← CI/CD 流水线定义
├── automation/
│   ├── config/config.yaml           ← YAML 驱动配置 (Chrome/Edge/代理)
│   ├── pages/                       ← Page Object 模式 (5 个页面类)
│   ├── testcases/                   ← Pytest 用例
│   │   ├── test_login.py            ← 登录模块 (成功 + 异常场景)
│   │   ├── test_inventory.py        ← 商品列表排序验证
│   │   └── test_checkout.py         ← 结账流程 + 购物车同步
│   ├── utils/
│   │   ├── driver_factory.py        ← 企业级 WebDriver 工厂
│   │   └── settings.py             ← 配置单例
│   ├── data/                        ← JSON/YAML 测试数据
│   ├── pytest.ini                   ← 自定义 markers (smoke/regression/...)
│   └── requirements.txt
├── 测试用例/                         ← Excel 测试资产 (83 条用例)
├── 测试文档/                         ← 执行日志 + 项目方案
├── 架构图与抓包/                      ← Mermaid 流程图 + HAR 抓包
├── CHANGELOG.md                     ← 版本变更日志
└── CLAUDE.md                        ← 项目记忆文件
```

---

## 🔧 本地运行

```bash
# 1. 克隆仓库
git clone https://github.com/jjc-jj/SwagLabs-Pytest-Selenium.git
cd SwagLabs-Pytest-Selenium

# 2. 安装依赖
pip install -r requirements.txt

# 3. 运行测试 (Edge 浏览器 — 国内直连)
cd automation
pytest testcases/ -v --tb=short

# 4. 生成 HTML 报告
pytest testcases/ --html=reports/report.html --self-contained-html

# 5. 生成 Allure 报告
pytest testcases/ --alluredir=reports/allure-results --clean-alluredir
allure generate reports/allure-results -o reports/allure-report --clean
allure open reports/allure-report
```

---

## 📊 缺陷概览 (13 条)

| 严重程度 | 数量 | 示例 |
|---------|:--:|------|
| 严重 | 5 | DEF-001 登录错误提示不明确 / DEF-004 结账金额计算错误 |
| 一般 | 5 | DEF-003 商品排序不稳定 / DEF-009 购物车徽章延迟同步 |
| 轻微 | 3 | DEF-007 页面标题不一致 / DEF-010 按钮 hover 无反馈 |

全部 13 条已通过 REST API 批量提交至禅道 (Bug #73 ~ #97)。

---

## 🎓 技术栈

| 层级 | 技术 |
|------|------|
| 测试框架 | Pytest 9.x + Selenium 4.45 |
| 报告 | Allure 2.33 + pytest-html |
| CI/CD | GitHub Actions (ubuntu-latest) |
| 配置管理 | YAML 驱动 (PyYAML) |
| 页面模式 | Page Object Model |
| 浏览器 | Edge 149 (本地) / Chrome Headless (CI) |
| 缺陷管理 | 禅道 REST API |
| 测试资产 | Excel (openpyxl) |

---

## 🔜 下一步

- [ ] 补齐购物车 / 安全测试 / 边界值测试模块 Pytest 用例
- [ ] 对接 GitHub Actions 质量门禁（通过率 < 阈值 → 阻塞 PR）
- [ ] 测试报告自动通知（企业微信/Slack Webhook）
- [ ] 第七阶段：测试总结报告
