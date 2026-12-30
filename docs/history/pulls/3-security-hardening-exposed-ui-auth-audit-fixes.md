# Security hardening: exposed-UI auth + audit fixes

Pull request #3

- Auteur : 4e4c52
- État : MERGED
- Créée : 2026-06-15T09:51:38Z
- Mise à jour : 2026-10-25T19:52:02Z
- Fermée : 2026-06-15T13:35:37Z
- Fusionnée : 2026-06-15T13:35:37Z
- Fusionnée par : 4e4c52
- Branche : `feature/harden-exposed-ui` vers `main`
- Commit de fusion : `f5d3e58af811ff1eea779fe4e85d22a96c7cbec6`
- Checks : aucun
- URL d'origine : https://github.com/sxnlabs/onsen-server/pull/3
- Réactions : 👍 chatgpt-codex-connector

## Description

## Why

The web UI is now live at **https://onsen.softwarexnihilo.com** (Scaleway LB → kamal-proxy → container → WireGuard tunnel → spa). Since it's exposed to the internet, this adds defense-in-depth on top of the existing signed-cookie + strong-password gate.

## What

- **Login brute-force protection** (`auth.LoginThrottle`): per-IP lockout (5 failures / 15 min) **plus a fixed delay on every failed attempt**, so online guessing stays bounded even if the source IP rotates. Client IP comes from `X-Forwarded-For` (behind the LB + kamal-proxy). Locked clients get `429` + `Retry-After`.
- **Secure session cookie** when the request reached the edge over HTTPS (`X-Forwarded-Proto: https`), while keeping the plain-HTTP SSH-tunnel dev path working.
- **Security headers** on every response (outermost middleware, so the gate's redirects/401s get them too): `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Content-Security-Policy: frame-ancestors 'none'`, `Referrer-Policy: no-referrer`.
- **Session lifetime** shortened 30 → 14 days.

Already solid and unchanged: constant-time password + cookie comparisons, HMAC-signed httponly cookie, `samesite=lax` (CSRF-safe POST), 142-bit generated password, TLS at the LB.

## Tests

4 new tests in `tests/test_auth.py` (throttle unit + window/reset, HTTP rate-limit → 429, security headers present, Secure-cookie-only-behind-HTTPS). Full suite: **201 passed**.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

## Fils de revue

### web/main.py:530 (résolu, obsolète)

**chatgpt-codex-connector** (2026-06-15T09:57:47Z) sur le commit `acc03791d41437d31f68e1acb96ea244e30fafc1`

```diff
@@ -500,18 +501,33 @@ async def login_form(request: Request):
 
     @app.post("/login")
     async def login_submit(request: Request):
+        ip = _client_ip(request)
+        retry = login_throttle.retry_after(ip)
+        if retry > 0:
+            resp = templates.TemplateResponse(
+                request, "login.html", _ctx(request, error=True), status_code=429
+            )
+            resp.headers["Retry-After"] = str(retry)
+            return resp
         body = (await request.body()).decode("utf-8", "replace")
         supplied = parse_qs(body).get("password", [""])[0]
         if password and auth.password_ok(supplied, password):
+            login_throttle.reset(ip)
             resp = RedirectResponse("/", status_code=303)
             resp.set_cookie(
                 auth.COOKIE_NAME,
                 auth.issue_token(secret),
                 max_age=auth.DEFAULT_MAX_AGE,
                 httponly=True,
                 samesite="lax",
+                secure=_forwarded_https(request),
             )
             return resp
+        # Wrong password: record the failure and impose a fixed delay so online
+        # guessing stays bounded even if the source IP rotates.
+        login_throttle.record_failure(ip)
+        if login_fail_delay > 0:
+            await asyncio.sleep(login_fail_delay)
```

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Add a real shared limit for failed logins**

For the internet-exposed login path, this per-request `asyncio.sleep` does not actually bound guessing when attempts are concurrent or the per-IP key is rotated: all of the sleeping request coroutines resume independently, so N parallel failures still complete after roughly the same one-second delay and only the per-IP lockout applies. If this delay is meant to be the fallback for rotated sources, use a shared token bucket/semaphore or edge rate limit instead of independent sleeps.

Useful? React with 👍 / 👎.

**4e4c52** (2026-06-15T10:25:10Z) sur le commit `acc03791d41437d31f68e1acb96ea244e30fafc1`

Fixed in b02299e — replaced the per-request `asyncio.sleep` with a process-wide token-bucket `GlobalRateLimiter`, consumed BEFORE password verification. It bounds total guessing throughput regardless of IP rotation or concurrency; the per-IP lockout stays as a secondary layer. Added a test proving rotating `X-Forwarded-For` does not bypass the global cap.

### AGENTS.md:48 (résolu, obsolète)

**chatgpt-codex-connector** (2026-06-15T09:57:47Z) sur le commit `acc03791d41437d31f68e1acb96ea244e30fafc1`

```diff
@@ -33,6 +33,23 @@ INTEX_SPA_HOST=<spa-ip> ./install.sh
 
 Server test config lives in `pyproject.toml`: `asyncio_mode = "auto"` (no `@pytest.mark.asyncio` needed), `pythonpath = [".", "tests"]`. Run these commands from the repo root.
 
+## Deployment
+
+Two supported runtimes, same one-process contract:
+
+- **Local (Mac) — LaunchAgent.** `INTEX_SPA_HOST=<spa-ip> ./install.sh` (see Commands).
+- **Remote (Linux) — Docker + WireGuard → UniFi.** Run off a server you own so the Mac can be off; a WireGuard tunnel terminated by the UniFi gateway lets the container reach the spa's LAN IP. Full runbook in [`DEPLOY.md`](DEPLOY.md).
+
+```bash
+# on the remote host, from the repo root
+cp .env.example .env                                 # INTEX_SPA_HOST, HERMES_PASSWORD, WEATHER_*
+cp wireguard/wg0.conf.example wireguard/wg0.conf     # paste the UniFi peer config
+docker compose up -d --build
+docker compose exec onsen python3 probe.py "$INTEX_SPA_HOST"   # read-only tunnel + spa check
```

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Move the probe before starting the app**

This quick-start starts the live `onsen` server and then runs `probe.py` inside it, but the supervisor is already polling the spa and the probe opens its own TCP client. For deployments following this snippet, that violates the single-client invariant documented below and can make the check fail or disrupt the live controller; the safe flow is the one in `DEPLOY.md`, where `docker compose run --rm onsen python3 probe.py ...` happens before `docker compose up`.

Useful? React with 👍 / 👎.

**4e4c52** (2026-06-15T10:25:12Z) sur le commit `acc03791d41437d31f68e1acb96ea244e30fafc1`

Fixed in b02299e — AGENTS.md and CLAUDE.md now run `docker compose run --rm onsen python3 probe.py …` BEFORE `docker compose up` (matching DEPLOY.md), so the probe never opens a second TCP client while the supervisor already holds the spa socket.

### web/main.py:510 (résolu, obsolète)

**chatgpt-codex-connector** (2026-06-15T12:27:52Z) sur le commit `b02299e44083b3b6c3947376639081d5bd42b177`

```diff
@@ -472,18 +502,33 @@ async def login_form(request: Request):
 
     @app.post("/login")
     async def login_submit(request: Request):
+        ip = _client_ip(request)
+        # Gate BEFORE verifying the password so guessing is actually bounded:
+        # a process-wide token bucket caps total throughput regardless of source
+        # IP or concurrency, plus the per-IP lockout (secondary — X-Forwarded-For
+        # is client-settable).
+        wait = login_limiter.take() or login_throttle.retry_after(ip)
```

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Check IP lockout before taking global tokens**

Once a client has hit the per-IP lockout, each later request from that same locked IP still calls `login_limiter.take()` first. A single already-locked client sending about one request per second can therefore keep the process-wide bucket empty and make valid logins from other IPs receive 429, even though those locked requests are no longer allowed to check a password. Check `login_throttle.retry_after(ip)` before consuming a global token so locked clients don't starve everyone else.

Useful? React with 👍 / 👎.

**4e4c52** (2026-06-15T12:30:34Z) sur le commit `b02299e44083b3b6c3947376639081d5bd42b177`

Fixed in a314a40 — the per-IP lockout is now checked first (`login_throttle.retry_after(ip) or login_limiter.take()`), so an already-locked IP short-circuits to 429 without consuming a global token and can no longer starve logins from other IPs. Added a regression test (locked IP must leave a token for a different IP).

## Revues

**chatgpt-codex-connector** : COMMENTED (2026-06-15T09:57:46Z)


### 💡 Codex Review

Here are some automated review suggestions for this pull request.

**Reviewed commit:** `acc03791d4`
    

<details> <summary>ℹ️ About Codex in GitHub</summary>
<br/>

[Your team has set up Codex to review pull requests in this repo](https://chatgpt.com/codex/cloud/settings/general). Reviews are triggered when you
- Open a pull request for review
- Mark a draft as ready
- Comment "@codex review".

If Codex has suggestions, it will comment; otherwise it will react with 👍.




Codex can also answer questions or update the PR. Try commenting "@codex address that feedback".
            
</details>

**4e4c52** : COMMENTED (2026-06-15T10:25:11Z)

**4e4c52** : COMMENTED (2026-06-15T10:25:12Z)

**chatgpt-codex-connector** : COMMENTED (2026-06-15T12:27:51Z)


### 💡 Codex Review

Here are some automated review suggestions for this pull request.

**Reviewed commit:** `b02299e440`
    

<details> <summary>ℹ️ About Codex in GitHub</summary>
<br/>

[Your team has set up Codex to review pull requests in this repo](https://chatgpt.com/codex/cloud/settings/general). Reviews are triggered when you
- Open a pull request for review
- Mark a draft as ready
- Comment "@codex review".

If Codex has suggestions, it will comment; otherwise it will react with 👍.




Codex can also answer questions or update the PR. Try commenting "@codex address that feedback".
            
</details>

**4e4c52** : COMMENTED (2026-06-15T12:30:34Z)

## Commentaires

**4e4c52** (2026-06-15T10:18:04Z)

## Security audit (full codebase) + remediation

Ran a 3-front audit (web/auth attack surface · ffmpeg/subprocess/filesystem/SSRF · protocol/secrets/deploy/deps), then verified each finding against the code.

**Result: no Critical/High. Secrets CLEAN (working tree *and* git history). Dependencies current & CVE-clean.**

Fixed in commit `16d54fa` (this PR):
- **`/healthz` info disclosure (Low)** — was returning the raw `SpaUnreachable` string (leaked the spa's internal tunnel IP/port) to unauthenticated callers → now a coarse `error` boolean.
- **`client.py` uncaught `ValueError` (Low)** — oversized/garbled spa frame (asyncio readline limit) now caught as a network error (retry → `SpaUnreachable`) instead of escaping.
- **Container hardening (Medium)** — `cap_drop: [ALL]` + `no-new-privileges:true` on the onsen service.

Accepted / recommended follow-ups (not blocking):
- `X-Forwarded-For` is client-settable, so the per-IP login lockout is best-effort — the fixed per-attempt delay + 142-bit password are the real bound. (Low; would need proxy-trusted IP parsing.)
- Run the container as non-root (state-volume ownership friction) and pin dependency upper bounds. (Low.)

Verified live: security headers present, `/healthz` no longer leaks the IP, `cap_drop`/`no-new-privileges` applied, spa still controlled. 202 tests pass.

**4e4c52** (2026-06-15T12:22:16Z)

@codex review

**4e4c52** (2026-06-15T12:34:30Z)

@codex review

**chatgpt-codex-connector** (2026-06-15T12:40:56Z)

Codex Review: Didn't find any major issues. Swish!

**Reviewed commit:** `a314a40d66`

<details> <summary>ℹ️ About Codex in GitHub</summary>
<br/>

[Your team has set up Codex to review pull requests in this repo](https://chatgpt.com/codex/cloud/settings/general). Reviews are triggered when you
- Open a pull request for review
- Mark a draft as ready
- Comment "@codex review".

If Codex has suggestions, it will comment; otherwise it will react with 👍.




Codex can also answer questions or update the PR. Try commenting "@codex address that feedback".
            
</details>
