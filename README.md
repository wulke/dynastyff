# dynastyff

A local web app for practicing dynasty startup drafts. Run a full 12-team snake mock against simulated bots, with an optional Claude-backed advisor for pick guidance and strategy stress-testing. A **My Team** section connects your real Sleeper leagues (read-only) and keeps their rosters, teams, and trade offers synced into the local database as the foundation for season management.

## Prerequisites

- Node.js 22.14+ (`.nvmrc` pins Node 22 — run `nvm use`; `better-sqlite3` 13 needs N-API 10)
- Playwright (for ETL scraping)
- `ANTHROPIC_API_KEY` (required for advisor features only — draft pick advice and My Team trade analysis; core draft and roster scoring run offline)

## Setup

```bash
# Install dependencies
npm install

# Upgrade an existing local SQLite database without deleting its data
npm run db:migrate

# Initialize a fresh local SQLite schema (destructive: deletes the local DB file)
npm run db:init

# Install Playwright browsers
npx playwright install

# Configure environment
cp .env.example .env
# Add your ANTHROPIC_API_KEY to .env

# Populate NFL and devy player values
npm run etl
npm run etl:devy

# Export the browser snapshot used by the static build
npm run export:snapshot

# Start the backend API server
npm run serve

# Start the UI dev server in a second terminal
npm run dev
```

The Vite dev server proxies `/drafts`, `/configs`, `/sleeper`, `/season`, `/league-imports`, `/devy-players`, and `/devy-notes` requests to `http://localhost:3001`, so both commands should be running for draft creation, saved-config reads/writes, state/history reads, the live draft SSE stream, My Team Sleeper connections/sync/roster overview, and the Devy view.

Open the Vite URL shown in the terminal to begin.

## Usage

1. **Resume or start** — if saved drafts exist, the Drafts List page lets you resume an in-progress draft, review a completed one, or start a new draft. Otherwise you land on the config screen.
2. **Configure your league** — set team count, roster slots, scoring, and your draft position; optionally import the same settings from a public Sleeper league ID or URL, then adjust any field before starting.
3. **Draft** — the app runs a full snake draft; bots pick for the other 11 teams automatically, may initiate a value-thresholded trade with another bot before selecting a pick, may proactively bring you trade offers during their turns, and will evaluate your counters before the bot chain resumes. If no available player clears a bot's configured position-value floor, it makes a one-pass attempt to move its current pick for future capital, then fills its greatest open roster need or takes noisy BPA once its roster is full. The live draft room is split into **Board**, **Players**, **Feed**, and **Roster** tabs so you can inspect the draft board, available players, the room-wide pick feed, or a single team's pick log without leaving the room.
4. **Use the advisor (optional)** — open the **Advisor** control in the Draft Board header for a non-blocking right-side panel. Ask Claude to **Advise me** for a recommendation, or **Grill me** to pressure-test your own reasoning.
5. **Review your results** — once the draft completes, open the **Draft Grade Summary** for your overall grade, the room leaderboard, and your final roster, then drill into **Full History** (Pick Log / Roster View / Trade Log) if you want it.
6. **Connect a real league (My Team)** — open **My Team** in the header to connect Sleeper leagues by username or league ID. Connected leagues land on the **Roster Overview**: overall and per-position grades (QB/RB/WR/TE) with percentiles, plus a contender/middle/rebuilder tier derived from starter strength, points scored, and record; the same tier badge appears in **Trade Recommendations**. Your full roster includes taxi/IR — taxi rows carrying a commissioner-set devy nickname render the college player as the primary label with the placeholder NFL player as muted secondary text. The header warns when synced data is stale; **Refresh** re-syncs from Sleeper. League tabs switch between multiple connected leagues; **Manage connections** exposes sync status and disconnect. Below the roster, the **Devy Claims** panel (leagues with devy taxi nicknames only) lists every team's devy claims alongside the unclaimed KTC devy board with a draft-year filter — who's already picked vs. who's left for upcoming rookie drafts. **Pending Offers** lists incoming Sleeper trade proposals with a five-signal verdict badge (win / loss / neutral); **Analyze** asks Claude to explain the score (needs `ANTHROPIC_API_KEY`; without it you still get the signal scores). **Trade Recommendations** scans every other roster for exploitable imbalances — surplus positions against counterparties that need them — and groups proactive candidates by the need they address (QB/RB/WR/TE targets, pick acquisitions, value sells; top three per group, positive composites only). Each candidate's **Analyze** posts the hypothetical offer to the same Claude endpoint. **Waiver Wire** scans the league's free agents (top 50 by value) and proposes add/drop pairs — the lowest-value bench player at the position when your roster is full, no drop when it isn't — ranked by value delta plus positional need (max five per position, positive deltas only); **Analyze** gets Claude's take on a specific pair. This completes the Season Management roadmap.

A GitHub Pages–hosted static build (no backend, no advisor) is also available for offline practice; see `docs/llds/static-build.md`.

## Configuration

| Setting | Default | Notes |
|---|---|---|
| Sleeper league import | Optional | Enter a public Sleeper league ID or full league URL to pre-fill team count, scoring, TE premium, and supported roster slots. Sleeper `draft_rounds` is ignored; rounds are suggested from the roster-slot total. |
| Teams | 12 | |
| Draft rounds | 20 | |
| Scoring | PPR | Base scoring format; TE Premium is selected independently (Off, TE+, TE++, TE+++) |
| User pick position | Configurable | Selected on the config screen |
| Future pick years | 3 | |

All settings are configurable on the league config screen before starting a draft. Claude-backed features — draft pick advice and My Team trade analysis — require `ANTHROPIC_API_KEY` set in `.env`; the core draft loop and all roster/trade scoring run fully offline (trade analysis degrades to signal scores when the key is absent).

`config/archetypes.json` tunes bot behavior. For pick scoring, `preferredPositionValueFloors` acts as a hard pre-filter before scoring and triggers the one-pass pick-trade/need/BPA fallback only when every available player misses its position floor; `candidatePoolThreshold` keeps weighted-random sampling inside a score tier near the best candidate, and `needModifier` is a bounded bias-band half-width rather than a raw multiplier: the shipped defaults are `0.05` for `bpa` and `0.25` for the other archetypes, so need/position/youth/handcuff signals can only nudge a player's score within that band around pure dynasty value. `randomness` is applied as score-relative weight jitter, so the same setting has a visible effect whether player scores are in the hundreds or thousands.

Bot decision-making (bounded need-bias pick scoring, trade evaluation, archetype tuning in `config/archetypes.json`) is documented in [`docs/llds/bot-simulator.md`](docs/llds/bot-simulator.md). Draft engine and API behavior is documented in [`docs/llds/draft-engine.md`](docs/llds/draft-engine.md). UI behavior is documented in [`docs/llds/ui.md`](docs/llds/ui.md).

## ETL

`npm run etl` scrapes NFL player and pick values from KTC, FantasyCalc, and RosterAudit, normalizes them on each source's player scale, and writes the local `players` and `pick_values` tables; it then syncs all connected Sleeper leagues as its final step (skipped silently when none are connected — a failed Sleeper sync never fails the ETL run). Run `npm run db:migrate` once to backfill existing stored pick values from raw snapshots. `npm run sync:sleeper` runs the Sleeper sync in isolation. `npm run etl:devy` independently scrapes KTC's devy board into `devy_players`; it does not mix college values into NFL rankings. Run both before `npm run export:snapshot` to include devy data in the static build. The global **Devy** link opens a browsable college-values view (it and **My Team** are mutually exclusive — opening one closes the other) with position, draft-year, and school filters. For a connected Sleeper league it also resolves each player's devy ownership (taxi `devy_name` claims): claimed players show the owning team's name, unclaimed ones an explicit **Unowned** marker (unknown shows `—` when no league is connected). A notes icon on every row opens a per-player scouting-note modal — notes persist in the local `devy_player_notes` table and are keyed by the player's stable board id, so they survive `etl:devy` refreshes.

Full scraper, normalization, and matching behavior is documented in [`docs/llds/etl-pipeline.md`](docs/llds/etl-pipeline.md). Sleeper sync behavior (connection flow, week-sweeping trade transactions, player matching, partial failures) is documented in [`docs/llds/sleeper-sync.md`](docs/llds/sleeper-sync.md).

A weekly GitHub Actions workflow (`.github/workflows/scheduled-refresh.yml`) runs the ETL on a schedule, gates the result with `npm run etl:sanity-check` (fixed player/pick-count floors), and opens a PR with the refreshed `data/snapshot.json` for review rather than pushing to `main` directly. It dispatches CI for the refresh branch. `workflow_dispatch` triggers an on-demand refresh. See [`docs/llds/etl-scheduling.md`](docs/llds/etl-scheduling.md).

`player-aliases.json` lives at the project root and lets you map scraper name variants onto a canonical player:

```json
{
  "aliases": [
    {
      "canonical": "Odell Beckham Jr.",
      "variants": ["Odell Beckham", "OBJ"]
    }
  ]
}
```

## Commands

| Command | Purpose |
|---|---|
| **Setup** | |
| `npm run db:migrate` | Upgrade an existing local SQLite schema without deleting synced data, ETL history, or drafts |
| `npm run db:init` | **Destructively** delete and recreate the local SQLite schema; use only for a fresh database |
| `npm run etl` | Scrape and normalize player/pick values |
| `npm run etl:devy` | Scrape and normalize KTC devy player values |
| `node scripts/devy-claims.mjs` | Extract devy claims from Sleeper taxi-squad nicknames (roster `p_nick_` metadata) and regenerate `data/analysis/devy-ownership.csv` + `devy-available.csv`; also prints trade context (records, open taxi slots, trading block, future-pick trades) |
| `npm run sync:sleeper` | Sync all connected Sleeper leagues without the scraper pipeline |
| `npm run export:snapshot` | Refresh `data/snapshot.json` for the static build |
| `npm run etl:sanity-check` | Gate a refreshed snapshot against player/pick-count floors |
| **Dev** | |
| `npm run serve` | Start the local HTTP API server and SSE stream |
| `npm run dev` | Start the Vite React frontend |
| `npm run dev:static` | Run the static (browser-only) build in Vite dev mode |
| **Test** | |
| `npm run test` | Run the full server + UI test suite |
| `npm run test:server` | Run backend tests |
| `npm run test:server:slow` | Run the isolated full-draft bot characterization test |
| `npm run test:ui` | Run UI tests |
| `npm run test:coverage` | Run tests with coverage thresholds |
| `npm run typecheck` | Verify TypeScript types without emitting build files |
| **Build** | |
| `npm run build` | Build the TypeScript backend and the Vite UI bundle |
| `npm run build:static` | Build the browser-only GitHub Pages bundle into `dist/static/` |
| `npm run preview` | Preview the built Vite UI bundle locally |
| **Workflow** | |
| `/grill-me` | Stress-test a feature idea or design before implementing |
| `/to-issues @<spec-or-lld>` | Break a spec or LLD into independently-grabbable GitHub issues |
| `./scripts/do-work.sh [claude\|codex\|pi]` | Spin up an agent to implement an open issue |

## Project Structure

```
docs/
  high-level-design.md   # System overview and design decisions
  llds/                   # Low-level designs per component
  specs/                  # EARS specs per component
config/
  archetypes.json         # Bot archetype tuning (trade thresholds, floor/tier pick filters, bounded pick-scoring bias bands)
src/
  db/                     # SQLite schema and init
  draft/                  # Draft engine, bot logic, and trade/transaction service
  etl/                    # Scraper pipeline and snapshot export
  server/                 # Express API and SSE stream
  ui/                      # React frontend (HTTP-backed)
  ui-static/              # Browser-only frontend for the GitHub Pages build
tests/                    # Server and UI test suites
.github/workflows/        # ETL snapshot refresh and Pages deploy
```

## Architecture

See [`docs/high-level-design.md`](docs/high-level-design.md) for the full system design, and [`docs/llds/`](docs/llds/) for component deep-dives.
