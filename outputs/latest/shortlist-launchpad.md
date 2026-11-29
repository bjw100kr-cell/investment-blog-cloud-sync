# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `3`

## 1. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-11-30` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (6개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - Latvia's central bank pushes back on bitcoin reserve plans, takes cautious line on tokenization
  - Bitcoin not delivering: The bear market has digital asset veteran questioning BTC's value
  - Trump-linked crypto token WLFI plunges 50% to record lows
- recent_evidence:
  - Investing.com Crypto News | 2026-11-29 06:15:29 | Bitcoin price hovers near $59k as investor losses fuel bottom debate
  - CoinDesk RSS | 2026-11-28T19:06:11+00:00 | Latvia's central bank pushes back on bitcoin reserve plans, takes cautious line on tokenization
  - CoinDesk RSS | 2026-11-28T13:02:18+00:00 | Bitcoin not delivering: The bear market has digital asset veteran questioning BTC's value
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword `ai_semiconductors` / publish `2026-12-01` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (2개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - Bitcoin price drops below $59K as Anthropic joins tech stock rebound
  - We are living in perilous times if Nvidia CEO Jensen Huang dictates your 401(k) balance
- recent_evidence:
  - 무역킹 Trade King YouTube | 무역킹 Trade King | Semiconductors and Software Are Down—Who Is Actually Making Money from AI? Wall Street Legend Dru...
  - MarketWatch Breaking News | 2026-11-28T16:00:00+00:00 | We are living in perilous times if Nvidia CEO Jensen Huang dictates your 401(k) balance
  - Cointelegraph | 2026-11-27T16:48:51+00:00 | Bitcoin price drops below $59K as Anthropic joins tech stock rebound
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors --apply`

## 3. 중국 변수와 시장 영향: 환율, 경기부양, 원자재를 같이 봐야 하는 이유

- keyword `china` / publish `2026-12-02` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (5개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - China sets March 2027 rollout for blockchain identity regulations
  - China’s green energy trading revolution
  - PODCAST: China boost lifts tech - Reuters
- recent_evidence:
  - 무역킹 Trade King YouTube | 6.9K | Island Nation Ditches China Security Pact for Australia
  - 무역킹 Trade King YouTube | 43K | Taiwan Election Interference: Is China Aiming for Division?
  - Financial Times World | 2026-11-29T04:34:43+00:00 | China warns Taiwan over ‘secessionist’ forces after local elections
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china --apply`
