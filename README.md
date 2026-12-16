# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-16T20:03:15+00:00 · 174 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 10 | 35 | -0.39% | 40% | 0 | – | – |
| cn | 蓝筹收益质量 | 10 | 35 | +0.66% | 60% | 0 | – | – |
| cn | 资金热度 | 10 | 35 | -1.19% | 37% | 0 | – | – |
| cn | 双低选股 | 10 | 35 | +3.94% | 89% | 0 | – | – |
| cn | 低波质量 | 10 | 35 | +3.38% | 74% | 0 | – | – |
| cn | 趋势质量 | 10 | 35 | +0.73% | 54% | 0 | – | – |
| cn | 超跌反转 | 10 | 35 | +1.48% | 60% | 0 | – | – |
| cn | 稳健价值 | 10 | 35 | +3.69% | 86% | 0 | – | – |
| cn | 缩量回踩 | 10 | 35 | +1.95% | 74% | 0 | – | – |
| cn | 放量突破 | 10 | 12 | +1.86% | 58% | 0 | – | – |
| hk | 全球低估值 | 11 | 35 | +0.83% | 57% | 0 | – | – |
| in | 全球低估值 | 11 | 35 | -0.09% | 43% | 0 | – | – |
| jp | 全球低估值 | 10 | 30 | +1.04% | 67% | 0 | – | – |
| kr | 全球低估值 | 10 | 30 | +3.78% | 70% | 0 | – | – |
| tw | 全球低估值 | 10 | 35 | +3.79% | 89% | 0 | – | – |
| us | 全球低估值 | 11 | 30 | -0.65% | 50% | 0 | – | – |
| us | US Momentum Quality | 11 | 30 | +0.21% | 50% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-16T20:02:11+00:00: 10/10 strategies ok (5 skipped)
- **us** finished 2026-12-16T09:55:40+00:00: 0/0 strategies ok (2 skipped)

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
