# Text the owner when the spa goes quiet

Pull request #6

- Auteur : 4e4c52
- État : MERGED
- Créée : 2026-08-24T17:30:36Z
- Mise à jour : 2026-08-25T08:36:11Z
- Fermée : 2026-08-25T08:28:59Z
- Fusionnée : 2026-08-25T08:28:59Z
- Fusionnée par : 4e4c52
- Branche : `alerts-sms` vers `main`
- Commit de fusion : `527b2eaa7ae67c69746de3d0b181a3d8bec70650`
- Checks : aucun
- URL d'origine : https://github.com/sxnlabs/onsen-server/pull/6

## Description

Suite à la panne du 22/08 : le spa a quitté le réseau à 20:34 en pleine chauffe, et rien ne l'a signalé pendant 46 h. Chaque couche s'est comportée « correctement » — le superviseur a gardé sa dernière trame valide, le panel l'a affichée, `/healthz` a répondu 200 tout du long. La seule trace était `network error (attempt 1): `, vide, parce que `str()` d'un timeout socket vaut `""`.

## Ce que ça change

- **`errors.describe()`** — rendu jamais vide d'une exception. Utilisé par le client pour le log de retry *et* pour le message de `SpaUnreachable`, donc la bannière de l'UI ne se termine plus par deux-points.
- **`supervisor.last_ok_at`** — `state["updated_at"]` avance aussi sur les polls en échec, il ne pouvait donc pas dater une panne. Celui-ci le peut.
- **`/spa-healthz`** — 503 dès que le lien spa est périmé. `/healthz` reste à 200 : c'est le healthcheck du conteneur, et marquer le conteneur unhealthy parce que le spa est débranché serait le mauvais signal.
- **`alerts.py` + `sms.py`** — `evaluate()` pure sur le même snapshot et le même historique que produit déjà la boucle de poll, un moniteur async qui la débounce, et un envoi OVH (urllib stdlib, signature v1). Un SMS par épisode, un à la résolution, `state/alerts.json` pour qu'un redeploy en pleine panne reste silencieux.

## Déclencheurs

| Condition | Délai |
| --- | --- |
| Spa injoignable (spa, tunnel ou hôte) | 1 h |
| Code d'erreur remonté par le spa (E90…) | 5 min |
| Chauffe ≥ 2 h sans gagner 1 °C | la fenêtre elle-même |
| Eau ≤ 30 °C avec une consigne plus haute | 15 min |

## Pourquoi pas Argos

Argos tourne sur le même hôte que Onsen : il ne peut pas être ce qui remarque la disparition de cet hôte. Et seul Onsen peut écrire « E90 » plutôt que « pas de report ». Le trou qui reste, c'est la mort complète de la machine — `/spa-healthz` est public pour qu'un moniteur externe le surveille.

## Tests

`uv run pytest -q` → 235 passed. Les règles sont testées sans horloge, sans spa et sans identifiants OVH ; la régression qui compte (« deux échantillons après un redémarrage ne sont pas une chauffe bloquée de 2 h ») a son test.

## Reste à faire

Remplir `.env` sur delta avec les clés OVH (celles d'Argos) et `ONSEN_SMS_TO`, puis `docker compose up -d --build`.


## Fils de revue

### intex_spa/alerts.py:275 (résolu, obsolète)

**chatgpt-codex-connector** (2026-08-24T17:38:34Z) sur le commit `a6aee6c8133762cfa1a82c59516fd4ca53cc8d44`

```diff
@@ -0,0 +1,334 @@
+"""Watchdog: notice trouble, text once, text again when it clears.
+
+Written after the outage of 2026-08-22, where the spa dropped off the network at
+20:34 in mid-heat and nothing said so for 46 hours: the UI showed a stale-but-
+useful panel, `/healthz` answered 200, and the only trace was `network error
+(attempt 1):` in the logs.
+
+Shape follows `schedule.py` / `scheduler.py`: `evaluate()` is pure — given a
+snapshot, the recent history and a config it returns the conditions currently
+firing — and `AlertMonitor` is the async loop that debounces them, sends, and
+persists. All the rule logic is unit-testable with no clock, no spa and no SMS
+credentials.
+
+Two deliberate choices:
+
+- **One SMS per episode, plus one when it clears.** No re-notification while a
+  condition holds: the 46h outage is worth one text at the one-hour mark, not
+  46. The persisted state file is what makes that survive a restart — a
+  container that reboots mid-outage must not text again.
+- **Offline suppresses the spa-side rules.** When the spa is unreachable its
+  last status is stale by definition; reporting "water at 32C" off a two-day-old
+  frame would be a lie, and would bury the one alert that matters.
+"""
+
+from __future__ import annotations
+
+import asyncio
+import json
+import logging
+import time
+from dataclasses import dataclass
+from pathlib import Path
+
+_LOG = logging.getLogger("intex_spa.alerts")
+
+UNREACHABLE = "unreachable"
+ERROR_CODE = "error_code"
+HEATING_STALLED = "heating_stalled"
+WATER_LOW = "water_low"
```
(tronqué : 236 lignes de plus)

**<sub><sub>![P1 Badge](https://img.shields.io/badge/P1-orange?style=flat)</sub></sub>  Keep spa-side episodes open while the spa is offline**

When an already-notified `ERROR_CODE`, `WATER_LOW`, or `HEATING_STALLED` episode exists and the next poll marks the spa offline, `evaluate()` deliberately suppresses that key, so this loop treats it as cleared and sends a reassuring resolution using stale status. A connectivity loss after an E90 therefore texts “erreur disparue” without observing a recovery; preserve spa-side episodes until a fresh online status proves that they cleared.

AGENTS.md reference: [AGENTS.md:L63-L63](https://github.com/sxnlabs/onsen-server/blob/a6aee6c8133762cfa1a82c59516fd4ca53cc8d44/AGENTS.md#L63-L63)

Useful? React with 👍 / 👎.

**4e4c52** (2026-08-24T18:27:20Z) sur le commit `a6aee6c8133762cfa1a82c59516fd4ca53cc8d44`

Corrigé dans `6b3a858`. C'était le vrai défaut du lot : la boucle de fermeture lisait le silence de `evaluate()` comme une guérison. Seule une trame `online` fraîche peut désormais clore un épisode côté spa — sinon on passe le tour. Test : `test_offline_does_not_resolve_a_spa_side_episode` (E90 → perte réseau → aucun SMS → retour online sans erreur → « erreur disparue »).

### intex_spa/alerts.py:118 (résolu, obsolète)

**chatgpt-codex-connector** (2026-08-24T17:38:34Z) sur le commit `a6aee6c8133762cfa1a82c59516fd4ca53cc8d44`

```diff
@@ -0,0 +1,334 @@
+"""Watchdog: notice trouble, text once, text again when it clears.
+
+Written after the outage of 2026-08-22, where the spa dropped off the network at
+20:34 in mid-heat and nothing said so for 46 hours: the UI showed a stale-but-
+useful panel, `/healthz` answered 200, and the only trace was `network error
+(attempt 1):` in the logs.
+
+Shape follows `schedule.py` / `scheduler.py`: `evaluate()` is pure — given a
+snapshot, the recent history and a config it returns the conditions currently
+firing — and `AlertMonitor` is the async loop that debounces them, sends, and
+persists. All the rule logic is unit-testable with no clock, no spa and no SMS
+credentials.
+
+Two deliberate choices:
+
+- **One SMS per episode, plus one when it clears.** No re-notification while a
+  condition holds: the 46h outage is worth one text at the one-hour mark, not
+  46. The persisted state file is what makes that survive a restart — a
+  container that reboots mid-outage must not text again.
+- **Offline suppresses the spa-side rules.** When the spa is unreachable its
+  last status is stale by definition; reporting "water at 32C" off a two-day-old
+  frame would be a lie, and would bury the one alert that matters.
+"""
+
+from __future__ import annotations
+
+import asyncio
+import json
+import logging
+import time
+from dataclasses import dataclass
+from pathlib import Path
+
+_LOG = logging.getLogger("intex_spa.alerts")
+
+UNREACHABLE = "unreachable"
+ERROR_CODE = "error_code"
+HEATING_STALLED = "heating_stalled"
+WATER_LOW = "water_low"
```
(tronqué : 79 lignes de plus)

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Omit unavailable water temperature from error texts**

For every real error frame, `protocol.decode_status()` sets `current_temp=None` while setting `error_code`, so this alert always includes text such as `Eau NoneC`. That makes the diagnostic SMS misleading precisely for the sensor/error condition it is intended to report; omit the water clause when the reading is unavailable.

AGENTS.md reference: [AGENTS.md:L75-L75](https://github.com/sxnlabs/onsen-server/blob/a6aee6c8133762cfa1a82c59516fd4ca53cc8d44/AGENTS.md#L75-L75)

Useful? React with 👍 / 👎.

**4e4c52** (2026-08-24T18:27:22Z) sur le commit `a6aee6c8133762cfa1a82c59516fd4ca53cc8d44`

Corrigé dans `6b3a858`. Vérifié dans `protocol.decode_status` : `current_temp=None` est posé exactement quand `error_code` l'est (`current_raw >= 181`). La clause eau disparaît quand il n'y a pas de lecture, la consigne reste. Test : `test_error_text_omits_the_water_when_the_frame_has_none`.

### intex_spa/alerts.py:275 (résolu, obsolète)

**chatgpt-codex-connector** (2026-08-24T17:38:34Z) sur le commit `a6aee6c8133762cfa1a82c59516fd4ca53cc8d44`

```diff
@@ -0,0 +1,334 @@
+"""Watchdog: notice trouble, text once, text again when it clears.
+
+Written after the outage of 2026-08-22, where the spa dropped off the network at
+20:34 in mid-heat and nothing said so for 46 hours: the UI showed a stale-but-
+useful panel, `/healthz` answered 200, and the only trace was `network error
+(attempt 1):` in the logs.
+
+Shape follows `schedule.py` / `scheduler.py`: `evaluate()` is pure — given a
+snapshot, the recent history and a config it returns the conditions currently
+firing — and `AlertMonitor` is the async loop that debounces them, sends, and
+persists. All the rule logic is unit-testable with no clock, no spa and no SMS
+credentials.
+
+Two deliberate choices:
+
+- **One SMS per episode, plus one when it clears.** No re-notification while a
+  condition holds: the 46h outage is worth one text at the one-hour mark, not
+  46. The persisted state file is what makes that survive a restart — a
+  container that reboots mid-outage must not text again.
+- **Offline suppresses the spa-side rules.** When the spa is unreachable its
+  last status is stale by definition; reporting "water at 32C" off a two-day-old
+  frame would be a lie, and would bury the one alert that matters.
+"""
+
+from __future__ import annotations
+
+import asyncio
+import json
+import logging
+import time
+from dataclasses import dataclass
+from pathlib import Path
+
+_LOG = logging.getLogger("intex_spa.alerts")
+
+UNREACHABLE = "unreachable"
+ERROR_CODE = "error_code"
+HEATING_STALLED = "heating_stalled"
+WATER_LOW = "water_low"
```
(tronqué : 236 lignes de plus)

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Retain resolved episodes until the SMS succeeds**

If OVH is temporarily unavailable when a condition clears, `sender.send()` returns `False`, but the episode has already been removed and the resulting state is persisted. No later tick can retry the resolution SMS, unlike the retry behavior implemented for opening alerts; retain a pending resolution until its send succeeds.

Useful? React with 👍 / 👎.

**4e4c52** (2026-08-24T18:27:24Z) sur le commit `a6aee6c8133762cfa1a82c59516fd4ca53cc8d44`

Corrigé dans `6b3a858`. L'asymétrie avec l'alerte d'ouverture n'avait pas de raison d'être. L'épisode porte maintenant `cleared_at` et survit jusqu'à ce que l'envoi passe. Cas limite tranché au passage : si la condition revient avant que la résolution parte, on annule la résolution en attente et on ne renvoie pas d'alerte — de son point de vue l'incident ne s'est jamais fermé. Tests : `test_resolution_sms_is_retried_until_it_lands` et `test_a_condition_that_comes_back_cancels_its_pending_resolution`.

### intex_spa/alerts.py:197 (résolu)

**chatgpt-codex-connector** (2026-08-24T17:38:34Z) sur le commit `a6aee6c8133762cfa1a82c59516fd4ca53cc8d44`

```diff
@@ -0,0 +1,334 @@
+"""Watchdog: notice trouble, text once, text again when it clears.
+
+Written after the outage of 2026-08-22, where the spa dropped off the network at
+20:34 in mid-heat and nothing said so for 46 hours: the UI showed a stale-but-
+useful panel, `/healthz` answered 200, and the only trace was `network error
+(attempt 1):` in the logs.
+
+Shape follows `schedule.py` / `scheduler.py`: `evaluate()` is pure — given a
+snapshot, the recent history and a config it returns the conditions currently
+firing — and `AlertMonitor` is the async loop that debounces them, sends, and
+persists. All the rule logic is unit-testable with no clock, no spa and no SMS
+credentials.
+
+Two deliberate choices:
+
+- **One SMS per episode, plus one when it clears.** No re-notification while a
+  condition holds: the 46h outage is worth one text at the one-hour mark, not
+  46. The persisted state file is what makes that survive a restart — a
+  container that reboots mid-outage must not text again.
+- **Offline suppresses the spa-side rules.** When the spa is unreachable its
+  last status is stale by definition; reporting "water at 32C" off a two-day-old
+  frame would be a lie, and would bury the one alert that matters.
+"""
+
+from __future__ import annotations
+
+import asyncio
+import json
+import logging
+import time
+from dataclasses import dataclass
+from pathlib import Path
+
+_LOG = logging.getLogger("intex_spa.alerts")
+
+UNREACHABLE = "unreachable"
+ERROR_CODE = "error_code"
+HEATING_STALLED = "heating_stalled"
+WATER_LOW = "water_low"
```
(tronqué : 125 lignes de plus)

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Require continuous samples before declaring a heating stall**

After a polling outage or process pause, two heater-on samples can span the full two-hour window while containing a long unobserved gap; this code checks only the total first-to-last span and that the observed points have `heat=True`, so it reports continuous stalled heating immediately after connectivity returns even though the heater state during the gap is unknown. Reject windows with gaps materially larger than the normal history cadence before sending this alert.

AGENTS.md reference: [AGENTS.md:L57-L57](https://github.com/sxnlabs/onsen-server/blob/a6aee6c8133762cfa1a82c59516fd4ca53cc8d44/AGENTS.md#L57-L57)

Useful? React with 👍 / 👎.

**4e4c52** (2026-08-24T18:27:25Z) sur le commit `a6aee6c8133762cfa1a82c59516fd4ca53cc8d44`

Corrigé dans `6b3a858`. Couvert n'est pas continu, c'est juste. Rejet des fenêtres dont un trou dépasse `sample_max_gap` (600 s, contre une cadence d'historique d'environ 60 s). Test : `test_a_gap_in_the_samples_is_not_a_stall`.

### intex_spa/alerts.py:301 (résolu)

**chatgpt-codex-connector** (2026-08-24T17:38:34Z) sur le commit `a6aee6c8133762cfa1a82c59516fd4ca53cc8d44`

```diff
@@ -0,0 +1,334 @@
+"""Watchdog: notice trouble, text once, text again when it clears.
+
+Written after the outage of 2026-08-22, where the spa dropped off the network at
+20:34 in mid-heat and nothing said so for 46 hours: the UI showed a stale-but-
+useful panel, `/healthz` answered 200, and the only trace was `network error
+(attempt 1):` in the logs.
+
+Shape follows `schedule.py` / `scheduler.py`: `evaluate()` is pure — given a
+snapshot, the recent history and a config it returns the conditions currently
+firing — and `AlertMonitor` is the async loop that debounces them, sends, and
+persists. All the rule logic is unit-testable with no clock, no spa and no SMS
+credentials.
+
+Two deliberate choices:
+
+- **One SMS per episode, plus one when it clears.** No re-notification while a
+  condition holds: the 46h outage is worth one text at the one-hour mark, not
+  46. The persisted state file is what makes that survive a restart — a
+  container that reboots mid-outage must not text again.
+- **Offline suppresses the spa-side rules.** When the spa is unreachable its
+  last status is stale by definition; reporting "water at 32C" off a two-day-old
+  frame would be a lie, and would bury the one alert that matters.
+"""
+
+from __future__ import annotations
+
+import asyncio
+import json
+import logging
+import time
+from dataclasses import dataclass
+from pathlib import Path
+
+_LOG = logging.getLogger("intex_spa.alerts")
+
+UNREACHABLE = "unreachable"
+ERROR_CODE = "error_code"
+HEATING_STALLED = "heating_stalled"
+WATER_LOW = "water_low"
```
(tronqué : 208 lignes de plus)

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Include the unreachable threshold in the history lookback**

When `ONSEN_ALERT_UNREACHABLE_AFTER` is configured above this unrelated 3–4 hour history window, a restart during an outage can discard the last successful sample even though `TempHistory` still retains it. For example, with a six-hour threshold and a restart five hours into the outage, `supervisor.last_ok_at` is `None`, this query returns no samples, and `_last_ok_at()` resets the outage clock to process startup, delaying the promised alert until roughly eleven hours; size the lookup to cover at least `unreachable_after`.

Useful? React with 👍 / 👎.

**4e4c52** (2026-08-24T18:27:27Z) sur le commit `a6aee6c8133762cfa1a82c59516fd4ca53cc8d44`

Corrigé dans `6b3a858`. Le lookback couvre maintenant `unreachable_after` en plus de la fenêtre de chauffe. Test : `test_history_lookback_covers_a_long_unreachable_delay` (seuil 6 h, redémarrage, dernier échantillon à −7 h).

### web/main.py:879 (résolu, obsolète)

**chatgpt-codex-connector** (2026-08-24T17:38:34Z) sur le commit `a6aee6c8133762cfa1a82c59516fd4ca53cc8d44`

```diff
@@ -795,11 +862,37 @@ def _configured_io_threads() -> int:
     return max(1, value)
 
 
+def _configured_alerting() -> tuple[SmsSender | None, AlertConfig]:
+    """Build the SMS sender from the environment, or None when not configured.
+
+    Half-configured is the dangerous state — a phone number with no OVH keys
+    looks like alerting is on and texts nothing — so it's logged loudly rather
+    than degrading in silence.
+    """
+    recipient = (os.environ.get("ONSEN_SMS_TO") or "").strip()
+    credentials = OvhCredentials.from_env()
+    if bool(recipient) != bool(credentials):
+        _ALERT_LOG.error(
+            "SMS alerting is half-configured (%s) — no alert will be sent",
+            "ONSEN_SMS_TO set, OVH_* missing" if recipient else "OVH_* set, ONSEN_SMS_TO missing",
+        )
+    sender = SmsSender(credentials, recipient) if (recipient and credentials) else None
```

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Pass SMS configuration into the LaunchAgent**

In the supported macOS LaunchAgent deployment, these values are available only if the generated plist carries them, but repository-wide inspection of `install.sh` and `com.sxnlabs.spa.plist.tmpl` shows substitutions only for the spa, poll interval, and I/O settings. Supplying `ONSEN_SMS_TO` and the OVH credentials while invoking `install.sh` is therefore lost when launchd starts the service, leaving alerting silently disabled; persist or add plist placeholders for the SMS settings.

AGENTS.md reference: [AGENTS.md:L38-L41](https://github.com/sxnlabs/onsen-server/blob/a6aee6c8133762cfa1a82c59516fd4ca53cc8d44/AGENTS.md#L38-L41)

Useful? React with 👍 / 👎.

**4e4c52** (2026-08-24T18:27:28Z) sur le commit `a6aee6c8133762cfa1a82c59516fd4ca53cc8d44`

Corrigé dans `6b3a858`, mais pas en ajoutant des placeholders au plist : ce sont des identifiants OVH, ils n'ont rien à faire dans un fichier lisible par tous. `install.sh` écrit `state/.sms` en 0600 et l'app le lit en repli de l'environnement réel — même découpe que `state/.password`, qui est déjà « persisté, gardé hors du plist ». Tests : `test_alerting_env_reads_the_state_file_and_the_env_wins`.

### intex_spa/alerts.py:129 (résolu, obsolète)

**chatgpt-codex-connector** (2026-08-24T18:35:18Z) sur le commit `6b3a858efd683f8429513cca1a04c7c37be1ccd9`

```diff
@@ -0,0 +1,372 @@
+"""Watchdog: notice trouble, text once, text again when it clears.
+
+Written after the outage of 2026-08-22, where the spa dropped off the network at
+20:34 in mid-heat and nothing said so for 46 hours: the UI showed a stale-but-
+useful panel, `/healthz` answered 200, and the only trace was `network error
+(attempt 1):` in the logs.
+
+Shape follows `schedule.py` / `scheduler.py`: `evaluate()` is pure — given a
+snapshot, the recent history and a config it returns the conditions currently
+firing — and `AlertMonitor` is the async loop that debounces them, sends, and
+persists. All the rule logic is unit-testable with no clock, no spa and no SMS
+credentials.
+
+Two deliberate choices:
+
+- **One SMS per episode, plus one when it clears.** No re-notification while a
+  condition holds: the 46h outage is worth one text at the one-hour mark, not
+  46. The persisted state file is what makes that survive a restart — a
+  container that reboots mid-outage must not text again.
+- **Offline suppresses the spa-side rules.** When the spa is unreachable its
+  last status is stale by definition; reporting "water at 32C" off a two-day-old
+  frame would be a lie, and would bury the one alert that matters.
+"""
+
+from __future__ import annotations
+
+import asyncio
+import json
+import logging
+import time
+from dataclasses import dataclass
+from pathlib import Path
+
+_LOG = logging.getLogger("intex_spa.alerts")
+
+UNREACHABLE = "unreachable"
+ERROR_CODE = "error_code"
+HEATING_STALLED = "heating_stalled"
+WATER_LOW = "water_low"
```
(tronqué : 90 lignes de plus)

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Check the live heater state before sending stall alerts**

When the current status says `heater=False` just before an alert tick, `TempHistory.record()` can suppress that heater-off observation if the temperature is unchanged and the previous point is less than 60 seconds old. The historical window therefore still contains only `heat=True` points, and this unconditional call sends “chauffe active” even though the fresh status proves heating has stopped; require the current status to have the heater on before evaluating the stall window.

Useful? React with 👍 / 👎.

**4e4c52** (2026-08-24T18:50:35Z) sur le commit `6b3a858efd683f8429513cca1a04c7c37be1ccd9`

Corrigé dans `b5e707f`. Juste : `record()` avale l'observation heater-off quand la température n'a pas bougé et que le point précédent a moins de 60 s. La trame live commande maintenant la fenêtre — pas de `heater` actif, pas d'évaluation. Test : `test_the_live_heater_state_outranks_the_window`.

### web/main.py:887 (résolu, obsolète)

**chatgpt-codex-connector** (2026-08-24T18:35:18Z) sur le commit `6b3a858efd683f8429513cca1a04c7c37be1ccd9`

```diff
@@ -795,11 +862,64 @@ def _configured_io_threads() -> int:
     return max(1, value)
 
 
+def _alerting_env(state_path: str = "state/.sms") -> dict:
+    """Alerting settings: `state/.sms` (key=value), overridden by the real env.
+
+    launchd carries no environment of its own, so on the LaunchAgent path
+    anything not baked into the plist is lost — and these are credentials, which
+    belong in a 0600 file rather than a world-readable plist. Same split as the
+    UI password (`state/.password`, written by install.sh, kept out of the plist).
+    """
+    values: dict[str, str] = {}
+    path = Path(state_path)
+    if path.exists():
+        try:
+            lines = path.read_text().splitlines()
+        except OSError:
+            _ALERT_LOG.warning("failed to read %s", state_path, exc_info=True)
+            lines = []
+        for line in lines:
+            line = line.strip()
+            if not line or line.startswith("#") or "=" not in line:
+                continue
+            key, _, value = line.partition("=")
+            values[key.strip()] = value.strip().strip('"').strip("'")
+    values.update({k: v for k, v in os.environ.items() if v})
```

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Honor empty settings when disabling persisted SMS alerts**

After the supported LaunchAgent installation has written `state/.sms`, setting `ONSEN_SMS_TO` to an empty value cannot disable alerting as documented: this comprehension discards the empty environment override, while `install.sh` preserves the existing file when the value is empty. The old recipient and credentials therefore remain active and can continue sending texts until the operator manually discovers and deletes the state file; preserve explicit empty overrides or provide a documented removal path.

AGENTS.md reference: [AGENTS.md:L38-L41](https://github.com/sxnlabs/onsen-server/blob/6b3a858efd683f8429513cca1a04c7c37be1ccd9/AGENTS.md#L38-L41)

Useful? React with 👍 / 👎.

**4e4c52** (2026-08-24T18:50:36Z) sur le commit `6b3a858efd683f8429513cca1a04c7c37be1ccd9`

Corrigé dans `b5e707f`. Le `if v` du merge annulait l'interrupteur documenté. Les valeurs vides explicites l'emportent désormais, et la suppression de `state/.sms` est le chemin permanent (documenté dans CLAUDE.md ; `install.sh` affiche déjà « SMS alerting kept from state/.sms » quand il conserve le fichier). Test : `test_an_empty_env_value_disables_a_persisted_recipient`.

### intex_spa/alerts.py:302 (résolu, obsolète)

**chatgpt-codex-connector** (2026-08-24T18:35:18Z) sur le commit `6b3a858efd683f8429513cca1a04c7c37be1ccd9`

```diff
@@ -0,0 +1,372 @@
+"""Watchdog: notice trouble, text once, text again when it clears.
+
+Written after the outage of 2026-08-22, where the spa dropped off the network at
+20:34 in mid-heat and nothing said so for 46 hours: the UI showed a stale-but-
+useful panel, `/healthz` answered 200, and the only trace was `network error
+(attempt 1):` in the logs.
+
+Shape follows `schedule.py` / `scheduler.py`: `evaluate()` is pure — given a
+snapshot, the recent history and a config it returns the conditions currently
+firing — and `AlertMonitor` is the async loop that debounces them, sends, and
+persists. All the rule logic is unit-testable with no clock, no spa and no SMS
+credentials.
+
+Two deliberate choices:
+
+- **One SMS per episode, plus one when it clears.** No re-notification while a
+  condition holds: the 46h outage is worth one text at the one-hour mark, not
+  46. The persisted state file is what makes that survive a restart — a
+  container that reboots mid-outage must not text again.
+- **Offline suppresses the spa-side rules.** When the spa is unreachable its
+  last status is stale by definition; reporting "water at 32C" off a two-day-old
+  frame would be a lie, and would bury the one alert that matters.
+"""
+
+from __future__ import annotations
+
+import asyncio
+import json
+import logging
+import time
+from dataclasses import dataclass
+from pathlib import Path
+
+_LOG = logging.getLogger("intex_spa.alerts")
+
+UNREACHABLE = "unreachable"
+ERROR_CODE = "error_code"
+HEATING_STALLED = "heating_stalled"
+WATER_LOW = "water_low"
```
(tronqué : 263 lignes de plus)

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Defer unreachable resolution while the spa is offline again**

If an unreachable alert was sent, the spa briefly reconnects, and that resolution SMS fails, a second outage shorter than `unreachable_after` is absent from `firing`; this exception then retries and can successfully send “spa de nouveau joignable” while `online` is currently false. Fresh evidence is that the new cancellation test advances 5,000 seconds, so it only covers a second outage that has already crossed the threshold and re-entered `firing`; defer or cancel the pending resolution as soon as the link is offline again.

AGENTS.md reference: [AGENTS.md:L63-L63](https://github.com/sxnlabs/onsen-server/blob/6b3a858efd683f8429513cca1a04c7c37be1ccd9/AGENTS.md#L63-L63)

Useful? React with 👍 / 👎.

**4e4c52** (2026-08-24T18:50:37Z) sur le commit `6b3a858efd683f8429513cca1a04c7c37be1ccd9`

Corrigé dans `b5e707f`, et bien vu sur la faiblesse du test : les 5 000 s ne couvraient que le cas déjà re-déclenché. La règle est maintenant plus simple qu'une exception de plus — **on n'annonce jamais rien comme terminé tant que le spa est hors ligne**, ce qui absorbe aussi le cas côté spa du premier tour. Test : `test_no_resolution_while_the_spa_is_offline_again` (reconnexion, envoi raté, seconde coupure sous le seuil).

### intex_spa/alerts.py:344 (résolu, obsolète)

**chatgpt-codex-connector** (2026-08-24T18:35:18Z) sur le commit `6b3a858efd683f8429513cca1a04c7c37be1ccd9`

```diff
@@ -0,0 +1,372 @@
+"""Watchdog: notice trouble, text once, text again when it clears.
+
+Written after the outage of 2026-08-22, where the spa dropped off the network at
+20:34 in mid-heat and nothing said so for 46 hours: the UI showed a stale-but-
+useful panel, `/healthz` answered 200, and the only trace was `network error
+(attempt 1):` in the logs.
+
+Shape follows `schedule.py` / `scheduler.py`: `evaluate()` is pure — given a
+snapshot, the recent history and a config it returns the conditions currently
+firing — and `AlertMonitor` is the async loop that debounces them, sends, and
+persists. All the rule logic is unit-testable with no clock, no spa and no SMS
+credentials.
+
+Two deliberate choices:
+
+- **One SMS per episode, plus one when it clears.** No re-notification while a
+  condition holds: the 46h outage is worth one text at the one-hour mark, not
+  46. The persisted state file is what makes that survive a restart — a
+  container that reboots mid-outage must not text again.
+- **Offline suppresses the spa-side rules.** When the spa is unreachable its
+  last status is stale by definition; reporting "water at 32C" off a two-day-old
+  frame would be a lie, and would bury the one alert that matters.
+"""
+
+from __future__ import annotations
+
+import asyncio
+import json
+import logging
+import time
+from dataclasses import dataclass
+from pathlib import Path
+
+_LOG = logging.getLogger("intex_spa.alerts")
+
+UNREACHABLE = "unreachable"
+ERROR_CODE = "error_code"
+HEATING_STALLED = "heating_stalled"
+WATER_LOW = "water_low"
```
(tronqué : 305 lignes de plus)

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Persist successful error-frame timestamps across restarts**

When the spa successfully answers with an error frame, `Supervisor.last_ok_at` advances but no history point is recorded because `current_temp` is `None`; if the process then restarts and cannot reconnect, this fallback uses the potentially much older last valid-temperature sample and can send the unreachable alert immediately even though the link only just failed. Fresh evidence beyond the prior history-lookback fix is that successful error frames are absent from that history regardless of how wide the query is; persist the last successful reply time independently or record a timestamp-only witness for these frames.

AGENTS.md reference: [AGENTS.md:L75-L75](https://github.com/sxnlabs/onsen-server/blob/6b3a858efd683f8429513cca1a04c7c37be1ccd9/AGENTS.md#L75-L75)

Useful? React with 👍 / 👎.

**4e4c52** (2026-08-24T18:50:38Z) sur le commit `6b3a858efd683f8429513cca1a04c7c37be1ccd9`

Corrigé dans `b5e707f`. C'est le meilleur des quatre : pendant un E90 durable la série de températures s'arrête complètement, donc élargir le lookback ne servait à rien. `state/alerts.json` porte maintenant un témoin `last_ok_at` grossier (une écriture par 10 min, `WITNESS_INTERVAL`) qui prime sur le dernier échantillon. Test : `test_an_error_frame_still_dates_the_outage_after_a_restart`.

### intex_spa/alerts.py:315 (résolu, obsolète)

**chatgpt-codex-connector** (2026-08-24T18:58:33Z) sur le commit `b5e707f26cf602469f8d40b42a4957f341b97818`

```diff
@@ -0,0 +1,404 @@
+"""Watchdog: notice trouble, text once, text again when it clears.
+
+Written after the outage of 2026-08-22, where the spa dropped off the network at
+20:34 in mid-heat and nothing said so for 46 hours: the UI showed a stale-but-
+useful panel, `/healthz` answered 200, and the only trace was `network error
+(attempt 1):` in the logs.
+
+Shape follows `schedule.py` / `scheduler.py`: `evaluate()` is pure — given a
+snapshot, the recent history and a config it returns the conditions currently
+firing — and `AlertMonitor` is the async loop that debounces them, sends, and
+persists. All the rule logic is unit-testable with no clock, no spa and no SMS
+credentials.
+
+Two deliberate choices:
+
+- **One SMS per episode, plus one when it clears.** No re-notification while a
+  condition holds: the 46h outage is worth one text at the one-hour mark, not
+  46. The persisted state file is what makes that survive a restart — a
+  container that reboots mid-outage must not text again.
+- **Offline suppresses the spa-side rules.** When the spa is unreachable its
+  last status is stale by definition; reporting "water at 32C" off a two-day-old
+  frame would be a lie, and would bury the one alert that matters.
+"""
+
+from __future__ import annotations
+
+import asyncio
+import json
+import logging
+import time
+from dataclasses import dataclass
+from pathlib import Path
+
+_LOG = logging.getLogger("intex_spa.alerts")
+
+UNREACHABLE = "unreachable"
+ERROR_CODE = "error_code"
+HEATING_STALLED = "heating_stalled"
+WATER_LOW = "water_low"
```
(tronqué : 276 lignes de plus)

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Restart unconfirmed debounces after connectivity gaps**

When an error or low-water condition is observed for less than its debounce delay and the spa then goes offline, this blanket skip also retains the never-notified episode and its original `since`. If the spa reconnects hours later with the condition present, it is texted immediately even though continuous persistence was not observed; only already-notified spa-side episodes need preservation during an outage, while pending debounces should restart. Fresh evidence beyond the prior resolution fix is that its offline branch applies equally to episodes whose `notified_at` is still `None`.

AGENTS.md reference: [AGENTS.md:L63-L63](https://github.com/sxnlabs/onsen-server/blob/b5e707f26cf602469f8d40b42a4957f341b97818/AGENTS.md#L63-L63)

Useful? React with 👍 / 👎.

**4e4c52** (2026-08-25T07:44:05Z) sur le commit `b5e707f26cf602469f8d40b42a4957f341b97818`

Corrigé dans `2ecb3db`. Exact, et la distinction est la bonne : un debounce interrompu n'est pas un debounce. Les épisodes jamais notifiés sont maintenant supprimés dès que la condition ne se déclenche plus, hors ligne comprise ; seuls ceux déjà annoncés sont préservés. Test : `test_an_interrupted_debounce_starts_over` (eau basse 5 min sur 15, coupure de 6 h, retour à froid → nouveau compteur de 15 min).

### intex_spa/alerts.py:198 (résolu)

**chatgpt-codex-connector** (2026-08-24T18:58:33Z) sur le commit `b5e707f26cf602469f8d40b42a4957f341b97818`

```diff
@@ -0,0 +1,404 @@
+"""Watchdog: notice trouble, text once, text again when it clears.
+
+Written after the outage of 2026-08-22, where the spa dropped off the network at
+20:34 in mid-heat and nothing said so for 46 hours: the UI showed a stale-but-
+useful panel, `/healthz` answered 200, and the only trace was `network error
+(attempt 1):` in the logs.
+
+Shape follows `schedule.py` / `scheduler.py`: `evaluate()` is pure — given a
+snapshot, the recent history and a config it returns the conditions currently
+firing — and `AlertMonitor` is the async loop that debounces them, sends, and
+persists. All the rule logic is unit-testable with no clock, no spa and no SMS
+credentials.
+
+Two deliberate choices:
+
+- **One SMS per episode, plus one when it clears.** No re-notification while a
+  condition holds: the 46h outage is worth one text at the one-hour mark, not
+  46. The persisted state file is what makes that survive a restart — a
+  container that reboots mid-outage must not text again.
+- **Offline suppresses the spa-side rules.** When the spa is unreachable its
+  last status is stale by definition; reporting "water at 32C" off a two-day-old
+  frame would be a lie, and would bury the one alert that matters.
+"""
+
+from __future__ import annotations
+
+import asyncio
+import json
+import logging
+import time
+from dataclasses import dataclass
+from pathlib import Path
+
+_LOG = logging.getLogger("intex_spa.alerts")
+
+UNREACHABLE = "unreachable"
+ERROR_CODE = "error_code"
+HEATING_STALLED = "heating_stalled"
+WATER_LOW = "water_low"
```
(tronqué : 148 lignes de plus)

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Preserve heater transitions used for stall detection**

When the heater switches off and back on within `TempHistory`'s 60-second throttle while temperature is unchanged, `record()` discards the off observation, leaving this test with an all-true window and allowing a false “continuous two-hour heating stall” alert. Fresh evidence beyond the existing live-state comment is that the heater can be on again at the alert tick, so the current-status guard does not recover the suppressed transition; relay-state changes must be recorded or continuity must use an unthrottled signal.

AGENTS.md reference: [AGENTS.md:L94-L95](https://github.com/sxnlabs/onsen-server/blob/b5e707f26cf602469f8d40b42a4957f341b97818/AGENTS.md#L94-L95)

Useful? React with 👍 / 👎.

**4e4c52** (2026-08-25T07:44:07Z) sur le commit `b5e707f26cf602469f8d40b42a4957f341b97818`

Corrigé dans `2ecb3db`, à la source plutôt que dans l'alerte : `TempHistory.record()` ne throttle plus sur la seule température, un changement de relais est un changement. La garde sur la trame live du tour précédent ne pouvait effectivement pas récupérer une transition jamais enregistrée. Bénéfice au passage : les bandes chauffe/filtration du graphe perdaient aussi ces cycles courts. Test : `test_records_when_a_relay_flips_even_if_fast`.

### install.sh:56 (résolu, obsolète)

**chatgpt-codex-connector** (2026-08-24T18:58:33Z) sur le commit `b5e707f26cf602469f8d40b42a4957f341b97818`

```diff
@@ -33,6 +33,32 @@ uv run python -m pytest -q
 
 mkdir -p state
 
+# SMS alerting (optional): persisted to state/.sms, kept out of the plist.
+# launchd carries no environment, so anything not written here is lost — and
+# these are OVH credentials, which don't belong in a world-readable plist.
+if [ -n "${ONSEN_SMS_TO:-}" ]; then
+  : "${OVH_APPLICATION_KEY:?set OVH_APPLICATION_KEY alongside ONSEN_SMS_TO}"
+  : "${OVH_APPLICATION_SECRET:?set OVH_APPLICATION_SECRET alongside ONSEN_SMS_TO}"
+  : "${OVH_CONSUMER_KEY:?set OVH_CONSUMER_KEY alongside ONSEN_SMS_TO}"
+  : "${OVH_SMS_SERVICE:?set OVH_SMS_SERVICE alongside ONSEN_SMS_TO}"
+  {
+    echo "ONSEN_SMS_TO=$ONSEN_SMS_TO"
+    echo "OVH_APPLICATION_KEY=$OVH_APPLICATION_KEY"
+    echo "OVH_APPLICATION_SECRET=$OVH_APPLICATION_SECRET"
+    echo "OVH_CONSUMER_KEY=$OVH_CONSUMER_KEY"
+    echo "OVH_SMS_SERVICE=$OVH_SMS_SERVICE"
+    [ -n "${OVH_SMS_SENDER:-}" ] && echo "OVH_SMS_SENDER=$OVH_SMS_SENDER"
+    [ -n "${ONSEN_ALERT_UNREACHABLE_AFTER:-}" ] && echo "ONSEN_ALERT_UNREACHABLE_AFTER=$ONSEN_ALERT_UNREACHABLE_AFTER"
+    [ -n "${ONSEN_ALERT_WATER_LOW_C:-}" ] && echo "ONSEN_ALERT_WATER_LOW_C=$ONSEN_ALERT_WATER_LOW_C"
+    [ -n "${ONSEN_ALERT_HEATING_STALL_HOURS:-}" ] && echo "ONSEN_ALERT_HEATING_STALL_HOURS=$ONSEN_ALERT_HEATING_STALL_HOURS"
+    true
+  } > state/.sms
+  chmod 600 state/.sms
```

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Create the SMS credential file with restrictive permissions**

On a first LaunchAgent installation under the usual `022` umask, this redirection creates `state/.sms` as mode 0644 before the following `chmod` runs. Another local user can read the OVH secrets during that window, and an interruption between these commands leaves them world-readable indefinitely; set a restrictive umask or create the file with mode 0600 before writing any credentials.

Useful? React with 👍 / 👎.

**4e4c52** (2026-08-25T07:44:08Z) sur le commit `b5e707f26cf602469f8d40b42a4957f341b97818`

Corrigé dans `2ecb3db`. Écriture sous `umask 077` dans un sous-shell (pour ne pas contaminer le reste de l'install) au lieu d'un `chmod` après coup. `state/.password`, deux lignes plus bas, avait le même défaut de naissance — corrigé aussi.

### DEPLOY.md:116 (résolu, obsolète)

**chatgpt-codex-connector** (2026-08-24T18:58:33Z) sur le commit `b5e707f26cf602469f8d40b42a4957f341b97818`

```diff
@@ -89,6 +89,61 @@ must never run at the same time.
 3. Once the remote instance looks healthy, leave the agent off — the Mac can be
    shut down.
 
+## 6. Arm the SMS alerting
+
+On 2026-08-22 the spa dropped off the network at 20:34 in mid-heat and nobody
+knew for 46 hours: the UI kept showing the last good reading, `/healthz` kept
+answering 200, and the only trace was `network error (attempt 1):` in the logs.
+
+Onsen now texts its owner itself. It does **not** route through Argos: Argos runs
+on this same host, so it can't be what notices this host go away — and a
+spa-side fault (an E90, a heat cycle that stopped climbing) is something only
+Onsen can name in the message.
+
+Fill in `.env` (all of it, or none — see `.env.example`):
+
+```bash
+ONSEN_SMS_TO=+336xxxxxxxx
+OVH_APPLICATION_KEY=…        # same OVH SMS account Argos uses
+OVH_APPLICATION_SECRET=…
+OVH_CONSUMER_KEY=…
+OVH_SMS_SERVICE=sms-xxxxxxx-1
+```
+
+Then `docker compose up -d` and confirm it's armed:
+
+```bash
+curl -fsS http://127.0.0.1:8731/api/alerts     # {"enabled": true, "config": {...}, "episodes": {}}
```

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Authenticate the alert-status verification command**

In the documented remote deployment, `HERMES_PASSWORD` enables the auth middleware and `/api/alerts` is not one of its public paths, so this unauthenticated `curl` receives a 303 login redirect rather than the shown JSON. Because `curl -f` does not treat a 3xx response as failure, the command can appear successful without confirming that SMS alerting is armed; document a login-cookie flow or provide a suitable authenticated verification method.

Useful? React with 👍 / 👎.

**4e4c52** (2026-08-25T07:44:11Z) sur le commit `b5e707f26cf602469f8d40b42a4957f341b97818`

Corrigé dans `2ecb3db` — et je suis tombé dedans pour de vrai en armant delta il y a dix minutes : `303 See Other` dans les logs, `curl -f` content de lui. DEPLOY.md documente maintenant le flux avec cookie de session, et précise que `enabled:true` est ce qui prouve que le destinataire *et* les clés OVH sont là.

### intex_spa/alerts.py:127 (résolu)

**chatgpt-codex-connector** (2026-08-25T07:53:32Z) sur le commit `2ecb3dbb490c2456ece4be5e543c4f84441d01c2`

```diff
@@ -0,0 +1,412 @@
+"""Watchdog: notice trouble, text once, text again when it clears.
+
+Written after the outage of 2026-08-22, where the spa dropped off the network at
+20:34 in mid-heat and nothing said so for 46 hours: the UI showed a stale-but-
+useful panel, `/healthz` answered 200, and the only trace was `network error
+(attempt 1):` in the logs.
+
+Shape follows `schedule.py` / `scheduler.py`: `evaluate()` is pure — given a
+snapshot, the recent history and a config it returns the conditions currently
+firing — and `AlertMonitor` is the async loop that debounces them, sends, and
+persists. All the rule logic is unit-testable with no clock, no spa and no SMS
+credentials.
+
+Two deliberate choices:
+
+- **One SMS per episode, plus one when it clears.** No re-notification while a
+  condition holds: the 46h outage is worth one text at the one-hour mark, not
+  46. The persisted state file is what makes that survive a restart — a
+  container that reboots mid-outage must not text again.
+- **Offline suppresses the spa-side rules.** When the spa is unreachable its
+  last status is stale by definition; reporting "water at 32C" off a two-day-old
+  frame would be a lie, and would bury the one alert that matters.
+"""
+
+from __future__ import annotations
+
+import asyncio
+import json
+import logging
+import time
+from dataclasses import dataclass
+from pathlib import Path
+
+_LOG = logging.getLogger("intex_spa.alerts")
+
+UNREACHABLE = "unreachable"
+ERROR_CODE = "error_code"
+HEATING_STALLED = "heating_stalled"
+WATER_LOW = "water_low"
```
(tronqué : 88 lignes de plus)

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Treat a changed spa error code as a new alert**

If the spa changes directly from one fault to another, such as E90 to E94, this still emits the same `ERROR_CODE` key, so `AlertMonitor` reuses the already-notified episode and never sends the new diagnosis. A potentially more severe hardware fault can therefore remain unreported until an error-free frame closes the episode; include the code in the episode identity or restart notification when it changes.

AGENTS.md reference: [AGENTS.md:L69-L71](https://github.com/sxnlabs/onsen-server/blob/2ecb3dbb490c2456ece4be5e543c4f84441d01c2/AGENTS.md#L69-L71)

Useful? React with 👍 / 👎.

**4e4c52** (2026-08-25T08:28:23Z) sur le commit `2ecb3dbb490c2456ece4be5e543c4f84441d01c2`

Corrigé dans `aa974ca`. Le code fait maintenant partie de l'identité de l'épisode : un passage direct E90 → E94 remet `since`/`notified_at` à zéro et renvoie le nouveau diagnostic, sans passer par une résolution mensongère entre les deux. Test : `test_a_different_fault_is_a_different_alert`.

### intex_spa/alerts.py:201 (résolu)

**chatgpt-codex-connector** (2026-08-25T07:53:32Z) sur le commit `2ecb3dbb490c2456ece4be5e543c4f84441d01c2`

```diff
@@ -0,0 +1,412 @@
+"""Watchdog: notice trouble, text once, text again when it clears.
+
+Written after the outage of 2026-08-22, where the spa dropped off the network at
+20:34 in mid-heat and nothing said so for 46 hours: the UI showed a stale-but-
+useful panel, `/healthz` answered 200, and the only trace was `network error
+(attempt 1):` in the logs.
+
+Shape follows `schedule.py` / `scheduler.py`: `evaluate()` is pure — given a
+snapshot, the recent history and a config it returns the conditions currently
+firing — and `AlertMonitor` is the async loop that debounces them, sends, and
+persists. All the rule logic is unit-testable with no clock, no spa and no SMS
+credentials.
+
+Two deliberate choices:
+
+- **One SMS per episode, plus one when it clears.** No re-notification while a
+  condition holds: the 46h outage is worth one text at the one-hour mark, not
+  46. The persisted state file is what makes that survive a restart — a
+  container that reboots mid-outage must not text again.
+- **Offline suppresses the spa-side rules.** When the spa is unreachable its
+  last status is stale by definition; reporting "water at 32C" off a two-day-old
+  frame would be a lie, and would bury the one alert that matters.
+"""
+
+from __future__ import annotations
+
+import asyncio
+import json
+import logging
+import time
+from dataclasses import dataclass
+from pathlib import Path
+
+_LOG = logging.getLogger("intex_spa.alerts")
+
+UNREACHABLE = "unreachable"
+ERROR_CODE = "error_code"
+HEATING_STALLED = "heating_stalled"
+WATER_LOW = "water_low"
```
(tronqué : 151 lignes de plus)

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Check the current setpoint before reporting a heating stall**

When a two-hour window began with `set > cur` but the setpoint has since been lowered to or below the current water temperature, this checks only the first sample and can still send a stalled-heating alert such as `eau 30C, consigne 30C`. The heater toggle may remain enabled while the spa thermostat correctly stops demanding a rise, so the live setpoint—or every relevant setpoint transition—must also show that heating is still requested.

AGENTS.md reference: [AGENTS.md:L77-L77](https://github.com/sxnlabs/onsen-server/blob/2ecb3dbb490c2456ece4be5e543c4f84441d01c2/AGENTS.md#L77-L77)

Useful? React with 👍 / 👎.

**4e4c52** (2026-08-25T08:28:24Z) sur le commit `2ecb3dbb490c2456ece4be5e543c4f84441d01c2`

Corrigé dans `aa974ca`, avec le point suivant : la garde exige désormais une trame lisible, sans code d'erreur, et une consigne toujours au-dessus de l'eau. « eau 30C, consigne 30C » est une arrivée, pas une panne. Test : `test_a_setpoint_lowered_mid_window_is_not_a_stall`.

### intex_spa/alerts.py:206 (résolu, obsolète)

**chatgpt-codex-connector** (2026-08-25T07:53:32Z) sur le commit `2ecb3dbb490c2456ece4be5e543c4f84441d01c2`

```diff
@@ -0,0 +1,412 @@
+"""Watchdog: notice trouble, text once, text again when it clears.
+
+Written after the outage of 2026-08-22, where the spa dropped off the network at
+20:34 in mid-heat and nothing said so for 46 hours: the UI showed a stale-but-
+useful panel, `/healthz` answered 200, and the only trace was `network error
+(attempt 1):` in the logs.
+
+Shape follows `schedule.py` / `scheduler.py`: `evaluate()` is pure — given a
+snapshot, the recent history and a config it returns the conditions currently
+firing — and `AlertMonitor` is the async loop that debounces them, sends, and
+persists. All the rule logic is unit-testable with no clock, no spa and no SMS
+credentials.
+
+Two deliberate choices:
+
+- **One SMS per episode, plus one when it clears.** No re-notification while a
+  condition holds: the 46h outage is worth one text at the one-hour mark, not
+  46. The persisted state file is what makes that survive a restart — a
+  container that reboots mid-outage must not text again.
+- **Offline suppresses the spa-side rules.** When the spa is unreachable its
+  last status is stale by definition; reporting "water at 32C" off a two-day-old
+  frame would be a lie, and would bury the one alert that matters.
+"""
+
+from __future__ import annotations
+
+import asyncio
+import json
+import logging
+import time
+from dataclasses import dataclass
+from pathlib import Path
+
+_LOG = logging.getLogger("intex_spa.alerts")
+
+UNREACHABLE = "unreachable"
+ERROR_CODE = "error_code"
+HEATING_STALLED = "heating_stalled"
+WATER_LOW = "water_low"
```
(tronqué : 167 lignes de plus)

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Use resolution texts that match the observed recovery**

These fixed labels assume why each predicate disappeared: a stalled-heating episode also clears when the heater is switched off or history becomes inconclusive, yet it texts `la chauffe repart`, and a water-low episode clears when the setpoint is lowered while the water remains below the threshold, yet it claims the temperature rose above it. Choose the resolution from the fresh status or use neutral wording so the SMS does not reassure the owner with the opposite of what was observed.

Useful? React with 👍 / 👎.

**4e4c52** (2026-08-25T08:28:25Z) sur le commit `2ecb3dbb490c2456ece4be5e543c4f84441d01c2`

Corrigé dans `aa974ca`. C'est la meilleure des quatre : le libellé affirmait la cause au lieu de l'observation. `HEATING_STALLED` et `WATER_LOW` passent à un libellé neutre (« alerte chauffe levee », « alerte eau basse levee ») suivi de la lecture fraîche, qui parle d'elle-même. `UNREACHABLE` et `ERROR_CODE` gardent leur formulation : eux **sont** l'observation — une trame en ligne, et une trame en ligne sans code. Test : `test_resolution_wording_claims_only_what_was_observed`.

### intex_spa/alerts.py:149 (résolu)

**chatgpt-codex-connector** (2026-08-25T07:53:33Z) sur le commit `2ecb3dbb490c2456ece4be5e543c4f84441d01c2`

```diff
@@ -0,0 +1,412 @@
+"""Watchdog: notice trouble, text once, text again when it clears.
+
+Written after the outage of 2026-08-22, where the spa dropped off the network at
+20:34 in mid-heat and nothing said so for 46 hours: the UI showed a stale-but-
+useful panel, `/healthz` answered 200, and the only trace was `network error
+(attempt 1):` in the logs.
+
+Shape follows `schedule.py` / `scheduler.py`: `evaluate()` is pure — given a
+snapshot, the recent history and a config it returns the conditions currently
+firing — and `AlertMonitor` is the async loop that debounces them, sends, and
+persists. All the rule logic is unit-testable with no clock, no spa and no SMS
+credentials.
+
+Two deliberate choices:
+
+- **One SMS per episode, plus one when it clears.** No re-notification while a
+  condition holds: the 46h outage is worth one text at the one-hour mark, not
+  46. The persisted state file is what makes that survive a restart — a
+  container that reboots mid-outage must not text again.
+- **Offline suppresses the spa-side rules.** When the spa is unreachable its
+  last status is stale by definition; reporting "water at 32C" off a two-day-old
+  frame would be a lie, and would bury the one alert that matters.
+"""
+
+from __future__ import annotations
+
+import asyncio
+import json
+import logging
+import time
+from dataclasses import dataclass
+from pathlib import Path
+
+_LOG = logging.getLogger("intex_spa.alerts")
+
+UNREACHABLE = "unreachable"
+ERROR_CODE = "error_code"
+HEATING_STALLED = "heating_stalled"
+WATER_LOW = "water_low"
```
(tronqué : 97 lignes de plus)

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Skip stall evaluation on invalid temperature frames**

When an online error frame retains `heater=True`, `decode_status()` supplies `current_temp=None`, but this guard still evaluates the preceding history; if that window qualifies, the monitor sends a second stalled-heating SMS containing `eau NoneC` and a diagnosis based on samples from before the sensor fault. Fresh evidence beyond the corrected error-code text is that this independent stall branch still runs and formats the missing live temperature; require a valid current temperature and no error before evaluating it.

AGENTS.md reference: [AGENTS.md:L75-L75](https://github.com/sxnlabs/onsen-server/blob/2ecb3dbb490c2456ece4be5e543c4f84441d01c2/AGENTS.md#L75-L75)

Useful? React with 👍 / 👎.

**4e4c52** (2026-08-25T08:28:26Z) sur le commit `2ecb3dbb490c2456ece4be5e543c4f84441d01c2`

Corrigé dans `aa974ca` par la même garde que le commentaire sur la consigne : `current_temp is not None and not error_code`. Test : `test_an_error_frame_never_produces_a_stall_alert` (la seule alerte qui sort sur une trame E90 est l'alerte d'erreur).

### intex_spa/alerts.py:200 (non résolu)

**chatgpt-codex-connector** (2026-08-25T08:36:11Z) sur le commit `aa974cad9fb730f1fc6cdb3f73a8977064cce67f`

```diff
@@ -0,0 +1,442 @@
+"""Watchdog: notice trouble, text once, text again when it clears.
+
+Written after the outage of 2026-08-22, where the spa dropped off the network at
+20:34 in mid-heat and nothing said so for 46 hours: the UI showed a stale-but-
+useful panel, `/healthz` answered 200, and the only trace was `network error
+(attempt 1):` in the logs.
+
+Shape follows `schedule.py` / `scheduler.py`: `evaluate()` is pure — given a
+snapshot, the recent history and a config it returns the conditions currently
+firing — and `AlertMonitor` is the async loop that debounces them, sends, and
+persists. All the rule logic is unit-testable with no clock, no spa and no SMS
+credentials.
+
+Two deliberate choices:
+
+- **One SMS per episode, plus one when it clears.** No re-notification while a
+  condition holds: the 46h outage is worth one text at the one-hour mark, not
+  46. The persisted state file is what makes that survive a restart — a
+  container that reboots mid-outage must not text again.
+- **Offline suppresses the spa-side rules.** When the spa is unreachable its
+  last status is stale by definition; reporting "water at 32C" off a two-day-old
+  frame would be a lie, and would bury the one alert that matters.
+"""
+
+from __future__ import annotations
+
+import asyncio
+import json
+import logging
+import time
+from dataclasses import dataclass
+from pathlib import Path
+
+_LOG = logging.getLogger("intex_spa.alerts")
+
+UNREACHABLE = "unreachable"
+ERROR_CODE = "error_code"
+HEATING_STALLED = "heating_stalled"
+WATER_LOW = "water_low"
```
(tronqué : 161 lignes de plus)

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Reset the stall window across setpoint drops**

If the setpoint is lowered to the water temperature during the window and raised again before the alert tick, `heater` can remain true while the spa thermostat correctly pauses heating; the preset route changes only the setpoint, and `_heater_demand()` retains the heater flag inside its hysteresis band. Fresh evidence after the earlier setpoint review is that this code checks only the first sample and the live setpoint, so intermediate samples with `set <= cur` are ignored and can still produce a false “chauffe active depuis 2h” alert; reject such windows or restart them at the last setpoint transition.

Useful? React with 👍 / 👎.

## Revues

**chatgpt-codex-connector** : COMMENTED (2026-08-24T17:38:33Z)


### 💡 Codex Review

Here are some automated review suggestions for this pull request.

**Reviewed commit:** `a6aee6c813`
    

<details> <summary>ℹ️ About Codex in GitHub</summary>
<br/>

[Your team has set up Codex to review pull requests in this repo](https://chatgpt.com/codex/cloud/settings/general). Reviews are triggered when you
- Open a pull request for review
- Mark a draft as ready
- Comment "@codex review".

If Codex has suggestions, it will comment; otherwise it will react with 👍.




Codex can also answer questions or update the PR. Try commenting "@codex address that feedback".
            
</details>

**4e4c52** : COMMENTED (2026-08-24T18:27:20Z)

**4e4c52** : COMMENTED (2026-08-24T18:27:22Z)

**4e4c52** : COMMENTED (2026-08-24T18:27:24Z)

**4e4c52** : COMMENTED (2026-08-24T18:27:25Z)

**4e4c52** : COMMENTED (2026-08-24T18:27:27Z)

**4e4c52** : COMMENTED (2026-08-24T18:27:28Z)

**chatgpt-codex-connector** : COMMENTED (2026-08-24T18:35:18Z)


### 💡 Codex Review

Here are some automated review suggestions for this pull request.

**Reviewed commit:** `6b3a858efd`
    

<details> <summary>ℹ️ About Codex in GitHub</summary>
<br/>

[Your team has set up Codex to review pull requests in this repo](https://chatgpt.com/codex/cloud/settings/general). Reviews are triggered when you
- Open a pull request for review
- Mark a draft as ready
- Comment "@codex review".

If Codex has suggestions, it will comment; otherwise it will react with 👍.




Codex can also answer questions or update the PR. Try commenting "@codex address that feedback".
            
</details>

**4e4c52** : COMMENTED (2026-08-24T18:50:35Z)

**4e4c52** : COMMENTED (2026-08-24T18:50:36Z)

**4e4c52** : COMMENTED (2026-08-24T18:50:37Z)

**4e4c52** : COMMENTED (2026-08-24T18:50:38Z)

**chatgpt-codex-connector** : COMMENTED (2026-08-24T18:58:32Z)


### 💡 Codex Review

Here are some automated review suggestions for this pull request.

**Reviewed commit:** `b5e707f26c`
    

<details> <summary>ℹ️ About Codex in GitHub</summary>
<br/>

[Your team has set up Codex to review pull requests in this repo](https://chatgpt.com/codex/cloud/settings/general). Reviews are triggered when you
- Open a pull request for review
- Mark a draft as ready
- Comment "@codex review".

If Codex has suggestions, it will comment; otherwise it will react with 👍.




Codex can also answer questions or update the PR. Try commenting "@codex address that feedback".
            
</details>

**4e4c52** : COMMENTED (2026-08-25T07:44:05Z)

**4e4c52** : COMMENTED (2026-08-25T07:44:07Z)

**4e4c52** : COMMENTED (2026-08-25T07:44:08Z)

**4e4c52** : COMMENTED (2026-08-25T07:44:11Z)

**chatgpt-codex-connector** : COMMENTED (2026-08-25T07:53:32Z)


### 💡 Codex Review

Here are some automated review suggestions for this pull request.

**Reviewed commit:** `2ecb3dbb49`
    

<details> <summary>ℹ️ About Codex in GitHub</summary>
<br/>

[Your team has set up Codex to review pull requests in this repo](https://chatgpt.com/codex/cloud/settings/general). Reviews are triggered when you
- Open a pull request for review
- Mark a draft as ready
- Comment "@codex review".

If Codex has suggestions, it will comment; otherwise it will react with 👍.




Codex can also answer questions or update the PR. Try commenting "@codex address that feedback".
            
</details>

**4e4c52** : COMMENTED (2026-08-25T08:28:23Z)

**4e4c52** : COMMENTED (2026-08-25T08:28:24Z)

**4e4c52** : COMMENTED (2026-08-25T08:28:25Z)

**4e4c52** : COMMENTED (2026-08-25T08:28:26Z)

**chatgpt-codex-connector** : COMMENTED (2026-08-25T08:36:11Z)


### 💡 Codex Review

Here are some automated review suggestions for this pull request.

**Reviewed commit:** `aa974cad9f`
    

<details> <summary>ℹ️ About Codex in GitHub</summary>
<br/>

[Your team has set up Codex to review pull requests in this repo](https://chatgpt.com/codex/cloud/settings/general). Reviews are triggered when you
- Open a pull request for review
- Mark a draft as ready
- Comment "@codex review".

If Codex has suggestions, it will comment; otherwise it will react with 👍.




Codex can also answer questions or update the PR. Try commenting "@codex address that feedback".
            
</details>
