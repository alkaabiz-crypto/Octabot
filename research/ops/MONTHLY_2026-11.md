# Monthly honesty check (G7): November 2026

Run 2026-12-01 06:42 UTC. Paper research only.

## Tests

- **Total evaluated configurations: 20,868** (`ops/TEST_COUNT.md`, regenerated today; no new batch since the last update).
- The first count, on 2026-11-14, was 11,573, so about **9,300 configurations were added after that date** this month.
- With this many tests, about 5% of useless ideas pass any single 5% test by chance, so only forward tests on new data count.

## Integrity checks

- **Theory-library freeze (other branch, read-only extract):** `freeze intact: 90 files match`.
- **Private data archive** (fresh clone): every checksum file passed.
  - `exness_adp_2026-11-12/SHA256SUMS`: PASS (2 files).
  - `research_data_2026-11-13/SHA256SUMS_part1`: PASS (7 files).
  - `research_data_2026-11-13/SHA256SUMS_part2`: PASS (40 files).
  - `research_data_2026-11-13/SHA256SUMS_part3`: PASS (4 files).

## Verdicts set this month (`CANDIDATES.md`, 29 commits in November)

- Registered and decided this month: indicators IND-035..088, strategies STR-027..050, signal services SIG-004/005.
- **No candidate reached SCREEN-PASS.**
- **WATCH:**
  - STR-008 Coinbase premium (forward test running);
  - STR-023 VWAP momentum (forward test running);
  - STR-040 crypto weekly momentum (fading);
  - STR-050b GBP/USD–USD/CHF reversion (tiny samples);
  - THE-008 pre-holiday effect;
  - THE-013 volatility long memory (a volatility result, not a direction result).
- **PARTLY SUPPORTED:** THE-001 (previous-day zones + signal candle) and THE-014 (Coinbase premium); both are re-checked on 2027-02-15.
- **REJECTED** this month, among others:
  - all TradingView indicator batches (003–005);
  - STR-027 order blocks;
  - the social-media strategies (STR-032, 033, 041, 043, 044, 049);
  - SIG-005 CryptoMeter (UNPROFITABLE, claim inaccurate);
  - STR-042 market making;
  - STR-045 short-hold ETF flows;
  - STR-048 yields → gold;
  - STR-050a/c/d/e.
- STR-047 funding carry: SOMETIMES worth it (high in 2020–22, below the T-bill rate now).

## Forward tests (all paper, as of 2026-12-01)

| Test | Closed trades | Result | Limit / decision |
|---|---|---|---|
| BTC Pivot Reversal | 9 | −3.66R | −49R limit; futility at 200 |
| ETH Pivot Reversal | 11 | −7.17R | −37R limit; futility at 200 |
| Gold KST (48 h stop) | 5 | −2.37R | −37R limit; futility at 100 |
| Gold KST (2×ATR + news close) | 5 | −2.36R | −58R limit; futility at 100 |
| STR-008 Coinbase premium | 4 | −146 bp mean | first look at 100 |
| STR-023 VWAP momentum BTC / ETH | 6 / 8 | −0.19R / −0.37R mean | first look at 100 each |
| STR-046 ETF flows | 0 | BTC short open to 12-12 | futility 20, look 40 |
| Batch 2 (H1–H4) | 1–9 per test | mixed, mostly negative | earliest evaluation 2027-05-14 |

No test reached a checkpoint, futility rule or drawdown limit.

## What failed this month

- **STR-008 data revision.** The run STOPPED on 2026-11-28, 11-29 and 12-01 with "DATA REVISION at 2026-11-14 18:00" and ran normally on 11-30. The source data for that hour appears to flip between two versions. Nothing was edited or worked around, and the decision on how to handle it is with the user.
- **Delayed runs on 2026-11-24.** Several scheduled runs were delayed about 10 hours by worker restarts; all completed.
- **The other branch's library tests have had no commits since 2026-11-13** (commits paused by the user).
