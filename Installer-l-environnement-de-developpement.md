# Installer l'environnement de développement

Pour un nouveau développeur. Commencez par [Essayer Sentinel en 10 minutes](Essayer-Sentinel-en-10-minutes) : même installation, cette page ajoute ce qu'il faut pour coder. Les règles de l'équipe (branches, commits, pull requests, règles produit) sont dans [CONTRIBUTING](https://github.com/Sentinel-EIP/Sentinel/blob/dev/CONTRIBUTING.md) : lisez-le avant votre première PR.

## Pouvoir pousser sur GitHub

Le clone en `https://` de la page « Essayer » suffit pour lire le code, pas pour pousser : `git push` répond `fatal: could not read Username for 'https://github.com'`. Pour contribuer, il faut :

1. **Un accès en écriture** au dépôt : demandez à un administrateur de l'organisation `Sentinel-EIP` de vous ajouter.
2. **Votre identité git**, celle qui signera vos commits :

   ```bash
   git config --global user.name "Prénom Nom"
   git config --global user.email "vous@example.com"
   ```

3. **Une clé SSH reconnue par GitHub**. Si `ls ~/.ssh/id_ed25519.pub` ne trouve rien, créez-en une avec `ssh-keygen -t ed25519`, puis ajoutez le contenu du fichier `.pub` dans GitHub, *Settings → SSH and GPG keys*. Vérifiez :

   ```bash
   ssh -T git@github.com
   # Hi <votre compte>! You've successfully authenticated, but GitHub does not provide shell access.
   ```

4. **Un dépôt cloné en SSH** : `git clone git@github.com:Sentinel-EIP/Sentinel.git`. Si vous avez déjà cloné en `https://`, changez seulement l'adresse, sans recloner :

   ```bash
   git remote set-url origin git@github.com:Sentinel-EIP/Sentinel.git
   ```

Vérifiez sans rien envoyer : `git push --dry-run origin dev` doit répondre `Everything up-to-date`.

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

Avant chaque push, lancez `./scripts/dev.sh lint` puis `./scripts/dev.sh test`. Résultat attendu : aucun échec, couverture au-dessus des seuils (90 % backend, 80 % ML, 60 % front). Quelques tests sont « sautés » (`skipped`), c'est normal : 6 tests backend ne tournent que sur PostgreSQL (voir ci-dessous), et 1 test ML ne tourne pas en root, or les conteneurs de dev tournent en root.

## Tests contre PostgreSQL, comme la CI

`./scripts/dev.sh test` fait tourner les tests backend sur une base SQLite en mémoire : rapide, mais pas identique à la production. La CI les lance sur PostgreSQL/TimescaleDB, où les 6 tests backend sautés (`backend/tests/test_postgres.py`) tournent aussi. Les deux bases peuvent donner des résultats différents : en cas de doute, laissez la CI trancher, ou lancez la suite avec `TEST_DATABASE_URL` vers une base de test (voir le commentaire en tête de `backend/tests/conftest.py`).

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

Relisez le fichier généré dans `backend/migrations/versions/` avant de le commiter : l'autogénération ne voit pas tout (un renommage devient « supprimer puis ajouter »). Le conteneur `api` de dev tourne en root : le fichier généré appartient à root ; `sudo chown "$USER": backend/migrations/versions/*.py` règle le problème sous Linux. La CI vérifie qu'aucun modèle n'a changé sans migration (`alembic check`).

## Éditeur et outils locaux (facultatif)

Tout tourne dans Docker, mais votre éditeur a besoin des dépendances pour l'autocomplétion :

- backend et ML : [uv](https://docs.astral.sh/uv/getting-started/installation/) (ouvrez un nouveau terminal après l'installation), puis `uv sync --extra dev --python 3.11` dans `backend/` et dans `ml/`. Sans `--python 3.11`, uv prend le Python du système (3.13 sous Fedora 41), alors que les images et la CI sont en 3.11 ; uv télécharge la 3.11 s'il ne la trouve pas ;
- front : Node 22, puis `npm ci` dans `frontend/`.

**Sous Linux, les fichiers créés par Docker appartiennent à root.** Les conteneurs de dev tournent en root : `up` crée un dossier `frontend/node_modules` vide, et `lint`, `test` et `revision` laissent des caches et des rapports (`.ruff_cache`, `.mypy_cache`, `.pytest_cache`, `.hypothesis`, `.coverage`, `frontend/coverage`, `frontend/tsconfig.tsbuildinfo`, migrations générées). Les mêmes outils lancés hors de Docker (`npm ci`, ruff, mypy, tsc, vitest, ou votre éditeur) ne peuvent plus y écrire et échouent avec `EACCES` ou `Permission denied` (voir [Problèmes fréquents](Problemes-frequents)). Rendez-vous ces fichiers, depuis la racine du dépôt :

```bash
sudo chown -R "$USER": .
```

À refaire après un `lint` ou un `test` lancé par `./scripts/dev.sh`, si vous utilisez aussi les outils en local.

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
