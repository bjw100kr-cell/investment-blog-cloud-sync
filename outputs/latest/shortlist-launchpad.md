# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `3`

## 1. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-12-31` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (3개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - 21Shares to shutter 9 US crypto ETFs in January
  - Strategy adds 2,500 BTC, but Bitcoin holdings per share fall 5%
  - BitMart liquidators, founder clash over unauthorized crypto transfers
- recent_evidence:
  - Cointelegraph | 2026-12-29T22:12:43+00:00 | Strategy adds 2,500 BTC, but Bitcoin holdings per share fall 5%
  - Investing.com Crypto News | 2026-12-29 22:23:03 | Bitcoin pinned below $49,000 as weak spot demand, ETF outflows weigh
  - Investing.com Crypto News | 2026-12-28 22:27:51 | Bitcoin dips to $48.4k as China chip curbs weigh on risk appetite
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword `ai_semiconductors` / publish `2027-01-01` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (4개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - Claude Desktop privacy backlash tests Anthropic’s safety pitch
  - Bitcoin dips to $48.4k as China chip curbs weigh on risk appetite
  - How China’s illicit Nvidia chip trade intersects with its AI industry
- recent_evidence:
  - Financial Times Home | 2026-12-30T05:00:04+00:00 | How China’s illicit Nvidia chip trade intersects with its AI industry
  - CNBC Top News | 2026-12-30T04:37:33+00:00 | Claude Desktop privacy backlash tests Anthropic’s safety pitch
  - NYT Business | 2026-12-29T21:30:47+00:00 | How Megaspeed Became a Conduit for Nvidia Chips to China
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors --apply`

## 3. 중국 변수와 시장 영향: 환율, 경기부양, 원자재를 같이 봐야 하는 이유

- keyword `china` / publish `2027-01-02` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (4개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - China's stock market is headed for its worst year since 2022. Here’s what to expect in 2027
  - Bitcoin dips to $48.4k as China chip curbs weigh on risk appetite
  - How China’s illicit Nvidia chip trade intersects with its AI industry
- recent_evidence:
  - Financial Times Home | 2026-12-30T05:00:04+00:00 | How China’s illicit Nvidia chip trade intersects with its AI industry
  - CNBC Top News | 2026-12-30T04:51:27+00:00 | China's stock market is headed for its worst year since 2022. Here’s what to expect in 2027
  - NYT Business | 2026-12-29T21:30:47+00:00 | How Megaspeed Became a Conduit for Nvidia Chips to China
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china --apply`
