# Colosseum changelog

All notable changes to Colosseum are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

---

## [1.2.2] — 2026-12-18

### Fixed
- **EPD openings keep their move number.** A position from an EPD book
  always started at move 1 with the fifty-move count at zero, whatever the
  book said. It now takes the halfmove clock and fullmove number written
  after the position, or the `hmvc` and `fmvn` opcodes, and only falls
  back to `0 1` when the line gives neither. Engines, the fifty-move rule
  and the saved PGN's move numbers all follow.

---

## [1.2.1] — 2026-11-22

### Fixed
- **The Arena tab stays smooth with a large history.** With hundreds of
  thousands of stored games it froze for over a second every second, and
  opening it or choosing a tournament froze the window for seconds. The
  tournament list now refreshes only when something changes, a tournament
  loads in the background behind a "Loading…" placeholder, and loading no
  longer reads the games' PGN text. The first start after the update
  prepares the database for this, which can take a few seconds once

---

## [1.2.0] — 2026-11-14

Colosseum now has a repository of its own,
[maelic13/colosseum](https://github.com/maelic13/colosseum). Releases are
now tagged `v1.2.0`, `v1.2.1` and so on.

**Installed 1.1.0 does not notice this release.** Its update check only
understands the old tag form. Download 1.2.0 from the
[release list](https://github.com/maelic13/colosseum/releases) by hand
once; from then on the update check works again, and it will offer
Colosseum 2.0 when that is out.

### Changed
- **The update check reads the new `v1.2.0` tag form**
- **Download files are named `colosseum-<version>-<platform>-<arch>`**,
  without the former `-gui`
- **Commands reach the engines sooner and cost less CPU**: each engine has
  its own thread writing its input. An engine's clock still runs from the
  `go` to the arrival of its `bestmove`
- Engine incident reports use plain ASCII dashes, so they read correctly in
  any editor or console

### Fixed
- **Threefold repetition counts the position a game starts from**, as the
  Laws of Chess do: the start position occurring for the third time ends the
  game as a draw. Before, it needed a fourth occurrence

---

## [1.1.0] — 2026-09-22

The application itself changes little; underneath, it now plays its games
on a new, more thoroughly tested engine-playing core.

**Installed 1.0.2 does not notice this release.** Its update check only
understands the old tag form. Download 1.1.0 by hand once; from then on
the update check works again.

### Added
- **`colosseum --version`** prints the installed version and exits
- **Search comments in every exported PGN** — after each engine move the
  score, depth, time, harness overhead and nodes as `{s= d= t= h= n=}`,
  `{book}` on pre-played opening moves, and the `OpeningPlyCount`,
  `WhiteTimeMarginMs` and `BlackTimeMarginMs` tags, so a game can be
  analysed elsewhere without the log
- **`Fixed` column** in the standings CSV export, `no` on every row
  (Colosseum has no pinned ratings)

### Changed
- **A game whose engine could not start is no longer scored.** When a
  tournament cannot launch an engine — a moved executable, a missing DLL, a
  permission — the game is reported as aborted and counted so the tournament
  finishes its other pairings, but it awards no points, no head-to-head
  record and no rating change to either side, it is left out of the PGN
  export, and it shows in the Arena as "not scored" with the reason.
  Previously the game was recorded as a draw, which quietly moved both
  engines' library ratings for a game nobody played. Correct the engine in
  the Engines tab and press Start: the tournament picks up the corrected
  executable and plays the games that were missed. An engine that starts and
  *then* misbehaves — a crash, an illegal move, a lost handshake or a lost
  clock — still loses its game, as before
- The update check reads the GUI's own release list and offers the newest
  stable GUI release; the fallback link is the releases page
- **Download files are named `colosseum-gui-<version>-<platform>-<arch>`**,
  where the architecture is `x64` or `arm64` — 1.0.2 called them
  `colosseum-<version>-…` with `x86_64` and `aarch64`. Nothing about
  installing changes; a script that fetches a release asset by name needs
  the new one

### Fixed
- **The time control in every exported PGN.** An increment below a tenth of a
  second was rounded away, so a 3+0.03 tournament wrote
  `[TimeControl "3+0.0"]` into every game it exported — and into the incident
  headers. The label is now built from the exact milliseconds
- **Engine crashes name their exit status.** When an engine's output ended
  because the process died, the incident report said only "engine terminated
  unexpectedly". It now carries the exit status where the engine can be
  reaped in time, which is what distinguishes an engine that failed from one
  that was stopped
- The application builds on Linux and macOS hosts again (the Windows icon
  resource is only compiled when both host and target are Windows)

---

## [1.0.2] — 2026-07-30

A quality-of-life release: a new performance rating and tiebreak in the
standings, a much clearer gauntlet view, an Arch Linux package, and a long
list of readability fixes.

### Added
- **Arch Linux package** — releases now ship a `.pkg.tar.zst` alongside the
  `.deb` and `.rpm`, installable with `sudo pacman -U` on Arch and its
  derivatives (CachyOS, EndeavourOS, Manjaro, …)
- **Perf column** — the rating an engine's results in this tournament
  correspond to, shown for every engine even when its library Elo is not
  being updated
- **SB column** — the Sonneborn–Berger tiebreak, sortable and explained on
  hover. Engines tied on points *and* SB now share a place, shown as a
  range: 1, 2-3, 2-3, 4
- **Rearrangeable standings columns** — drag any column header to move it;
  the order is remembered
- **Head-to-head cross-highlight** — hovering a cell highlights its whole
  row and column, so a matchup is easy to trace across a wide crosstable
- **Delete key** removes the selected engines or tournaments, with the same
  confirmation as the right-click menu
- Adding a single engine now selects it, ready for editing

### Changed
- **Gauntlet standings** — the gauntlet engine sits pinned at the top of the
  table, marked **G** and unranked; its opponents are ranked by the share of
  points they scored against it (Score column), which replaces the SB
  tiebreak that carries no meaning in a gauntlet
- **Large numbers are grouped** — "2,632,036 openings loaded",
  "5,551 / 15,000 games", and the Pts / SB / Gms columns are readable at a
  glance
- **Material imbalance** in the live view now shows each side's own extra
  pieces — white on the left, black on the right, point difference in the
  middle — and black pieces stay clearly visible in the dark theme
- **Whole option lines are clickable**: clicking a label toggles its
  checkbox (engine options, opening-book limit, UCI check options)
- **Threads and Parallel games are capped** to the machine's CPU core count,
  and never drop below 1
- The Arena tournaments list remembers separately whether it is open on the
  Standings and Live views (open on Standings, hidden on Live by default)
- Panel widths in the Engines and Tournament tabs are remembered
- Engine pickers are sorted by name
- Hovering an Elo the tournament does not update now explains that, instead
  of showing a confidence interval that cannot move

### Fixed
- Scrollbars were invisible in the light theme
- Shredder 13 never received the Syzygy 50-move-rule setting (its option
  name contains spaces, which the option forwarding missed)
- Medals in the standings were clipped on the left, and ranks below third
  did not line up under them

---

## [1.0.1] — 2026-07-10

A packaging and release-tooling patch; no functional changes to the app.

### Fixed
- macOS `.dmg` is now a proper installer: the disk image opens to a branded
  Finder window (light background with the gold-ring motif) with the
  Colosseum app icon and a drag-to-`/Applications` shortcut, carries a
  custom volume icon, and the bundled `Colosseum.app` shows its app icon.
  Previously the CI-built DMG contained a bare, icon-less `.app` and no
  Applications shortcut.
- The app now reports its version as 1.0.1, so a fresh install no longer
  claims an update is available

### Changed
- CI: GitHub Actions dependencies bumped to their latest majors (Node 24
  runtime), Homebrew tap-trust warning silenced

---

## [1.0.0] — 2026-07-09

The first stable release. Since 0.1.0 the app has been redesigned around the
**Arena** tab (live standings + live game view), gained real ratings math,
UCI pondering, and Linux packages.

### Added

#### Arena (replaces the Results tab)
- Live game view with a `Standings | Live` switcher: full-size board
  (bundled cburnett pieces), move list with ECO opening names (embedded
  lichess openings database), material balance, and per-engine panels —
  logo, live eval, depth/nodes/nps, big ticking clocks, and a Fritz-style
  per-depth search output log
- Evaluation graph between the engine panels, fed by **both** engines every
  ply — including the eval of the engine pondering on its opponent's time
- Games rail for parallel play with auto-follow; when a watched game ends,
  auto-follow jumps to the newly launched replacement game from move one
- Standings lens: sortable table (Elo, Δ, points, W-D-L, avg nps, avg depth,
  time/move, forfeits), head-to-head matrix (counts or per-game results),
  termination breakdown, and a settings summary in the side rail
- Tournament management: rename (inline in the header or via the list's
  right-click menu), multi-select with ctrl/shift click, context-menu
  Start / Stop / Force-stop / Delete for single or bulk selections
- Collapsible tournaments list and games rail; auto-load of the newest
  tournament on entry
- Incident forensics: engine crashes/timeouts/illegal moves write a per-game
  report (UCI transcript + stderr) under `data/logs/incidents/`

#### Ratings
- Ordo-style joint maximum-likelihood ratings, recomputed from the full
  standings after every game (never incremental K-factor), anchored to the
  participants' tournament-start ratings, with Fisher-information error bars
- Bayesian damping: virtual draws against each engine's prior keep a single
  upset from producing absurd rating swings
- Library write-back modes: **Never**, **All engines**, or **Chosen
  engines** (checkbox picker); applied after every finished game — the
  non-chosen engines stay anchored, visually and in the math

#### Engines & tournament setup
- Full UCI **pondering**: engines think on the opponent's time
  (`go ponder` / `ponderhit`), bail-outs and prediction misses handled;
  the live view shows "pondering…" with streaming search output
- **Use endgame tablebases** tournament option: off withholds every
  tablebase option from the engines without touching the global paths
- Gauntlet format (seeds vs. the field) alongside round robin
- Time controls: sudden death, base + increment, fixed nodes, fixed depth —
  in addition to time per move
- Global endgame-tablebase configuration (Syzygy / Nalimov / Gaviota paths,
  probe caches, 50-move rule, compression) shared by all engines
- Engine logos (auto-matched from a logo folder), change-executable, clone,
  multi-select with context menu (re-detect, open containing folder, delete)
- Allowlist-based UCI option mapping: thread/hash values are forwarded to
  whatever the engine actually calls them, clamped to declared ranges —
  and never to look-alikes (Rybka's "CPU Usage" throttle stays untouched)
- Config presets + last-used configuration restored on start
- Per-engine tournament overrides (beat library and common options)

#### App
- About dialog with a real **Check for updates** (queries GitHub releases,
  opens the download page; degrades gracefully offline)
- Theme setting: Dark / Light / System, persisted
- Avg depth and time/move statistics per engine, persisted per game
- One-transaction schedule inserts (large tournaments no longer freeze the
  UI on start)

### Changed
- Engine identity is "name version" everywhere a single string names an
  engine (PGN tags, live view, standings, error messages)
- Tournament deletion force-stops and unloads a running tournament first;
  bulk delete handles the currently loaded tournament correctly
- Store connections use WAL plus a busy timeout — concurrent GUI/driver
  writes no longer fail spuriously
- Force-stopped games are requeued at the front of the schedule and replay
  in launch order on resume; round numbering stays correct
- Termination counts and play clocks survive stop/resume
- Linux packaging: `.deb` and `.rpm` packages (with desktop entry and icon)
  replace the Flatpak manifest

### Fixed
- Engines reporting `nps 0` (e.g. Fruit) get their speed derived from
  nodes/time
- Live "Playing" panel shows all in-flight games and drops killed ones
  after Force-Stop
- Countless live-view layout fixes: no stray scrollbars above the minimum
  size, stable engine-card headers at any width, hover-stable widgets

---

## [0.1.0] — 2026-06-09

### Added

#### Engine Management
- Engine library tab: add a single executable or scan an entire folder
- Auto-detection via UCI handshake: reads `id name`, `id author`, and all `option` lines
- Typed option editors per UCI option type (check, spin, combo, string, button)
- Editable metadata: name, version, Elo, launch args, working directory, env vars
- Two-click delete confirmation; re-detect button refreshes options in place
- Engines persisted to `engines.json` in the OS config directory

#### Tournaments
- Round-robin format with configurable cycles and games-per-pair
- Time control: time-per-move with value + unit picker (ms / s / min); down to 10 ms/move
- Concurrency: configurable parallel games (semaphore-limited)
- Common forwarded engine options: Threads, Hash (MB), SyzygyPath, Syzygy50MoveRule,
  Ponder (default off for fair fast games)
- Adjudication: draw (eval threshold + consecutive plies), resign/win (eval threshold),
  max-move count — each individually toggleable
- Elo policy: per-game (default), end-of-tournament, or never

#### Opening Books
- EPD files: one position per line; extra opcodes ignored; FEN validated via shakmaty
- PGN files: first N plies of each game become one opening line
- Opening order: sequential or random (deterministic SplitMix64 shuffle from a seed,
  reproducible across resume)
- Optional count cap; live preview (count + sample label) while picking
- Both engines play the same opening from both sides per encounter

#### Live Results Table
- Updates after every game without blocking the GUI
- Columns: engine name / version / Elo / Elo Δ / points / games played / W-D-L /
  head-to-head matrix / avg NPS
- Click any column header to sort ascending; click again for descending
- Engine errors and crash messages surfaced in a dedicated error panel

#### Controls
- **Go**: start a new tournament or resume a stopped one
- **Stop**: graceful drain — no new games started, in-flight games count as real results
- **Force-Stop**: immediate kill of all engine processes; in-flight games discarded;
  tournament remains resumable from completed games only

#### Persistence & Resume
- SQLite database per data directory (or `--portable` for next-to-executable)
- Full tournament config snapshot stored for reproducibility and audit
- Opening FEN + pre-moves persisted per game; resume reuses the same openings
- Per-game PGN appended live to the user-chosen output file
- Correct FEN tags and fullmove numbering in PGN for non-standard start positions

#### GUI
- Dark theme with warm gold accent; custom procedurally-drawn arena icon
- Scalable two-pane layouts (egui `SidePanel`) that fill any window size
- Window geometry persisted and restored on next launch
- Confirm-on-close dialog while a tournament is running
- High-DPI support via eframe's native scaling

#### Distribution
- Single self-contained native binary; no runtime, no installer required for portable use
- Release CI: Windows MSI + zip, Linux tar.gz, macOS DMG + tar.gz
  (triggered by `v*.*.*` git tags)
- Flatpak manifest for Linux distribution (GNOME Platform 46)
- `docs/macos-signing.md`: guide for future codesign + notarization
- `--portable` flag: keeps all data next to the executable

### Technical notes
- Rust workspace: `colosseum-core`, `colosseum-uci`, `colosseum-engine`, `colosseum-gui`
- MSRV: Rust 1.88 (edition 2024)
- 70 unit + integration tests; tests use real Stockfish (skipped gracefully when absent)
- Guaranteed child-process cleanup on game end and app exit (Windows job objects /
  Unix process groups via `tokio::process`)

---

[Unreleased]: https://github.com/maelic13/colosseum/compare/v1.2.2...HEAD
[1.2.2]: https://github.com/maelic13/colosseum/releases/tag/v1.2.2
[1.2.1]: https://github.com/maelic13/colosseum/releases/tag/v1.2.1
[1.2.0]: https://github.com/maelic13/colosseum/releases/tag/v1.2.0
