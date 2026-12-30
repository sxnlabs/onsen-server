# Run the server remotely: Docker + WireGuard (and drop cover detection)

Pull request #2

- Auteur : 4e4c52
- État : MERGED
- Créée : 2026-06-14T19:17:13Z
- Mise à jour : 2026-10-25T19:52:03Z
- Fermée : 2026-06-15T07:28:14Z
- Fusionnée : 2026-06-15T07:28:14Z
- Fusionnée par : 4e4c52
- Branche : `feature/remote-docker-deployment` vers `main`
- Commit de fusion : `311a410da34d98348ba4ea8eb81da1b2721c5a47`
- Checks : aucun
- URL d'origine : https://github.com/sxnlabs/onsen-server/pull/2

## Description

## Why

Today the server runs as a LaunchAgent on the home Mac, which therefore has to stay on 24/7 just to control the spa. This moves it onto an always-on Linux host in Docker, reaching the spa's LAN IP over a **WireGuard tunnel terminated by the UniFi gateway** — the gateway is always on, so the Mac can be shut down.

## What

**1. Remote deployment (Docker + WireGuard → UniFi)**
- `Dockerfile` — multi-stage, Python 3.12, `ffmpeg` for the live camera, a single `uvicorn --factory` process (no `--workers`, no `--reload`), `tini` PID 1 for clean SIGTERM/lifespan teardown.
- `docker-compose.yml` — a `wireguard` sidecar (linuxserver) and the `onsen` app sharing its network namespace, so the raw TCP to the spa rides the tunnel transparently. `state/` is a bind-mounted volume.
- `wireguard/wg0.conf.example` + `.env.example` — split-tunnel template and config. **Real secrets (`.env`, `wireguard/wg0.conf`) are gitignored.**
- `DEPLOY.md` — full runbook: UniFi WireGuard server, firewalling the spa, deploy, verify via `probe.py` through the tunnel, and the one-time cutover from the LaunchAgent.

**2. Drop the spa cover detection (keep the live camera)**
- The ROI-based cover ON/OFF heuristic was never reliable (only a partial view of the spa) and pulled `Pillow` + `numpy`. Removed the whole detection surface — `cover_detect`, the ROI/baseline/forced-state config, the calibration endpoints, and the cover UI — while keeping the RTSP snapshot, timelapse and recap.
- The camera now needs only a system `ffmpeg`, no Python image deps.

## Invariants preserved

The spa firmware accepts only **one** TCP client, so the LaunchAgent and the container must never run together (cutover documented). One process only: never scale `onsen`, never add `--workers`. Python stays pinned to 3.12.

## Verification

- `.venv/bin/python -m pytest -q` → **195 passed** after the removal.
- `docker build` succeeds; the container boots (uvicorn factory, `/healthz` → 200, `/` → 200, clean shutdown) — smoke-tested against an unreachable TEST-NET IP so it never contended for the spa's single connection.
- `docker compose config` validates (netns sharing, `NET_ADMIN`, `src_valid_mark`, port 8731, state volume).

## Follow-up (manual, not in this PR)

Enable the WireGuard server on UniFi, fill `.env` + `wireguard/wg0.conf` on the host, firewall the spa's `:8990` to the VPN peer, then `docker compose up -d --build` and stop the Mac LaunchAgent. See `DEPLOY.md`.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

## Fils de revue

### intex_spa/scheduler.py:536 (résolu, obsolète)

**chatgpt-codex-connector** (2026-06-14T19:22:17Z) sur le commit `8e590d6ea35d8659a10113d340067c772c62fc97`

```diff
@@ -516,10 +518,26 @@ def _note_external_manual_changes(self, status: dict) -> None:
                 key = _OVERRIDE_FOR_STATUS_FIELD.get(field, field)
                 if self._ignore_observed_until.get(key, 0.0) > _time.time():
                     continue
+                if self._looks_like_filter_autostop(field, status):
+                    continue
                 changed.append(key)
         if changed:
             self.note_manual(*changed)
 
+    def _looks_like_filter_autostop(self, field: str, status: dict) -> bool:
+        if field != "filter":
+            return False
+        if self._last_seen_status is None:
+            return False
+        if self._last_seen_status.get("filter") is not True or status.get("filter") is not False:
+            return False
+        last_auto = self._auto_changed_at.get("filter")
+        if last_auto is None:
+            return False
```

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Preserve filter start timestamps across restarts**

When the app restarts more than `min_automation_toggle_seconds` (10 min) after it turned the filter on, `_load_auto_cooldowns` does not restore `_auto_changed_at` because it only keeps active cooldowns, but the firmware autostop happens about 2 hours later. In that restart-between-start-and-autostop case `last_auto` is `None`, the off transition is treated as a manual override, and automation leaves the filter off for the override window even though the configured filter window is still active. Keep a separate last auto-start timestamp or persist this one long enough for the autostop window.

Useful? React with 👍 / 👎.

**4e4c52** (2026-06-14T19:42:40Z) sur le commit `8e590d6ea35d8659a10113d340067c772c62fc97`

Good catch — fixed in ff52904. The auto filter-start time is now persisted on its own ~2h autostop horizon (separate from the 10-min cooldown map), so a restart between the auto-start and the firmware autostop no longer mistakes the stop for a manual action. Added restart-survival and legacy-format tests.

### DEPLOY.md:58 (résolu, obsolète)

**chatgpt-codex-connector** (2026-06-14T19:22:17Z) sur le commit `8e590d6ea35d8659a10113d340067c772c62fc97`

```diff
@@ -0,0 +1,90 @@
+# Deploying Onsen on a remote server (Docker + WireGuard → UniFi)
+
+Goal: run the server off a Linux host you already keep on, so the Mac at home no
+longer has to stay powered just to control the spa. The UniFi gateway is always
+on and terminates a WireGuard tunnel; the container dials the spa's LAN IP
+through that tunnel.
+
+## Why not Scaleway Serverless Containers
+
+Serverless Containers are the wrong fit here: no persistent volume for `state/`,
+scale-to-zero/idle freezing breaks the poll loop that keeps the spa's single TCP
+connection alive, and there's no TUN device for WireGuard. Use a plain always-on
+host (a VPS you own, or a small Scaleway **Instance**/VM) running Docker.
+
+## Prerequisites
+
+- An always-on Linux host with Docker + Docker Compose.
+- A modern UniFi gateway (UDM / UDR / UCG / UXG, Network 8+) with the built-in
+  **WireGuard VPN Server**.
+- A DHCP reservation (fixed IP) for the spa — and for the IP camera, if you use it.
+- The host kernel usually has WireGuard built in. If not, uncomment the
+  `/lib/modules` mount in `docker-compose.yml`.
+
+## 1. WireGuard server on UniFi
+
+1. UniFi OS → **Settings → VPN → VPN Server → Create New → WireGuard**.
+2. Add a client/peer for the remote host and download/copy its config.
+3. If your home WAN IP is dynamic, enable UniFi **Dynamic DNS** and note the
+   hostname — you'll use it as the peer `Endpoint`.
+
+## 2. Lock down the spa
+
+The spa firmware has **no authentication**. At the UniFi firewall, restrict the
+spa's `:8990` (and the camera) so only the VPN peer / app host can reach them.
+
+## 3. On the remote host
+
+```bash
+git clone <repo-url> onsen && cd onsen
```
(tronqué : 19 lignes de plus)

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Avoid probing while the app owns the spa socket**

Following this runbook, `docker compose up -d` has already started the `onsen` supervisor and its persistent `IntexSpaClient`, while `probe.py` opens a separate TCP connection to the spa. On the real firmware's one-client limit, this “read-only” check can evict or wedge the live app even though it does not toggle anything. Run the probe before starting `onsen`/with it stopped, or verify through the app's existing connection.

Useful? React with 👍 / 👎.

**4e4c52** (2026-06-14T19:42:41Z) sur le commit `8e590d6ea35d8659a10113d340067c772c62fc97`

Fixed in 988fddb. The runbook now verifies the spa via a one-off `docker compose run` (tunnel up, no supervisor) *before* `compose up`, and warns never to run probe.py while the live `onsen` server owns the connection.

## Revues

**chatgpt-codex-connector** : COMMENTED (2026-06-14T19:22:17Z)


### 💡 Codex Review

Here are some automated review suggestions for this pull request.

**Reviewed commit:** `8e590d6ea3`
    

<details> <summary>ℹ️ About Codex in GitHub</summary>
<br/>

[Your team has set up Codex to review pull requests in this repo](https://chatgpt.com/codex/cloud/settings/general). Reviews are triggered when you
- Open a pull request for review
- Mark a draft as ready
- Comment "@codex review".

If Codex has suggestions, it will comment; otherwise it will react with 👍.




Codex can also answer questions or update the PR. Try commenting "@codex address that feedback".
            
</details>

**4e4c52** : COMMENTED (2026-06-14T19:42:40Z)

**4e4c52** : COMMENTED (2026-06-14T19:42:41Z)
