# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `3`

## 1. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-12-21` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (3개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - Binance restricts KuCoin transactions following EU sanctions
  - Here’s what happened in crypto today
  - Texas adopts new power grid fees for Bitcoin miners, AI data centers
- recent_evidence:
  - Investing.com Crypto News | 2026-12-19 22:57:07 | Bitcoin climbs above $47,000 as dormant wallets stir, exchange curbs tighten
  - Cointelegraph | 2026-12-18T21:09:22+00:00 | Texas adopts new power grid fees for Bitcoin miners, AI data centers
  - Reuters Markets via Google News RSS | 2026-12-18T20:26:13+00:00 | Bitcoin likely to remain subdued next year after a painful 2026 - Reuters
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword `ai_semiconductors` / publish `2026-12-22` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (3개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - Chocolate, beer and auto parts once fueled this corner of the Rust Belt. Now comes Micron’s $100 billion AI chip bet
  - Anthropic soars 12% to close above $2 trillion market cap for the first time
  - Stocks close higher for third day but Micron weighs on chip rally - Reuters
- recent_evidence:
  - CNBC Top News | 2026-12-18T22:13:40+00:00 | Anthropic soars 12% to close above $2 trillion market cap for the first time
  - CNBC Top News | 2026-12-18T21:26:06+00:00 | Chocolate, beer and auto parts once fueled this corner of the Rust Belt. Now comes Micron’s $100 billion AI chip bet
  - Reuters Markets via Google News RSS | 2026-12-18T11:41:50+00:00 | COMMENTARY: Morning Bid: Is Nvidia off Santa's naughty list? - Reuters
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors --apply`

## 3. 중국 변수와 시장 영향: 환율, 경기부양, 원자재를 같이 봐야 하는 이유

- keyword `china` / publish `2026-12-23` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (2개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - China pulls first screenings of ‘Dune: Part Three’
- recent_evidence:
  - Financial Times Home | 2026-12-19T11:39:02+00:00 | China pulls first screenings of ‘Dune: Part Three’
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china --apply`
