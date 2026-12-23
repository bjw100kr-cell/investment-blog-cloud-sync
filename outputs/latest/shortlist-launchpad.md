# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `3`

## 1. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-12-24` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (3개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - US lawmakers urge crypto, banks to go post-quantum in ‘no-fail mission’
  - Crypto exchange Paribu halts withdrawals after hot wallet incident
  - Here’s what happened in crypto today
- recent_evidence:
  - Investing.com Crypto News | 2026-12-23 03:18:09 | Bitcoin rallies above $49,000 as Anthropic research eases quantum fears
  - Reuters Markets via Google News RSS | 2026-12-22T22:11:43+00:00 | Bitcoin rises 6% to $47,580 - Reuters
  - Investing.com Crypto News | 2026-12-22 22:22:40 | Bitcoin surges, closing in on $49k and heading for its best day since February
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword `ai_semiconductors` / publish `2026-12-25` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (7개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - Trump leaves open whether he’ll sign AI chip export control bill
  - Bitcoin rallies above $49,000 as Anthropic research eases quantum fears
  - Zcash rallies 31% as Anthropic research puts quantum-resistant crypto in focus
- recent_evidence:
  - Financial Times World | 2026-12-23T05:31:29+00:00 | FirstFT: Anthropic’s AI agent guardrails are insufficient, study warns
  - Reuters Markets via Google News RSS | 2026-12-23T03:53:33+00:00 | Stocks stumble as sweeping US chip curbs rattle sentiment - Reuters
  - NYT Business | 2026-12-23T01:11:17+00:00 | Chip Export Bills Could Reorder Trade and Risk Retaliation
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors --apply`

## 3. 중국 변수와 시장 영향: 환율, 경기부양, 원자재를 같이 봐야 하는 이유

- keyword `china` / publish `2026-12-26` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (3개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - Trump leaves open whether he’ll sign AI chip export control bill
  - Nvidia and other chip stocks slide after the Match Act passes. China’s next move is the big question.
  - Chip Export Bills Could Reorder Trade and Risk Retaliation
- recent_evidence:
  - MarketWatch Breaking News | 2026-12-22T22:45:00+00:00 | Nvidia and other chip stocks slide after the Match Act passes. China’s next move is the big question.
  - NYT Business | 2026-12-22T15:54:21+00:00 | U.S. Restrictions on A.I. Chips Draws Backlash From China, Europe and Japan
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china --apply`
