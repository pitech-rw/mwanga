# Référence de configuration

> Public : développeurs et DevOps. Version anglaise : [../../en/developer-guide/configuration.md](../../en/developer-guide/configuration.md)

Mwanga se configure uniquement par variables d'environnement. Le **serveur** les lit à l'exécution. L'**application web** en lit quelques-unes **à la compilation** : elles sont figées dans l'image.

## 1. Chargement de la configuration

### Serveur

Le serveur charge des fichiers selon `NODE_ENV` (par défaut `development`), voir `server/src/load-env.ts` :

| Ordre de priorité | Source | Usage |
|---|---|---|
| 1 (prioritaire) | Variables d'environnement réelles (`environment` Compose, CI, shell) | Surcharges par conteneur |
| 2 | `.env.<NODE_ENV>` (ex. `.env.staging`, `.env.production`) | Valeurs d'un environnement |
| 3 | `.env` | Valeurs par défaut communes à tous les environnements |

- Tous les fichiers `.env*` sauf `.env.example` sont ignorés par git. **Ne jamais versionner de secrets.**
- Les fichiers absents sont ignorés. Un conteneur dont toutes les variables viennent de Compose ne charge aucun fichier.
- Point de départ : `cp server/.env.example server/.env`.

### Sur un hôte déployé

`docker-compose.yml` transmet `.env` puis `.env.${NODE_ENV}` (facultatif) au serveur. Le `.env` de l'hôte **doit** contenir `NODE_ENV=staging` ou `NODE_ENV=production`, sinon `scripts/deploy-remote.sh` refuse de déployer. Le même `.env` est donné au conteneur web, qui redéfinit lui-même `PORT`, `NODE_ENV` et `HOSTNAME`.

### Application web

Les variables `NEXT_PUBLIC_*` sont intégrées au JavaScript à la compilation. Les modifier sur un hôte en marche n'a **aucun effet**. La CI construit une image web par environnement (`<sha>-staging`, `<sha>-production`). Voir la [section 4](#4-variables-de-lapplication-web).

## 2. Les environnements en bref

| | development | staging | production |
|---|---|---|---|
| `NODE_ENV` | absent / `development` | `staging` | `production` |
| Base de données | Conteneur `db` de Compose (`docker-compose-dev.yml`) | Conteneur intégré (`COMPOSE_PROFILES=local-db`) ou externe | PostgreSQL externe (Supabase). `local-db` est refusé par le script de déploiement |
| Stockage des images | `uploads/` local ou R2 (`STAGING_STORAGE_*`) | R2 (`STAGING_STORAGE_*`) | R2 (`STORAGE_*`) obligatoire, sauf `ALLOW_LOCAL_UPLOADS=true` |
| Port serveur | 3005 | 3005 (lié à 127.0.0.1) | 3005 (lié à 127.0.0.1) |
| Port web | 5000 | 3000 (lié à 127.0.0.1) | 3000 (lié à 127.0.0.1) |

## 3. Variables du serveur

Légende : **Obl.** = obligatoire. Sauf indication contraire, le serveur démarre sans les valeurs facultatives et applique la valeur par défaut indiquée.

### 3.1 Base

| Variable | Obl. | Défaut | Description |
|---|---|---|---|
| `NODE_ENV` | `.env` de l'hôte : oui | `development` | Choisit `.env.<NODE_ENV>`, le tag de l'image web et le jeu de variables de stockage. Valeurs : `development`, `staging`, `production`. |
| `PORT` | non | `3005` | Port HTTP. Le serveur écoute sur `0.0.0.0`. |
| `DATABASE_URL` | **oui** | aucun | Chaîne de connexion PostgreSQL (version 15 ou plus). Utilisée par l'application et les migrations. |
| `JWT_SECRET` | **oui** | aucun | Clé de signature des jetons de connexion. Le serveur ne démarre pas sans elle. Utiliser une longue chaîne aléatoire, différente par environnement. La changer déconnecte tout le monde. |
| `JWT_EXPIRES_IN` | non | `8h` | Durée de vie du jeton, au format [`ms`](https://github.com/vercel/ms) (`15m`, `8h`, `7d`). |

**Notes sur `DATABASE_URL`**

- La production utilise Supabase. Prendre le **session pooler** (port `5432`) ou la connexion **directe**, avec `?sslmode=require`.
- **Ne pas utiliser le transaction pooler (port `6543`).** Les migrations exigent une vraie session.
- Avec le conteneur Postgres intégré, l'hôte est `postgres` et non `localhost` : `postgresql://<user>:<password>@postgres:5432/<db>?schema=public`.
- Avec ce conteneur, définir aussi `POSTGRES_USER`, `POSTGRES_PASSWORD` et `POSTGRES_DB` dans `.env`.

**CORS.** L'API accepte actuellement les requêtes de **toute origine** (`origin: true`, avec identifiants). Il n'existe pas de variable de liste blanche. Si nécessaire, restreindre l'accès au niveau du reverse proxy.

### 3.2 Courriel (réinitialisation du mot de passe)

Le serveur choisit le transport dans cet ordre : **SMTP** si `SMTP_HOST`, `SMTP_USER` et `SMTP_PASS` sont tous définis, sinon **Resend** si `RESEND_API_KEY` est défini, sinon **aucun** (aucun courriel envoyé).

| Variable | Obl. | Défaut | Description |
|---|---|---|---|
| `SMTP_HOST` | pour SMTP | aucun | ex. `smtppro.zoho.com` |
| `SMTP_PORT` | non | `465` | |
| `SMTP_SECURE` | non | `true` | Toute valeur autre que `false` active TLS. Mettre `false` pour les ports STARTTLS comme 587. |
| `SMTP_USER` | pour SMTP | aucun | Identifiant. Sert aussi à construire l'expéditeur si `MAIL_FROM` est absent. |
| `SMTP_PASS` | pour SMTP | aucun | Utiliser un mot de passe d'application si le fournisseur impose la 2FA. |
| `MAIL_FROM` | non | `Mwanga <SMTP_USER>` | Expéditeur, `Mwanga <support@mwanga.app>`. |
| `RESEND_API_KEY` | pour Resend | aucun | Transport de secours. |
| `RESEND_FROM_EMAIL` | non | `Mwanga <onboarding@resend.dev>` | Expéditeur avec Resend. En production, utiliser un domaine vérifié. |
| `NEXT_PUBLIC_API_URL` (côté serveur) | **oui en staging/prod** | `http://localhost:5000` | **Comportement actuel :** le serveur construit le lien comme `<NEXT_PUBLIC_API_URL>/reset-password?token=…` (jeton valable 1 heure). |

### 3.3 Stockage des images (Cloudflare R2)

Définir **les quatre** valeurs `*_STORAGE_*` de votre environnement, ou **aucune**. Un jeu partiel empêche le démarrage du serveur.

| Environnement | Variables |
|---|---|
| development, staging | `STAGING_STORAGE_BUCKET`, `STAGING_STORAGE_ID`, `STAGING_STORAGE_SECRET`, `STAGING_STORAGE_PUBLIC_BASE_URL` |
| production | `STORAGE_BUCKET`, `STORAGE_ID`, `STORAGE_SECRET`, `STORAGE_PUBLIC_BASE_URL` |

| Valeur | Format |
|---|---|
| `…_BUCKET` | `https://<compte>.r2.cloudflarestorage.com/<bucket>`. Le nom du bucket doit être le premier segment du chemin. |
| `…_ID` / `…_SECRET` | Identifiant et secret de la clé d'accès R2. |
| `…_PUBLIC_BASE_URL` | URL publique d'où les images sont servies (`https://pub-xxxx.r2.dev` ou un domaine personnalisé). URL absolue. |

Comportement quand le stockage n'est **pas** configuré :

- **Développement/staging :** les images sont stockées sur le disque local, dans `uploads/`.
- **Production :** le serveur **refuse de démarrer**, car les fichiers locaux sont perdus quand le conteneur est remplacé et seul le réplica qui les a enregistrés peut les servir. Pour accepter le disque local sur un seul hôte avec un volume `uploads/` persistant, définir `ALLOW_LOCAL_UPLOADS=true`.

### 3.4 Recharges des agents, commission et reçus

Ces réglages pilotent le parcours de l'agent : l'agent recharge le portefeuille d'un conducteur, un reçu est imprimé, et l'agent gagne une commission.

| Variable | Obl. | Défaut | Description |
|---|---|---|---|
| `TOPUP_MIN` | non | `0.01` | Plus petit montant de recharge. |
| `TOPUP_MAX` | non | `1000000` | Plus grand montant de recharge. |
| `TOPUP_STEP` | non | aucun | Si défini, le montant doit être un multiple de cette valeur (valeur positive validée). |
| `TOPUP_TAX_RATE_BPS` | non | `0` | Taux de taxe en points de base (`1800` = 18 %). La taxe est **incluse** : elle est extraite du crédit du portefeuille (`montant × bps / (10000 + bps)`), non ajoutée. |
| `TOPUP_DISCOUNT_JSON` | non | aucun (pas de code) | Codes de remise, ex. `{"WELCOME":{"amountOff":5}}`. Les codes sont comparés en majuscules. Une remise réduit l'argent payé par le conducteur, pas le crédit du portefeuille, et doit laisser un montant à payer supérieur à 0. **Un JSON mal formé, ou des entrées dont `amountOff` n'est pas positif, sont ignorés sans message.** Vérifier la valeur après modification. |
| `AGENT_COMMISSION_RATE_BPS` | non | `200` | Commission en points de base de l'argent réellement encaissé par l'agent (`200` = 2 %, `0` = désactivée). Entier de 0 à 10000. |
| `AGENT_COMMISSION_MAX` | non | pas de plafond | Plafond de la commission pour **une** recharge, en unités monétaires, 2 décimales au plus, supérieur à 0. Recommandé, car `TOPUP_MAX` autorise de très grosses recharges. |

**Fonctionnement de la commission.** La base est l'argent réellement encaissé par l'agent (après remise éventuelle). Elle est créditée sur le float de l'agent dans la même transaction de grand livre que la recharge, arrondie **à l'inférieur** au centime, puis plafonnée par `AGENT_COMMISSION_MAX`. Un taux ou un plafond invalide **fait échouer la recharge** avec l'erreur `commissionConfigInvalid`, plutôt que de verser une mauvaise commission : une faute de frappe bloque donc toutes les recharges jusqu'à correction.

> 1 point de base (bps) = 0,01 %. `100 bps = 1 %`.

Reçu (ticket texte 58 mm, 32 colonnes) et numérotation :

| Variable | Défaut | Description |
|---|---|---|
| `RECEIPT_MERCHANT_NAME` | `Mwanga` | Nom imprimé en en-tête. |
| `RECEIPT_MERCHANT_TIN` | vide | Numéro d'identification fiscale. |
| `RECEIPT_MERCHANT_ADDRESS` | vide | Adresse. |
| `RECEIPT_SUPPORT_PHONE` | vide | Imprimé en pied de reçu si défini, ex. `+250 788 000 000`. |
| `RECEIPT_PREFIX` | `TU` | Préfixe des numéros de reçu de recharge. |
| `SALE_PREFIX` | `SL` | Préfixe des numéros de vente, ex. `SL-2026-000001`. |
| `RECEIPT_DEFAULT_LOCALE` | `fr` | Langue du reçu si aucune n'est demandée. `fr` ou `en`. |
| `RECEIPT_TIMEZONE` | `Africa/Kigali` | Fuseau horaire IANA des dates sur les reçus. |

> Modifier `RECEIPT_PREFIX` ou `SALE_PREFIX` n'affecte que les numéros émis ensuite. Les documents existants gardent leur numéro.

### 3.5 Échanges de batteries

| Variable | Obl. | Défaut | Description |
|---|---|---|---|
| `SWAP_FULL_BATTERY_FEE` | **oui** | aucun | Prix d'une batterie chargée à 100 %. Doit être supérieur à 0. Absente ou invalide, le calcul des frais échoue avec `swapFullBatteryFeeUnset`. |
| `SWAP_MAX_INCOMING_SOC` | non | `20` | Niveau de charge maximal (%) accepté sur la batterie **rendue**, de 0 à 100. Au-delà, l'attribution d'une batterie est refusée. |
| `SWAP_FEE_VAT_RATE_BPS` | non | `0` | Taux de TVA incluse, en points de base, sur les frais d'échange. Les frais sont répartis entre le revenu `swap_fees` et `tax_payable`. **Absente de `.env.example`.** |

**Formule des frais.** `frais = max(0, valeurSortante − valeurEntrante)`, avec `valeur = SOC % × SWAP_FULL_BATTERY_FEE`. Le portefeuille du conducteur est débité à la fin de l'échange. Exemple avec des frais de 100 : le conducteur rend une batterie à 15 % et en reçoit une à 95 %, les frais sont 95 − 15 = **80**.

### 3.6 Premier administrateur (amorçage)

Sur une base vide, personne ne peut se connecter. Créer le premier utilisateur une seule fois avec `npm run bootstrap:admin`. La commande **refuse de s'exécuter dès qu'un utilisateur existe** : on peut donc la laisser en place sans risque.

| Variable | Obl. | Défaut | Description |
|---|---|---|---|
| `BOOTSTRAP_ADMIN_PASSWORD` | **oui** | aucun | 8 caractères au moins. |
| `BOOTSTRAP_ADMIN_USERNAME` | non | `admin` | |
| `BOOTSTRAP_ADMIN_EMAIL` | non | `admin@mwanga.local` | Enregistré en minuscules. |
| `BOOTSTRAP_ADMIN_FIRST_NAME` | non | `Admin` | |
| `BOOTSTRAP_ADMIN_LAST_NAME` | non | `User` | |
| `BOOTSTRAP_ADMIN_ROLE` | non | `admin` | Doit être un nom de type d'utilisateur valide, sinon la commande s'arrête avec une erreur. |

Retirer `BOOTSTRAP_ADMIN_PASSWORD` de l'environnement après usage.

### 3.7 Variables propres aux conteneurs

| Variable | Défaut | Description |
|---|---|---|
| `RUN_MIGRATIONS` | `true` | Définie par Compose. Le service ponctuel `migrate` la met à `true`, les réplicas de l'API à `false`, afin qu'ils ne se disputent jamais les migrations. |
| `MIGRATION_ATTEMPTS` | `3` | Nombre d'essais si une migration échoue (par exemple si un autre exécuteur a appliqué le plan en premier). |
| `IMAGE_TAG` | aucun (obligatoire) | SHA complet (40 caractères) du commit à déployer. Transmis par `scripts/deploy.sh`. |
| `COMPOSE_PROFILES` | aucun | Mettre `local-db` pour lancer le conteneur Postgres intégré (staging/dev uniquement). |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | aucun | Identifiants du conteneur Postgres intégré. |

## 4. Variables de l'application web

Définies dans `web/.env` en développement local. En CI, elles sont passées comme arguments de build Docker.

| Variable | Obl. | Où la définir en CI | Description |
|---|---|---|---|
| `NEXT_PUBLIC_API_URL` | **oui (le build échoue sans elle)** | Variable de GitHub Environment, une par environnement (`staging`, `production`) | URL publique de l'API. Par défaut en local : `http://localhost:3005`. |
| `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` | **oui (le build échoue sans elle)** | Variable de dépôt (commune à tous les environnements) | Clé Google Maps pour la recherche de lieux et les cartes. La restreindre par référent HTTP dans Google Cloud, car elle est envoyée aux navigateurs. |
| `NEXT_PUBLIC_DEFAULT_PASSWORD` | non | non définie par la CI | Mot de passe prérempli dans les formulaires de création d'utilisateur. Défaut `change-me`. Visible par tous les navigateurs : simple commodité, jamais un secret. |

## 5. Variables et secrets de CI/CD

| Nom | Type | Portée | Utilisé par |
|---|---|---|---|
| `DOCKERHUB_USERNAME` | secret | dépôt | Connexion Docker Hub et espace de noms des images |
| `DOCKERHUB_TOKEN` | secret | dépôt | Connexion Docker Hub |
| `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` | variable | dépôt | build de l'image web |
| `NEXT_PUBLIC_API_URL` | variable | environnements `staging` et `production` | build de l'image web |

Variables du script de déploiement (lancé depuis un poste de développeur, voir `scripts/deploy.sh`) :

| Variable | Obl. | Description |
|---|---|---|
| `DEPLOY_HOST` | oui | Nom d'hôte ou IP du serveur. |
| `DEPLOY_PATH` | oui | Dossier du serveur contenant `docker-compose.yml`, `.env` et `.env.<NODE_ENV>`. |
| `DEPLOY_USER` | non | Utilisateur SSH. |
| `SSH_IDENTITY` | non | Chemin de la clé privée SSH. |
| `IMAGE_TAG` | oui | SHA complet du commit à déployer. |

## 6. Erreurs de démarrage et leur sens

| Message (abrégé) | Cause | Solution |
|---|---|---|
| `Configuration key "JWT_SECRET" does not exist` | `JWT_SECRET` absent | La définir dans le fichier `.env` de l'environnement. |
| `Object storage is partly configured: missing …` | Seules certaines des quatre valeurs de stockage sont définies | Définir les quatre, ou aucune. |
| `Object storage (R2) is not configured. In production…` | `NODE_ENV=production` sans R2 | Définir les `STORAGE_*`, ou `ALLOW_LOCAL_UPLOADS=true` sur un seul hôte avec volume persistant. |
| `… must be an absolute URL, got "…"` | L'URL du bucket ou l'URL publique n'est pas complète | Inclure `https://`. |
| `STORAGE_BUCKET URL must include bucket name as the first path segment` | L'URL ne contient pas le bucket | Utiliser `https://<compte>.r2.cloudflarestorage.com/<bucket>`. |
| `set NODE_ENV (staging or production) in .env` | Le `.env` de l'hôte n'a pas `NODE_ENV` | Ajouter `NODE_ENV=staging` ou `production`. |
| `set IMAGE_TAG to the commit SHA to deploy` | Compose lancé sans `IMAGE_TAG` | Lancer `IMAGE_TAG=<sha> ./scripts/deploy.sh`. |
| `DATABASE_URL points at the postgres container but COMPOSE_PROFILES=local-db is not set` | URL et profil incohérents | Ajouter `COMPOSE_PROFILES=local-db` ou pointer vers la vraie base. |
| `production must use the external database` | `local-db` activé en production | Retirer `local-db` de `COMPOSE_PROFILES`. |
| `Database migrations failed after N attempt(s)` | Erreur de migration ou base injoignable | Vérifier `DATABASE_URL`, le port (5432, pas 6543) et les journaux du service `migrate`. |
| `MARKER_ORIGIN_MISMATCH` (pendant les essais) | Deux exécuteurs ont migré en même temps | Normal : le nouvel essai replanifie et se termine. S'assurer que seul `migrate` exécute les migrations. |
| `Set BOOTSTRAP_ADMIN_PASSWORD (min 8 characters)` | Amorçage sans mot de passe | La définir, puis relancer `npm run bootstrap:admin`. |
| `BOOTSTRAP_ADMIN_ROLE must be one of: …` | Nom de rôle inconnu | Utiliser l'un des noms listés. |

### Erreurs renvoyées par l'API à cause de la configuration

| Code | Signification | Solution |
|---|---|---|
| `commissionConfigInvalid` (avec `setting`) | `AGENT_COMMISSION_RATE_BPS` ou `AGENT_COMMISSION_MAX` est invalide. Toutes les recharges échouent. | Corriger le réglage nommé et redémarrer le serveur. |
| `swapFullBatteryFeeUnset` | `SWAP_FULL_BATTERY_FEE` est absente, non numérique ou non supérieure à 0. | La définir et redémarrer. |
| `swapFeeQuoteInvalid` | Une valeur de SOC est hors de 0 à 100, ou `SWAP_MAX_INCOMING_SOC` est invalide. | Vérifier la saisie de l'opérateur et le réglage. |

La plupart des variables sont lues au démarrage du processus : **redémarrer le serveur après toute modification**. Les réglages de commission et de frais d'échange sont relus à chaque requête, mais il faut redémarrer quand même pour que tous les réplicas soient alignés.

## 7. Liste de contrôle avant déploiement

- [ ] `NODE_ENV` est défini dans le `.env` de l'hôte (`staging` ou `production`).
- [ ] `DATABASE_URL` utilise le session pooler ou la connexion directe avec `sslmode=require` (production).
- [ ] `JWT_SECRET` est long, aléatoire et propre à cet environnement.
- [ ] Base du lien de réinitialisation : `NEXT_PUBLIC_API_URL` dans l'environnement du serveur pointe vers l'URL **web** publique (voir le problème connu en 3.2).
- [ ] Transport courriel configuré (SMTP ou Resend) et un courriel de réinitialisation a été reçu lors d'un test.
- [ ] `STORAGE_*` R2 définies (production) et l'URL publique ouvre une image téléversée.
- [ ] `SWAP_FULL_BATTERY_FEE`, `AGENT_COMMISSION_RATE_BPS`, `AGENT_COMMISSION_MAX` validées avec le métier.
- [ ] Nom, NIF, adresse et téléphone du support renseignés pour les reçus.
- [ ] `NEXT_PUBLIC_API_URL` du GitHub Environment correspondant pointe vers l'API de cet environnement.
- [ ] Premier administrateur créé avec `npm run bootstrap:admin`, puis `BOOTSTRAP_ADMIN_PASSWORD` retirée.

## 8. Hébergement

Le fournisseur d'hébergement actuel est Contabo. Deux serveurs tournent actuellement : un pour le staging et un pour la production. Les applications sont hébergées dans la région UE. Elles s'exécutent sous forme de conteneurs tirés de Docker Hub. Le serveur de staging utilise 3 conteneurs (server, web, postgres), tandis que celui de production en utilise 2 (server, web) et sa base de données est sur Supabase. Voir `infra.md` pour les identifiants et la manière de se connecter à ces serveurs.
