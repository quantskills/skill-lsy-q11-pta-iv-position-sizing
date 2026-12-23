<!-- LIANGSHUYUAN:BADGE:START -->
<div align="center">

[![量枢院](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2&message=Quant+Pivot+Academy&color=0f172a&style=for-the-badge)](https://lsy.quant789.com/)
[![期次](https://img.shields.io/static/v1?label=%E6%9C%9F%E6%AC%A1&message=%E9%87%8F%E6%9E%A2%E9%99%A2%E5%9B%9B%E6%9C%9F&color=0e6ba8&style=for-the-badge)](https://github.com/quantskills/LiangShuYuan)
[![成员](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2%E6%88%90%E5%91%98&message=%E7%86%8A%E5%87%BA%E6%9D%A5%E6%B2%A1&color=d97706&style=for-the-badge)](https://lsy.quant789.com/honors)

**🏛️ 量枢院（Quant Pivot Academy）共创成果** · **量枢院四期（2026年11月）** · 编号 `LSY04-Q11` · 作者：**熊出来没**

量枢院是 PandaAI 生态中的 AI 量化研究共建社区 · [🏛️ 量枢院官网](https://lsy.quant789.com/) · [🏆 公开荣誉榜](https://lsy.quant789.com/honors) · [📚 全部往期成果](https://github.com/quantskills/LiangShuYuan) · [🌐 三平台策略展厅](https://quantskills.github.io/LiangShuYuan/)

</div>

---
<!-- LIANGSHUYUAN:BADGE:END -->

简体中文 | [English](README.en.md)

# PTA 期货 IV 仓位控制

本项目以 PTA 为单一标的，比较同一冻结趋势策略上的固定仓位、HV、纯 IV 和 HV+IV。2025 年为探索对照，2026 年为时间外验证。平台运行、数据可用时点和成本假设可在下列文件逐项核对。

| 文件 | 内容 |
|---|---|
| [成果说明](成果说明.md) | 主结果、仓位实例和研究决策 |
| [主报告](REPORT.md) | 冻结规则、两期对照、四档成本、滞后及换手结果 |
| [数据与时点](DATA-ALIGNMENT.md) | 原始输入、交易日、标的和到期对齐、发布证据 |
| [证据索引](EVIDENCE-INDEX.md) | QuantStudio 原生记录、输入哈希和逐日结果 |
| [评审自查](REVIEW.md) | 完成、方法、平台、文档及待验收项 |

## 复跑

解压后将项目根目录设为 QuantStudio 工作目录，打开会话，让平台实际执行下列命令并保留工具输出。也可在终端复核。运行时读取包内数据快照，Python 仅依赖标准库，已验证 macOS 上的 Python 3.14.4。

```bash
shasum -a 256 -c --quiet REPLAY-SHA256SUMS &&
  PYTHONDONTWRITEBYTECODE=1 python3 workflow/replay.py
```

程序在新的临时目录输出结果，运行日志首行给出路径。也可将一个尚未存在的目录作为最后一个参数。预期标记为 `PTA_PORTABLE_REPLAY_OK`。每期生成六组逐日账、四档成本指标与逐日时点审计。2025 的原账列逐字段比较，2026 的原账逐字节比较。T−3/T−5 另外生成匹配记录和成本结果。用 `shasum -a 256 -c --quiet SHA256SUMS` 核对整包。

## 输入和失败边界

- `workflow/frozen/` 保持原归档的相对布局。目录名中的 `ma/` 为原共用策略代码、郑商所历史日表和日历的路径，回测只提取 PTA。2025 年及更早的郑商所日表按 PTA 合约保留原始数据行，2026 年日表和原文取证所需日表保存全品种原文。输入另含本次工作区的 PandaData 期货日盘回执，面向有相应权限的项目评审。重取 PandaData 使用记录中的合约、日期、字段和平台工具，服务权限由评审环境提供。
- 文件指纹不符、报价缺失、同日同合约价格核对失败或逐日账与冻结参考值偏离，程序中止。正常的 IV 合约失配或无效值按当时可用的 HV 处理。测试窗口和到期规则随历史快照固定。
- 期货日盘开盘作为成交代理，按统一手续费情景和固定滑点压力测试。历史 IV 首发时间、发布前快照和完整修订链的核验状态见[数据与时点](DATA-ALIGNMENT.md)。本项目记录历史模拟及其边界。

[限额版输入裁剪说明与原始指纹](PACKAGE.md)

## 风险边界、社区声明与开源协议

- **数据来源**：CZCE PTA futures and PTA options market data sourced via PandaData with archived platform receipts (`platform/2025/`, `platform/2026/`).
- **核心假设**：Options IV snapshots are aligned strictly to pre-decision availability timestamps (`DATA-ALIGNMENT.md`); margin is assumed sufficient during option exercise scenarios.
- **关键参数**：Frozen trend signal parameters, HV/IV lookback windows, volatility targets, term-structure thresholds, and four-tier commission/slippage schedules.
- **适用限制**：Single-commodity scope (PTA) on daily bars cannot verify synchronous intraday option-leg execution or order-book slippage around expiry.
- **风险边界**：Futures and options carry leverage, expiry-assignment, and liquidity risks; comparative sizing metrics are strictly for quantitative research.
- **非投资建议声明**：本仓库内容仅用于量化研究与教育学习，**不构成任何投资建议**、交易要约或收益承诺；历史回测与样本研究不代表未来表现。
- **社区项目状态**：本项目由量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **熊出来没** 共创贡献，属于 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：本项目采用 [GNU GPL-3.0-only](LICENSE) 开源协议。
