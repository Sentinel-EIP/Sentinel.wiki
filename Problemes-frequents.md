# Problèmes fréquents

Les messages ci-dessous sont les vrais messages, relevés le 20/12/2026 sur Linux (Fedora 43 et Fedora 41). Pour voir ce qui se passe : `./scripts/dev.sh ps` (état des services) et `./scripts/dev.sh logs <service>` (journaux, par exemple `logs api`).

## Au démarrage

**`Absence de .env — copier .env.example puis le remplir.`**
Le fichier de configuration manque. Refaites l'étape 3 de [Essayer Sentinel en 10 minutes](Essayer-Sentinel-en-10-minutes).

**`required variable APP_DB_PASSWORD is missing a value: APP_DB_PASSWORD manquant (openssl rand -hex 32)`** (ou `REDIS_PASSWORD`, `POSTGRES_PASSWORD`, `API_SECRET_KEY`)
Un des quatre secrets est vide dans `.env`. Remplissez-le avec la valeur que donne `openssl rand -hex 32`. Attention : pas de commentaire en fin de ligne après `API_SECRET_KEY=…`, il ferait partie de la clé.

**`sed: 1: ".env": invalid command code .`** (macOS, message connu, non reproduit ici)
La forme `sed -i "…"`, sans suffixe, ne marche que sous Linux. Utilisez `sed -i.bak "…"` comme dans la page « Essayer ».

**`failed to bind host port 127.0.0.1:8000/tcp: address already in use`** ou **`Bind for 127.0.0.1:8000 failed: port is already allocated`**
Un autre programme (premier message) ou un autre conteneur (second message) utilise déjà ce port (8000, 8100, 5173 ou 8025). Trouvez-le avec `ss -ltnp | grep 8000` (Linux) ou `lsof -i :8000` (macOS), puis arrêtez-le.

**`Conflict. The container name "/sentinel-db" is already in use by container "…"`**
Les conteneurs de Sentinel ont des noms fixes : une seule pile peut tourner par machine. Une autre copie du dépôt (un autre dossier) a déjà la sienne. Arrêtez-la depuis son dossier (`./scripts/dev.sh down`), ou supprimez les anciens conteneurs : `docker ps -a | grep sentinel-`, puis `docker rm -f <nom>`.

**`Droits de .env ramenes a 600 (il contient les secrets).`**
Ce n'est pas une erreur : le script protège le fichier des secrets.

## Une fois démarré

**`/health/ready` répond `503` ou `"status":"degraded"`**
Un service n'est pas encore prêt, ou est arrêté. La réponse dit lequel (`database`, `redis` ou `ml`). Juste après `up`, attendez quelques secondes. Sinon : `./scripts/dev.sh logs <service>`.

**Aucune bougie, aucun prix**
Les bougies arrivent dans la minute qui suit le démarrage, puis tous les quarts d'heure. Il faut un accès Internet vers l'API publique de Binance. Si Binance refuse les requêtes depuis votre pays ou votre réseau (codes HTTP 451, 418 ou 429 dans `./scripts/dev.sh logs worker`), la collecte s'arrête volontairement pour ne pas insister.

**L'interface affiche `API injoignable` alors que `/health/ready` répond `ok`**
Vous avez ouvert l'interface par `http://127.0.0.1:5173` (ou une autre adresse) : ouvrez-la par **http://localhost:5173**. L'API n'accepte que les origines prévues (`localhost:5173` et `localhost:8000` en dev) ; le navigateur bloque la requête avant même qu'elle parte, d'où ce message trompeur. C'est une protection contre les requêtes venues d'autres sites. Si `/health/ready` ne répond pas, l'API est vraiment arrêtée : `./scripts/dev.sh logs api`.

**Swagger : `Origine de la requete refusee` (403)**
Même cause, côté documentation de l'API : ouvrez **http://localhost:8000/docs**, pas `http://127.0.0.1:8000/docs`.

**Le lien d'invitation ne marche plus**
Une invitation ne sert qu'une fois et expire. Créez-en une nouvelle avec `python -m app.cli inviter` (voir la page « Essayer »).

**WebSocket des prix : rien n'arrive**
Le serveur envoie l'état du flux à l'ouverture, puis rien tant que le client ne s'est pas abonné : envoyez `{"type": "subscribe", "symbols": ["BTCUSDC"]}`. La réponse `{"type":"error","code":"unknown_symbol",…}` veut dire que ce symbole n'est pas suivi : seuls `BTCUSDC`, `ETHUSDC` et `SOLUSDC` le sont. Une fermeture avec le code `4401` veut dire « pas de session valide » : connectez-vous d'abord. Un refus `403` à l'ouverture veut dire « origine étrangère ».

**Le port 8080 ne répond pas**
Normal en dev : le reverse proxy ne démarre pas. Utilisez les ports 8000 (API) et 5173 (interface).

## En développement

**`command not found: docker compose -f docker-compose.yml …`** (zsh, macOS)
Vous avez mis la commande dans une variable (`DC="docker compose …"` puis `$DC exec …`) : zsh ne la découpe pas en mots. Utilisez l'alias de la page [Installer l'environnement de développement](Installer-l-environnement-de-developpement).

**`git push` : `fatal: could not read Username for 'https://github.com'`**
Le dépôt a été cloné en `https://` : il faut passer en SSH. Voir « Pouvoir pousser sur GitHub » dans [Installer l'environnement de développement](Installer-l-environnement-de-developpement).

**`git push` ou `ssh -T git@github.com` : `Permission denied (publickey)`**
GitHub ne connaît pas votre clé SSH : ajoutez le contenu de `~/.ssh/id_ed25519.pub` dans GitHub, *Settings → SSH and GPG keys*. Si la clé est acceptée mais que le push est refusé (`Permission to Sentinel-EIP/Sentinel.git denied`), votre compte n'a pas encore d'accès en écriture : demandez-le à un administrateur.

**Un outil lancé hors de Docker échoue sur un fichier de root** (Linux). Messages relevés :
- `npm ci` : `EACCES: permission denied, mkdir '…/frontend/node_modules/@babel'` ;
- ruff : `Failed to create temporary file` puis `Permission denied (os error 13) at path "…/backend/.ruff_cache/…"` ;
- mypy : `error: INTERNAL ERROR -- Please try using mypy master on GitHub` (cache `.mypy_cache` en root) ;
- tsc : `error TS5033: Could not write file '…/frontend/tsconfig.tsbuildinfo': EACCES` ;
- vitest : `EACCES: permission denied, rmdir '…/frontend/coverage/lcov-report'`.

Les conteneurs de dev tournent en root : ce qu'ils écrivent dans le dépôt lui appartient. Depuis la racine du dépôt : `sudo chown -R "$USER": .`, puis relancez. Les conteneurs n'en sont pas gênés.

**`./scripts/dev.sh shell frontend` : `exec: "bash": executable file not found`**
L'image du front n'a que `sh` : `docker compose -f docker-compose.yml -f docker-compose.dev.yml exec frontend sh`.

**Un fichier de migration généré n'est pas modifiable**
Le conteneur `api` de dev tourne en root : le fichier appartient à root. Sous Linux : `sudo chown "$USER": backend/migrations/versions/*.py`.

**`./scripts/dev.sh lint` s'arrête sans message, ou avec le code 137**
Mémoire insuffisante : l'analyse de types (mypy) monte à environ 700 Mo. Donnez au moins 4 Go de mémoire à Docker (réglage de Docker Desktop sur macOS).

**Après un changement de dépendances (`pyproject.toml`, `package.json`), un import échoue**
Les dépendances sont installées dans les images : relancez `./scripts/dev.sh up`, qui reconstruit.

**Tout remettre à zéro**
`./scripts/dev.sh reset` (répondez `oui`) efface la base, Redis et les modèles, puis `./scripts/dev.sh up` repart d'une base neuve. Vos comptes sont perdus : recréez une invitation.

Toujours bloqué ? Ouvrez une issue sur le dépôt avec la commande lancée et le message complet (sans votre fichier `.env`).
