# Trim scheduled jobs

## Current jobs (6)

| Job | Runs | Per day | Verdict |
|---|---|---|---|
| market-indexer-sync | every 5 min | 288 | Duplicate — remove |
| market-indexer-every-5-min | every 5 min | 288 | Keep, slow to every 30 min |
| deployer-wallet-monitor-every-6h | every 6 h | 4 | Slow to once a day |
| deadline-alerts-daily | daily 07:00 UTC | 1 | Keep |
| trader-deadline-alerts-daily | daily 08:00 UTC | 1 | Keep |
| weekly-auto-update-fragility-signals | Mon 06:00 UTC | weekly | Keep |

Today ~581 runs/day, 576 of them the two market syncs, which keep the database awake around the clock.

## Proposed changes

1. **Delete `market-indexer-sync`** — both jobs run the same market sync at the same time (copies trade totals from Algorand TestNet into the database). One is enough.
2. **Slow the remaining market sync to every 30 minutes** (48/day). In-app trades already update the database at once; this sync only catches bets placed outside the app (e.g. via Lora), which are rare and already handled by the admin "Sync" button. Trade-off: an external bet can take up to 30 min to show up.
   - Option: hourly (24/day) if a 1-hour delay is fine.
3. **Wallet monitor: every 6 h → once a day** (09:00 UTC). It only warns when the deployer wallet runs low; balance moves only when markets are deployed by an admin. Trade-off: a low-balance warning may arrive up to 24 h later.
4. Leave the daily alerts and weekly signal update untouched.

Result: ~581 → ~51 runs/day (about 90% fewer wake-ups). Actual credit savings depend on whether the database can then idle; this will be checked in usage after a week.

## Technical details
- `cron.unschedule(1)`; `cron.alter_job(7, schedule := '*/30 * * * *')`; `cron.alter_job(8, schedule := '0 9 * * *')`.
- Verify afterwards with `SELECT jobid, jobname, schedule, active FROM cron.job`.
- No code changes.
