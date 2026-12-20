# Sentinel : lancer le projet

Sentinel est un outil d'aide à la décision pour traders particuliers : tableau de bord avec indicateurs, assistant qui évalue une position avant qu'elle soit prise, et limites réglées par le trader. Sentinel ne passe jamais d'ordre seul.

Ce wiki explique comment lancer le projet sur votre machine. Choisissez votre page :

| Vous êtes… | Lisez |
|---|---|
| Curieux, client, évaluateur : vous voulez **voir tourner** Sentinel | [Essayer Sentinel en 10 minutes](Essayer-Sentinel-en-10-minutes) |
| Nouveau développeur : vous allez **coder** sur le projet | [Installer l'environnement de développement](Installer-l-environnement-de-developpement) |
| Quelque chose ne marche pas | [Problèmes fréquents](Problemes-frequents) |

## Ce qu'il faut savoir avant de commencer

- Tout tourne dans **Docker** : vous n'installez ni Python, ni Node, ni PostgreSQL sur votre machine.
- Systèmes : **Linux** (procédure testée de bout en bout le 20/12/2026 sur Fedora 43, avec un vrai navigateur, puis sur un second poste sous Fedora 41, jusqu'à l'essai d'envoi d'une branche) et **macOS** (Intel ou Apple Silicon ; images et dépendances vérifiées pour ARM64, procédure complète **non testée sur un Mac**). Windows : passez par WSL2 avec Docker Desktop, et clonez le dépôt dans le système de fichiers de WSL (non testé).
- Ressources : environ **1 Go de mémoire** pour la pile au repos (mesuré : 850 Mo), **4 Go** conseillés pour Docker (l'analyse de types monte à 700 Mo pendant `lint`), et environ **3 Go de disque** pour les images.
- Les prix viennent de l'API publique de Binance (BTC, ETH et SOL, cotés en USDC : `BTCUSDC`, `ETHUSDC`, `SOLUSDC`) : il faut un accès Internet. Aucune donnée de marché n'est stockée dans le dépôt.
- Tout reste sur votre machine : les ports ne sont ouverts que sur `127.0.0.1`.

## État du projet (décembre 2026)

Sentinel est en développement, avant une bêta prévue en mars 2027. Aujourd'hui, l'**API** est la partie la plus avancée : comptes sur invitation, prix en direct, bougies, analyse de volatilité, synthèse de risque. L'**interface web** est en construction : elle permet de créer son compte, se connecter et voir l'état des services. Pour explorer le reste, utilisez la documentation interactive de l'API (expliqué dans [Essayer Sentinel en 10 minutes](Essayer-Sentinel-en-10-minutes)).

## Pour aller plus loin

- [README](https://github.com/Sentinel-EIP/Sentinel/blob/dev/README.md) : présentation du projet et liste des routes.
- [CONTRIBUTING](https://github.com/Sentinel-EIP/Sentinel/blob/dev/CONTRIBUTING.md) : branches, commits, pull requests, règles produit.
