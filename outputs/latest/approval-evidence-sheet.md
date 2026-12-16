# Approval Evidence Sheet

사용자가 초안을 최종 확인하기 전에, 왜 이 글이 오늘 올라올 가치가 있는지 근거를 빠르게 보는 시트입니다.
- 원칙: 초안 내용과 함께 근거 소스, 검색 수요, 시의성을 같이 보고 최종 확인합니다.
- generated_at: `2026-12-16T05:50:38.490872+00:00`
- item_count: `3`

## 1. FOMC 이후 시장, 주식과 코인이 같이 흔들리는 이유와 확인할 3가지

- keyword: `fomc`
- publish_date: `2026-12-16`
- priority_score: `134.0`
- ready_now: `True` / quality_status `pass`
- reason: 공식 소스 기반 확인 가능, 복수 소스 교차 확인 가능 (2개), 거시 해설형 글로 전환 가치 높음
- format: `macro_explainer`
- demand_signal_score: `3500`
- fallback_source: `source_snapshot_rank`
- source_count: `2`
- score_breakdown: search `23` / timeliness `25` / monetization `15`
- source_names: Federal Reserve Monetary Policy Press, Reuters Markets via Google News RSS
- sample_headlines:
  - Federal Reserve issues FOMC statement
  - Federal Reserve Board and Federal Open Market Committee release economic projections from the December 8-9 FOMC meeting
  - Federal Reserve announces revised tentative schedule of Federal Open Market Committee meetings in 2027
  - Gold slips on Fed rate-hike bets - Reuters
- recent_evidence:
  - Federal Reserve Monetary Policy Press | 2026-12-09T19:00:00+00:00 | Federal Reserve issues FOMC statement | https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm
  - Federal Reserve Monetary Policy Press | 2026-12-09T19:00:00+00:00 | Federal Reserve Board and Federal Open Market Committee release economic projections from the December 8-9 FOMC meeting | https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209b.htm
  - Federal Reserve Monetary Policy Press | 2026-10-28T18:00:00+00:00 | Federal Reserve issues FOMC statement | https://www.federalreserve.gov/newsevents/pressreleases/monetary20261028a.htm
  - Federal Reserve Monetary Policy Press | 2026-11-18T19:00:00+00:00 | Minutes of the Federal Open Market Committee, October 27-28, 2026 | https://www.federalreserve.gov/newsevents/pressreleases/monetary20261118a.htm
  - Federal Reserve Monetary Policy Press | 2026-11-12T17:45:00+00:00 | Federal Reserve announces revised tentative schedule of Federal Open Market Committee meetings in 2027 | https://www.federalreserve.gov/newsevents/pressreleases/monetary20261112a.htm

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword: `ai_semiconductors`
- publish_date: `2026-12-18`
- priority_score: `126.0`
- ready_now: `True` / quality_status `pass`
- reason: 검색 트렌드 반응 존재, 복수 소스 교차 확인 가능 (6개), 섹터/세계 흐름 연결 해설 가능, 실제 급상승 검색어 반영 (nvidia jensen huang)
- format: `sector_analysis`
- demand_signal_score: `5200`
- fallback_source: `trend_match`
- source_count: `6`
- score_breakdown: search `30` / timeliness `21` / monetization `15`
- trend_queries: nvidia jensen huang
- trend_regions: US
- source_names: CNBC Top News, Financial Times Home, Google Trends US, MarketWatch Breaking News, NYT Business, Reuters Markets via Google News RSS
- sample_headlines:
  - nvidia jensen huang
  - Nvidia’s Huang admitted to affairs with more foreign nationals, sources say
  - Trump says he spoke to Xi about allegations against Nvidia CEO Jensen Huang
  - AI testing startup linked to OpenAI, Anthropic rogue agent breaches raises $200 million
  - Bootleggers sell access to Anthropic’s Claude in China
- recent_evidence:
  - Financial Times Home | 2026-12-16T05:00:06+00:00 | Bootleggers sell access to Anthropic’s Claude in China | https://www.ft.com/content/d526e272-17b4-45c4-9ec2-408da36caf53?syn-25a6b1a6=1
  - CNBC Top News | 2026-12-16T04:13:32+00:00 | Nvidia’s Huang admitted to affairs with more foreign nationals, sources say | https://www.cnbc.com/2026/12/15/nvidia-jensen-huang-affairs-foreign-nationals-congress.html
  - CNBC Top News | 2026-12-16T02:54:29+00:00 | Trump says he spoke to Xi about allegations against Nvidia CEO Jensen Huang | https://www.cnbc.com/2026/12/16/trump-xi-nvidia-huang.html
  - MarketWatch Breaking News | 2026-12-16T01:35:00+00:00 | Nvidia’s stock has officially shed 50% in less than 50 trading days: ‘We think it will be hard for a while’ | https://www.marketwatch.com/story/nvidias-stock-has-officially-shed-50-in-less-than-50-trading-days-we-think-it-will-be-hard-for-a-while-781ee437?mod=mw_rss_topstories
  - Financial Times Home | 2026-12-16T01:34:12+00:00 | Oracle to refund $13.3bn to customers after US tightens AI chip export rules | https://www.ft.com/content/00e1b0e3-8b59-4d4b-8d4c-5c09c3a7ee01?syn-25a6b1a6=1

## 3. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword: `bitcoin`
- publish_date: `2026-12-17`
- priority_score: `119.0`
- ready_now: `True` / quality_status `pass`
- reason: 복수 소스 교차 확인 가능 (3개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- format: `crypto_analysis`
- demand_signal_score: `3900`
- fallback_source: `source_snapshot_rank`
- source_count: `3`
- score_breakdown: search `26` / timeliness `15` / monetization `15`
- source_names: Cointelegraph, Investing.com Crypto News, 무역킹 Trade King YouTube
- sample_headlines:
  - Crypto insurers could scrutinize post-quantum plans at next renewals
  - Here’s what happened in crypto today
  - Bitcoin dormant for 15 years moves at record pace: Galaxy
  - Bitcoin pinned below $45k amid little relief from rate hike jitters
  - Bitcoin pares a chunk of losses, but remains under pressure amid AI, rate jitters
- recent_evidence:
  - Investing.com Crypto News | 2026-12-16 03:34:00 | Bitcoin pinned below $45k amid little relief from rate hike jitters | https://www.investing.com/news/cryptocurrency-news/bitcoin-pinned-below-45k-amid-little-relief-from-rate-hike-jitters-5088819
  - Cointelegraph | 2026-12-15T22:02:20+00:00 | Bitcoin dormant for 15 years moves at record pace: Galaxy | https://cointelegraph.com/news/record-23100-btc-dormant-15-years-moves-galaxy?utm_source=rss_feed&utm_medium=rss&utm_campaign=rss_partner_inbound
  - Investing.com Crypto News | 2026-12-15 22:22:06 | Bitcoin pares a chunk of losses, but remains under pressure amid AI, rate jitters | https://www.investing.com/news/cryptocurrency-news/bitcoin-sinks-to-455k-as-ai-rate-jitters-subdue-crypto-appetite-5086192
  - Investing.com Crypto News | 2026-12-14 22:35:33 | Bitcoin drops over 4%, back below $46k as rates, security jitters persist | https://www.investing.com/news/cryptocurrency-news/bitcoin-stalls-at-47k-as-rates-security-jitters-persist-5084231
  - 무역킹 Trade King YouTube | 42K | From Fridges and Planes to Crypto, Everything’s Been Hacked: The Hacking War [Binge Watch] | https://www.youtube.com/watch?v=_b3CxAalVFA
