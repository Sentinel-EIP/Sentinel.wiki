# Essayer Sentinel en 10 minutes

Pour voir tourner Sentinel sur votre machine, sans rien coder. Procédure testée sur Linux le 20/12/2026 ; sur macOS, voir les encadrés.

## 1. Installer les prérequis

- **Git**.
- **Docker** avec **Docker Compose v2** (la commande `docker compose`, sans tiret).
  - Linux : [Docker Engine](https://docs.docker.com/engine/install/) et le plugin Compose. Votre utilisateur doit pouvoir lancer `docker` sans `sudo` (groupe `docker`).
  - macOS : [Docker Desktop](https://docs.docker.com/desktop/setup/install/mac-install/) ou [OrbStack](https://orbstack.dev/). Dans les réglages de Docker Desktop, donnez au moins **4 Go** de mémoire.
- **OpenSSL**, pour générer les secrets (présent par défaut sur Linux et macOS).

Vérifiez :

```bash
git --version
docker compose version     # version 2 ou plus récente (par exemple v2.40 ou 5.0)
docker run --rm hello-world
```

## 2. Récupérer le code

```bash
git clone https://github.com/Sentinel-EIP/Sentinel.git
cd Sentinel
git switch dev             # la branche de développement, la plus à jour
```

Vous allez coder sur le projet ? Clonez plutôt en SSH (`git clone git@github.com:Sentinel-EIP/Sentinel.git`) : un clone en `https://` ne permet pas d'envoyer vos branches. Voir « Pouvoir pousser sur GitHub » dans [Installer l'environnement de développement](Installer-l-environnement-de-developpement).

## 3. Créer le fichier de configuration

Le fichier `.env` contient les réglages et les secrets de **votre** installation. Il n'est jamais envoyé sur GitHub. Quatre secrets sont obligatoires ; la commande ci-dessous les tire au hasard :

```bash
cp .env.example .env
for v in POSTGRES_PASSWORD APP_DB_PASSWORD REDIS_PASSWORD API_SECRET_KEY; do
  sed -i.bak "s/^$v=$/$v=$(openssl rand -hex 32)/" .env
done
rm .env.bak
```

> **macOS** : écrivez bien `sed -i.bak` comme ci-dessus. La forme `sed -i "…"` (sans suffixe) des autres docs ne marche que sous Linux.

Vous devez voir les quatre lignes remplies (64 caractères chacune) :

```bash
grep -E "^(POSTGRES_PASSWORD|APP_DB_PASSWORD|REDIS_PASSWORD|API_SECRET_KEY)=" .env | cut -c1-30
```

Les autres variables vides (`SMTP_*`, `SENTRY_DSN`…) sont facultatives : laissez-les vides.

## 4. Démarrer

```bash
./scripts/dev.sh up
```

La première fois, Docker télécharge et construit les images : comptez plusieurs minutes selon votre connexion. Les fois suivantes : moins d'une minute (mesuré : 45 à 60 s). À la fin, le script affiche :

```
  API      http://localhost:8000/docs
  ML       http://localhost:8100/docs
  Front    http://localhost:5173
```

Vérifiez que tout répond :

```bash
curl -s http://localhost:8000/health/ready
# {"status":"ok","checks":{"database":"ok","redis":"ok","ml":"ok"}}
```

`./scripts/dev.sh ps` liste les services : `api`, `db`, `redis`, `ml`, `frontend`, `mailpit` doivent être « healthy », `worker`, `scheduler`, `feed` et `backup` « Up ».

## 5. Créer votre compte

Les comptes se créent **sur invitation**. Créez la vôtre, en administrateur (remplacez l'adresse ; aucun e-mail ne part vraiment, voir plus bas) :

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml \
  exec api python -m app.cli inviter vous@example.com --admin
```

La commande affiche un lien comme `http://localhost:5173/inscription#…`. Ouvrez-le dans votre navigateur, choisissez un mot de passe (12 caractères au moins) : vous êtes connecté.

L'e-mail d'invitation est aussi visible dans **Mailpit**, sur http://localhost:8025 : en développement, tous les e-mails y sont capturés au lieu de partir.

## 6. Explorer

- **L'interface** (http://localhost:5173) : connexion, inscription et état des services. Le tableau de bord est en construction.
- **L'API** (http://localhost:8000/docs) : la documentation interactive. Pour appeler les routes protégées, ouvrez `POST /auth/login`, cliquez **Try it out**, entrez votre e-mail et votre mot de passe, **Execute** : le navigateur garde la session, les autres routes marchent ensuite. À essayer :
  - `GET /market/assets` : les actifs suivis et leur dernier prix ;
  - `GET /market/candles` (par exemple `symbol=BTCUSDC`, `timeframe=1h`) : les bougies ; elles arrivent dans la minute qui suit le démarrage ;
  - `POST /analysis/volatility` avec `{"symbol": "BTCUSDC", "timeframe": "1h"}` : l'analyse de volatilité ;
  - `GET /risk/summary` (avec `symbol=BTCUSDC`) et `GET /alerts` : la synthèse de risque.

  Les symboles suivis sont `BTCUSDC`, `ETHUSDC` et `SOLUSDC` (`GET /market/symbols` les liste). Un autre symbole, comme `BTCEUR`, répond « Aucune bougie ».
- **Les prix en direct** passent par un WebSocket (`ws://localhost:8000/ws/prices`) : le client envoie `{"type": "subscribe", "symbols": ["BTCUSDC"]}` puis reçoit un prix par seconde au plus. Rien n'arrive tant qu'on ne s'est pas abonné.

## 7. Arrêter, puis tout effacer

```bash
./scripts/dev.sh down      # arrête ; vos comptes et vos données restent
./scripts/dev.sh up        # redémarre avec les mêmes données
./scripts/dev.sh reset     # efface TOUT (base, Redis, modèles) : répondez « oui »
```

Pour libérer aussi l'espace disque des images : `docker image prune -a` (supprime toutes les images inutilisées de votre machine, pas seulement celles de Sentinel).

Un problème ? Voir [Problèmes fréquents](Problemes-frequents).
