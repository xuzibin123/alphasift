# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-18T16:29:59+00:00 · 208 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 12 | 40 | -0.16% | 40% | 0 | – | – |
| cn | 蓝筹收益质量 | 12 | 40 | +0.60% | 60% | 0 | – | – |
| cn | 资金热度 | 12 | 40 | -1.02% | 40% | 0 | – | – |
| cn | 双低选股 | 12 | 40 | +3.61% | 90% | 0 | – | – |
| cn | 低波质量 | 12 | 40 | +2.83% | 68% | 0 | – | – |
| cn | 趋势质量 | 12 | 40 | +0.78% | 55% | 0 | – | – |
| cn | 超跌反转 | 12 | 40 | +1.38% | 57% | 0 | – | – |
| cn | 稳健价值 | 12 | 40 | +3.66% | 85% | 0 | – | – |
| cn | 缩量回踩 | 12 | 40 | +1.70% | 70% | 0 | – | – |
| cn | 放量突破 | 12 | 17 | +0.43% | 41% | 0 | – | – |
| hk | 全球低估值 | 13 | 40 | +1.07% | 62% | 0 | – | – |
| in | 全球低估值 | 13 | 45 | -0.40% | 40% | 0 | – | – |
| jp | 全球低估值 | 12 | 35 | +1.00% | 60% | 0 | – | – |
| kr | 全球低估值 | 12 | 35 | +2.23% | 63% | 0 | – | – |
| tw | 全球低估值 | 12 | 35 | +3.79% | 89% | 0 | – | – |
| us | 全球低估值 | 13 | 40 | -1.31% | 40% | 0 | – | – |
| us | US Momentum Quality | 13 | 40 | +0.06% | 48% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-18T16:28:33+00:00: 15/15 strategies ok
- **us** finished 2026-12-18T01:38:07+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
