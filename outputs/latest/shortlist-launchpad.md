# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `3`

## 1. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-12-01` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (4개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - Bitcoin climbs back above $60,000 as AI rebound lifts Asian stocks
  - Russia's crypto pivot shows sanctions work as evasion networks evolve, Latvia FIU says
  - Prediction market court moves will take some time: State of Crypto
- recent_evidence:
  - CoinDesk RSS | 2026-11-30T04:15:23+00:00 | Bitcoin climbs back above $60,000 as AI rebound lifts Asian stocks
  - Investing.com Crypto News | 2026-11-30 06:33:45 | Bitcoin steadies above $60k but set for deep November losses
  - Investing.com Crypto News | 2026-11-29 21:12:09 | Bitcoin price hovers near $59k as investor losses fuel bottom debate
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword `ai_semiconductors` / publish `2026-12-02` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (3개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - Anthropic lattice breakthrough report, K-shaped crypto recovery: Hodler’s Digest
  - Nvidia-backed Sakana AI CEO says foundation models are among history’s fastest-depreciating assets
  - China-U.S. AI gap could widen as Washington cracks down on chip access
- recent_evidence:
  - 무역킹 Trade King YouTube | 무역킹 Trade King | Semiconductors and Software Are Down—Who Is Actually Making Money from AI? Wall Street Legend Dru...
  - CNBC Top News | 2026-11-30T07:20:26+00:00 | Nvidia-backed Sakana AI CEO says foundation models are among history’s fastest-depreciating assets
  - Reuters Markets via Google News RSS | 2026-11-30T00:59:00+00:00 | Asia shares bounce, Nvidia under the microscope - Reuters
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors --apply`

## 3. 중국 변수와 시장 영향: 환율, 경기부양, 원자재를 같이 봐야 하는 이유

- keyword `china` / publish `2026-12-03` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (3개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - China-U.S. AI gap could widen as Washington cracks down on chip access
  - North Korea’s Kim Jong Un to visit China at Xi’s invitation, state media report
  - Island Nation Ditches China Security Pact for Australia
- recent_evidence:
  - CNBC Top News | 2026-11-30T05:28:42+00:00 | North Korea’s Kim Jong Un to visit China at Xi’s invitation, state media report
  - CNBC Top News | 2026-11-29T23:03:44+00:00 | China-U.S. AI gap could widen as Washington cracks down on chip access
  - 무역킹 Trade King YouTube | 19K | Island Nation Ditches China Security Pact for Australia
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china --apply`
