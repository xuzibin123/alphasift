# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-05T03:44:39+00:00 · 85 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 5 | 5 | -0.85% | 40% | 0 | – | – |
| cn | 蓝筹收益质量 | 5 | 5 | +1.39% | 80% | 0 | – | – |
| cn | 资金热度 | 5 | 5 | +5.21% | 60% | 0 | – | – |
| cn | 双低选股 | 5 | 5 | +1.08% | 80% | 0 | – | – |
| cn | 低波质量 | 5 | 5 | +3.92% | 100% | 0 | – | – |
| cn | 趋势质量 | 5 | 5 | +4.35% | 40% | 0 | – | – |
| cn | 超跌反转 | 5 | 5 | +2.89% | 100% | 0 | – | – |
| cn | 稳健价值 | 5 | 5 | +1.44% | 80% | 0 | – | – |
| cn | 缩量回踩 | 5 | 5 | +1.18% | 80% | 0 | – | – |
| cn | 放量突破 | 5 | 0 | – | – | 0 | – | – |
| hk | 全球低估值 | 5 | 0 | – | – | 0 | – | – |
| in | 全球低估值 | 5 | 0 | – | – | 0 | – | – |
| jp | 全球低估值 | 5 | 0 | – | – | 0 | – | – |
| kr | 全球低估值 | 5 | 0 | – | – | 0 | – | – |
| tw | 全球低估值 | 5 | 0 | – | – | 0 | – | – |
| us | 全球低估值 | 5 | 5 | -1.20% | 60% | 0 | – | – |
| us | US Momentum Quality | 5 | 5 | -2.86% | 20% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-04T19:22:17+00:00: 15/15 strategies ok
- **us** finished 2026-12-05T03:44:29+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
