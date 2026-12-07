# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `3`

## 1. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-12-08` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (4개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - BN254 explained: What Ethereum’s warning means for crypto
  - Crypto fights back! Did AI find a secret NSA backdoor? Hodler’s Digest
  - Here’s what happened in crypto today
- recent_evidence:
  - CNBC Top News | 2026-12-07T07:26:07+00:00 | Bitcoin rebounds past $48,000 as AI labs calm encryption panic, but choppy trading ahead
  - Reuters Markets via Google News RSS | 2026-12-07T04:50:03+00:00 | Bitcoin hovers near lowest in almost 3 years, hurt by AI threat to encryption - Reuters
  - Investing.com Crypto News | 2026-12-07 00:26:35 | Bitcoin rises to $47.8k after AI, encryption fears spark crypto crash
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword `ai_semiconductors` / publish `2026-12-09` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 검색 트렌드 반응 존재, 복수 소스 교차 확인 가능 (5개), 섹터/세계 흐름 연결 해설 가능, 실제 급상승 검색어 반영 (nvidia stocks)
- sample_headlines:
  - nvidia stocks
  - NSA mulls restrictions on AI-powered cryptography research: Reuters
  - Morning Bid: Great, now we have to watch Nvidia 23 hours a day - Reuters
- recent_evidence:
  - Reuters Markets via Google News RSS | 2026-12-07T06:58:48+00:00 | Shares slip in Asia, Nvidia reporting deadline looms - Reuters
  - Reuters Markets via Google News RSS | 2026-12-07T06:17:09+00:00 | Morning Bid: Great, now we have to watch Nvidia 23 hours a day - Reuters
  - MarketWatch Breaking News | 2026-12-07T02:37:00+00:00 | Micron’s stock set to fall as Bernstein warns its memory-chip advantage could flip
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors --apply`

## 3. 중국 변수와 시장 영향: 환율, 경기부양, 원자재를 같이 봐야 하는 이유

- keyword `china` / publish `2026-12-10` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (2개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - China has the world’s highest carbon emissions. It’s also the world's biggest exporter of green technology — by miles
  - China’s $3 trillion succession-planning test for Beijing’s ‘common prosperity’
  - 6,000 Ebola deaths: As the U.S. pulls out, China steps in...
- recent_evidence:
  - 무역킹 Trade King YouTube | 68K | 6,000 Ebola deaths: As the U.S. pulls out, China steps in...
  - CNBC Top News | 2026-12-07T06:47:44+00:00 | China has the world’s highest carbon emissions. It’s also the world's biggest exporter of green technology — by miles
  - CNBC Top News | 2026-12-07T00:52:54+00:00 | China’s $3 trillion succession-planning test for Beijing’s ‘common prosperity’
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china --apply`
