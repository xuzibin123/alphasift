# AlphaSift track record

Every trading day after the close, a GitHub Action runs each built-in strategy with `--no-llm --save-run` and commits the saved run here. Picks are never edited afterwards; the git history is the timestamped record. Each pick is then measured at T+5 / T+10 / T+20 trading days against its market benchmark.

**Dashboard:** https://alphasift.zhulinsen.tech/ · Code: [ZhuLinsen/alphasift](https://github.com/ZhuLinsen/alphasift) · Updated 2026-12-10T01:05:43+00:00 · 121 saved runs

> For research only, not investment advice. From 2026-11-21, entry uses `next_open` (explicitly tracking one-price limit-up untradable blocks); legacy pre-switch runs used signal-day `close`. Returns deduct round-trip costs, ignore dividends, and small samples are noisy.

## Scorecard (T+5 / T+20)

| Market | Strategy | Runs | T+5 n | T+5 excess | T+5 beat | T+20 n | T+20 excess | T+20 beat |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| cn | 均衡多因子 | 7 | 10 | +2.49% | 60% | 0 | – | – |
| cn | 蓝筹收益质量 | 7 | 10 | +2.52% | 90% | 0 | – | – |
| cn | 资金热度 | 7 | 10 | +0.33% | 30% | 0 | – | – |
| cn | 双低选股 | 7 | 10 | +1.61% | 90% | 0 | – | – |
| cn | 低波质量 | 7 | 10 | +4.20% | 80% | 0 | – | – |
| cn | 趋势质量 | 7 | 10 | +2.26% | 50% | 0 | – | – |
| cn | 超跌反转 | 7 | 10 | +3.35% | 100% | 0 | – | – |
| cn | 稳健价值 | 7 | 10 | +4.46% | 90% | 0 | – | – |
| cn | 缩量回踩 | 7 | 10 | +3.76% | 90% | 0 | – | – |
| cn | 放量突破 | 7 | 2 | -3.20% | 0% | 0 | – | – |
| hk | 全球低估值 | 8 | 10 | +1.80% | 80% | 0 | – | – |
| in | 全球低估值 | 8 | 10 | +1.43% | 70% | 0 | – | – |
| jp | 全球低估值 | 7 | 10 | -0.50% | 40% | 0 | – | – |
| kr | 全球低估值 | 7 | 10 | +1.26% | 50% | 0 | – | – |
| tw | 全球低估值 | 7 | 10 | +1.52% | 60% | 0 | – | – |
| us | 全球低估值 | 7 | 10 | -0.75% | 70% | 0 | – | – |
| us | US Momentum Quality | 7 | 10 | -0.47% | 40% | 0 | – | – |

## Latest session

- **asia** finished 2026-12-10T01:04:42+00:00: 4/14 strategies ok (1 skipped)
  - cn balanced_alpha: failed All snapshot sources failed: em_datacenter: returned empty data; sina: HTTPSConnectionPool(host='vip.stock.finance.sina.com.cn', port=443): Read timed out. (read timeout=1.0); efinance: Expecting value: line 1 column 1 (char 0); akshare_em: 东方财富 push2 行情服务器断开了连接，通常是短时间内请求过多，当前 IP 被临时限流。首次限流一般约 5 分钟后恢复，反复触发后可能需要 40 分钟以上；等待期间不要重复调用东方财富的行情接口，否则会延长限流。
  - cn blue_chip_income: failed All snapshot sources failed: em_datacenter: returned empty data; sina: HTTPSConnectionPool(host='vip.stock.finance.sina.com.cn', port=443): Read timed out. (read timeout=1.0); efinance: Expecting value: line 1 column 1 (char 0); akshare_em: 东方财富 push2 行情服务器断开了连接，通常是短时间内请求过多，当前 IP 被临时限流。首次限流一般约 5 分钟后恢复，反复触发后可能需要 40 分钟以上；等待期间不要重复调用东方财富的行情接口，否则会延长限流。
  - cn capital_heat: failed All snapshot sources failed: em_datacenter: returned empty data; sina: HTTPSConnectionPool(host='vip.stock.finance.sina.com.cn', port=443): Read timed out. (read timeout=1.0); efinance: Expecting value: line 1 column 1 (char 0); akshare_em: 东方财富 push2 行情服务器断开了连接，通常是短时间内请求过多，当前 IP 被临时限流。首次限流一般约 5 分钟后恢复，反复触发后可能需要 40 分钟以上；等待期间不要重复调用东方财富的行情接口，否则会延长限流。
  - cn dual_low: failed All snapshot sources failed: em_datacenter: returned empty data; sina: HTTPSConnectionPool(host='vip.stock.finance.sina.com.cn', port=443): Read timed out. (read timeout=1.0); efinance: Expecting value: line 1 column 1 (char 0); akshare_em: 东方财富 push2 行情服务器断开了连接，通常是短时间内请求过多，当前 IP 被临时限流。首次限流一般约 5 分钟后恢复，反复触发后可能需要 40 分钟以上；等待期间不要重复调用东方财富的行情接口，否则会延长限流。
  - cn low_volatility_quality: failed All snapshot sources failed: em_datacenter: returned empty data; sina: HTTPSConnectionPool(host='vip.stock.finance.sina.com.cn', port=443): Read timed out. (read timeout=1.0); efinance: Expecting value: line 1 column 1 (char 0); akshare_em: 东方财富 push2 行情服务器断开了连接，通常是短时间内请求过多，当前 IP 被临时限流。首次限流一般约 5 分钟后恢复，反复触发后可能需要 40 分钟以上；等待期间不要重复调用东方财富的行情接口，否则会延长限流。
  - cn momentum_quality: failed All snapshot sources failed: em_datacenter: returned empty data; sina: HTTPSConnectionPool(host='vip.stock.finance.sina.com.cn', port=443): Read timed out. (read timeout=1.0); efinance: Expecting value: line 1 column 1 (char 0); akshare_em: 东方财富 push2 行情服务器断开了连接，通常是短时间内请求过多，当前 IP 被临时限流。首次限流一般约 5 分钟后恢复，反复触发后可能需要 40 分钟以上；等待期间不要重复调用东方财富的行情接口，否则会延长限流。
  - cn oversold_reversal: failed All snapshot sources failed: em_datacenter: returned empty data; sina: HTTPSConnectionPool(host='vip.stock.finance.sina.com.cn', port=443): Read timed out. (read timeout=1.0); efinance: Expecting value: line 1 column 1 (char 0); akshare_em: 东方财富 push2 行情服务器断开了连接，通常是短时间内请求过多，当前 IP 被临时限流。首次限流一般约 5 分钟后恢复，反复触发后可能需要 40 分钟以上；等待期间不要重复调用东方财富的行情接口，否则会延长限流。
  - cn quality_value: failed All snapshot sources failed: em_datacenter: returned empty data; sina: HTTPSConnectionPool(host='vip.stock.finance.sina.com.cn', port=443): Read timed out. (read timeout=1.0); efinance: Expecting value: line 1 column 1 (char 0); akshare_em: 东方财富 push2 行情服务器断开了连接，通常是短时间内请求过多，当前 IP 被临时限流。首次限流一般约 5 分钟后恢复，反复触发后可能需要 40 分钟以上；等待期间不要重复调用东方财富的行情接口，否则会延长限流。
  - cn shrink_pullback: failed All snapshot sources failed: em_datacenter: returned empty data; sina: HTTPSConnectionPool(host='vip.stock.finance.sina.com.cn', port=443): Read timed out. (read timeout=1.0); efinance: Expecting value: line 1 column 1 (char 0); akshare_em: 东方财富 push2 行情服务器断开了连接，通常是短时间内请求过多，当前 IP 被临时限流。首次限流一般约 5 分钟后恢复，反复触发后可能需要 40 分钟以上；等待期间不要重复调用东方财富的行情接口，否则会延长限流。
  - cn volume_breakout: failed All snapshot sources failed: em_datacenter: returned empty data; sina: HTTPSConnectionPool(host='vip.stock.finance.sina.com.cn', port=443): Read timed out. (read timeout=1.0); efinance: Expecting value: line 1 column 1 (char 0); akshare_em: 东方财富 push2 行情服务器断开了连接，通常是短时间内请求过多，当前 IP 被临时限流。首次限流一般约 5 分钟后恢复，反复触发后可能需要 40 分钟以上；等待期间不要重复调用东方财富的行情接口，否则会延长限流。
- **us** finished 2026-12-09T06:56:08+00:00: 2/2 strategies ok

Raw runs: [`data/runs/`](data/runs) · derived site data: [`site/`](site)
