# fpl-report

Weekly FPL mini-league report. Pulls data from the public FPL API, computes
a set of awards for the gameweek, and prints/posts a Slack-formatted summary.

No dependencies — plain Node 22+ (`fetch`, `process.loadEnvFile()`).

## Setup

```
cp .env.example .env
# edit .env with your league ID and Slack webhook URL
```

## Usage

```
node fpl-report.js               # print report to console only
node fpl-report.js --post        # also post to Slack (requires SLACK_WEBHOOK_URL)
node fpl-report.js --gw=3        # force a specific gameweek instead of auto-detecting
node fpl-report.js --post --force  # post even if this gameweek was already reported
node fpl-report.js --dry-run     # don't write data/last-standings.json
node fpl-report.js --list-managers --dry-run   # print FPL entry ID -> name, for building manager-mapping.json
```

The gameweek is auto-detected as the most recently finished, bonus-confirmed
event from `bootstrap-static/events`. Override with `--gw` for backfills or
debugging.

With `--post`, a gameweek that's already been reported (per
`data/last-standings.json`) is skipped, so scheduled runs during an
international break don't repeat the last report. Pass `--force` to post anyway.

## Manager mentions

`manager-mapping.json` (FPL entry ID → Slack user ID) lets the report
`@mention` managers instead of printing their FPL name. It's optional — any
manager without an entry just falls back to "Player Name (Team Name)".

To fill it in:
1. `node fpl-report.js --list-managers --dry-run` — prints each manager's FPL
   entry ID next to their name, ready to paste into the JSON file.
2. In Slack, open each person's profile → `...` → **Copy member ID** to get
   their Slack user ID (looks like `U012ABC3DEF`).
3. Fill in the matching entry:
   ```json
   { "1884325": "U012ABC3DEF" }
   ```

Update it whenever someone joins the league.

## Insights

Manager of the Week, Runner Up, average points, bench watch, best/worst
transfer, most transfers this season, best team value, rank rise/fall, most
captained/owned, most transferred in/out, plus:

- **Super Sub** — biggest points swing from an automatic bench substitution
- **Differential Captain** — highest-scoring captain pick owned by <10% of the league
- **Team Twins** — the two closest squads in the league (shown when they differ by ≤2 players)
- **Hit Regret** — took a transfer hit and still scored below the league average
- **On the Rise / In Freefall** — longest current streak of consecutive weeks climbing/falling in rank
- **Most Consistent** — lowest week-to-week variance in score across the season
- **In Form** — the three managers with the most points over the last five gameweeks
  (only managers who played all five; silent until GW5)
- **Longest-Suffering Bench Warmer** — player who's sat unused on the same manager's bench for the most consecutive weeks

Several of these need multiple gameweeks of history to say anything (streaks,
consistency, bench-warmer) and will be silent for the first few runs — this
is expected, not a bug.

## Themes

A one-off festive re-skin of the weekly report: new header, an intro line, themed
award names (the plain name stays in brackets) and a sign-off. Numbers and award
logic are unchanged.

```
node fpl-report.js --gw=15 --theme=christmas --dry-run   # preview
```

`--intro="..."` (or the **intro** box on a manual workflow run) replaces the top
line with a hand-written blurb, themed or not.

To theme just the *next* report, commit `data/next-report-theme.json`:

```json
{ "theme": "christmas" }
```

It's used by the next successful `--post` and then deleted (and the deletion is
committed by the workflow along with the snapshot), so the report after that is
back to normal. To cancel, delete the file. Themes live in `THEMES` in
`fpl-report.js`.

## Snapshot

`data/last-standings.json` stores last run's league standings, plus rolling
per-manager rank history and bench-warmer streak state, so week-over-week
insights (rank rise/fall, streaks, bench warmer) can be computed as deltas.
It's overwritten (not appended) each run and is meant to be committed back to
the repo by CI — see the workflow.

## GitHub Actions

`.github/workflows/weekly-report.yml` runs early on Tuesday (05:07 UTC, with a
second attempt at 09:07 UTC — GitHub often starts scheduled runs hours late),
retries on Wednesday and Thursday in case the gameweek hadn't settled yet (e.g.
Monday night football), and runs via manual `workflow_dispatch`. Retries are
harmless: an already-reported gameweek is skipped.
Configure these repository secrets:

- `FPL_LEAGUE_ID`
- `SLACK_WEBHOOK_URL`

The workflow commits the updated snapshot back to the repo after each run.

## Failure behaviour

The FPL API is undocumented and occasionally changes shape. This script
fails loudly (non-zero exit, descriptive error naming the endpoint/field)
rather than silently producing an incomplete report.
