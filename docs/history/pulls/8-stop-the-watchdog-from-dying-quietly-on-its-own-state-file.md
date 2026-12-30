# Stop the watchdog from dying quietly on its own state file

Pull request #8

- Auteur : 4e4c52
- État : MERGED
- Créée : 2026-08-29T13:14:39Z
- Mise à jour : 2026-08-29T20:24:37Z
- Fermée : 2026-08-29T19:57:02Z
- Fusionnée : 2026-08-29T19:57:02Z
- Fusionnée par : 4e4c52
- Branche : `cc/alerts-state-resilience` vers `main`
- Commit de fusion : `00d4c32a59090d40ef51a41a910aaebd743e9efb`
- Checks : aucun
- URL d'origine : https://github.com/sxnlabs/onsen-server/pull/8

## Description

Constat issu de la review de #7, laissé hors périmètre là-bas. Branche partant de `main`, indépendante de #7.

## Le défaut

`_load()` ne validait que la présence d'un `since` numérique, alors que `tick()` lit `episode["notified_at"]` sans garde. Un `state/alerts.json` écrit par une version antérieure, tronqué par une écriture interrompue, ou édité à la main levait donc `KeyError` à chaque tick — et `_loop()` l'avalait en `alert tick failed (non-fatal)` toutes les 60 secondes, indéfiniment. Le watchdog SMS était mort et la seule trace était une ligne que personne ne lit : exactement le mode de panne de l'incident du 2026-08-22 (spa injoignable 46 h sans alerte) que ce module a été écrit pour couvrir.

## La correction

**Frontière de confiance.** `_episode_from()` normalise ou jette : ce qui vient du disque devient un épisode complet (`notified_at` à `None` par défaut, `cleared_at` et `code` préservés quand ils sont valides) ou disparaît avec un warning nommant la clé. `_stamp()` rejette aussi les booléens — `isinstance(True, int)` est vrai et `float(True)` daterait un épisode à janvier 1970, soit un SMS annonçant 56 ans de panne.

**Avaler n'est plus cacher.** `_loop()` compte les échecs — pas les échecs *consécutifs* : le `KeyError` n'était atteint que pendant qu'une condition firait, et trois des quatre règles vont et viennent, donc un compteur consécutif aurait plafonné à 1 et n'aurait jamais sonné. Cinq échecs → `CRITICAL`, puis une ligne par heure au lieu d'une traceback par minute. La série ne se referme qu'après cinq ticks sains, et remonte sur `/api/alerts` sous `failing`.

**`failing: null` ne prouve rien tout seul** — c'est aussi ce que renvoie une boucle jamais démarrée, ou une tâche tuée par une `BaseException` que `except Exception` ne rattrape pas. Le snapshot porte donc `alive` et `last_tick_at` à côté, et `DEPLOY.md` dit de les lire d'abord.

## Vérifications

- TDD : les trois premiers tests ont d'abord échoué (`KeyError: 'notified_at'`, puis `KeyError: 'failing'`).
- `uv run pytest -q` → 270 passed. 100 % de couverture sur les lignes du diff.
- Cinq mutations passées, chacune tuée par le test qui la vise (préservation de `code`, de `cleared_at`, filtre du témoin, reprise instantanée, `_failure_since` non réinitialisé).
- QA : la vraie app contre `tests/fake_spa.py` avec un `state/alerts.json` volontairement corrompu — `/api/alerts` répond 200, une seule entrée retenue, le tick qui levait `KeyError` passe, le fichier réécrit se relit tel quel.
- Aucun consommateur existant de `/api/alerts` (templates, static, specs, app iOS) : l'ajout de clés est sûr.

`.gitignore` gagne `.coverage` ici aussi — cette branche part de `main`, qui n'a pas encore l'entrée ajoutée dans #7. Conflit trivial si les deux sont mergées.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

## Commentaires

**chatgpt-codex-connector** (2026-08-29T13:14:44Z)

You have reached your Codex usage limits for code reviews. You can see your limits in the [Codex usage dashboard](https://chatgpt.com/codex/cloud/settings/usage).
