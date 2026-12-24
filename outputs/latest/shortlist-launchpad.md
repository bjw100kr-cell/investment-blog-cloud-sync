# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `3`

## 1. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-12-25` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (4개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - Over 70% of surveyed Korean banks, brokers eye stablecoin deals
  - Singapore police, Tether recover $3.8M in stolen crypto in 6 hours
  - Crypto wallet tracker Cielo to shut down five months after trading bot acquisition
- recent_evidence:
  - Cointelegraph | 2026-12-23T17:40:18+00:00 | Bitcoin trades near $47K as US inflation fuels rate hike expectations
  - Investing.com Crypto News | 2026-12-23 22:34:29 | Bitcoin extends gains to $46.6k as Anthropic research lifts crypto sentiment
  - Investing.com Crypto News | 2026-12-23 20:56:21 | Zcash co-founder says Bitcoin must adapt to quantum threat or risk going obsolete
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword `ai_semiconductors` / publish `2026-12-26` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (6개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - AI enters its voice era as OpenAI, Anthropic and Meta vie to win users
  - From a KOSPI boom to K-pop AI: How the technology reshaped South Korea in 2026
  - Altimeter’s Gerstner got back into buying Nvidia and CoreWeave after stocks got ‘too cheap to ignore’
- recent_evidence:
  - Financial Times Home | 2026-12-24T01:04:15+00:00 | Is this the end for Nvidia in China?
  - Reuters Markets via Google News RSS | 2026-12-24T00:33:24+00:00 | Wall St ends higher on Nvidia but trade choppy as inflation data spurs caution - Reuters
  - CNBC Top News | 2026-12-23T22:12:49+00:00 | U.S., China extend trade truce by six months as Trump weighs AI chip export bill
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors --apply`

## 3. 중국 변수와 시장 영향: 환율, 경기부양, 원자재를 같이 봐야 하는 이유

- keyword `china` / publish `2026-12-27` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (6개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - U.S., China extend trade truce by six months as Trump weighs AI chip export bill
  - Trump leaves open whether he’ll sign AI chip export control bill
  - US and China agree 6-month extension to trade truce
- recent_evidence:
  - Reuters Markets via Google News RSS | 2026-12-24T04:48:52+00:00 | US, China trade truce lends Christmas lift to stocks - Reuters
  - NYT Business | 2026-12-24T01:57:23+00:00 | U.S. Firms Seek New Sources for Rare Earths Amid Trade Sparring With China
  - Financial Times Home | 2026-12-24T01:04:15+00:00 | Is this the end for Nvidia in China?
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china --apply`
