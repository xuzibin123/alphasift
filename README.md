# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-11T03:50:22+00:00 · 128 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 7 | 20 | -1.46% | 30% | 0 | – | – |
| cn | 蓝筹收益质量 | 7 | 20 | +1.25% | 75% | 0 | – | – |
| cn | 资金热度 | 7 | 20 | -2.03% | 30% | 0 | – | – |
| cn | 双低选股 | 7 | 20 | +2.19% | 85% | 0 | – | – |
| cn | 低波质量 | 7 | 20 | +4.60% | 85% | 0 | – | – |
| cn | 趋势质量 | 7 | 20 | -0.41% | 40% | 0 | – | – |
| cn | 超跌反转 | 7 | 20 | +1.51% | 80% | 0 | – | – |
| cn | 稳健价值 | 7 | 20 | +5.05% | 95% | 0 | – | – |
| cn | 缩量回踩 | 7 | 20 | +2.66% | 85% | 0 | – | – |
| cn | 放量突破 | 7 | 2 | -3.20% | 0% | 0 | – | – |
| hk | 全球低估值 | 9 | 20 | +0.66% | 60% | 0 | – | – |
| in | 全球低估值 | 9 | 19 | +1.44% | 63% | 0 | – | – |
| jp | 全球低估值 | 8 | 20 | -0.12% | 55% | 0 | – | – |
| kr | 全球低估值 | 8 | 20 | +4.28% | 70% | 0 | – | – |
| tw | 全球低估值 | 8 | 20 | +3.51% | 80% | 0 | – | – |
| us | 全球低估值 | 8 | 15 | -0.83% | 60% | 0 | – | – |
| us | US Momentum Quality | 8 | 15 | +0.26% | 47% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-11T03:49:14+00:00: 5/15 strategies ok
  - cn balanced_alpha: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
  - cn blue_chip_income: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
  - cn capital_heat: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
  - cn dual_low: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
  - cn low_volatility_quality: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
  - cn momentum_quality: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
  - cn oversold_reversal: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
  - cn quality_value: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
  - cn shrink_pullback: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
  - cn volume_breakout: failed stale CN snapshot quote_date 2026-12-10 < 2026-12-11
- **us** finished 2026-12-10T10:36:39+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
