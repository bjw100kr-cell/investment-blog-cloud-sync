# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `2`

## 1. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-12-09` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (2개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - BitTorrent creator proposes 41% smaller post-quantum Bitcoin signatures
  - Fidelity’s $340M haul drags Bitcoin ETFs out of slump
  - Ionic Digital sells remaining Bitcoin for $175M to fund data center push
- recent_evidence:
  - Cointelegraph | 2026-12-08T10:03:06+00:00 | BitTorrent creator proposes 41% smaller post-quantum Bitcoin signatures
  - Cointelegraph | 2026-12-08T08:31:57+00:00 | Fidelity’s $340M haul drags Bitcoin ETFs out of slump
  - Cointelegraph | 2026-12-08T07:43:49+00:00 | Ionic Digital sells remaining Bitcoin for $175M to fund data center push
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword `ai_semiconductors` / publish `` / verdict `approve` / quality `needs_fix`
- ready_now: `False` / hero_image_selected: `True`
- intent: 
- why_now: 복수 소스 교차 확인 가능 (3개), 섹터/세계 흐름 연결 해설 가능
- sample_headlines:
  - Nvidia lawyer Tim Teter contradicted Jensen Huang on Megaspeed sales block: Transcript
  - Chinese smugglers reroute AI chips through Europe
  - Nvidia legal chief distances himself from customer vetting over smuggling
- recent_evidence:
  - Financial Times Home | 2026-12-08T09:38:35+00:00 | US tech stocks set to rise after Nvidia sparks sell-off
  - Financial Times Home | 2026-12-08T05:00:29+00:00 | Chinese smugglers reroute AI chips through Europe
  - Financial Times Home | 2026-12-08T01:50:45+00:00 | Nvidia legal chief distances himself from customer vetting over smuggling
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords ai_semiconductors`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword ai_semiconductors --apply`
