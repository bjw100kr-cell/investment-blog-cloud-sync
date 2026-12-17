# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `3`

## 1. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-12-18` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (2개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - Robinhood joins crypto firms seeking US national bank charters
  - Here’s what happened in crypto today
  - Bitcoin mining could make a comeback as AI economics shift: Schwab strategist
- recent_evidence:
  - Investing.com Crypto News | 2026-12-17 03:46:26 | Bitcoin flat below $45k with c.bank meetings in focus
  - Cointelegraph | 2026-12-16T21:44:46+00:00 | Bitcoin mining could make a comeback as AI economics shift: Schwab strategist
  - Cointelegraph | 2026-12-16T18:54:11+00:00 | Gemini seeks $50M debt raise, flags potential Bitcoin sales
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword `ai_semiconductors` / publish `2026-12-19` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (4개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - Gov. Abbott looks to cement his legacy with TSMC’s $22 billion Texas buildout plan
  - Anthropic data centre partner pays steep borrowing cost on $5bn debt sale
  - Nvidia nears $17bn chip sale to Anthropic in Wall Street financing deal
- recent_evidence:
  - Financial Times World | 2026-12-17T05:00:16+00:00 | Can Nvidia remain the central bank of AI?
  - NYT Business | 2026-12-17T04:18:08+00:00 | Chipotle Abandons Nonstick Sheets on Its Grills After Online Backlash
  - Financial Times Home | 2026-12-17T00:14:01+00:00 | Anthropic data centre partner pays steep borrowing cost on $5bn debt sale
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors --apply`

## 3. 중국 변수와 시장 영향: 환율, 경기부양, 원자재를 같이 봐야 하는 이유

- keyword `china` / publish `2026-12-20` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (2개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - Senate passes bill banning Chinese automakers in U.S. through at least 2042
  - Beyond the hype: The race to bring robots into everyday life in Asia
  - Engineering nature China-style
- recent_evidence:
  - Financial Times Home | 2026-12-17T00:30:06+00:00 | Engineering nature China-style
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china --apply`
