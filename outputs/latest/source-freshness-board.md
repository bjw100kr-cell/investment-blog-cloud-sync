# Source Freshness Board

사용자에게 초안을 보여주기 전에, 근거 소스가 지금 시점에도 충분히 신선한지 확인하는 보드입니다.
- generated_at: `2026-12-29T19:50:45.333809+00:00`
- snapshot_generated_at: `2026-12-29T19:50:40.439496+00:00`
- snapshot_age_days: `0.0`
- snapshot_status: `fresh`
- counts: fresh `2` / aging `0` / stale `1` / unknown `0`

## 1. FOMC 이후 시장, 주식과 코인이 같이 흔들리는 이유와 확인할 3가지

- keyword: `fomc`
- freshness_status: `stale`
- newest_evidence_age_days: `20.0`
- newest_evidence_iso: `2026-12-09T19:00:00+00:00`
- quality_status: `pass` / ready_now `True`
- summary: 핵심 근거가 이미 오래돼 그대로 올리기에는 위험합니다. 마지막 대표 근거: Federal Reserve issues FOMC statement
- recommendation: 지금 상태로는 데일리 뉴스형 게시보다 refresh 후 재작성 또는 evergreen 해설형 전환이 더 안전합니다.
- recovery_mode: `full_refresh_needed`
- recovery_summary: 현재 fresh 근거가 없어서 먼저 전체 파이프라인을 다시 돌려 새 소스가 들어오는지 확인해야 합니다.
- recovery_command: `bash scripts/run_pipeline.sh`
- evidence: Federal Reserve Monetary Policy Press / 2026-12-09T19:00:00+00:00 / Federal Reserve issues FOMC statement
- evidence: Federal Reserve Monetary Policy Press / 2026-12-09T19:00:00+00:00 / Federal Reserve Board and Federal Open Market Committee release economic projections from the December 8-9 FOMC meeting
- evidence: Federal Reserve Monetary Policy Press / 2026-10-28T18:00:00+00:00 / Federal Reserve issues FOMC statement

## 2. 비트코인 가격보다 먼저 봐야 할 것: ETF 자금, 달러, 규제 체크포인트

- keyword: `bitcoin`
- freshness_status: `fresh`
- newest_evidence_age_days: `0.1`
- newest_evidence_iso: `2026-12-29T17:41:49+00:00`
- quality_status: `pass` / ready_now `True`
- summary: 최신 근거가 살아 있어 데일리 해설로 다루기 좋은 상태입니다. 대표 근거: Crypto exchange Brasil Bitcoin halts operations after suspected $6.7M hack
- recommendation: 사용자 검토만 통과하면 바로 게시 후보로 유지해도 됩니다.
- recovery_mode: `publish_direct`
- recovery_summary: 현재 신선도가 살아 있어 데일리 해설형으로 바로 검토를 이어가도 됩니다.
- evidence: Cointelegraph / 2026-12-29T17:41:49+00:00 / Crypto exchange Brasil Bitcoin halts operations after suspected $6.7M hack
- evidence: Cointelegraph / 2026-12-29T16:52:31+00:00 / Bitcoin faces $45K downside risk as US Treasury yields climb
- evidence: Cointelegraph / 2026-12-29T13:46:45+00:00 / Metaplanet invests in Japanese fintech Nudge, plans Bitcoin rewards card

## 3. AI 반도체 주가를 볼 때 실적보다 먼저 확인할 3가지

- keyword: `ai_semiconductors`
- freshness_status: `fresh`
- newest_evidence_age_days: `0.1`
- newest_evidence_iso: `2026-12-29T17:50:04+00:00`
- quality_status: `pass` / ready_now `True`
- summary: 최신 근거가 살아 있어 데일리 해설로 다루기 좋은 상태입니다. 대표 근거: Anthropic disables hidden Claude fraud test after spyware accusations
- recommendation: 사용자 검토만 통과하면 바로 게시 후보로 유지해도 됩니다.
- recovery_mode: `publish_direct`
- recovery_summary: 현재 신선도가 살아 있어 데일리 해설형으로 바로 검토를 이어가도 됩니다.
- evidence: Financial Times World / 2026-12-29T17:50:04+00:00 / Anthropic disables hidden Claude fraud test after spyware accusations
- evidence: Reuters Markets via Google News RSS / 2026-12-29T17:14:07+00:00 / Nvidia's grip on AI market loosens as Huang's troubles persist - Reuters
- evidence: NYT Business / 2026-12-29T16:48:41+00:00 / How Megaspeed Became a Conduit for Nvidia Chips to China
