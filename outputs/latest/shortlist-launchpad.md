# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `3`

## 1. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-12-16` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (3개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - US producer prices fall less than expected as Bitcoin slides to $44K
  - Google Cloud shuts down blockchain node services amid institutional push
  - Here’s what happened in crypto today
- recent_evidence:
  - Cointelegraph | 2026-12-15T18:03:32+00:00 | US producer prices fall less than expected as Bitcoin slides to $44K
  - Investing.com Crypto News | 2026-12-15 15:05:19 | Bitcoin tumbles to $45k as AI, rate jitters batter crypto appetite
  - Investing.com Crypto News | 2026-12-14 22:35:33 | Bitcoin drops over 4%, back below $46k as rates, security jitters persist
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword `ai_semiconductors` / publish `2026-12-17` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (5개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - AI testing startup linked to OpenAI, Anthropic rogue agent breaches raises $200 million
  - Nvidia gives Amazon ‘buy now, pay later’ deal on chips
  - Morning Bid: Nvidia's China pullback clouds Oracle's AI cheer - Reuters
- recent_evidence:
  - NYT Business | 2026-12-15T17:37:22+00:00 | The U.S. Has the Chips but China Controls the Robots
  - MarketWatch Breaking News | 2026-12-15T15:28:00+00:00 | Broadcom’s stock is this analyst’s top chip pick as Anthropic and OpenAI spend enormous amounts
  - CNBC Top News | 2026-12-15T13:30:01+00:00 | AI testing startup linked to OpenAI, Anthropic rogue agent breaches raises $200 million
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors --apply`

## 3. 중국 변수와 시장 영향: 환율, 경기부양, 원자재를 같이 봐야 하는 이유

- keyword `china` / publish `2026-12-18` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (4개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - G20: Trump says he will discuss AI ‘guardrails’ with China’s Xi
  - Trump-Xi bonhomie conceals deep US-China tensions
  - Morning Bid: Nvidia's China pullback clouds Oracle's AI cheer - Reuters
- recent_evidence:
  - NYT Business | 2026-12-15T17:37:22+00:00 | The U.S. Has the Chips but China Controls the Robots
  - Financial Times Home | 2026-12-15T16:04:23+00:00 | Trump-Xi bonhomie conceals deep US-China tensions
  - Financial Times Home | 2026-12-15T13:19:15+00:00 | G20: Trump says he will discuss AI ‘guardrails’ with China’s Xi
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china --apply`
