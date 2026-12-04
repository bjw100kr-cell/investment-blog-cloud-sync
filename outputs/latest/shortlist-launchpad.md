# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `3`

## 1. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-12-05` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (4개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - Bitcoin Core developers promise quantum fix proposals by end of January 2027
  - Bitcoin slid on a cryptography warning that never said which systems were at risk
  - Crypto for Advisors: Crypto markets priced Anthropic before Wall Street did
- recent_evidence:
  - CoinDesk RSS | 2026-12-03T21:42:27+00:00 | Bitcoin Core developers promise quantum fix proposals by end of January 2027
  - Reuters Markets via Google News RSS | 2026-12-03T21:18:04+00:00 | Stocks rise, bitcoin tumbles on encryption worries - Reuters
  - Cointelegraph | 2026-12-03T18:06:57+00:00 | Trump Media reveals Bitcoin loan terms as sell-off pressures collateral
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword `ai_semiconductors` / publish `2026-12-06` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (7개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - Crypto for Advisors: Crypto markets priced Anthropic before Wall Street did
  - Metaplanet expands to US and plunges 15%, Nvidia’s Chinese chips: Asia Express
  - Nvidia CEO tells Senate he believes company’s chips are being smuggled to China
- recent_evidence:
  - Financial Times Home | 2026-12-04T00:15:31+00:00 | OpenAI and Anthropic disclosures triggered US encryption warning
  - Reuters Markets via Google News RSS | 2026-12-04T00:07:42+00:00 | Wall Street ends mixed after US senators grill Nvidia CEO - Reuters
  - NYT Business | 2026-12-03T22:52:23+00:00 | Takeaways From a Contentious Senate Hearing With Jensen Huang, Nvidia’s CEO
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors --apply`

## 3. 중국 변수와 시장 영향: 환율, 경기부양, 원자재를 같이 봐야 하는 이유

- keyword `china` / publish `2026-12-07` / verdict `approve` / quality `review_before_publish`
- ready_now: `False` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - Metaplanet expands to US and plunges 15%, Nvidia’s Chinese chips: Asia Express
  - Nvidia CEO tells Senate he believes company’s chips are being smuggled to China
- recent_evidence:
  - Cointelegraph | 2026-12-03T20:19:09+00:00 | Nvidia CEO tells Senate he believes company’s chips are being smuggled to China
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china --apply`
