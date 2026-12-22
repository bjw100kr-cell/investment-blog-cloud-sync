# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `3`

## 1. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-12-23` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (2개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - Here’s what happened in crypto today
  - Bitcoin wallet provider Casa warns of phishing after customer data breach
  - Bank cyber incidents double in Europe as ECB flags AI, crypto risks
- recent_evidence:
  - Cointelegraph | 2026-12-22T00:25:54+00:00 | Bitcoin wallet provider Casa warns of phishing after customer data breach
  - Investing.com Crypto News | 2026-12-21 22:20:14 | Bitcoin down at $45k as ETF outflows, security fears dent crypto sentiment
  - Investing.com Crypto News | 2026-12-20 07:37:50 | Citi weighs Bitcoin’s four-year cycle: Historical pattern or predictive tool?
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword `ai_semiconductors` / publish `2026-12-24` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (6개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - House passes AI export control bills, sending them to Trump amid Nvidia scandal fallout
  - US lawmakers vote for sweeping controls on AI chip exports to China
  - What US chip export controls will mean for Nvidia and the world
- recent_evidence:
  - Financial Times World | 2026-12-22T05:30:58+00:00 | FirstFT: US lawmakers back curbs on AI chip exports to China
  - Financial Times World | 2026-12-22T05:12:13+00:00 | China summons its chipmakers over threat from new US export controls
  - Financial Times Home | 2026-12-22T05:12:13+00:00 | China summons its chipmakers over threat from new US controls
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors --apply`

## 3. 중국 변수와 시장 영향: 환율, 경기부양, 원자재를 같이 봐야 하는 이유

- keyword `china` / publish `2026-12-25` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (4개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - House passes AI export control bills, sending them to Trump amid Nvidia scandal fallout
  - China's record-low bond yields are stoking worries of a Japan-style stagnation
  - US lawmakers vote for sweeping controls on AI chip exports to China
- recent_evidence:
  - Financial Times World | 2026-12-22T05:30:58+00:00 | FirstFT: US lawmakers back curbs on AI chip exports to China
  - Financial Times World | 2026-12-22T05:12:13+00:00 | China summons its chipmakers over threat from new US export controls
  - Financial Times Home | 2026-12-22T05:12:13+00:00 | China summons its chipmakers over threat from new US controls
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china --apply`
