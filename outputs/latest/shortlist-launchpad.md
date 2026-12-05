# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `3`

## 1. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-12-06` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (5개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - Bitcoin falls below $42,000, leaving leveraged traders and bitcoin-backed borrowers exposed
  - Margin calls are going out across the industry as bitcoin nosedives, Maple Finance says
  - Custody firm Anchorage says it was never Trump Media's bitcoin custodian, despite SEC filings
- recent_evidence:
  - CoinDesk RSS | 2026-12-05T02:11:09+00:00 | Bitcoin falls below $42,000, leaving leveraged traders and bitcoin-backed borrowers exposed
  - CoinDesk RSS | 2026-12-05T01:33:03+00:00 | Margin calls are going out across the industry as bitcoin nosedives, Maple Finance says
  - CoinDesk RSS | 2026-12-04T23:59:34+00:00 | Custody firm Anchorage says it was never Trump Media's bitcoin custodian, despite SEC filings
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword `ai_semiconductors` / publish `2026-12-07` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (5개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - Jensen Huang to testify at closed-door House Intelligence hearing Dec. 10, committee says
  - Nvidia finds ‘material weaknesses’ in controls over financial reporting
  - Jensen Huang’s closed-door House testimony: five takeaways
- recent_evidence:
  - MarketWatch Breaking News | 2026-12-05T03:07:00+00:00 | Why Nvidia’s CEO says he cut off contact with Alice Huang — and other takeaways from his House testimony
  - Financial Times Home | 2026-12-05T02:50:21+00:00 | Nvidia filing delay raises new questions for chip group
  - Financial Times Home | 2026-12-04T23:08:10+00:00 | Nvidia finds ‘material weaknesses’ in controls over financial reporting
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors --apply`

## 3. 중국 변수와 시장 영향: 환율, 경기부양, 원자재를 같이 봐야 하는 이유

- keyword `china` / publish `2026-12-08` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (3개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - China has the world’s highest carbon emissions. It’s also the world's biggest exporter of green technology — by miles
  - 6,000 Ebola deaths: As the U.S. pulls out, China steps in...
  - Sympathy and Indignation in China After Huang’s Grilling in Congress
- recent_evidence:
  - 무역킹 Trade King YouTube | 46K | 6,000 Ebola deaths: As the U.S. pulls out, China steps in...
  - CNBC Top News | 2026-12-05T06:00:01+00:00 | China has the world’s highest carbon emissions. It’s also the world's biggest exporter of green technology — by miles
  - NYT Business | 2026-12-05T05:24:34+00:00 | Sympathy and Indignation in China After Huang’s Grilling in Congress
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china --apply`
