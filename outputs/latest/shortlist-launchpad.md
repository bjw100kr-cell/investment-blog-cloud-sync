# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `3`

## 1. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-12-17` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (4개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - Strategy admits STRC overissuance, eyes cash for Bitcoin downturns
  - Bitcoin could bottom at $40K or sink to $30K, CryptoQuant CEO says
  - Here’s what happened in crypto today
- recent_evidence:
  - Cointelegraph | 2026-12-16T10:05:34+00:00 | Strategy admits STRC overissuance, eyes cash for Bitcoin downturns
  - Cointelegraph | 2026-12-16T08:43:09+00:00 | Bitcoin could bottom at $40K or sink to $30K, CryptoQuant CEO says
  - Investing.com Crypto News | 2026-12-16 10:30:52 | Bitcoin slides to $43k amid little relief from rate hike jitters
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword `ai_semiconductors` / publish `2026-12-18` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (5개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - Nvidia’s Huang admitted to affairs with more foreign nationals, sources say
  - Trump tells Xi U.S. is willing to export more chips to China, Xinhua says
  - Coinbase launches stock perpetual futures for U.S. customers in push toward round-the-clock trading
- recent_evidence:
  - Financial Times World | 2026-12-16T11:02:44+00:00 | Howard Lutnick: Trump’s hard-charging dealmaker in the hot seat over Nvidia
  - MarketWatch Breaking News | 2026-12-16T10:49:00+00:00 | The scandal that ‘shook Warren to his core’ — and why Buffett passed on Nvidia, according to longtime Berkshire insider Todd Combs
  - NYT Business | 2026-12-16T10:06:29+00:00 | How Nvidia’s Chips Transformed A.I. Technology
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors --apply`

## 3. 중국 변수와 시장 영향: 환율, 경기부양, 원자재를 같이 봐야 하는 이유

- keyword `china` / publish `2026-12-19` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (3개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - Trump tells Xi U.S. is willing to export more chips to China, Xinhua says
  - China says Trump and Xi agreed to ‘co-operate’ on chips
  - What should Europe do about China?
- recent_evidence:
  - CNBC Top News | 2026-12-16T07:58:06+00:00 | Trump tells Xi U.S. is willing to export more chips to China, Xinhua says
  - Financial Times Home | 2026-12-16T07:12:40+00:00 | China says Trump and Xi agreed to ‘co-operate’ on chips
  - Financial Times Home | 2026-12-16T05:00:25+00:00 | What should Europe do about China?
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china --apply`
