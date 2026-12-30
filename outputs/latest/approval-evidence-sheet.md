# Approval Evidence Sheet

사용자가 초안을 최종 확인하기 전에, 왜 이 글이 오늘 올라올 가치가 있는지 근거를 빠르게 보는 시트입니다.
- 원칙: 초안 내용과 함께 근거 소스, 검색 수요, 시의성을 같이 보고 최종 확인합니다.
- generated_at: `2026-12-30T19:21:10.727226+00:00`
- item_count: `3`

## 1. FOMC 이후 시장, 주식과 코인이 같이 흔들리는 이유와 확인할 3가지

- keyword: `fomc`
- publish_date: `2026-12-30`
- priority_score: `140.0`
- ready_now: `True` / quality_status `pass`
- reason: 공식 소스 기반 확인 가능, 복수 소스 교차 확인 가능 (6개), 거시 해설형 글로 전환 가치 높음
- format: `macro_explainer`
- demand_signal_score: `5700`
- fallback_source: `source_snapshot_rank`
- source_count: `6`
- score_breakdown: search `29` / timeliness `25` / monetization `15`
- source_names: CNBC Top News, Cointelegraph, Federal Reserve Monetary Policy Press, MarketWatch Breaking News, NYT Business, Reuters Markets via Google News RSS
- sample_headlines:
  - Federal Reserve issues FOMC statement
  - Federal Reserve Board and Federal Open Market Committee release economic projections from the December 8-9 FOMC meeting
  - Federal Reserve announces revised tentative schedule of Federal Open Market Committee meetings in 2027
  - Bitcoin price tests $49K as markets brace for Fed minutes
- recent_evidence:
  - Federal Reserve Monetary Policy Press | 2026-12-09T19:00:00+00:00 | Federal Reserve issues FOMC statement | https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm
  - Federal Reserve Monetary Policy Press | 2026-12-09T19:00:00+00:00 | Federal Reserve Board and Federal Open Market Committee release economic projections from the December 8-9 FOMC meeting | https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209b.htm
  - Federal Reserve Monetary Policy Press | 2026-10-28T18:00:00+00:00 | Federal Reserve issues FOMC statement | https://www.federalreserve.gov/newsevents/pressreleases/monetary20261028a.htm
  - Federal Reserve Monetary Policy Press | 2026-12-30T19:00:00+00:00 | Minutes of the Federal Open Market Committee, December 8-9, 2026 | https://www.federalreserve.gov/newsevents/pressreleases/monetary20261230a.htm
  - Federal Reserve Monetary Policy Press | 2026-11-18T19:00:00+00:00 | Minutes of the Federal Open Market Committee, October 27-28, 2026 | https://www.federalreserve.gov/newsevents/pressreleases/monetary20261118a.htm

## 2. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword: `bitcoin`
- publish_date: `2026-12-31`
- priority_score: `124.0`
- ready_now: `True` / quality_status `pass`
- reason: 복수 소스 교차 확인 가능 (5개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- format: `crypto_analysis`
- demand_signal_score: `4500`
- fallback_source: `source_snapshot_rank`
- source_count: `5`
- score_breakdown: search `26` / timeliness `21` / monetization `15`
- source_names: CNBC Top News, Cointelegraph, Financial Times Home, Financial Times World, Investing.com Crypto News
- sample_headlines:
  - Ethereum researcher claims AI advance that could weaken crypto wallet security
  - Why Coinbase may need a new clearinghouse for Bitcoin perpetuals
  - Bitcoin price tests $49K as markets brace for Fed minutes
  - Here’s what happened in crypto today
  - Would Bitcoin survive a zombie apocalypse? Big Questions
- recent_evidence:
  - Cointelegraph | 2026-12-30T16:21:32+00:00 | Why Coinbase may need a new clearinghouse for Bitcoin perpetuals | https://cointelegraph.com/news/why-coinbase-may-need-new-clearinghouse-bitcoin-perpetuals?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
  - Cointelegraph | 2026-12-30T15:59:01+00:00 | Bitcoin price tests $49K as markets brace for Fed minutes | https://cointelegraph.com/markets/bitcoin-price-tests-49k-as-markets-brace-for-fed-minutes?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
  - Cointelegraph | 2026-12-30T13:03:00+00:00 | Would Bitcoin survive a zombie apocalypse? Big Questions | https://cointelegraph.com/magazine/would-bitcoin-survive-a-zombie-apocalypse-big-questions?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
  - Investing.com Crypto News | 2026-12-30 10:34:26 | Bitcoin edges up to $48.6k as Treasury yields, ETF outflows weigh | https://www.investing.com/news/cryptocurrency-news/bitcoin-slips-as-treasury-yields-top-5-etf-outflows-return-5107108
  - Investing.com Crypto News | 2026-12-29 22:23:03 | Bitcoin pinned below $49,000 as weak spot demand, ETF outflows weigh | https://www.investing.com/news/cryptocurrency-news/bitcoin-climbs-above-49000-as-asia-stocks-rebound-but-spot-demand-lags-5105745

## 3. 미국 증시 지수 흐름: 나스닥, 금리, 빅테크 실적을 같이 봐야 하는 이유

- keyword: `us_index_flow`
- publish_date: `2027-01-01`
- priority_score: `86.0`
- ready_now: `False` / quality_status `review_before_publish`
- reason: 복수 소스 교차 확인 가능 (2개), 검색량 높은 미국 증시 키워드를 시장 맥락으로 해설 가능
- format: `sector_analysis`
- demand_signal_score: `0`
- fallback_source: `mapped_candidate`
- source_count: `2`
- score_breakdown: search `8` / timeliness `10` / monetization `15`
- source_names: Financial Times Home, NYT Business
- sample_headlines:
  - Five tech giants on track to spend $1.2tn next year as AI dominates Wall Street
  - A Spy Warning, Trump’s Silence and the Undoing of Nvidia CEO Jensen Huang
- recent_evidence:
  - NYT Business | 2026-12-30T10:18:27+00:00 | A Spy Warning, Trump’s Silence and the Undoing of Nvidia CEO Jensen Huang | https://www.nytimes.com/2026/12/30/technology/nvidia-jensen-huang-megaspeed-spy-trump.html
