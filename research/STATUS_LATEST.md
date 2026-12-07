# Research status, 2026-12-07 (weekly, Monday)

**Bottom line:** three of the paper tests have been stopped by their own safety checks for most of the week and are waiting for a decision. Both gold KST tests stopped on 3 Dec (a recorded trade no longer recomputes the same) and the Coinbase-premium test has been stopped since 1 Dec (the 14 Nov 18:00 data keeps being revised). Every other test ran normally. All tests are still small and losing slightly, far from any decision point and far inside their drawdown limits. No new research this week.

## Scheduled runs (last 7 days)

- Daily paper runs: **3 SUCCESS, 5 FAILED** (2026-11-30 → 2026-12-07). Every failure since 2026-12-03 is the same: both gold KST tests stop with `LedgerChangedError ... recorded leg 5 (2026-11-25 19:00) changed; investigate before continuing`. The BTC and ETH Pivot tests, the briefing and the news evaluations ran and were committed each day.
- Gold data is also stale: the newest gold bar is 2026-12-02 00:00 (123 h old today against an 84 h weekend limit).
- Coinbase premium (STR-008): **STOPPED every day since 2026-12-01** ("DATA REVISION at 2026-11-14 18:00"). Last normal report 2026-11-30 04:48.
- STR-023, Batch 2 and STR-046 (ETF flows): ran normally every day.
- Watchdog today: 3 problems (the gold failure line, STR-008 MISSED, STR-008 FAILED). All required scheduled tasks are enabled.

## Running tests

| Test | Closed trades | Mean (primary cost) | Cumulative / drawdown limit | Decision state |
|---|---|---|---|---|
| BTC Pivot Reversal BUY | 11 (27% win) | −0.38R | −4.15R / −49R | futility check at 200 legs |
| ETH Pivot Reversal BUY | 14 (21% win) | −0.70R | −9.86R / −37R | futility check at 200 legs |
| Gold KST, 48 h time stop (primary) | 6 (17% win) | −0.57R | −3.40R / −37R | **STOPPED since 12-03 (ledger check)**; futility check at 100 legs |
| Gold KST, 2×ATR stop + news close | 6 (17% win) | −0.56R | −3.38R / −58R | **STOPPED since 12-03 (ledger check)**; futility check at 100 legs |
| STR-008 Coinbase premium (BTC) | 4 | −146 bp | – | **STOPPED since 12-01 (data revision)**; first look at 100 |
| STR-023 VWAP momentum BTC / ETH | 7 / 10 | −0.10R / −0.38R | – | first look at 100 per market; no position |
| STR-025 volatility-sizing shadow | 7 / 10 | −0.20R / −0.42R (worse than unsized) | – | follows STR-023 |
| STR-046 ETF flows | 0 | – | – | futility at 20, first look at 40; BTC SHORT open from 11-22 at 60,215.78, exit due 12-12 |
| Batch 2 (H1–H4, BTC/ETH) | H1 BTC 2 (−145 bp), H1 ETH 2 (+133 bp), H2 BTC 1 (−232 bp), H2 ETH 1 (−433 bp), H3 BTC 13 (−47 bp), H3 ETH 8 (+5 bp), H4 BTC 1 (−169 bp) | – | – | monitoring only; earliest evaluation 2027-05-14; H4 BTC long exits 12-11, H4 ETH long exits 12-12 |
| ADP contrarian (gold) | new row 12-04: SELL, −3.47R | – | – | see news_surprise reports |
| Library paper tests (other branch) | 0 / 0 / 0 | – | – | other branch's commits **still paused** (last commit 2026-11-13 01:10) |
| SignalPro (SIG-001–004) | 1 prospective | −1.0R | – | no new screenshots logged |

- Theory-library freeze (other branch): **intact, 90 files match.**
- Monthly honesty check ran on 2026-12-01 (`research/ops/MONTHLY_2026-11.md`).
- NFP was captured on 2026-12-04.

## Due in the next 7 days

- 2026-12-08 03:30 / 2026-12-09 01:00: RBA and RBNZ rate decisions (no US high-impact event before CPI).
- **2026-12-10 13:30:** CPI capture (scheduled task at 13:12).
- 2026-12-11 / 12-12: Batch 2 H4 longs close; **STR-046 BTC short closes 12-12** (its first closed trade).
- Next weekly status: 2026-12-14 05:13 UTC. No decision look is due.

## Failures and open decisions

- Gold KST (both tracks): stopped by the ledger-recompute check since 2026-12-03, and gold data stale since 2026-12-02. Needs the user's decision (leave stopped / read-only investigation / documented rule change).
- STR-008: stopped by the data-revision check since 2026-12-01. Same decision needed.
- The alert file `new_discovery/forward_h4/RUN_ALERT.md` is left uncommitted while STR-008 is stopped.
