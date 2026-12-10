# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `3`

## 1. FOMC 이후 시장, 주식과 코인이 같이 흔들리는 이유와 확인할 3가지

- keyword `fomc` / publish `2026-12-10` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 공식 소스 기반 확인 가능, 복수 소스 교차 확인 가능 (7개), 거시 해설형 글로 전환 가치 높음
- sample_headlines:
  - Federal Reserve issues FOMC statement
  - Federal Reserve Board and Federal Open Market Committee release economic projections from the December 8-9 FOMC meeting
  - Federal Reserve announces revised tentative schedule of Federal Open Market Committee meetings in 2027
- recent_evidence:
  - Federal Reserve Monetary Policy Press | 2026-12-09T19:00:00+00:00 | Federal Reserve issues FOMC statement
  - Federal Reserve Monetary Policy Press | 2026-12-09T19:00:00+00:00 | Federal Reserve Board and Federal Open Market Committee release economic projections from the December 8-9 FOMC meeting
  - Federal Reserve Monetary Policy Press | 2026-10-28T18:00:00+00:00 | Federal Reserve issues FOMC statement
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords fomc`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords fomc`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword fomc`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword fomc --apply`

## 2. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-12-11` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (3개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - Here’s what happened in crypto today
  - Fed’s Warsh holds hawkish line as inflation outlook shows signs of relief
  - Fed raises rates by 25 basis points, projects further hikes in 2027
- recent_evidence:
  - MarketWatch Breaking News | 2026-12-09T23:24:00+00:00 | Coinbase CFO plays down encryption scare, says most of its stored bitcoins are already ‘postquantum resilient’
  - Investing.com Crypto News | 2026-12-09 22:33:00 | Bitcoin pares gains after Fed forecasts two rate hikes in 2027, remains above $50k
  - Investing.com Crypto News | 2026-12-08 15:29:15 | Bitcoin muted at $46k with encryption upgrades, Fed in focus
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 3. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword `ai_semiconductors` / publish `` / verdict `approve` / quality `needs_fix`
- ready_now: `False` / hero_image_selected: `True`
- intent: 
- why_now: 복수 소스 교차 확인 가능 (6개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - Anthropic’s elliptic curve attack could cost ‘hundreds of millions to billions’
  - Nvidia says in delayed 10-Q that SEC, DOJ and Commerce are investigating matters related to Megaspeed and others
  - Broadcom beats on earnings and issues strong guidance as AI chip sales soar 245%
- recent_evidence:
  - Financial Times Home | 2026-12-10T01:44:48+00:00 | Nscale halts construction of $45bn Anthropic data centre
  - Reuters Markets via Google News RSS | 2026-12-10T01:28:19+00:00 | Asia markets stage relief rally as Fed hikes, Nvidia files 10-Q - Reuters
  - MarketWatch Breaking News | 2026-12-10T01:05:00+00:00 | Nvidia warns of stock volatility and investor lawsuits as it finally files its 10-Q
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors --apply`
