# onsen-server passe en trunk : `bin/ci` pour la porte locale
- Date : 2026-12-30
- Auteur : Nathan
- SHA de base : ecf1ad0
- Risque : ordinaire (outillage CI et documentation, aucun code du serveur)
- Relu par : claude reviewer
- Statut: landed

## Pourquoi

Vague 3 du passage de tous les projets hors Manda en trunk (`~/Workspace/SXN-Labs/trunk/docs/specs/2026-12-29-migration-trunk/decisions.md`). La porte locale `trunk gate ci` exécute `bin/ci` dans la VM `ci` du Mac `server`.

## Ce qui change (et ce qui disparaît)

- `bin/ci` : `uv sync --frozen --extra dev`, la suite hors ligne (`uv run pytest -q`, spa simulé par `tests/fake_spa.py`), puis `python3 probe.py --selftest`, avec le Python de `.python-version` (3.12). Le dépôt n'avait aucune CI : rien ne disparaît.
- `AGENTS.md` et `CLAUDE.md` : paragraphe trunk partagé (`docs/agents-snippet.md` de trunk), ajouté à la fin sans rien retirer.
- `.gitignore` : `/docs/progress/`.
- Hors dépôt : entrée `Onsen` (nom du clone `~/Workspace/Web/Onsen`) dans `trunk/repos.py` (`gate="linux"`, `deploy="none"`), hook `pre-push` de trunk, remote `server` (`~/Backups/git/onsen-server.git`). Juste après cet atterrissage, Dependabot (correctifs de sécurité automatiques) est coupé au profit de `trunk deps`, et les issues GitHub désactivées.

## Décisions prises

- Dépôt public : seul ce que Nathan atterrit passe par la porte de la VM, jamais une PR externe.
- Rien à déployer par trunk : le serveur s'installe à la main en LaunchAgent (`install.sh`) ou en Docker (`DEPLOY.md`).

## Review
| Source | Constat | Sort | Preuve |
|--------|---------|------|--------|
| claude reviewer | aucun constat (bin/ci reprend les trois commandes de test d'AGENTS.md, Python 3.12 conforme à requires-python) | sans objet | review du diff complet |

## Porte
Les trailers du commit atterri (`Gate-CI`, `Gate-CodeScene`) donnent les lignes exactes.
- QA, captures : sans objet (aucun rendu).

## Issues fermées
Aucune.
