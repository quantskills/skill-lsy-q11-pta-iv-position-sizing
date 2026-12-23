---
name: skill-lsy-q11-pta-iv-position-sizing
description: Compare fixed sizing, historical volatility (HV), pure implied volatility (IV), and HV+IV position sizing on a frozen PTA futures trend strategy across 2025 exploration and 2026 out-of-sample periods. Use when evaluating whether options IV improves futures sizing.
quantSkills:
  schema_version: "2.0.0"
  organization: quantskills
  organization_url: https://github.com/quantskills
  repository: skill-lsy-q11-pta-iv-position-sizing
  repository_url: https://github.com/quantskills/skill-lsy-q11-pta-iv-position-sizing
  project_type: skill
  license: GPL-3.0-only
  maintainer: LiangShuYuan / 熊出来没
  catalog:
    category: "05"
    subcategory: 05.position-orders
  workflow:
    primary_stage: backtesting
    workflow_stages:
    - feature-engineering
    - portfolio-construction
    - backtesting
    - risk
  tags:
  - futures
  - pta
  - implied-volatility
  - position-sizing
  - options
  requires: []
  summary_zh: 在冻结 PTA 趋势策略上对照固定仓位、HV、纯 IV 与 HV+IV 仓位规则，覆盖多档成本、滞后与 2026 样本外检验。
  summary_en: Compares fixed, HV, pure IV, and HV+IV position sizing on a frozen PTA futures trend strategy across 2025–2026 OOS periods.
  status: active
  validation_level: listed
  maintainer_type: community
  platforms:
  - cursor
  - claude-code
  - codex
  - hermes
  - openclaw
  interface:
    mode: natural-language
---

# 隐含波动率信息是否改善期货仓位管理 (`skill-lsy-q11-pta-iv-position-sizing`)

> **量枢院（LiangShuYuan）社区共创项目** · 期次：`LSY-04` · 任务编号：`LSY04-Q11` · 成员作者：**熊出来没**

## 定位与适用场景

- **中文简介**：在冻结 PTA 趋势策略上对照固定仓位、HV、纯 IV 与 HV+IV 仓位规则，覆盖多档成本、滞后与 2026 样本外检验。
- **English Summary**: Compares fixed, HV, pure IV, and HV+IV position sizing on a frozen PTA futures trend strategy across 2025–2026 OOS periods.
- **触发与适用场景**：Compare fixed sizing, historical volatility (HV), pure implied volatility (IV), and HV+IV position sizing on a frozen PTA futures trend strategy across 2025 exploration and 2026 out-of-sample periods. Use when evaluating whether options IV improves futures sizing.

## 仓库入口与结构

核心文档与证据入口：

- [`README.md`](README.md)
- [`README.en.md`](README.en.md)
- [`REPORT.md`](REPORT.md)
- [`EVIDENCE-INDEX.md`](EVIDENCE-INDEX.md)
- [`DATA-ALIGNMENT.md`](DATA-ALIGNMENT.md)
- [`成果说明.md`](成果说明.md)

主要目录：`platform/`、`results/`、`workflow/`

## 多端运行时兼容（5 Runtimes）

| 运行时 | 加载入口 | 说明 |
|---|---|---|
| Claude Code | 根目录 `SKILL.md` | 直接读取声明、仓库文档与脚本目录 |
| Codex | 根目录 `SKILL.md` | 作为规范入口指导任务执行与复现 |
| Cursor | 根目录 `SKILL.md` | 结合仓库规则与脚本运行研究流程 |
| Hermes | 根目录 `SKILL.md` | 便携加载并遵守下方风险边界约束 |
| OpenClaw | 根目录 `SKILL.md` | 按声明的分类与工作流阶段调用 |

## 风险边界、社区声明与开源协议

- **数据来源（Data Source）**：CZCE PTA futures and PTA options market data sourced via PandaData with archived platform receipts (`platform/2025/`, `platform/2026/`).
- **核心假设（Assumptions）**：Options IV snapshots are aligned strictly to pre-decision availability timestamps (`DATA-ALIGNMENT.md`); margin is assumed sufficient during option exercise scenarios.
- **关键参数（Parameters）**：Frozen trend signal parameters, HV/IV lookback windows, volatility targets, term-structure thresholds, and four-tier commission/slippage schedules.
- **适用限制（Limitations）**：Single-commodity scope (PTA) on daily bars cannot verify synchronous intraday option-leg execution or order-book slippage around expiry.
- **风险边界（Risk Boundary）**：Futures and options carry leverage, expiry-assignment, and liquidity risks; comparative sizing metrics are strictly for quantitative research.
- **研究与教育用途 / 非投资建议**：本项目仅用于量化研究与教育学习，**不构成任何投资建议**、交易推荐或收益承诺；历史回测与样本分析不代表未来表现。
- **社区项目声明**：本项目为量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **熊出来没** 贡献的 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：[GNU GPL-3.0-only](LICENSE)
