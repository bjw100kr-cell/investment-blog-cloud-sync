# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `3`

## 1. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-12-07` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (5개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - Bitcoin rebounds to $44,600 as OpenAI, Anthropic downplay encryption threat
  - Iran restricts bank withdrawals at 8 crypto exchanges as rial weakens against dollar
  - FinCEN delays U.S. transfer ban on crypto exchange MEXC over money laundering concerns
- recent_evidence:
  - Investing.com Crypto News | 2026-12-06 05:34:07 | Bitcoin hovers near $44k as security overhaul and mounting losses grip market
  - CoinDesk RSS | 2026-12-05T17:56:00+00:00 | Bitcoin rebounds to $44,600 as OpenAI, Anthropic downplay encryption threat
  - CNBC Top News | 2026-12-05T15:23:35+00:00 | Bitcoin trades below $41,000, cut in half in one month from AI encryption fears
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword `ai_semiconductors` / publish `2026-12-08` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (5개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - Bitcoin rebounds to $44,600 as OpenAI, Anthropic downplay encryption threat
  - Jensen Huang’s drubbing in Washington has open-source AI developers on edge
  - OpenAI and Anthropic accelerate plans to overhaul encryption systems
- recent_evidence:
  - Financial Times Home | 2026-12-06T05:00:06+00:00 | Chipmakers seek to reduce dependence on Nvidia
  - Financial Times Home | 2026-12-05T19:33:59+00:00 | OpenAI and Anthropic accelerate plans to overhaul encryption systems
  - CoinDesk RSS | 2026-12-05T17:56:00+00:00 | Bitcoin rebounds to $44,600 as OpenAI, Anthropic downplay encryption threat
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors --apply`

## 3. 중국 변수와 시장 영향: 환율, 경기부양, 원자재를 같이 봐야 하는 이유

- keyword `china` / publish `2026-12-09` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (3개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - 6,000 Ebola deaths: As the U.S. pulls out, China steps in...
  - China’s EV triumph hammers Germany’s once-mighty unions
  - Sympathy and Indignation in China After Huang’s Grilling in Congress
- recent_evidence:
  - 무역킹 Trade King YouTube | 61K | 6,000 Ebola deaths: As the U.S. pulls out, China steps in...
  - Financial Times World | 2026-12-06T05:00:15+00:00 | China’s EV triumph hammers Germany’s once-mighty unions
  - NYT Business | 2026-12-05T09:55:43+00:00 | Sympathy and Indignation in China After Huang’s Grilling in Congress
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china --apply`
