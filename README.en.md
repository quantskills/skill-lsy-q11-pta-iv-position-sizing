[简体中文](README.md) | English

> **LiangShuYuan (量枢院) Community Contribution** · Contributor: **熊出来没** · Program: Cohort 4 (LSY-04) (`LSY04-Q11`)  
> [LiangShuYuan](https://lsy.quant789.com/) is an AI quantitative research co-creation community in the PandaAI ecosystem (independent of and not subordinate to QuantSkills). Full community showcase: [quantskills/LiangShuYuan](https://github.com/quantskills/LiangShuYuan).

# PTA Futures Implied-Volatility Position Sizing Skill

A controlled single-asset (CZCE PTA futures + PTA options) position-sizing study comparing Fixed, Historical Volatility (HV), Implied Volatility (IV), and combined HV+IV sizing rules on top of an identical frozen trend signal. Covers 2025 exploratory comparisons, 2026 out-of-sample tests, four transaction-cost tiers, availability-lag checks, term-structure inversion rules, and FOMC option-exit ablations.

## Key Highlights

- Holds the underlying trend signal fixed so return, drawdown, and turnover differences isolate the sizing rule itself.
- Includes full QuantStudio platform run records, PandaData receipts, alignment specs (`DATA-ALIGNMENT.md`), and reference outputs (`results/`).
- Evaluates 2025 IS vs. 2026 OOS performance across four cost tiers plus option exercise and liquidity constraints.

## Entrypoint & Repository Layout

- **Canonical Declaration**: [`SKILL.md`](SKILL.md)
- **Primary Chinese Documentation**: [`README.md`](README.md)

### Top-Level Files & Directories

- `platform/`
- `results/`
- `workflow/`
- `.gitignore`
- `DATA-ALIGNMENT.md`
- `EVIDENCE-INDEX.md`
- `LICENSE`
- `PACKAGE.md`
- `README.en.md`
- `README.md`
- `REPLAY-SHA256SUMS`
- `REPORT.md`
- `REVIEW.md`
- `SHA256SUMS`
- `SKILL.md`
- `成果说明.md`
- `提交清单.md`

## Multi-Runtime Compatibility

| Runtime | Entrypoint | Notes |
|---|---|---|
| Claude Code | `SKILL.md` | Load the root declaration and inspect local docs/scripts |
| Codex | `SKILL.md` | Use root declaration and scripts for reproducible execution |
| Cursor | `SKILL.md` | Reference root declaration alongside repository workflows |
| Hermes | `SKILL.md` | Portable root declaration with explicit risk boundaries |
| OpenClaw | `SKILL.md` | Invoked by declared catalog category and workflow stage |

## Quant Risk & Methodological Boundaries

- **Data Source**: CZCE PTA futures and PTA options market data sourced via PandaData with archived platform receipts (`platform/2025/`, `platform/2026/`).
- **Assumptions**: Options IV snapshots are aligned strictly to pre-decision availability timestamps (`DATA-ALIGNMENT.md`); margin is assumed sufficient during option exercise scenarios.
- **Parameters**: Frozen trend signal parameters, HV/IV lookback windows, volatility targets, term-structure thresholds, and four-tier commission/slippage schedules.
- **Limitations**: Single-commodity scope (PTA) on daily bars cannot verify synchronous intraday option-leg execution or order-book slippage around expiry.
- **Risk Boundary**: Futures and options carry leverage, expiry-assignment, and liquidity risks; comparative sizing metrics are strictly for quantitative research.

## Community Project Status & Disclaimer

- **Research & Education Only**: This repository is published strictly for quantitative research and education. It **does not constitute investment advice**, a solicitation, or a guarantee of future returns.
- **Community Project**: This is an independent community contribution from LiangShuYuan member **熊出来没** to the QuantSkills catalog (`maintainer_type: community`, `validation_level: listed`). It does not claim official QuantSkills verification or endorsement.
- **Third-Party Data**: Any external data accessed via PandaData or public sources remains subject to the respective provider's terms of use.

## License

This repository is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).
