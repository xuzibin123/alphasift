# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-08T07:49:09+00:00 · 100 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 6 | 10 | +2.49% | 60% | 0 | – | – |
| cn | 蓝筹收益质量 | 6 | 10 | +2.52% | 90% | 0 | – | – |
| cn | 资金热度 | 6 | 10 | +0.33% | 30% | 0 | – | – |
| cn | 双低选股 | 6 | 10 | +1.61% | 90% | 0 | – | – |
| cn | 低波质量 | 6 | 10 | +4.20% | 80% | 0 | – | – |
| cn | 趋势质量 | 6 | 10 | +2.26% | 50% | 0 | – | – |
| cn | 超跌反转 | 6 | 10 | +3.35% | 100% | 0 | – | – |
| cn | 稳健价值 | 6 | 10 | +4.46% | 90% | 0 | – | – |
| cn | 缩量回踩 | 6 | 10 | +3.76% | 90% | 0 | – | – |
| cn | 放量突破 | 6 | 2 | -3.20% | 0% | 0 | – | – |
| hk | 全球低估值 | 6 | 5 | +3.58% | 100% | 0 | – | – |
| in | 全球低估值 | 6 | 5 | +0.10% | 40% | 0 | – | – |
| jp | 全球低估值 | 5 | 5 | -2.54% | 20% | 0 | – | – |
| kr | 全球低估值 | 5 | 5 | -0.90% | 20% | 0 | – | – |
| tw | 全球低估值 | 6 | 5 | -2.15% | 20% | 0 | – | – |
| us | 全球低估值 | 6 | 10 | -0.75% | 70% | 0 | – | – |
| us | US Momentum Quality | 6 | 10 | -0.47% | 40% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-07T23:58:36+00:00: 13/13 strategies ok (2 skipped)
- **us** finished 2026-12-08T07:48:55+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
