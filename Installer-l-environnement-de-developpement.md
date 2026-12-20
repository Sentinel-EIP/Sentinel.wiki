# Installer l'environnement de développement

Pour un nouveau développeur. Commencez par [Essayer Sentinel en 10 minutes](Essayer-Sentinel-en-10-minutes) : même installation, cette page ajoute ce qu'il faut pour coder. Les règles de l'équipe (branches, commits, pull requests, règles produit) sont dans [CONTRIBUTING](https://github.com/Sentinel-EIP/Sentinel/blob/dev/CONTRIBUTING.md) : lisez-le avant votre première PR.

## Ce qui tourne

| Service | Rôle | Adresse en dev |
|---|---|---|
| `api` | FastAPI : routes REST, WebSocket des prix, migrations au démarrage | http://localhost:8000/docs |
| `frontend` | React + Vite, rechargement à chaud | http://localhost:5173 |
| `ml` | service d'analyse (volatilité) | http://localhost:8100/docs |
| `db` | PostgreSQL 18 + TimescaleDB | non publié : `./scripts/dev.sh psql` |
| `redis` | file des tâches, bus des prix | non publié |
| `worker`, `scheduler` | Celery : collecte des bougies, tâches planifiées | — |
| `feed` | flux des prix Binance en direct | — |
| `backup` | sauvegarde quotidienne de la base | — |
| `mailpit` | capture les e-mails du dev | http://localhost:8025 |

Le code est monté dans les conteneurs : une modification de `backend/` ou de `frontend/src/` est prise en compte sans reconstruire. Le reverse proxy (`proxy`, port 8080) ne démarre pas en dev : on parle directement aux ports ci-dessus.

## Les commandes du quotidien

Toutes passent par `./scripts/dev.sh`, depuis la racine du dépôt :

| Commande | Effet |
|---|---|
| `up` | construit et démarre la pile (à relancer après un changement de dépendances) |
| `down` | arrête, garde les données |
| `ps`, `logs [service]` | état des services, journaux (`logs api`) |
| `test` | tests backend, ML et front (mesuré : 40 s) |
| `lint` | mêmes vérifications que la CI : ruff, mypy, eslint… (mesuré : 25 s) |
| `shell [service]` | un terminal dans un conteneur : `api` (par défaut) ou `ml`. Le conteneur `frontend` n'a pas `bash` : voir [Problèmes fréquents](Problemes-frequents) |
| `psql` | client PostgreSQL, avec le rôle applicatif |
| `migrate` | applique les migrations de la base |
| `revision "message"` | génère une migration après un changement de modèle |
| `db-roles` | recrée le rôle applicatif de la base |
| `reset` | efface toutes les données locales (demande « oui ») |

Avant chaque push, lancez `./scripts/dev.sh lint` puis `./scripts/dev.sh test`. Résultat attendu : aucun échec, couverture au-dessus des seuils (90 % backend, 80 % ML, 60 % front). Quelques tests sont « sautés » (`skipped`) : ils ne tournent que sur PostgreSQL, c'est normal.

## Tests contre PostgreSQL, comme la CI

`./scripts/dev.sh test` fait tourner les tests backend sur une base SQLite en mémoire : rapide, mais pas identique à la production. La CI les lance sur PostgreSQL/TimescaleDB, où les 5 tests sautés tournent aussi. Les deux bases peuvent donner des résultats différents : en cas de doute, laissez la CI trancher, ou lancez la suite avec `TEST_DATABASE_URL` vers une base de test (voir le commentaire en tête de `backend/tests/conftest.py`).

## Créer des comptes de test

Les commandes sont longues : créez d'abord un alias, `dcdev` (il marche sous bash et sous zsh, le shell par défaut de macOS ; il dure le temps du terminal) :

```bash
alias dcdev='docker compose -f docker-compose.yml -f docker-compose.dev.yml'
```

```bash
dcdev exec api python -m app.cli inviter testeur@example.com           # invitation simple (rôle testeur)
dcdev exec api python -m app.cli inviter admin@example.com --admin     # administrateur
dcdev exec api python -m app.cli --help
```

Une fois que la personne a ouvert le lien et créé son compte (avant, ces commandes répondent « Aucun compte pour … ») :

```bash
dcdev exec api python -m app.cli role testeur@example.com admin        # rôle : admin ou testeur
dcdev exec api python -m app.cli desactiver testeur@example.com        # couper l'accès
dcdev exec api python -m app.cli reactiver testeur@example.com         # le rendre
```

N'écrivez pas `DC="docker compose …"` puis `$DC exec …` : sous zsh, cela donne `command not found`.

Les liens d'invitation et de mot de passe oublié arrivent dans Mailpit (http://localhost:8025).

## Modifier la base

Un modèle SQLModel modifié dans `backend/app/models/` demande une migration :

```bash
./scripts/dev.sh revision "ajoute la colonne x"
./scripts/dev.sh migrate
```

Relisez le fichier généré dans `backend/migrations/versions/` avant de le commiter : l'autogénération ne voit pas tout (un renommage devient « supprimer puis ajouter »). Le conteneur `api` de dev tourne en root : le fichier généré peut appartenir à root ; `sudo chown "$USER": backend/migrations/versions/*.py` règle le problème sous Linux. La CI vérifie qu'aucun modèle n'a changé sans migration (`alembic check`).

## Éditeur et outils locaux (facultatif)

Tout tourne dans Docker, mais votre éditeur a besoin des dépendances pour l'autocomplétion :

- backend et ML : [uv](https://docs.astral.sh/uv/), puis `uv sync --extra dev` dans `backend/` et dans `ml/` (Python 3.11) ;
- front : Node 22, puis `npm ci` dans `frontend/`. Sous Linux, si vous avez déjà lancé `./scripts/dev.sh up`, Docker a créé un dossier `frontend/node_modules` vide qui appartient à root, et `npm ci` échoue (`EACCES`) : lancez d'abord `sudo chown "$USER": frontend/node_modules`.

## Spécificités macOS (non testé sur un Mac)

- Docker Desktop ou OrbStack. Donnez au moins 4 Go de mémoire à Docker.
- Apple Silicon : toutes les images de base existent en ARM64, et l'installation des dépendances verrouillées (backend, ML, front) a été vérifiée sur ARM64 par émulation. Aucune option `platform` n'est nécessaire.
- `scripts/dev.sh` est compatible avec le bash 3.2 de macOS (syntaxe vérifiée).
- Utilisez `sed -i.bak` (voir la page précédente), pas `sed -i` seul.
- Les volumes portent l'option `:z` (étiquetage SELinux, utile sous Fedora) ; Docker Desktop est censé l'ignorer. Si un montage échoue sur cette option, signalez-le dans une issue.

## Avant votre première pull request

- Une branche par sujet : `feat/<scope>-<sujet>` ou `fix/<scope>-<sujet>`, à partir de `dev`, et la PR vers `dev`.
- Titre et commits au format Conventional Commits, avec un scope autorisé : `feat(api): ajouter la route x`. La liste des scopes et les règles sont dans [CONTRIBUTING](https://github.com/Sentinel-EIP/Sentinel/blob/dev/CONTRIBUTING.md).
- Jamais de secret, de clé ou de donnée de marché dans un commit.
