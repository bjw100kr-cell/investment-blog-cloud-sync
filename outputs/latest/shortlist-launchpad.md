# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `3`

## 1. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-12-28` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (3개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - US crypto regulation: The year in review and what’s at stake in 2027
  - EU’s MiCA crypto register shows cracks 2 years after rollout
  - Bitcoin went mainstream, but can it stay revolutionary?
- recent_evidence:
  - Investing.com Crypto News | 2026-12-27 03:42:15 | Bitcoin holds near $49,000 as rate outlook, liquidity concerns weigh
  - Investing.com Crypto News | 2026-12-26 08:31:00 | Bitcoin slips as rebound stalls, heads for 17% drop in December
  - Cointelegraph | 2026-12-25T18:00:00+00:00 | Bitcoin went mainstream, but can it stay revolutionary?
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword `ai_semiconductors` / publish `2026-12-29` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (2개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - Bitcoin extends gains to $46.6k as Anthropic research lifts crypto sentiment
  - 331-0, AI Chip Exports to China Blocked... What About Samsung and SK's Chinese Factories?
- recent_evidence:
  - 무역킹 Trade King YouTube | 51k | 331-0, AI Chip Exports to China Blocked... What About Samsung and SK's Chinese Factories?
  - Investing.com Crypto News | 2026-12-23 22:34:29 | Bitcoin extends gains to $46.6k as Anthropic research lifts crypto sentiment
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors --apply`

## 3. 중국 변수와 시장 영향: 환율, 경기부양, 원자재를 같이 봐야 하는 이유

- keyword `china` / publish `2026-12-30` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (2개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - China's industrial profit growth slows to 3-month low in November as demand stays weak - Reuters
  - China's lab-grown diamond boom, fading demand squeeze global industry - Reuters
  - China plans to boost spending next year to prop up economy - Reuters
- recent_evidence:
  - 무역킹 Trade King YouTube | 51k | 331-0, AI Chip Exports to China Blocked... What About Samsung and SK's Chinese Factories?
  - Reuters Markets via Google News RSS | 2026-12-27T02:43:15+00:00 | China's industrial profit growth slows to 3-month low in November as demand stays weak - Reuters
  - Reuters Markets via Google News RSS | 2026-12-26T01:01:00+00:00 | China's lab-grown diamond boom, fading demand squeeze global industry - Reuters
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords china`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword china --apply`
