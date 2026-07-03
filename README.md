# Pucha Resource Aggregator

Pucha Resource Aggregator is a community-maintained index and navigation system for specialized sports and competitive event information resources. It is designed for sports analysts, data researchers, and enthusiasts who require rapid access to structured, curated external reference links related to regional competitive leagues, forecasting models, and statistical breakdowns. The project does not host primary data; instead, it provides a verified, version-controlled catalog of external URLs, along with tooling to validate their availability and categorize them by thematic domain. The primary goal is to reduce discovery friction and provide a reproducible baseline for downstream automation, scraping pipelines, or manual research workflows.

Target users include data journalists, academic researchers in sports economics, odds compilers, and hobbyist developers building composite dashboards. By centralizing a diverse set of domain-specific references into a single, machine-readable manifest, the project enables consistent cross-referencing and reduces the risk of link rot through periodic validation scripts. The repository also serves as a canonical entry point for new researchers needing to quickly understand the landscape of available public data sources in this niche.

## 功能概览

- **Curated Link Catalog** – Maintains a hand-verified list of external URLs, categorized by event type and geographic region, with metadata tags for content freshness and estimated update frequency.

- **Availability Health Checks** – Includes a Python-based validation script that periodically tests each URL for HTTP reachability, records response times, and flags broken or redirected links.

- **Structured Metadata Export** – Provides the link collection in multiple machine-readable formats including JSON, YAML, and CSV, suitable for ingestion into external databases or visualization tools.

- **Versioned Change Tracking** – Every addition, removal, or modification to the resource list is logged with a timestamp and contributor attribution, enabling full audit history.

- **Search and Filter Interface** – Offers a lightweight static HTML client-side search page that allows filtering by keyword, category, or status code without requiring a backend server.

- **Batch Update Automation** – Supports batch import from tab-separated files, allowing maintainers to update multiple entries simultaneously while preserving existing metadata.

- **Custom Tagging System** – Users can attach arbitrary key-value tags to each URL (e.g., `region=asia`, `sport=football`, `type=results`) for advanced grouping and querying.

- **Offline Cache Manifest** – Generates a recommended cache policy file for downstream proxies or CDNs, optimizing repeated access patterns.

## 应用场景

- **Competitive Intelligence Aggregation** – Analysts compiling pre-match and post-match statistics for regional Asian leagues can use the catalog as a starting point to gather disparate data from multiple sources, ensuring no major reference site is overlooked during initial data collection phases.

- **Academic Longitudinal Studies** – Researchers studying performance trends over multiple seasons can rely on the versioned history of the catalog to reproduce exactly which external links were considered valid at the time of their earlier analyses, improving study reproducibility.

- **Automated Monitoring Dashboards** – System administrators can integrate the health-check script with alerting tools (e.g., Prometheus or Nagios) to receive notifications when critical reference sites become unavailable, allowing rapid manual fallback.

- **Educational Workshops** – Instructors teaching web scraping or data journalism can use the curated list as a safe, pre-approved set of targets for student exercises, reducing the risk of trainees accidentally hitting rate-limited or forbidden endpoints.

- **Personal Bookmark Syncing** – Individual power users can clone the repository and maintain their private annotations on top of the public catalog, merging upstream updates via Git while preserving local notes.

## 快速开始

Clone the repository, install the minimal Python dependencies, and run the validation suite to verify all external links are accessible.

```bash
git clone https://github.com/pucha-resource/pucha-aggregator.git
cd pucha-aggregator
pip install -r requirements.txt
python validate.py --check-all
```

To generate the static search interface, run:

```bash
python build_static.py --output ./docs
```

Then open `./docs/index.html` in any modern browser. For batch updates, place a tab-separated file at `data/new_links.tsv` and execute:

```bash
python import_batch.py --file data/new_links.tsv --append
```

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|----------|----------|------|
| Python | 3.9 或更高 | 核心脚本运行环境，用于验证和构建工具 |
| pip | 22.0 或更高 | Python 包管理工具，用于安装 requirements |
| requests | 2.28.0 或更高 | HTTP 客户端库，用于执行健康检查请求 |
| pyyaml | 6.0 或更高 | YAML 序列化支持，用于导出元数据 |
| git | 2.30 或更高 | 版本控制，用于克隆仓库和提交变更记录 |
| make | 3.81 或更高 | 可选，用于自动化构建任务（如 `make check`） |
| shellcheck | 0.8.0 或更高 | 可选，用于验证辅助 shell 脚本的语法 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户手册 | `docs/user-guide.md` | 如何浏览、搜索和过滤资源列表？如何解读健康检查报告？ |
| 维护者手册 | `docs/maintainer-guide.md` | 如何添加新 URL？如何更新元数据？如何解决冲突的合并请求？ |
| 开发者参考 | `docs/developer-api.md` | 核心 Python 模块的函数签名是什么？如何扩展新的导出格式？ |
| 运维指南 | `docs/ops-runbook.md` | 如何部署健康检查的定时任务？如何配置告警阈值？ |
| 设计文档 | `docs/design-decisions.md` | 为什么选择这种目录结构？元数据模型的设计权衡是什么？ |
| 变更日志 | `CHANGELOG.md` | 每个版本发布了哪些新功能、修复了哪些缺陷？ |

## 资源列表

### 亚洲综合赛事资源

puchaojifenbang.asia

puchaoqianzhan.asia

puchaosaicheng.asia

puchaosheshoubang.asia

puchaozhugongbang.asia

### 专项联赛资源

putaoyayachaojiliansai.asia

ribenjliansai.asia

### 赛事结果资源

tuchaobisaijieguo.asia

## 项目结构

```
pucha-aggregator/
├── .github/                         # GitHub 工作流配置
│   └── workflows/
│       └── validate-daily.yml       # 每日定时健康检查 Action
├── bin/                             # 可执行脚本
│   ├── validate.py                  # 主验证器，检查所有 URL 可达性
│   └── build_static.py              # 生成静态 HTML 搜索页面
├── data/                            # 核心数据目录
│   ├── catalog.json                 # 主资源清单 (JSON)
│   ├── catalog.yaml                 # 同等内容的 YAML 副本
│   ├── archive/                     # 历史版本快照
│   │   ├── 2026-01-01.json
│   │   └── 2026-04-01.json
│   └── tags.csv                     # 标签定义表 (tag_id, display_name)
├── docs/                            # 生成的静态站点输出
│   ├── index.html                   # 搜索和过滤界面
│   └── assets/
│       └── style.css                # 最小化 CSS 主题
├── lib/                             # 可复用 Python 库
│   ├── checker.py                   # HTTP 状态检查逻辑
│   ├── parser.py                    # TSV/CSV 导入解析器
│   └── exporter.py                  # 多格式导出器 (JSON/YAML/CSV)
├── tests/                           # 单元测试
│   ├── test_checker.py
│   └── test_parser.py
├── .env.example                     # 环境变量模板 (代理设置、超时)
├── .gitignore
├── CHANGELOG.md
├── LICENSE                          # MIT 许可证
├── Makefile                         # 常用任务快捷方式 (check, build)
├── README.md                        # 本文档
└── requirements.txt                 # Python 依赖清单
```

## 贡献指南

1.  **Fork 仓库并创建功能分支** – 从主分支 checkout 一个新的分支，命名格式为 `feature/<short-description>` 或 `fix/<issue-number>`，确保分支名称具有描述性。

2.  **更新资源清单** – 编辑 `data/catalog.json`，遵循现有的 schema 结构（包含 `url`、`category`、`tags`、`status` 字段）。若新增 URL 属于全新类别，需同步更新 `data/tags.csv` 并添加对应的标签定义。

3.  **运行本地验证** – 在执行提交前，必须运行 `make check` 或 `python validate.py --check-new` 以验证新增条目是否可访问，且元数据格式正确。所有验证必须通过（绿标）才能继续。

4.  **编写变更日志条目** – 在 `CHANGELOG.md` 的 `[Unreleased]` 区块顶部添加简短的变更说明，注明修改类型（Added/Changed/Fixed）并附上您的 GitHub 用户名。

5.  **提交并创建 Pull Request** – 提交信息应遵循约定式提交规范（如 `feat: add new regional tag` 或 `fix: correct typo in URL`）。PR 描述中需链接相关的 Issue（若存在），并附上本地验证通过的截图或日志摘要。

## 常见问题

**Q: 我添加的 URL 验证不通过，但我知道该网站实际可以访问，为什么？**

A: 可能原因包括：目标站点启用了反爬机制（如 User-Agent 过滤）或临时限流。您可以尝试在 `.env` 文件中设置 `USER_AGENT` 和 `REQUEST_TIMEOUT` 环境变量来调整客户端行为。如果问题持续存在，请手动在浏览器中访问该 URL，并向项目维护者提交包含 HTTP 状态码和响应头信息的 Issue，以便我们调整验证策略。

**Q: 如何请求删除某个已收录的 URL？**

A: 如果某个链接已永久失效或迁移，请先确认该站点是否已更换新域名（可通过 WHOIS 查询）。若确定需要删除，请创建一个 Issue 并选择 `Resource Removal` 模板，提供删除理由和最后确认日期。维护者会在 7 天内审查并合并删除请求。如果只是暂时不可达，不会立即删除，而是标记为 `degraded` 状态并持续监控。

**Q: 我可以将这个项目用于商业产品吗？**

A: 可以。本项目采用 MIT 许可证，允许商业使用、修改和再分发，仅需保留版权声明即可。但请注意，本仓库仅提供外部链接的索引，不保证外部站点的内容合法性或可用性，您需自行承担因使用这些外部资源而产生的任何风险或责任。

## 许可证

MIT

> 外链数量: 8 | 生成时间: 2026-07-03 20:45:46
