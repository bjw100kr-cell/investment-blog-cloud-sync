# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `3`

## 1. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-12-30` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (4개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - Coinbase hacker probed crypto exchanges for 19 months before attack
  - Here’s what happened in crypto today
  - Bitget Wallet denies breach after discovery of fake AI agent tools
- recent_evidence:
  - CNBC Top News | 2026-12-29T03:44:43+00:00 | The Iran war tested crypto. Here's how Dubai and bitcoin fared
  - Investing.com Crypto News | 2026-12-29 05:53:50 | Bitcoin climbs above $49,000 as Asia stocks rebound, but spot demand lags
  - Cointelegraph | 2026-12-28T19:17:10+00:00 | Gold faces worst year since 2013, Bitcoin braces for back-to-back annual losses
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword `ai_semiconductors` / publish `2026-12-31` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (4개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - From the jet fuel crunch to AI frenzy: 8 charts that defined the year in global markets
  - Tougher U.S. chip curbs put Washington and Beijing’s trade truce to test
  - Bitcoin dips to $48.4k as China chip curbs weigh on risk appetite
- recent_evidence:
  - CNBC Top News | 2026-12-29T04:42:42+00:00 | Tougher U.S. chip curbs put Washington and Beijing’s trade truce to test
  - MarketWatch Breaking News | 2026-12-28T19:31:00+00:00 | The ‘Dogs of the Dow’ have lagged the S&P 500 for years. This blue-chip strategy does better.
  - NYT Business | 2026-12-28T19:03:14+00:00 | Singapore Charges Megaspeed in Nvidia Chip Diversion Case
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors --apply`

## 3. 중국 변수와 시장 영향: 환율, 경기부양, 원자재를 같이 봐야 하는 이유

- keyword `china` / publish `2027-01-01` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (4개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - The Federal Reserve is the 'most dangerous enemy' of the U.S., Trump says, calling for lower rates
  - Bitcoin dips to $48.4k as China chip curbs weigh on risk appetite
  - China has a trade advantage — but not because of subsidies
- recent_evidence:
  - Financial Times World | 2026-12-29T05:00:12+00:00 | China has a trade advantage — but not because of subsidies
  - Investing.com Crypto News | 2026-12-28 22:27:51 | Bitcoin dips to $48.4k as China chip curbs weigh on risk appetite
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china --apply`
