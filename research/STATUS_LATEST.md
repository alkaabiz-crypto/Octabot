# Research status, 2026-11-30 (weekly, Monday)

**Bottom line:** every daily paper run succeeded. The Coinbase-premium test stopped on 28 and 29 Nov on a data revision and ran normally again today. All tests are still at 0–10 closed trades, mostly small losses, far from any decision point and far inside their drawdown limits. No new research this week.

## Scheduled runs (last 7 days)

- Daily paper runs: **8 SUCCESS, 0 FAILED** (2026-11-23 → 2026-11-30).
- Coinbase premium (STR-008): **STOPPED on 2026-11-28 and 2026-11-29** ("DATA REVISION at 2026-11-14 18:00"). It ran normally on 2026-11-30 with nothing edited, so the exchange data apparently went back to the stored values.
- Watchdog today: 1 problem. It is the leftover alert file `new_discovery/forward_h4/RUN_ALERT.md` from those stops; the test itself reports OK at 2026-11-30 04:48. The file will keep the watchdog flagging FAILED until it is removed.

## Running tests

| Test | Closed trades | Mean (primary cost) | Cumulative / drawdown limit | Decision state |
|---|---|---|---|---|
| BTC Pivot Reversal BUY | 8 (25% win) | −0.30R | −2.41R / −49R | futility check at 200 legs |
| ETH Pivot Reversal BUY | 10 (20% win) | −0.57R | −5.71R / −37R | futility check at 200 legs |
| Gold KST, 48 h time stop (primary) | 5 (20% win) | −0.47R | −2.37R / −37R | futility check at 100 legs |
| Gold KST, 2×ATR stop + news close | 5 (20% win) | −0.47R | −2.36R / −58R | futility check at 100 legs |
| STR-008 Coinbase premium (BTC) | 4 | −146 bp | – | first look at 100; no position |
| STR-023 VWAP momentum BTC / ETH | 4 / 7 | +0.10R / −0.32R | – | first look at 100 per market; no position |
| STR-025 volatility-sizing shadow | 4 / 7 | −0.05R / −0.36R (worse than unsized so far) | – | follows STR-023 |
| STR-046 ETF flows | 0 | – | – | futility at 20, first look at 40; BTC SHORT open from 11-22 at 60,215.78, exit due 12-12 |
| Batch 2 (H1–H4, BTC/ETH) | H1 BTC 2 (−145 bp), H1 ETH 2 (+133 bp), H3 BTC 8 (−26 bp), H3 ETH 8 (+5 bp), H4 BTC 1 (−169 bp) | – | – | monitoring only; earliest evaluation 2027-05-14; H2 BTC/ETH longs due to close 11-30 00:01 |
| Library paper tests (other branch) | 0 / 0 / 0 | – | – | other branch's commits **still paused** (last commit 2026-11-13 01:10) |
| SignalPro (SIG-001–004) | 1 prospective | −1.0R | – | no new screenshots since 11-13 |

- Theory-library freeze (other branch): **intact, 90 files match.**

## Due in the next 7 days

- **2026-12-01 06:41:** first monthly honesty check (G7).
- **2026-12-02 13:15:** US ADP (forecast 80K).
- **2026-12-04 13:30:** NFP capture (forecast 92K, unemployment 4.1%).
- 2026-12-05 10:17: proxy-vs-Exness reconciliation (other session's task).
- Next weekly status: 2026-12-07 05:13 UTC. Later: CPI capture 2026-12-10, STR-046 BTC exit 2026-12-12. No decision look is due.

## Failures

- STR-008 stopped 2026-11-28 and 2026-11-29 (data revision); recovered 2026-11-30.
- Stale alert file makes the watchdog report a problem (see above).
