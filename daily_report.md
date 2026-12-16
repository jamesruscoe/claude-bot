# Daily report — 2026-12-16T09:33:51+00:00

Market: **fx** · judge: deterministic · paper only

## Candidates (1)
- **USDCAD=X** long score 50 R:R 2.0 — TAKE/low/quarter · blocked: below calibrated FX_MIN_SCORE (50<85)

## Ledger (running, sized R)
- 0 open · 2 closed · win rate n/a · total +0.01R

## Rejections by reason (all-time)
- no_setup: 836
- stale_feed: 99
- below calibrated FX_MIN_SCORE (50<85): 66
- regime_blocked: 23

> Paper only. Live bid/ask via an OANDA practice account is a documented TODO (see ARCHITECTURE.md / PROGRESS.md) — fills here use yfinance mid + assumed spread.