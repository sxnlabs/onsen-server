# Stop texting about a spa that is merely cold

Pull request #7

- Auteur : 4e4c52
- État : MERGED
- Créée : 2026-08-29T12:36:17Z
- Mise à jour : 2026-08-29T20:24:38Z
- Fermée : 2026-08-29T14:02:03Z
- Fusionnée : 2026-08-29T14:02:02Z
- Fusionnée par : 4e4c52
- Branche : `cc/sms-critical-alerts-only-0e3bb3` vers `main`
- Commit de fusion : `43eed7de6f67b2c1d00d4f665b65e98a08e70023`
- Checks : aucun
- URL d'origine : https://github.com/sxnlabs/onsen-server/pull/7

## Description

## Pourquoi

Le propriétaire recevait des SMS à chaque remise en chauffe. Le plancher d'eau froide fire à 30 °C dès que la consigne est plus haute — c'est-à-dire à chaque démarrage à froid d'un spa qui monte vers 37 °C. Chaque cycle coûtait deux SMS (l'alerte, puis sa levée), et noyait les trois règles qui veulent dire que quelque chose est cassé.

## Ce que ça change

- `AlertConfig.water_low_c` passe à `None` par défaut. La règle reste, désarmée, pour qui veut une alerte gel (`ONSEN_ALERT_WATER_LOW_C=5`). Non définie signifie désormais « off » et non plus « 30 ».
- Les trois règles de panne sont intactes, seuils compris : spa injoignable ≥ 1 h, code erreur après 5 min, chauffe active 2 h sans gagner 1 °C. Le contrat « 1 SMS à l'ouverture, 1 à la levée » ne change pas.
- Nouveau `AlertConfig.disabled_keys()` : au chargement, `AlertMonitor` supprime — sur disque, pas seulement en mémoire — les épisodes ouverts d'une règle désarmée. Désarmer une alerte n'est pas une observation : personne ne doit payer un dernier « alerte levée ». Sans l'écriture disque, ré-armer le plancher des mois plus tard rechargeait l'épisode, envoyait cette résolution fantôme, puis avalait la première vraie alerte gel.
- `_alert_number()` dans `web/main.py` : les seuils d'alerting ne peuvent plus lever `ValueError` dans la factory uvicorn. `ONSEN_ALERT_HEATING_STALL_HOURS=off` faisait partir le conteneur en boucle de redémarrage — spa non piloté **et** plus aucun SMS possible, puisque c'est ce processus qui les envoie. `off`/`none`/`0` désarment, une valeur illisible est loguée et ignorée. L'alarme d'injoignable n'a pas d'off switch.

## Migration

Une install qui n'a jamais défini `ONSEN_ALERT_WATER_LOW_C` se tait d'elle-même. Une install qui porte encore `=30` (la valeur que l'ancienne doc affichait comme défaut) continue de sonner : supprimer la ligne de `.env`, ou de `state/.sms` sur le chemin LaunchAgent. Documenté dans `DEPLOY.md`. Vérifié sur `delta` : ni l'un ni l'autre n'y sont définis.

## Vérifications

- `uv run pytest -q` → 263 passed. 100 % de couverture sur les lignes du diff.
- Mutation testée : retirer le `_save()` du purge fait tomber son test.
- QA sur la vraie app contre `tests/fake_spa.py`, `/api/alerts` interrogé sur quatre environnements (`unset` / `28` / `off` / vide).

## Connu, non traité

`AlertMonitor.tick` lève `KeyError` sur un `state/alerts.json` malformé (un épisode sans `notified_at` passe le filtre de `_load()`), et `_loop()` l'avale en log — l'alerting meurt en silence. Pré-existant, hors périmètre de ce diff.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

## Commentaires

**chatgpt-codex-connector** (2026-08-29T12:36:22Z)

You have reached your Codex usage limits for code reviews. You can see your limits in the [Codex usage dashboard](https://chatgpt.com/codex/cloud/settings/usage).
