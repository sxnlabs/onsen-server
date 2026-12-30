# AGENTS.md

This file provides guidance to Codex (Codex.ai/code) when working with code in this repository.

## What this is

This repo is the Onsen **server**. The project is split across three locations: the server (here, `~/Workspace/SXN-Labs/onsen`), the native iOS/watchOS app (`~/Workspace/Apps/Onsen`), and the specs (`~/Specs/Onsen`). The server is the single-process FastAPI runtime that replaces the Intex iOS app for an Intex PureSpa (Baltik) on the LAN. It talks raw TCP to the spa's wifi module on port 8990. No cloud, no vendor SDK, protocol reverse-engineered from `mathieu-mp/aio-intex-spa` and validated against the real device (<spa-ip>). `~/Specs/Onsen/server.md` is the canonical server product spec — read it before this file for context.

## Commands

```bash
# run from the repo root

# first local provision
uv sync --extra dev

# dev (auto-reload, single process)
INTEX_SPA_HOST=<spa-ip> uv run uvicorn web.main:make_app --factory --reload

# all tests (offline — no spa needed; uses tests/fake_spa.py)
uv run pytest -q

# one test
uv run pytest tests/test_schedule.py::test_ready_by_leads_in -q

# read-only protocol diagnostic against the real device (stdlib only)
python3 probe.py <spa-ip>
python3 probe.py --selftest

# install as a LaunchAgent (com.sxnlabs.spa)
INTEX_SPA_HOST=<spa-ip> ./install.sh
```

Server test config lives in `pyproject.toml`: `asyncio_mode = "auto"` (no `@pytest.mark.asyncio` needed), `pythonpath = [".", "tests"]`. Run these commands from the repo root.

## Deployment

Two supported runtimes, same one-process contract:

- **Local (Mac) — LaunchAgent.** `INTEX_SPA_HOST=<spa-ip> ./install.sh` (see Commands).
- **Remote (Linux) — Docker + WireGuard → UniFi.** Run off a server you own so the Mac can be off; a WireGuard tunnel terminated by the UniFi gateway lets the container reach the spa's LAN IP. Full runbook in [`DEPLOY.md`](DEPLOY.md).

```bash
# on the remote host, from the repo root
cp .env.example .env                                 # INTEX_SPA_HOST, HERMES_PASSWORD, WEATHER_*
cp wireguard/wg0.conf.example wireguard/wg0.conf     # paste the UniFi peer config
docker compose run --rm onsen python3 probe.py "$INTEX_SPA_HOST"   # read-only: tunnel + spa, BEFORE the app holds the socket
docker compose up -d --build
```

The spa accepts only ONE TCP client, so the LaunchAgent and the container must never run at the same time — stop one before starting the other. The image CMD runs a single uvicorn in `--factory` mode; never add `--workers`, never scale the `onsen` service. `Dockerfile` is multi-stage (Python 3.12 + `ffmpeg` for the live camera; no Python image deps — cover detection was removed).

## Architecture — the invariants that drive every design choice

**One TCP connection, one supervisor, one process.** The spa firmware accepts only a single TCP client on :8990. The whole app funnels through one `IntexSpaClient` (internal `asyncio.Lock`) owned by one `Supervisor`. The LaunchAgent runs uvicorn with **no `--workers` flag**, not `--workers 1` — the latter switches uvicorn to a multiprocess manager that spawns a child worker and wedges under launchd. Never add workers, never instantiate a second `IntexSpaClient` or `Supervisor`.

**Polling is keepalive.** The firmware drops the connection if nothing talks to it. The 10s status poll in `Supervisor._poll_loop` doubles as the live UI feed (via SSE) and as the connection keeper.

**Toggles, not absolutes.** Every functional command (`power`/`heater`/`filter`/`bubbles`/`jets`/`sanitizer`) *inverts* current state on the wire. `IntexSpaClient.set()` reads status first and only sends when current ≠ desired — that's what makes it idempotent. `preset_temp` is the one absolute command. If you add a new command, check `protocol.TOGGLE_FIELDS` first.

**Pure decision engine, async reconciler.** `intex_spa/schedule.py::evaluate()` is a pure function — given config + clock + temp + rate it returns a `Desired` dataclass. `intex_spa/scheduler.py` is the async tick loop that calls it and reconciles via the supervisor's idempotent sets. Keep this split: all rule logic stays unit-testable without a clock or a spa (see `tests/test_schedule.py`).

**Stale-but-useful on error.** `Supervisor._set_state` keeps the last known status across failed polls; the UI shows an offline banner with the last reading. Don't clear state on errors.

**Manual override window.** UI actions call `scheduler.note_manual(field)` to set a 60-min per-field freeze so the scheduler doesn't immediately revert a hand toggle. Any new write path from the UI must do the same.

**Python is pinned to 3.12 via `.python-version`.** CPython 3.14 silently killed the service after ~30 s under launchd on this machine (uvicorn's native deps — `uvloop`/`httptools`/`pydantic-core` — produced a segfault with no Python traceback). Don't bump the interpreter without first running the LaunchAgent for ≥30 min and checking `~/Library/Logs/DiagnosticReports/` for fresh Python `.ips` files. See `~/Specs/Onsen/server.md` "Design constraints" for the full story.

## Hardware safety — protect the spa first

The spa pump died while this app was being developed. There is no proven causal link, but treat this as a serious hardware-safety incident: programming must never increase risk compared with careful manual use. When in doubt, fail closed, avoid writes, and leave the spa in a state the vendor controller can safely manage.

**Safety is not absolute.** The app cannot guarantee protection against firmware bugs, relay failures, blocked water flow, dirty filters, air locks, bad sensors, or anyone bypassing the app and talking directly to `<spa-ip>:8990`. The app can only make its own behavior conservative and auditable. Do not claim that automation is "impossible" to damage the spa; say what is enforced and what remains a hardware/network risk.

**Heating requires trustworthy water temperature and circulation.** Never enable `heater` unless the latest status has a valid `current_temp` and filtration/circulation is on first. If the temperature is missing or decoded as an error, the scheduler must request `heater=False`; this safety shutoff must override manual scheduler freezes. Turning `filter` off while `heater` is on must cut `heater` first.

**Scheduling must be gentle.** The scheduler may manage only `power`, `preset_temp`, `heater`, and `filter`, and only through `Supervisor.set_field()` / `Supervisor.set_preset()`. It must not rapidly cycle pump/heater relays, bypass manual override semantics except for safety shutoff, or add new modes that repeatedly toggle outputs to approximate thermostat logic. Let the spa's own thermostat hold temperature after a bounded setpoint command.

**Automated relay changes have a cooldown.** Scheduler-driven `power`/`heater`/`filter` toggles use `Scheduler.min_automation_toggle_seconds` to avoid relay chatter. Do not remove or shorten this casually. Safety shutoff (`heater=False` on sensor error) must bypass cooldown; pump/filter starts and stops must not.

**Keep setpoints bounded and model-specific.** `preset_temp` stays within `protocol.TEMP_MIN_C/MAX_C` (20–40 °C). The Baltik UI exposes only `power`, `heater`, `filter`, and `bubbles`; do not expose hidden HTTP controls for `jets` or `sanitizer` unless the real hardware is known to support them and the safety model is revisited.

**Audit every app-initiated write.** `Supervisor.set_field()` and `Supervisor.set_preset()` write command rows to `state/commands.jsonl` in production. Keep this fail-soft and append-only so a future pump/heater incident has a usable timeline.

**No real-spa writes during tests or exploratory work.** Unit/e2e tests use `tests/fake_spa.py`. `probe.py` is read-only by design; keep diagnostics read-only unless the user explicitly asks for a controlled real-device command. Never add tests, startup probes, migrations, or health checks that mutate the real spa.

**Every new write path needs safety tests.** Before changing scheduler/client/route behavior, add or update fake-spa tests that cover: read-before-toggle idempotence, lost-ack behavior, heater-on with filter-off, filter-off with heater-on, invalid/missing temperature, out-of-range setpoints, paused automation, and manual override interaction. Run `uv run pytest -q` before declaring the app safe to use.

### Layered structure

```
intex_spa/protocol.py    pure encode/decode (no I/O, no deps) — checksum is mod 0xFF, not 0x100
intex_spa/client.py      one async TCP socket + lock + retries
intex_spa/supervisor.py  owns the client; poll loop; SSE fanout; history record on each refresh
intex_spa/history.py     JSONL temp samples, throttled (new point on change or ≥60s), 7-day retention
intex_spa/weather.py     Open-Meteo client, in-memory + state/weather.json cache (30 min TTL), fail-soft
intex_spa/schedule.py    config validation + pure evaluate() + effective_heat_rate() calibration
intex_spa/scheduler.py   async reconciler, manual-override tracking, weather-aware heat-rate sizing
web/main.py              FastAPI factory; lifespan starts supervisor + scheduler; HTMX/SSE routes
web/auth.py              optional signed-cookie gate (HERMES_PASSWORD); UI-only, not spa-port
```

### State files (under `state/`, all auto-managed)

- `history.jsonl` — temp samples (water/setpoint/heater/air); 7-day retention; self-healing on corrupt lines.
- `commands.jsonl` — append-only audit trail of app-initiated spa writes (toggle/preset, before/after/error).
- `schedule.json` — user-edited schedule, served by `GET/POST /api/schedule`.
- `manual_overrides.json` — active per-field manual scheduler holds, so UI/physical-panel overrides survive restarts.
- `pause.json` — persisted automation pause flag; prevents restart from resuming comfort writes unexpectedly.
- `automation_cooldowns.json` — persisted relay cooldown timestamps; prevents restart from clearing anti-chatter protection.
- `weather.json` — last good Open-Meteo snapshot (kept across restarts so cold starts aren't blind).
- `.secret` — HMAC key for login cookies (generated on first run when `HERMES_PASSWORD` is set).
- `.password` — optional password file written by `install.sh` (alternative to the env var).

## Things to avoid

- **Inlining HTML** outside `web/templates/`. The UI is HTMX-driven: routes return either the full `index.html` shell or the `_panel.html` partial. Chart.js is the only client-side JS (loaded from `static/vendor/`, no CDN).
- **CDN deps.** All JS/CSS is vendored under `web/static/vendor/`. If you bump a version, re-vendor — the app must work offline (it's on the LAN).
- **Touching the spa from outside the supervisor.** Never construct an `IntexSpaClient` directly in a route or test against the real device — use `tests/fake_spa.py` for end-to-end tests.
- **Treating programming as harmless.** Any automation bug can become repeated hardware actuation. Default to no write, no retry of non-idempotent toggles, and no real-spa mutation unless the path is explicitly user initiated and safety-checked.
- **Background work that can block startup.** Weather warmup is fired with `asyncio.create_task` in `lifespan` precisely because the network can be slow/down. New startup work follows the same pattern.
- **Hand-rolling timestamps in the UI.** All temp samples and forecasts are epoch seconds; the templates do the formatting.

<!-- codex-review-kiss-yagni:start -->
## Code Review Rules

- Prioritize concrete, reachable regressions in current functional flows and security trust boundaries. Do not report hypothetical future requirements.
- Apply KISS and YAGNI: do not request abstractions, generalized compatibility, configurability, or defensive branches without a current caller, accepted input, existing data, explicit contract, observed incident, or exposed trust boundary.
- Report P1 only for a blocking issue with severe impact and demonstrated reachability or exploitability. Prefer a few well-evidenced findings over an open-ended architecture audit.
<!-- codex-review-kiss-yagni:end -->

PR history in `docs/history/pulls/` (GitHub pull requests imported on 2026-12-30).

<!-- trunk:begin -->
## trunk workflow

This repository is a **trunk** repository: no pull requests, no `@codex review`, no push to `main` by hand. A finished change goes through the local gate (`trunk gate ci`, `trunk gate codescene`, a review, a change record in `docs/changes/`) and lands with `trunk land`; anything that needs a go from Nathan is pushed as `hold/<slug>` only. Read `~/Workspace/SXN-Labs/trunk/docs/AGENTS.md` (or run `trunk help agents`) for the full sequence, the `--json` contract and the exit codes; `docs/progress/` is generated, never edit it.
<!-- trunk:end -->
