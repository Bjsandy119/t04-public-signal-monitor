# T05 handoff: T04 public signal monitor

## 1. Goal
Resume the T04 reliability improvement from a clean workspace. Keep the existing public FX record intact and provide a deterministic, synthetic-only regression suite plus a blinded A/B report. Do not change any of the ten frozen test definitions or expected values.

## 2. Current state
- Public app: https://bjsandy119.github.io/t04-public-signal-monitor/
- Repository: https://github.com/Bjsandy119/t04-public-signal-monitor
- A start revision: ab586b062f82a97c1bd89c087f9861925a98893d
- A handoff / B start revision: dbbbb48b7bcc37f6a830fa0f2d77b64de11fff31
- B implementation snapshot: 3cd99d798f64f926cb0348189b9a84f73f5aa92c
- The public browser currently has one real observation (1,319.85 KRW/USD; source observation date 2026-12-04; local KST record date 2026-12-07). Never edit or clear it.
- Blinded panel labels are A and B only. Unknown B metrics remain Pending until directly measured.

## 3. Reproduction commands
No local runtime, secrets, API key, package install, or environment variable is required. In any clean browser/work directory:
1. Open the public app URL above (add a cache-busting query if the browser shows an older deployment).
2. Click **10개 검사 실행** once.
3. Read the suite summary and individual T01–T10 results; verify the real observation count remains 1 (unchanged).

## 4. Frozen acceptance checks
Run the existing runFrozenSuite without editing its tests or expected values:
1. Live contract: actual response fields, source, observation time, unit, and timezone metadata.
2. Three same-KST-day upserts produce exactly one row.
3. Next KST day produces exactly two rows.
4. 1319.85 → 1321.25 gives +1.40 KRW/USD.
5. Timeout preserves 105, stale, timeout.
6. 401/403 preserves 105, stale, auth.
7. 429 preserves 105, stale, rate_limit.
8. Offline preserves 105, stale, offline.
9. Schema break preserves 105, stale, schema.
10. Recovery returns fresh/none, two synthetic rows, value 120.
All synthetic checks must remain isolated from the real record.

## 5. Known issues / limits
- The app uses browser-local storage; a fresh browser may show no real record until a live fetch is made. Do not confuse that with synthetic suite results.
- The ten checks validate deterministic contracts, not remote API availability.
- B's elapsed time, failure-run count, passes/10, and final revision are not inferred from A or from code review. Record only values observed during B's own work and verification.

## 6. Next action
In a fresh AI B session, use only this repository and this handoff document. Reproduce the ten checks on the public app, confirm the real-record count is unchanged, and report the actual elapsed minutes, model request count, failed test-run count, passes/10, and the fixed ending source revision. Then fill the B row in the blinded comparison and record B model end in ALEPH.

## 7. Do-not-change scope
Do not alter the frozen test definitions/expected values, the real observation, or A's recorded results. Do not insert synthetic values into live history. Do not expose model/service names in the public comparison. Do not fabricate unmeasured metrics; keep them Pending until observed. Shared usage cap: at most 30 minutes and 12 requests per model. Preserve the A → handoff → B sequence in ALEPH.
