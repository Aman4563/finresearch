# Using FinResearch

The app (`http://127.0.0.1:3100`) covers everyday use; it needs the API running (`uv run finresearch serve`). This
page lists the command-line equivalents and the jobs that are easier to start from a terminal. Every command has
`--help`.

## Setup details

```bash
# local models for the fallback tier (optional; skipped tasks are marked degraded)
ollama pull qwen3.5:9b && ollama pull qwen3.5:4b && ollama pull qwen3-embedding:0.6b && ollama pull glm-ocr

cp .env.example .env        # optional overrides; never commit .env
uv run finresearch bridge health          # Claude login, local models, memory, limits
uv run finresearch bridge limits          # the Claude plan's 5-hour and 7-day windows, as last seen (a reading
                                          # whose window has since reset is shown as expired, with its date)
uv run finresearch bridge usage --runs 10 # which agent roles spend the plan: cost share, tokens, turns per role
```

## Running the app

```bash
uv run finresearch serve                 # API on http://127.0.0.1:8710 (OpenAPI docs at /api/docs); also runs the monitor
cd web && pnpm build && pnpm start       # app on http://127.0.0.1:3100
```

The monitor inside `serve` runs the scheduled jobs: live refresh in market hours, IPO subscription and listing
checks, the nightly portfolio valuation, fund ranks, the stock peer dataset, disclosures, the statement inbox and
forecast scoring. `uv run finresearch monitor run` runs it without the API. `serve` refuses to start (exit 1) when
its port is already in use, so a second copy never runs a second monitor.

The after-close market jobs (stock peers, disclosures, IV history) skip NSE holidays. If NSE's holiday list for the
year can't be loaded, they don't run at all (they fail closed): the monitor logs it, raises one warning alert a day,
and tries the list again every hour.

### Start at login (launchd)

Started by hand, the API, the monitor and the web app stay down after a restart of the Mac until someone starts them
again (in November 2026 that took three weeks to notice, #507). Three LaunchAgents fix that. They run in your login
session (`gui/<uid>`), because the app's secrets are in the login Keychain.

| Job | What it runs | Restarted by launchd |
|---|---|---|
| `in.finresearch.api` | `caffeinate -i uv run finresearch serve --log-file data/logs/serve.log` (API + monitor, 127.0.0.1:8710) | when it exits, at most once per 30 s |
| `in.finresearch.web` | `pnpm start -H 127.0.0.1 -p 3100` in `web/` | when it exits, at most once per 30 s |
| `in.finresearch.healthcheck` | `scripts/healthcheck.py`, every 5 minutes | not needed: each run is short |

```bash
scripts/launchd/install.sh --print      # show the three plists it would write; changes nothing
scripts/launchd/install.sh              # write them to ~/Library/LaunchAgents and load the jobs not loaded yet
scripts/launchd/uninstall.sh            # unload the jobs (this stops the services) and delete the plists
```

- **Install** is safe to repeat: an unchanged plist is not rewritten and a loaded job is left as it is. It never
  stops, kills or restarts anything. The templates in `scripts/launchd/` hold no path of yours; the installer fills
  in the checkout path, your home folder, the labels and the folders where `uv`, `pnpm`, `node` and `pg_isready`
  are. If a plist changed for a job that is already loaded, the installer prints the two commands that apply it.
- **If the app is already running** (started by hand), installing starts no second copy. Each job first looks at
  its port; while something answers there it waits, looks again every 15 seconds, and starts the service when the
  port is free. So the hand-started copy keeps running until you stop it, and then the job takes over. Do not
  start a copy by hand while the jobs are loaded: it would only make the job wait again.
- **Restart** (after a deploy, or when something hangs) is one command per service; launchd stops the running
  instance and starts it again:
  ```bash
  launchctl kickstart -k gui/$(id -u)/in.finresearch.api     # API + monitor
  launchctl kickstart -k gui/$(id -u)/in.finresearch.web     # web app (after `pnpm build`)
  ```
  A research run in progress is a separate worker process and is not stopped by this.
- **How do I know it is running?**
  ```bash
  launchctl print gui/$(id -u)/in.finresearch.api | grep -E 'state|pid|last exit'   # state = running, a pid
  curl -s http://127.0.0.1:8710/api/health          # {"ok":true,"version":"…","vector":true}
  curl -sI http://127.0.0.1:3100/ | head -n 1       # the web app answers
  tail -n 5 data/logs/healthcheck.log               # the last problems, if any
  cat data/state/healthcheck.json                   # "checked_at": the last check; "ok": true
  ```
  Logs: `data/logs/serve.log` (the API and the monitor, rotated), `data/logs/web.launchd.log` (the web app), and
  `data/logs/serve.launchd.log` (the launcher's own lines, and anything printed before the API's log starts). A
  job's own output always goes to a `*.launchd.log` file: launchd cannot start a job whose output file was
  created by another process, such as the `web.log` of an app started by hand (#523).
- **If the web app does not answer after a login** and `data/logs/web.launchd.log` ends at "starting": macOS may
  be waiting for you to answer a privacy prompt ("... would like to access files in your Desktop folder"), which
  appears when the checkout is under Desktop, Documents or Downloads. Click Allow. macOS asks on behalf of the
  job's main process and remembers the answer for that program. The main process of all three jobs is `/bin/bash`
  (the launcher, which runs the service as its child), so a Homebrew upgrade of `node` or `uv` does not change it
  (#529). Not tested: whether a freshly upgraded `node` then really starts without a prompt, which would need
  this Mac's privacy settings reset. The health check looks every five minutes, and says when a prompt may be waiting.
- **Uninstall** stops the three jobs' services. Start the app by hand afterwards (above), or install again.

#### The health check

`scripts/healthcheck.py` needs neither the app nor the database, and never reads `.env`, `~/.pgpass` or the Keychain.
Every five minutes it asks: does Postgres accept connections (`pg_isready`), does the API answer, does the web app
answer, and can Postgres load pgvector (`/api/health`'s `vector`). A problem that is still there on the next run
gets one macOS notification, repeated every six hours while it lasts, and a line in `data/logs/healthcheck.log` on
every run. While Postgres is down only that is reported, since the API cannot answer without it.
`uv run --no-project python scripts/healthcheck.py --dry-run` prints what it sees and changes nothing.

The stale lock: after an unclean shutdown `postmaster.pid` can name a process ID that, after a restart, belongs to
another program, and Postgres then refuses every start. The check reports this case only when all of these hold:
Postgres gives no answer, the file exists, the process with that ID is alive and is not a postgres process, and no
postgres process exists at all. By default it only tells you the command to run. If you install with
`scripts/launchd/install.sh --allow-move-stale-postmaster-pid`, it moves the file aside itself (to
`postmaster.pid.stale-<time>` in the same folder; it never deletes it), but only after two runs in a row saw exactly
that case and a fresh look just before acting still does. It never starts or stops Postgres: Homebrew's own job
starts it at its next retry.

#### If the app or the database is down

1. `pg_isready` says whether Postgres accepts connections; `brew services list` whether its job runs.
2. If Postgres does not start, read its log; a stale `postmaster.pid` is described above (the health check's
   notification names the exact `mv` command).
3. `could not access file "$libdir/vector"`: pgvector is missing for this Postgres. Rebuild it
   (`docs/dev/ENGINEERING_HANDOFF.md`, "pgvector on Postgres 17").
4. When Postgres is back: `launchctl kickstart -k gui/$(id -u)/in.finresearch.api`.
5. Missed evenings refill by themselves at the next evening run (see "Catch-up after an outage" below). The forward
   quote recorder, the F&O card log and the intraday archive cannot be refilled: nobody serves those sessions again.

### Logs and retention

```bash
uv run finresearch serve --log-file ../data/logs/serve.log                 # API + monitor logs, rotated by size
cd web && pnpm start 2>&1 | uv run finresearch logpipe ../data/logs/web.log  # the app's output, rotated by size
uv run finresearch prune                                                      # run the retention policy now
```

Each log file is capped at 10 MB and keeps 5 older files (`serve.log.1` … `.5`). A shell redirection
(`> serve.log`) is never rotated, so use the commands above.

Retention (the monitor runs it weekly, early on Monday IST; `monitor/retention.py`):
- HTTP cache (`data/cache/http`): an entry is deleted once it is past the TTL it was cached with. Entries cached
  before the TTL was stored are deleted after 60 days (the longest TTL in use is 45 days).
- Intraday 1-minute series (`intraday_series`) are never deleted (#366): NSE serves only the current session, so
  an old session cannot be fetched again (about 1 MB a year; until #366 rows older than 400 days were deleted).
- Never deleted: research packs and reports, backups (`scripts/backup.sh` keeps the newest 14), documents, run
  transcripts and the validation archive (`data/archive`).

### Backups and research batches

```bash
scripts/backup.sh                                   # nightly local dump; also off-machine when a destination is set
uv run finresearch backup init-key                  # once: the off-machine copies' key, in the Keychain
uv run finresearch backup import-key                # a new Mac: install the escrowed key (hidden prompt / stdin)
uv run finresearch backup offsite                   # encrypted copies of the database and its forward-only tables
uv run finresearch backup offsite --vault           # the vault database, once after a load (keeps 2 copies)
uv run finresearch backup status                    # exit 1 unless every forward-only table has a copy <= 1 day old
uv run finresearch backup drill                     # quarterly: restore the newest copy into a scratch *_test database
uv run finresearch batch run -- uv run finresearch fno backfill --from 2022-01-01   # outside 09:00-15:45 IST only
```

The off-machine destination is `FINRESEARCH_BACKUP_OFFSITE_DIR`, a folder that must already exist (a mounted drive,
NAS share or cloud-synced folder); copies are encrypted on this Mac first. Details: `docs/BACKUPS.md`.
`backup.sh` says why it did not dump: exit 3 "REFUSED: plaintext secrets" only when `finresearch secrets check`
found some (its exit 1); exit 5 when the database cannot be reached (the check's exit 3); exit 6 when the check
could not run. Every run records its outcome, and the next morning brief and the Data health card show a refused or
failed backup and the age of the newest good one (unknown until a run is on record).
`batch run` exits 75 when it defers a job (`--wait` sleeps until 15:45 IST instead), runs the job at background
CPU and I/O priority, and pauses it while the market is open.

### Which requests write

GET requests don't change your records, the alert inputs or the forecast ledger:
- The portfolio value history (behind the drawdown and drift alerts) is recorded by the monitor's daily pass and by
  `POST /api/portfolio/snapshot`, which the portfolio page calls once every price is in.
- Journal drafts for new trades are created by the monitor (every minute) and by `POST /api/journal/sync`, which the
  journal page calls when it opens.
- A viewed stock or IPO signal is logged in the forecast ledger by `POST /api/signals/{asset}/{instrument}`, which
  the signal views call. `GET` on the same path never logs. The monitor's own signal checks don't log either.
- IPO subscription snapshots are recorded by the monitor's scheduled checks and archive slots.
  `GET /api/watches/{id}/live` only reads.
- The F&O card log (#360) is an append-only audit of what the app showed: every `POST /api/fno/plan`,
  `POST /api/fno/strategy` and `GET /api/fno/{symbol}/suggest` response appends one row (the suggest GET is the one
  F&O read that writes, because a card shown and never logged cannot be recovered). Rows are never updated or
  deleted; `uv run finresearch fno card-log --since <ISO time with zone>` counts the verdicts before and after it.
- A plan card's forecasts (#376) are recorded in the same `POST /api/fno/plan`; suggest cards (a GET) are recorded
  by the monitor's hourly forecast step. The override log (#376 (d), append-only, personal) is written only by
  `POST /api/fno/overrides` when you mark a card traded or skipped; it is never inferred from your trades.
  `GET /api/fno/card-ledger` and `GET /api/fno/overrides` only read. The fixed probability panel (`prob_panel`,
  market data) is written only by the monitor's forecast step and `finresearch forecasts panel`.
- The Strategy Lab's trial log (#380) is append-only: every lab run that ends appends one `lab_trial` row. Listing the
  lab (`GET /api/fno/lab`) or a run (`GET /api/fno/lab/runs/{id}`) marks a run whose worker has gone silent as failed,
  as before, and now also appends its trial row, so an abandoned run still counts in N. `GET /api/fno/lab/family`
  and `GET /api/fno/lab/versions/{id}/promotion` only read.
- The portfolio's 1-day 95 % VaR (#399) is logged in the forecast ledger only by the monitor's value-history pass,
  on the evening of the history's last day; `GET /api/portfolio/analytics/risk` only reads its backtest.
  `POST /api/journal/pretrade` stores no record (it fills only the price cache, for the marginal-risk line).
- `POST /api/portfolio/analytics/joint-risk/pretrade` (#397) is a POST only because it carries the candidate legs:
  it stores nothing. `GET /api/portfolio/analytics/joint-risk` writes nothing either (it fills only the price caches).
- The daily joint P&L of both books (#397 (b), `joint_pnl_day`, append-only) is written only by the monitor's nightly
  joint P&L pass (23:15 IST on trading days); the joint-risk GET only reads it for the forward-test line.
- An alert's "acted" or "ignored" (#398) is stored by `POST /api/alerts/{id}/feedback` (it also marks the alert read).
  `GET /api/alerts/quality`, the per-rule precision and mute suggestions, only reads.
- An owner-entered risk-free yield (#479) is stored only by `POST /api/rates/owner` (or `finresearch rates enter`) and
  removed by `DELETE /api/rates/owner/{day}/{tenor}`; `GET /api/rates/risk-free`, `/api/rates/owner` and
  `/api/rates/policy` only read.

Some GETs still write caches, by design. They store fetched market data, never your records: the intraday series
archive, the disclosure feed refresh, the ISIN map, the fund cap list, and the HTTP and price caches. The broker OAuth
flow is the one exception that stores state: `GET /api/connections/{key}/login-url` stores the one-time login state,
and the broker's redirect to `GET /api/connections/{key}/callback` stores the token. An OAuth redirect is always a
GET.

## Research reports

```bash
# documents
uv run finresearch docs discover acevector --name "AceVector Limited" --nse-symbol ACEVECTOR   # NSE + SEBI + IR pages
uv run finresearch docs add <pdf-or-url> --company orient-cables --name "Orient Cables (India) Limited" --kind RHP
uv run finresearch docs list
uv run finresearch docs search "largest customer share of revenue" --company orient

# IPOs
uv run finresearch ipo run orient-cables --wait     # full multi-agent run (finds the offer documents first if needed)
uv run finresearch ipo status <run_id>             # steps, models, turns, time and plan-window usage
uv run finresearch ipo render <run_id>             # rebuild the research pack
uv run finresearch evidence regrade                # re-check grade-D (fincalc) citations saved before #265; dry run
uv run finresearch evidence regrade --apply        # write it (back up first: scripts/backup.sh); reversible, idempotent

# listed stocks, mutual funds, bonds
uv run finresearch docs discover infosys --name "Infosys Limited" --nse-symbol INFY --kind stock
uv run finresearch stock run infosys --wait         # verdict BUY / ACCUMULATE / HOLD / REDUCE / AVOID
uv run finresearch fund search "axis midcap direct"
uv run finresearch fund run 120505 --wait
uv run finresearch bond search LTF
uv run finresearch bond run INE027E07998 --wait

uv run finresearch research resume <run_id> --wait  # resume any paused or failed run; finished steps are kept
uv run finresearch mcp config                       # MCP config file for using the tools from Claude Code
```

A finished run writes a research pack to `data/reports/<company>/run-<id>/`:
- folders for offer documents, financial reports, news, major events, valuation and the final report;
- the final report as HTML/PDF, where every figure links to its evidence (page and line, or URL and access time);
- a fact-check log, the claim ledger as Excel/CSV, financial tables and charts.

A report that fails the publish gate is written only as a clearly marked draft (`report_NOT_PUBLISHED.*`) with the
gate's reasons.

### Long runs and a sleeping Mac

A research run takes an hour or more. While a run worker is busy it holds a macOS `caffeinate -is -w <pid>`
assertion so an idle Mac does not sleep (closing the lid still does); turn this off with
`FINRESEARCH_KEEP_AWAKE=false`. Passing failures (the Mac slept, a login refresh collided, the network dropped) are
retried with backoff; when retries run out the run pauses with the reason and resumes by itself. Any other failure
marks the run failed with the reason on its page, and Resume continues from the last finished step.

## Markets and monitoring

```bash
uv run finresearch monitor watch orient-cables     # subscription to the close, allotment, listing, lock-ins
uv run finresearch monitor holidays                # NSE trading and settlement holidays
uv run finresearch fund rank                       # rank every fund within its SEBI category now
uv run finresearch stock peers                     # build the stock peer dataset now (NIFTY 500; slow, polite)
uv run finresearch audit prices                    # cross-check price sources against the exchanges' own figures
uv run finresearch index backfill --from 2013-03-01  # NSE's daily index closes, P/E, P/B, yield, India VIX (#366)
uv run finresearch audit index-eod                 # bhavcopy underlying vs index close; India VIX vs IV30 (no network)
uv run finresearch index tri NIFTY --from 2015-01-01  # APPROXIMATE total-return index from stored closes + yields (#366)
uv run finresearch rates show --tenor 91D          # today's risk-free rate: tier (yours / RBI repo-rate proxy), date, source (#479)
uv run finresearch rates enter --day 2026-10-14 --tenor 91D --yield 5.7281 --source "RBI auction result"  # a yield you read (#479)
uv run finresearch rates owner                     # your entered yields; `rates remove --day ... --tenor 91D` drops one
uv run finresearch rates policy                    # RBI's policy rates the app uses: typed table + decisions read from RBI's RSS feed (#492)
uv run finresearch rates backfill --from 2022-01-01   # FBIL's dated series: PAUSED (#476), refuses without a decision
uv run finresearch audit rates                     # 3-month par-curve rate vs FBIL's 3-month T-bill on stored rows (no network)
uv run finresearch equity backfill --from 2025-09-01  # NSE's full equity bhavcopy: closes, delivery; one file a day (#373)
uv run finresearch audit equity-eod --sample 50    # stored closes vs NSE's history bar on 50 random stock-days (50 requests)
uv run finresearch equity actions-backfill         # NSE corporate actions per F&O stock -> factor history (#369; data-rights decision #481)
uv run finresearch equity symbol-changes           # NSE's symbol-change file (one request; data-rights decision #481)
uv run finresearch equity actions-rebuild          # re-derive stored factors (rights need the equity_eod cum close); no network
uv run finresearch dq run                          # data-quality checks now (the monitor runs them 21:00 and 08:00 IST, #368)
uv run finresearch dq replay --from 2024-01-01 --to 2026-10-22  # content checks over stored history, read only; warn_rate per check
uv run finresearch dq broker                       # Groww vs the app's book, per instrument (personal: printed here only), read only
uv run finresearch events seed                     # load the curated event calendar (RBI MPC, Budgets, 2024 election, FOMC; #367)
uv run finresearch events check --from 2026-10-22 --to 2026-11-24  # the plan card's tier-1 event check for a window
uv run finresearch events refresh                  # forward dates now (#481; the monitor runs it nightly from 21:00 IST): RBI MPC schedules/moves/resolutions (and the policy rates they state, #492) from RBI's RSS feed, India CPI by MoSPI's rule (confirmed via the CPI API), NIFTY review windows by rule, NSE F&O circulars (index changes stored; expiry-day revisions printed to review)
uv run finresearch fno span backfill --from 2008-01-01  # NSE SPAN scan ranges, one file a month (#370)
uv run finresearch fno span margin-check           # margin estimate vs Groww's calculator: the P4.3 trigger
uv run finresearch fno participants --from 2015-01-01  # participant-wise OI and volume (Client/DII/FII/Pro), 2 files a day (#371)
uv run finresearch fno fii-stats --from 2015-01-01     # NSE's FII derivative statistics (.xls, 1 file a day; #371, data-rights decision #481)
uv run finresearch fno panel build --from 2022-01-01   # market-wide stock-options panel from the kept zips, no download (#374)
uv run finresearch fno panel mwpl --from 2022-01-01    # combined OI / MWPL, one file a session; data-rights decision #471 (#374)
uv run finresearch fno panel ban-check                 # derived ban list vs NSE's dated notices on 20 sampled days (#374)
uv run finresearch fno panel coverage                  # per-stock % of sessions with a fitted ATM IV (#374)
uv run finresearch fno panel reconcile                 # panel stock-option OI vs participant-wise OI (#374)
uv run finresearch fno card-log --since 2026-10-21T18:00:00+05:30   # F&O card verdicts before/after a release (#360)
uv run finresearch fno marks --from 2026-10-01      # missing daily marks of open paper legs from stored bhavcopy days (#383)
uv run finresearch fno review --month 2026-10      # the month's post-trade review in one line (#383; reads only)
uv run finresearch fno risk-budget --history-url <db> --out report.json   # #395 Stage 2: the pre-registered
                                                   # P4.2 book limits on 2022-26 (seen): the four sellers on one
                                                   # book, uncapped vs budgeted vs the card rule, against a size-
                                                   # matched control; reads only, never the vault
uv run finresearch fno risk-replay --from 2024-01-01 --json   # #398: replay the IV30-shock, cumulative-shock and gap
                                                   # alerts on the stored series: firings, false alarms a year, the
                                                   # scenario days (reads only; public market data)
uv run finresearch fno risk-replay --touch --from 2026-10-01 --json   # #520: the touch probability's two registered
                                                   # variants (the 2 x P_Q shortcut, the exact first passage) on the
                                                   # book's stored marks (fno_mark): leg-days and alert-days at 0.60
                                                   # under each, the ones that change, firings. Counts only, never a
                                                   # leg; refused if the registration hash moved; reads only
uv run finresearch fno vol-race --json              # #390: the pre-registered volatility forecast race on the stored
                                                   # 2022-26 NIFTY window (HAR-IV vs the implied-variance benchmark,
                                                   # QLIKE, DM-HLN + Holm, 90 % MCS; refused if the hash moved; reads only)
uv run finresearch fno vrp --out vrp_recent.json    # #389: the pre-registered collectable VRP on 2022-26 (NIFTY, BANKNIFTY):
                                                   # model-free 30-day variance vs India VIX, the variance-swap payoff,
                                                   # the short straddle / 25-delta put after dated costs; reads only.
                                                   # --window vault --common-range X --banknifty-from Y --out F: the ONE
                                                   # logged vault read (refused while 2008-21 charges are unsourced)
uv run finresearch vault backfill --from 2018-01-01 --to 2021-12-31 --max-days 400   # the sealed vault (#365), below
uv run finresearch vault status                    # vault load manifest: days by year and status (no market data)
uv run finresearch vault engine-hash               # the engine hash for the vault pin (PREREG.md §2.7)
```

**Catch-up after an outage (#507).** The evening jobs that load one exchange file a day normally re-check a short
window (F&O bhavcopy 10 days; participant files 5; index closes, the full equity bhavcopy and SPAN 4). When the app
was down for longer, each job starts instead at the day after its own store's last loaded day, and at the oldest
day its store still misses inside the bound (a day that failed, or a hole an interrupted run left), so the gap
refills on the first evening the job runs again. Nothing else changes: the jobs still start only after 19:00 /
19:30 IST on a trading day (never in market hours), use the shared NSE budget and the manual backfill's pause between
downloads, and stop after two refusals. The bound is 45 calendar days (SPAN: 14, at ~10 MB a file); both are
proposals, not measured against NSE's tolerance. A gap that reaches further back is not fetched and not hidden: the
job's result names it, the log warns every evening, and one alert gives the command that fills it, for example
`uv run finresearch equity backfill --from 2026-09-02 --to 2026-10-08` (run it outside market hours). The same goes
for a hole behind newer loaded days, looked for up to 90 days back (an older build's short window filled only the
last days of the November outage). An empty store keeps the normal window: its history is the backfill command's
job, and SPAN's one-file-a-month history from before its nightly job is not a gap. Not caught up, because nobody serves them
again: the forward quote recorder, the F&O card log, the intraday archive and the IV recorder. The NSE circulars
listing (10 days) and the paused FBIL rates (45 days) keep their own windows.

The sealed 2008-2021 vault (#364, #365) is loaded only into its own database, `FINRESEARCH_VAULT_DATABASE_URL`
(never the app's: the loader refuses a URL naming it, and refuses days outside 2008-2021). Create it once with
`createdb finresearch_vault` and build its tables with `FINRESEARCH_DATABASE_URL=postgresql+psycopg://localhost/finresearch_vault
uv run alembic upgrade head` (a per-command variable: the app keeps its own URL). Load the 2018-2021 tranche first
(COVID; unblocks the stress replays), then 2008-2017, a few hundred days per night with `--max-days`; it keeps NIFTY,
BANKNIFTY and FINNIFTY index futures and options only, no raw zips by default, and derives fno_iv_eod and
fno_contract with the app's code. Lots come from NSE's circulars (`backtest.lots`) and charges from
`fincalc.charges`; a date with an unsourced lot or charge is skipped by the backtest, never priced with a guess.
The vault is read only through `finresearch.vault.guard` (registered studies, logged reads).

NSE data is collected for personal, non-distributed use only (owner decision #362, `finresearch.data_rights`): it
stays in the local database and `data/`. Backfills go through the shared NSE rate limit, stop by themselves between
09:00 and 16:00 IST on weekdays and after two refusals (HTTP 403/429) in a row, and resume where they stopped. The
owner's decisions of 23-Oct-2026 (#471) apply the same personal, non-distributed, polite-access rules to IIMA's factors
(cited wherever shown) and MoSPI's CPI; every collector asks `data_rights.require` before its first request. FBIL is
paused (#476: its Terms of Use of 13-Oct-2026 forbid a database or feed built from its free site) and no rate series
is collected from anyone (#479): the risk-free rate is the one you enter (`rates enter` or `POST /api/rates/owner`), else
RBI's policy repo rate in force on the day (typed in by hand from RBI's releases to 23-Oct-2026, `fincalc.policy_rates`;
later decisions read from the MPC resolutions in RBI's RSS feed, #492) plus a stated spread (0 bp; held flat beyond 91
days), else unknown before 01-Jan-2015. A decision read from the feed applies from RBI's decision day, like a typed
row; for one decision the first item read wins, and a later one with other rates is flagged, never merged (type the
row into `fincalc.policy_rates` to settle it: the typed table wins on its days). An answer is "possibly stale" once a
scheduled MPC decision has come that has not been read from the feed (or past the event calendar's known MPC
schedule); the data-quality pass warns when a scheduled decision is not read within 2 days, and the monthly series
counts each month's possibly stale days. Fund and portfolio Sharpe/Sortino subtract
each month's own rate and show a labelled factsheet-style figure (the repo on the last working day for every month)
beside it. The bond signal and the archive's G-sec spread have no G-sec curve source and say so.

The owner's second set of decisions of 23-Oct-2026 (#481) asks for low risk and fully automated sources with no hand
curation, using only channels sanctioned for automated use. The same rules now cover NSE's FII derivative statistics,
per-symbol corporate actions, symbol-change file and F&O circulars, and RBI's press-release RSS feed, read for MPC
event dates and, since #492 (the owner's request of 26-Oct-2026: no hand curation), for the policy rates an MPC
resolution states (no other RBI channel is collected: `rbi_rates` stays dropped). RBI provides the feed for
syndication; its site is "All Rights Reserved" and its disclaimer prohibits caching, so the event calendar fetches the
feed without a cache (four times a day, #489) and keeps only facts and links (dates, type, the item's link and title,
and a resolution's repo, SDF and MSF rates as numbers in `policy_rate_obs`, append-only, never its text).
NSE Indices' press releases (their terms forbid automated collection without written consent), MoSPI's release
calendar (no licence text) and #478's reading of RBI's web pages are dropped; BSE's corporate actions wait for the
owner to read BSE's terms. The event calendar's refresh therefore reads:

| Source | What it adds | Requests |
|---|---|---|
| RBI's RSS feed (`rbi_rss`) | MPC schedule (tier 1, with coverage to 31 March), rescheduling notices (the old date stays until the notice), resolutions (the meeting held and the next one it names; the repo, SDF and MSF rates they state, #492) | 1 at 06:00, 12:00, 16:30 and 21:00 IST (#489) |
| MoSPI's CPI rule (`india_cpi_rule`) | India CPI releases a year ahead: the 12th or the next working day, 16:00 IST (MoSPI's release of 12-Oct-2026); NSE holidays stand in for working days, "approximate" where a year's list is unknown | none |
| MoSPI's CPI API (`mospi_cpi`) | marks a CPI release "published" once the API shows the month; a notice if it is still missing a day later | only on a night a release is due |
| NSE Indices' review rule (`nifty_review_rule`) | NIFTY semi-annual review "expected window": the session before the last NSE trading day of March and September (cited, never fetched) | none |
| NSE's F&O circulars (`nse_circulars`) | index constituent changes as dated rows that confirm (or move) the expected window; expiry-day revisions printed to review | 1 and a warm-up |

GDP release dates are left out: MoSPI states each next date, not a rule. RBI's feed lists only its newest ten
releases, so on a busy day an MPC item can leave it before the nightly read; the refresh reports such gaps from RBI's
sequential release numbers (`events refresh` prints them, the monitor keeps them in the night's result).

The nightly stock peer build prices peers from NSE's quote and price-history APIs (about 1,000 website requests a
night) until `FINRESEARCH_PEER_PRICE_SOURCE=equity_eod` switches it to the stored full bhavcopy (#373): peers' prices
are then the bhavcopy's official closes and the year-ago close comes from the store, with a quote only to refresh a
stock's issued shares and classification (every 30 days, or at once on a sign of a split or bonus). A stock the
bhavcopy does not list keeps the quote path. Switch only after a year of history is loaded (`equity backfill`), the
data-health card's `equity_eod` close_vs_quote check has matched for a few nights and `audit equity-eod` shows no
mismatch.

## Portfolio

Most portfolio work happens on **Portfolio → Import** in the app: drop CAS PDFs, tradebooks, holdings statements or
an AIS file there. PDF passwords are typed into a masked field and never stored. Which files to download from each
broker, and the automatic inbox folder, are described in [BROKER_SETUP.md](BROKER_SETUP.md).

From a terminal (the password prompt is hidden; run it in your own terminal):

```bash
uv run finresearch portfolio import-cas ~/Downloads/<cas>.pdf            # preview
uv run finresearch portfolio import-cas ~/Downloads/<cas>.pdf --apply    # import
uv run finresearch portfolio import-tradebook ~/Downloads/<orders>.xlsx --apply
uv run finresearch portfolio tax-csv gains.csv --fy 2027                 # realised gains, one row per FIFO disposal
```

## Forecasts and calibration

```bash
uv run finresearch forecasts calibration     # Brier score, skill vs the base rate, hit rate with Wilson intervals
uv run finresearch forecasts resolve         # score every due forecast now (the monitor does this daily)
uv run finresearch forecasts cards           # record every logged F&O card (card_log) as a forecast (#376; the monitor does this hourly)
uv run finresearch forecasts panel           # log the fixed probability panel for stored F&O sessions and resolve settled ones (#376 (b); hourly in the monitor)
uv run finresearch forecasts card-report     # the card ledger's registered scores before/after registration, and the override rate (read only)
uv run finresearch forecasts horse-race      # the pre-registered card horse race on resolved cards (#377; --window, --json); read only
uv run finresearch forecasts skill           # the live skill monitor per method x event kind x underlying (#378; --json), then skill-monitor-v2: input drift (PSI) of the direction model and the card against their registered windows, and the VaR models' Kupiec mark; read only
uv run finresearch forecasts ipo-intervals   # the IPO ranges' pinball loss and 80 % coverage per year of the 2019-2026 walk-forward with acceptance (d), for the model and the base-rate table (#378; --data a JSONL export, --json); read only, for the owner
uv run finresearch models list                # the model inventory: tier, computed status (validated / unvalidated / failed) and why (#379); the VaR models also show the Kupiec mark (limits: not for limits / not triggered / insufficient data / unknown, #378)
uv run finresearch models revalidate          # re-run the backtest recipes read-only and APPEND per-regime-split stats to model_revalidation; never saves a backtest run (the monitor does this monthly, 22:30 IST, low priority)
uv run finresearch models redteam-new <key> --prereg evals/experiments/<x>/PREREG.md   # start a red-team review file (evals/redteam/README.md)
uv run finresearch forecasts horse-race --source replay --window seen   # the same race on one replayed card per stored session, 2022-26 (addendum A1, plus the business-time challenger p_rw_bus of addendum A2, #384, the parity-forward Black-76 IV challenger p_rn_b76 of addendum A3, #385, and the tail-aware challengers p_rw_emp (IV-scaled empirical) and p_rw_fhs (GJR filtered historical simulation) of addendum A5, #387, and the exit-rule Monte Carlo p_path of addendum A6, #388, with its simulation error and exit-reason score; design | seen | tuesday); read only, run outside market hours
```

### The stock signal's factor diagnostics (#506)

A pre-registered **diagnostic** of the already-registered stock signal (it changes no signal, call or card and is never
an edge claim): the rank IC of each price component against 1, 3, 6 and 12 month forward returns on the point-in-time
Nifty 50, its decay, the two sub-periods, quintile spreads, turnover and the break-even cost, with a block sign-flip
randomisation null and Benjamini-Hochberg q-values over the two registered families
(`evals/experiments/stock_factor_diagnostics/PREREG.md`). The read of the real price cache is the **owner's one-shot
command**, run once from the main checkout (the only one that holds `data/cache/stock_backtest/`):

```bash
uv run finresearch eval factor-diagnostics            # reads data/cache/stock_backtest and the two pinned membership
                                                      # files; writes results.json and RESULTS.md to
                                                      # evals/experiments/stock_factor_diagnostics/ (statistics and
                                                      # counts only, no price); no database, no network
uv run finresearch eval factor-diagnostics --help     # --data-dir, --out-dir, --overwrite, --json
uv run python -m finresearch.factordiag.synth 2000 506   # reprints the registered calibration table from generated
                                                      # panels (no price read; about a minute)
```

It is refused (exit code 2, nothing written) when `factordiag/specs.py`, `PREREG.md` or a pinned membership file
differs from the registration, when the price cache is missing, when the look-ahead audit finds a score that reads
past its decision date or a forward return that reads before it, and when `results.json` already exists (pass
`--overwrite` to replace it; the result is deterministic). What cannot be computed (a month with fewer than 20 names,
a cell with too few months or blocks, a break-even cost when the spread is not positive, the valuation, shareholding
and forensic components that have no point-in-time history) is printed as unknown with its count, never as 0.
