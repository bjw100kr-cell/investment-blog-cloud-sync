# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `2`

## 1. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-12-29` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (2개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - No ‘Merry Christmas’ for crypto as holiday hacks hit record high
  - Bitcoin slips to $48.5K as Christmas rally loses steam again
  - Coinbase’s Christmas exploit, Bitcoin’s Santa rally: Hodler’s Digest
- recent_evidence:
  - Cointelegraph | 2026-12-28T03:28:24+00:00 | Bitcoin slips to $48.5K as Christmas rally loses steam again
  - Cointelegraph | 2026-12-28T01:41:23+00:00 | Coinbase’s Christmas exploit, Bitcoin’s Santa rally: Hodler’s Digest
  - Cointelegraph | 2026-12-27T12:00:00+00:00 | Bitcoin’s government adoption came with a hefty price tag in 2026
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword `ai_semiconductors` / publish `` / verdict `approve` / quality `needs_fix`
- ready_now: `False` / hero_image_selected: `True`
- intent: 
- why_now: 복수 소스 교차 확인 가능 (4개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - Singapore charges former Nvidia customer Megaspeed over $162 million in alleged criminal proceeds
  - Trump says he will let export-control bill become law without his signature
  - Bitcoin extends gains to $46.6k as Anthropic research lifts crypto sentiment
- recent_evidence:
  - 무역킹 Trade King YouTube | 53K | 331대 0, 중국 가는 AI 칩 막혔다… 삼성·SK 중국 공장은?
  - CNBC Top News | 2026-12-28T04:04:59+00:00 | Singapore charges former Nvidia customer Megaspeed over $162 million in alleged criminal proceeds
  - Reuters Markets via Google News RSS | 2026-12-28T01:09:39+00:00 | Stocks hesitant as US bill to curb China's chip access casts shadow - Reuters
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors --apply`
