# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-12T11:55:34+00:00 · 142 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 8 | 25 | -0.63% | 40% | 0 | – | – |
| cn | 蓝筹收益质量 | 8 | 25 | +1.03% | 68% | 0 | – | – |
| cn | 资金热度 | 8 | 25 | -0.85% | 36% | 0 | – | – |
| cn | 双低选股 | 8 | 25 | +2.24% | 88% | 0 | – | – |
| cn | 低波质量 | 8 | 25 | +3.96% | 76% | 0 | – | – |
| cn | 趋势质量 | 8 | 25 | +0.21% | 44% | 0 | – | – |
| cn | 超跌反转 | 8 | 25 | +1.13% | 72% | 0 | – | – |
| cn | 稳健价值 | 8 | 25 | +4.44% | 92% | 0 | – | – |
| cn | 缩量回踩 | 8 | 25 | +2.81% | 84% | 0 | – | – |
| cn | 放量突破 | 8 | 3 | -2.37% | 0% | 0 | – | – |
| hk | 全球低估值 | 9 | 20 | +0.66% | 60% | 0 | – | – |
| in | 全球低估值 | 9 | 19 | +1.44% | 63% | 0 | – | – |
| jp | 全球低估值 | 8 | 20 | -0.12% | 55% | 0 | – | – |
| kr | 全球低估值 | 8 | 20 | +4.28% | 70% | 0 | – | – |
| tw | 全球低估值 | 8 | 20 | +3.51% | 80% | 0 | – | – |
| us | 全球低估值 | 10 | 25 | -0.52% | 52% | 0 | – | – |
| us | US Momentum Quality | 10 | 25 | -0.10% | 48% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-12T03:36:15+00:00: 10/10 strategies ok (5 skipped)
- **us** finished 2026-12-12T11:55:22+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
