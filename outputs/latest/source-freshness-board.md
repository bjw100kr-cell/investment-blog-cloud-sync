# Source Freshness Board

사용자에게 초안을 보여주기 전에, 근거 소스가 지금 시점에도 충분히 신선한지 확인하는 보드입니다.
- generated_at: `2026-12-13T12:51:22.787406+00:00`
- snapshot_generated_at: `2026-12-13T12:51:18.743748+00:00`
- snapshot_age_days: `0.0`
- snapshot_status: `fresh`
- counts: fresh `2` / aging `1` / stale `0` / unknown `0`

## 1. FOMC 이후 시장, 주식과 코인이 같이 흔들리는 이유와 확인할 3가지

- keyword: `fomc`
- freshness_status: `aging`
- newest_evidence_age_days: `3.7`
- newest_evidence_iso: `2026-12-09T19:00:00+00:00`
- quality_status: `pass` / ready_now `True`
- summary: 아직 쓸 수는 있지만 뉴스 속도는 조금 늦었습니다. 대표 근거: Federal Reserve issues FOMC statement
- recommendation: 초안은 유지하되 발행 직전에 가격, 수치, headline을 한 번 더 갱신하는 편이 안전합니다.
- recovery_mode: `refresh_before_publish`
- recovery_summary: 발행 직전 전체 파이프라인을 다시 돌려 headline과 숫자를 최신 상태로 갱신하는 편이 안전합니다.
- recovery_command: `bash scripts/run_pipeline.sh`
- evidence: Federal Reserve Monetary Policy Press / 2026-12-09T19:00:00+00:00 / Federal Reserve issues FOMC statement
- evidence: Federal Reserve Monetary Policy Press / 2026-12-09T19:00:00+00:00 / Federal Reserve Board and Federal Open Market Committee release economic projections from the December 8-9 FOMC meeting
- evidence: Federal Reserve Monetary Policy Press / 2026-10-28T18:00:00+00:00 / Federal Reserve issues FOMC statement

## 2. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword: `ai_semiconductors`
- freshness_status: `fresh`
- newest_evidence_age_days: `1.4`
- newest_evidence_iso: `2026-12-12T04:04:00+00:00`
- quality_status: `pass` / ready_now `True`
- summary: 최신 근거가 살아 있어 데일리 해설로 다루기 좋은 상태입니다. 대표 근거: I made this game myself, but the balance is totally busted lol ChiChiPo Defense
- recommendation: 사용자 검토만 통과하면 바로 게시 후보로 유지해도 됩니다.
- recovery_mode: `publish_direct`
- recovery_summary: 현재 신선도가 살아 있어 데일리 해설형으로 바로 검토를 이어가도 됩니다.
- evidence: 무역킹 Trade King YouTube / 무역킹 Trade King / I made this game myself, but the balance is totally busted lol ChiChiPo Defense
- evidence: 무역킹 Trade King YouTube / 68K / 1. Jensen Huang admits to chip smuggling...
- evidence: Reuters Markets via Google News RSS / 2026-12-12T04:04:00+00:00 / Anthropic to join ​tech heavyweights in Nasdaq 100 on December 21 - Reuters

## 3. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword: `bitcoin`
- freshness_status: `fresh`
- newest_evidence_age_days: `0.3`
- newest_evidence_iso: `2026-12-13T05:59:43+00:00`
- quality_status: `pass` / ready_now `True`
- summary: 최신 근거가 살아 있어 데일리 해설로 다루기 좋은 상태입니다. 대표 근거: Bitcoin trades above $48k as $30bn wallet migration reshapes crypto holdings
- recommendation: 사용자 검토만 통과하면 바로 게시 후보로 유지해도 됩니다.
- recovery_mode: `publish_direct`
- recovery_summary: 현재 신선도가 살아 있어 데일리 해설형으로 바로 검토를 이어가도 됩니다.
- evidence: Investing.com Crypto News / 2026-12-13 05:59:43 / Bitcoin trades above $48k as $30bn wallet migration reshapes crypto holdings
- evidence: Cointelegraph / 2026-12-12T09:13:00+00:00 / Scaramucci says Bitcoin’s price may drop into the low-$30,000 range: Report
- evidence: Investing.com Crypto News / 2026-12-12 05:45:07 / Bitcoin rebounds above $47k as miner distress and capital outflows weigh
