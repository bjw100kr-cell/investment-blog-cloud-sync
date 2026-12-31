# Approval Evidence Sheet

사용자가 초안을 최종 확인하기 전에, 왜 이 글이 오늘 올라올 가치가 있는지 근거를 빠르게 보는 시트입니다.
- 원칙: 초안 내용과 함께 근거 소스, 검색 수요, 시의성을 같이 보고 최종 확인합니다.
- generated_at: `2026-12-31T19:44:16.306562+00:00`
- item_count: `3`

## 1. FOMC 이후 시장, 주식과 코인이 같이 흔들리는 이유와 확인할 3가지

- keyword: `fomc`
- publish_date: `2026-12-31`
- priority_score: `133.0`
- ready_now: `True` / quality_status `pass`
- reason: 공식 소스 기반 확인 가능, 복수 소스 교차 확인 가능 (2개), 거시 해설형 글로 전환 가치 높음
- format: `macro_explainer`
- demand_signal_score: `3400`
- fallback_source: `source_snapshot_rank`
- source_count: `2`
- score_breakdown: search `22` / timeliness `25` / monetization `15`
- source_names: Federal Reserve Monetary Policy Press, NYT Business
- sample_headlines:
  - Federal Reserve issues FOMC statement
  - Federal Reserve Board and Federal Open Market Committee release economic projections from the December 8-9 FOMC meeting
  - Federal Reserve announces revised tentative schedule of Federal Open Market Committee meetings in 2027
  - Fed Officials Said Progress on Taming Inflation Had ‘Stalled’
- recent_evidence:
  - Federal Reserve Monetary Policy Press | 2026-12-09T19:00:00+00:00 | Federal Reserve issues FOMC statement | https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm
  - Federal Reserve Monetary Policy Press | 2026-12-09T19:00:00+00:00 | Federal Reserve Board and Federal Open Market Committee release economic projections from the December 8-9 FOMC meeting | https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209b.htm
  - Federal Reserve Monetary Policy Press | 2026-10-28T18:00:00+00:00 | Federal Reserve issues FOMC statement | https://www.federalreserve.gov/newsevents/pressreleases/monetary20261028a.htm
  - Federal Reserve Monetary Policy Press | 2026-12-30T19:00:00+00:00 | Minutes of the Federal Open Market Committee, December 8-9, 2026 | https://www.federalreserve.gov/newsevents/pressreleases/monetary20261230a.htm
  - Federal Reserve Monetary Policy Press | 2026-11-18T19:00:00+00:00 | Minutes of the Federal Open Market Committee, October 27-28, 2026 | https://www.federalreserve.gov/newsevents/pressreleases/monetary20261118a.htm

## 2. 미국 증시 지수 흐름: 나스닥, 금리, 빅테크 실적을 같이 봐야 하는 이유

- keyword: `us_index_flow`
- publish_date: `2027-01-02`
- priority_score: `127.0`
- ready_now: `True` / quality_status `pass`
- reason: 검색 트렌드 반응 존재, 복수 소스 교차 확인 가능 (5개), 검색량 높은 미국 증시 키워드를 시장 맥락으로 해설 가능, 실제 급상승 검색어 반영 (stock market futures)
- format: `sector_analysis`
- demand_signal_score: `5200`
- fallback_source: `trend_match`
- source_count: `5`
- score_breakdown: search `30` / timeliness `21` / monetization `15`
- trend_queries: stock market futures
- trend_regions: US
- source_names: Cointelegraph, Google Trends US, MarketWatch Breaking News, NYT Business, Reuters Markets via Google News RSS
- sample_headlines:
  - stock market futures
  - Bitcoin battles for $50K as US stocks fall in last 2026 trading session
  - Oil and copper jump as Trump imposes tariffs, US stocks pull back - Reuters
  - How the stock market has been transformed heading into 2027
  - Stock Investors Survived 2026, but Few of Their Early Assumptions Did
- recent_evidence:
  - MarketWatch Breaking News | 2026-12-31T18:16:00+00:00 | How the stock market has been transformed heading into 2027 | https://www.marketwatch.com/story/how-the-stock-market-has-been-transformed-heading-into-2027-f71b8478?mod=mw_rss_topstories
  - Reuters Markets via Google News RSS | 2026-12-31T17:38:19+00:00 | Oil and copper jump as Trump imposes tariffs, US stocks pull back - Reuters | https://news.google.com/rss/articles/CBMigwFBVV95cUxPNWlWNlRCQmtCM2ZVcUh1UXFremZKQUFPVk5DUHBBOTVWVnp6QkR3TEpsdmFmc1JNR3N1UEZWV0hPcnRYQlhKVTYyTUI1ZXNFVEVETXdrZnhXcEpONWJtUVJrSnlnZ3FsaVB1eVR4YVJrUmNPSEhVU3BValJTOVB4ZlQ4bw?oc=5
  - Cointelegraph | 2026-12-31T17:32:01+00:00 | Bitcoin battles for $50K as US stocks fall in last 2026 trading session | https://cointelegraph.com/markets/bitcoin-battles-50k-us-stocks-fall-last-2026-trading-session?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
  - Google Trends US | 2026-12-31T11:30:00-08:00 | stock market futures | https://trends.google.com/trending/rss?geo=US

## 3. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword: `bitcoin`
- publish_date: `2027-01-01`
- priority_score: `119.0`
- ready_now: `True` / quality_status `pass`
- reason: 복수 소스 교차 확인 가능 (2개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- format: `crypto_analysis`
- demand_signal_score: `4200`
- fallback_source: `source_snapshot_rank`
- source_count: `2`
- score_breakdown: search `24` / timeliness `16` / monetization `15`
- source_names: Cointelegraph, Investing.com Crypto News
- sample_headlines:
  - Crypto’s New Year’s resolutions: What industry leaders want to see in 2027
  - Bitcoin battles for $50K as US stocks fall in last 2026 trading session
  - Here’s what happened in crypto today
  - Latvia draws Polish firms seeking crypto licenses amid MiCA deadlock
  - Bitcoin active addresses fall 11% in a week to lowest since 2019
- recent_evidence:
  - Cointelegraph | 2026-12-31T17:32:01+00:00 | Bitcoin battles for $50K as US stocks fall in last 2026 trading session | https://cointelegraph.com/markets/bitcoin-battles-50k-us-stocks-fall-last-2026-trading-session?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
  - Cointelegraph | 2026-12-31T10:25:50+00:00 | Bitcoin active addresses fall 11% in a week to lowest since 2019 | https://cointelegraph.com/markets/bitcoin-active-addresses-fall-2019-levels-return?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
  - Cointelegraph | 2026-12-31T08:38:29+00:00 | Bitcoin ETFs draw $53M in inflows on penultimate trading day of 2026 | https://cointelegraph.com/news/bitcoin-etfs-53m-inflows-final-trading-2026?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
  - Investing.com Crypto News | 2026-12-31 12:29:19 | Bitcoin jumps above $50k as quantum-security compromise fuels year-end rally | https://www.investing.com/news/cryptocurrency-news/bitcoin-tops-51000-as-quantumsecurity-compromise-fuels-yearend-rally-5108469
  - Investing.com Crypto News | 2026-12-30 22:57:28 | Bitcoin catches a break, climbs over 3% to snap a four-day losing streak | https://www.investing.com/news/cryptocurrency-news/bitcoin-slips-as-treasury-yields-top-5-etf-outflows-return-5107108
