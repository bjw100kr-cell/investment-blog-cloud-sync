# Shortlist Launchpad

shortlist 2개 글만 빠르게 검토하고 바로 다음 실행까지 이어가기 위한 시작 화면입니다.
- 원칙: 먼저 글을 읽고, 그 다음 confirm command 또는 helper apply command를 실행합니다.
- item_count: `2`

## 1. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword `bitcoin` / publish `2026-12-19` / verdict `approve` / quality `pass`
- ready_now: `True` / hero_image_selected: `True`
- intent: 당일 이슈가 내 투자에 어떤 영향을 주는지 빠르게 이해하고 싶은 독자
- why_now: 복수 소스 교차 확인 가능 (2개), 코인 독자 유입과 재방문 가능성, 코인 시장 신호 반영 (extreme_fear)
- sample_headlines:
  - Crypto firms make case for flexibility in Ethereum’s quantum upgrade
  - Coinbase joins OKX in offering retail perpetual futures in Australia
  - Block agrees to $964M penalty over Cash App anti-money laundering failures
- recent_evidence:
  - Investing.com Crypto News | 2026-12-18 02:53:52 | Bitcoin pinned below $45k, set for weekly losses as crypto appetite remains dull
  - Investing.com Crypto News | 2026-12-17 22:44:26 | Bitcoin rises over 4%, set for best day in over a week as risk sentiment surges
  - Cointelegraph | 2026-12-18T04:43:46+00:00 | Crypto firms make case for flexibility in Ethereum’s quantum upgrade
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords bitcoin`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword bitcoin --apply`

## 2. 미국 증시 지수 흐름: 나스닥, 금리, 빅테크 실적을 같이 봐야 하는 이유

- keyword `us_index_flow` / publish `` / verdict `approve` / quality `needs_fix`
- ready_now: `False` / hero_image_selected: `True`
- intent: 
- why_now: 복수 소스 교차 확인 가능 (5개), 검색량 높은 미국 증시 키워드를 시장 맥락으로 해설 가능
- sample_headlines:
  - S&P ranks Ethereum lowest risk for DeFi lending, ahead of Solana and Base
  - Lutnick blames Bessent and other Trump officials over Nvidia scandal
  - Stocks surge, Nasdaq leaps more than 4% as tech powers rally - Reuters
- recent_evidence:
  - Reuters Markets via Google News RSS | 2026-12-18T00:17:31+00:00 | Stocks surge, Nasdaq leaps more than 4% as tech powers rally - Reuters
  - Reuters Markets via Google News RSS | 2026-12-17T22:29:27+00:00 | Nasdaq rises 4% as AI-linked shares rally, euro up after ECB hike - Reuters
  - Financial Times World | 2026-12-17T21:43:48+00:00 | FirstFT: Nasdaq soars as AI optimism returns
- confirm_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords us_index_flow`
- next_command: `python3 /home/runner/work/investment-blog-cloud-sync/investment-blog-cloud-sync/scripts/set_review_approvals.py --keywords us_index_flow`
- helper_preview_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword us_index_flow`
- helper_apply_command: `python3 scripts/run_shortlist_keyword_flow.py --keyword us_index_flow --apply`
