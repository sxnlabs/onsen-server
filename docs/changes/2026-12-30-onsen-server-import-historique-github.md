# onsen-server : import de l'historique GitHub
- Date : 2026-12-30
- Auteur : Nathan
- SHA de base : 1fb466dd2177bfffe52d1ab95b320e1125c03a7d
- Risque : ordinaire (documentation seule, aucun code)
- Relu par : claude
- Statut: landed

## Pourquoi

onsen-server est trunk depuis l'atterrissage de son passage en trunk : les PR GitHub, qui expliquent le code, vivent désormais dans le dépôt, comme pour les vagues 1 et 2. Il faut les importer avant de désactiver les issues sur GitHub.

## Ce qui change (et ce qui disparaît)

- `docs/history/pulls/<n>-<slug>.md` : les 11 PR de `sxnlabs/onsen-server` (description, commentaires, revues, fils de review, réactions, checks finaux).
- Aucune issue GitHub : le dépôt n'en a jamais eu.
- `AGENTS.md` : une ligne dit où vivent l'historique et les issues.
- Pièces jointes gardées hors dépôt dans `~/Backups/github-export/sxnlabs-onsen-server/assets/` ; export brut (JSON de l'API GitHub) archivé à côté.
- Disparaissent ensuite, sur GitHub : les issues (désactivées) et les workflows (désactivés, les fichiers restent).

## Décisions prises

- Import par `python3.15 -m trunk.gh_import sxnlabs/onsen-server --assets-dir …`, comme pour les autres dépôts.
- Comptes vérifiés contre `gh api search/issues` : 11 PR et 0 issues, identiques.

## Review
| Source | Constat | Sort | Preuve |
|--------|---------|------|--------|
| claude | Import GitHub : aucun secret (jetons GitHub, AWS, Scaleway, Slack, clés privées, JWT) ; comptes identiques à GitHub ; pièces jointes hors du dépôt | aucun bloquant | `grep -rlE` des motifs sur `docs/history` et `docs/issues` ; `find docs/history -type f ! -name '*.md'` : 0 |

## Porte
Les trailers du commit atterri (`Gate-CI`, `Gate-CodeScene`) donnent les lignes exactes.
- QA, captures : sans objet (aucun rendu).

## Issues fermées
Aucune.
