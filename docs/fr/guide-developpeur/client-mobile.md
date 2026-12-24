# Construire le client mobile

> Public : développeurs qui construisent une application mobile (le dépôt contient un squelette Expo inachevé dans `misc/mwanga-mobile`). Version anglaise : [../../en/developer-guide/mobile-client.md](../../en/developer-guide/mobile-client.md)

Cette page liste les appels d'API dont une application mobile a besoin pour ses tâches : connexion, échange (opérateur d'échange), recharge d'un client (agent), émission d'une carte, signalement d'un incident de batterie, et vues du conducteur. Elle est écrite à partir du code du serveur. Les formes des requêtes et réponses sont résumées ; les schémas complets sont dans la documentation interactive sur **`/api/docs`** (JSON : `/api/docs-json`).

Pages liées : [Échanges de batteries](../guide-utilisateur/fonctionnalites/echanges-de-batteries.md), [Agents et recharges](../guide-utilisateur/fonctionnalites/agents-et-recharges.md), [Utilisateurs, rôles et accès](../guide-utilisateur/fonctionnalites/utilisateurs-et-roles.md), [Catalogue d'erreurs](../reference/catalogue-erreurs.md), [Configuration](configuration.md).

## 1. État du dépôt

`misc/mwanga-mobile` ne contient qu'un écran d'accueil (Expo SDK 57, Expo Router, React Native 0.86). Rien de ce qui suit n'y est implémenté. Tout ce qui suit décrit ce que le **serveur gère déjà**, pas ce que fait l'application.

## 2. Conventions

| Sujet | Règle |
|---|---|
| URL de base | L'hôte de l'API. Par défaut en local : `http://localhost:3005` (`PORT`, 3005 par défaut). **Aucun préfixe `/api`** : les routes sont `/auth/login`, `/swaps/assign`, … Le préfixe `api/docs` ne concerne que la documentation. |
| Authentification | `Authorization: Bearer <accessToken>`. Les jetons durent 8 heures par défaut (`JWT_EXPIRES_IN`). **Pas de point de rafraîchissement** : sur 401, reconnectez-vous. |
| Format | JSON, sauf les envois de photos (multipart). |
| Validation | Les champs inconnus sont **rejetés** (`forbidNonWhitelisted`) et validés un par un (première erreur seulement). N'envoyez que les champs documentés. |
| Erreurs | `{ "statusCode", "code", "params", "message", "errors" }`. **Raisonnez sur `code`**, jamais sur `message`. Liste complète dans le [catalogue d'erreurs](../reference/catalogue-erreurs.md). |
| Traduction | Le serveur ne traduit pas. L'application web associe `code` à un texte français ou anglais (`web/messages/sections/errors-server-*.ts`) ; une application mobile a besoin de sa propre table, ou peut réutiliser ces fichiers. |
| Pagination | Facultative sur certaines listes : paramètres `limit` et `cursor` ; le curseur suivant est dans l'en-tête de réponse `X-Next-Cursor`. |
| CORS | Ouvert à toute origine. Sans effet sur une application native. |
| Argent | Montants décimaux à 2 chiffres au plus dans l'API (`amount: 12.50`). |
| Heure | Chaînes ISO 8601, UTC. |

## 3. Types d'utilisateurs servis par l'application mobile

| Type | Tâche mobile |
|---|---|
| `swapper` | Effectuer les échanges à la station affectée ; signaler des incidents de batterie. |
| `agent` | Trouver un client, recharger son portefeuille, imprimer des reçus, voir la commission. |
| `rider` | Voir ses échanges et son portefeuille. |
| `owner` | Voir son portefeuille de flotte, ses motos et ses conducteurs. |

Après la connexion, lisez `user.type` et `user.permissions` et n'affichez que les écrans utilisables. Le serveur applique les mêmes règles (une permission manquante donne 403).

## 4. Connexion

| Appel | Notes |
|---|---|
| `POST /auth/login` `{ identifier, password }` | `identifier` est l'identifiant **ou** l'e-mail (255 caractères max.) ; mot de passe 8 à 128. Public. Renvoie `{ accessToken, tokenType: "Bearer", user }`. Mauvais identifiants, compte désactivé ou effacé : tous renvoient 401 `auth.invalidCredentials`. |
| `GET /auth/me` | Utilisateur courant avec `permissions`. Ajoutez `?view=full` pour le profil complet. À appeler au démarrage pour vérifier le jeton. |
| `PATCH /auth/me` | Modifier son profil. Changer le mot de passe exige `currentPassword`. |
| `POST /auth/signup` | Inscription libre publique. Crée un compte **conducteur** et connecte. Le conducteur doit ensuite être enregistré par le bureau. |
| `POST /auth/forgot-password` `{ email }`, `POST /auth/reset-password` | Répond toujours le même message : l'existence de l'e-mail n'est pas révélée. Le lien ouvre l'application **web**. |
| `POST /auth/erasure-request` (et `/confirm`, `GET`) | Effacement du compte depuis l'application, souvent exigé par les boutiques d'applications. Voir [Utilisateurs et rôles](../guide-utilisateur/fonctionnalites/utilisateurs-et-roles.md#7-effacement-dun-compte-droit-à-loubli). |

Le jeton contient `sub` (id utilisateur), `type`, `roleId`, `stationId` (opérateurs d'échange) et `adminBypass`. Traitez-le comme opaque ; utilisez `/auth/me`.

## 5. Opérateur d'échange : effectuer un échange

Un opérateur d'échange doit avoir une **station affectée** (`user.stationId`). Sans elle, les appels d'échange renvoient 403 « Only a swapper assigned to a station may start a swap ».

```
1  POST /swaps/nfc-tap                       passer la carte -> conducteur, moto, pack monté, carte
2  GET  /batteries/serial/:serial            (facultatif) confirmer le pack de la moto par code-barres
3  GET  /stations/:stationId/available-batteries   choisir le pack sortant
4  POST /swaps/assign                        réserver le pack (frais provisoires)
5  POST /swaps/:id/battery-percentage        photo + charge sortante (frais définitifs)
6  POST /swaps/:id/complete/completed        prélever les frais (ou failed / cancelled)
```

1. **Passage NFC.** `POST /swaps/nfc-tap` avec `{ "nfcToken": "<jeton lu sur la carte>" }`. Renvoie le pack monté sur la moto du conducteur (id, `serialNumber`, `status`, `soc`, …), avec `rider` (id, nom, portefeuille), `bike` (id, plaque, propriétaire) et `card` (`id`, `serialNumber`, `type`, `status`, `expiresAt`). Conservez `rider.id`, `bike.id`, `card.id` et le `serialNumber` du pack pour l'étape 4. Erreurs : 404 « No NFC card found for this token », `swaps.cardInactive`, `swaps.cardExpired`, `swaps.cardUnassigned`.
2. **Packs en rayon.** `GET /stations/:stationId/available-batteries` (utilisez le `stationId` de l'opérateur d'échange). Chaque pack a `id`, `serialNumber`, `soc`, `soh`, `voltage`, `cycleCount`. Affichez-les et laissez l'opérateur en scanner ou choisir un. Le `soc` est seulement indicatif.
3. **Attribution.** `POST /swaps/assign` avec :

| Champ | Valeur |
|---|---|
| `userId` | id du conducteur du passage NFC |
| `stationId` | la station de l'opérateur d'échange |
| `bikeId` | id de la moto du passage NFC |
| `cardId` | `card.id` du passage NFC |
| `incomingBatterySerialNumber` | série du pack sur la moto (doit correspondre au pack actuel de la moto) |
| `outgoingBatterySerialNumber` | série du pack choisi en rayon |
| `incomingSoc` | entier 0–100 **lu par l'opérateur** sur l'afficheur de la moto, pas sur la batterie. Au plus `SWAP_MAX_INCOMING_SOC` (20 par défaut) |
| `idempotencyKey` | recommandé : un UUID, 64 caractères max. |
| `notes` | facultatif, 500 caractères max. |

   N'envoyez **pas** `swapperId` (réservé aux admins). La réponse contient `assignment` et `swap` (id, statut `assigned`, frais provisoires). Conservez `swap.id`.
4. **Photo et charge sortante.** `POST /swaps/:id/battery-percentage` en **multipart/form-data** avec `file` (image, 5 Mo max. ; JPEG, PNG, WebP ou GIF) et `outgoingSoc` (entier 0–100, lu sur l'afficheur du nouveau pack, visible sur la photo). Renvoie le `swap` avec les **frais définitifs** et un `feeQuote` (`fullBatteryFee`, `incomingValue`, `outgoingValue`, `fee`, `feeFinalized`, `currency`). Montrez les frais au conducteur avant de terminer.
5. **Terminer.** `POST /swaps/:id/complete/completed` débite le portefeuille du conducteur (ou du propriétaire) et déplace les packs. Utilisez `failed` ou `cancelled` pour abandonner : le pack réservé retourne en rayon et rien n'est prélevé. Le corps est vide pour un opérateur d'échange ; seul un admin peut envoyer `swapperId`.

Statuts : `initiated` → `assigned` → `completed`, ou `failed` / `cancelled` ; `reversed` après un remboursement.

### 5.1 Rendre les appels rejouables
- **Attribution** avec `idempotencyKey` : si la requête expire, renvoyez-la avec la **même** clé et vous recevez l'échange d'origine au lieu de `swaps.swapAlreadyInProgress`. Réutiliser une clé avec d'autres valeurs renvoie 409. La clé est propre à l'utilisateur connecté.
- **Étape photo :** renvoyer avec le **même** `outgoingSoc` renvoie le résultat enregistré ; une autre valeur est refusée avec `swaps.feeLocked` (les admins peuvent refaire).
- **Terminer :** répéter la même action renvoie l'échange inchangé et ne prélève jamais deux fois.
- Enregistrez `swap.id` localement dès que l'étape 4 répond, pour reprendre à l'étape 5 ou 6 après un plantage ou une coupure.

### 5.2 Erreurs à prévoir
Les codes `swaps.*` n'ont **aucun texte traduit** aujourd'hui (voir le catalogue) : l'application mobile doit fournir ses propres messages. Courants : `ledger.insufficientWalletBalance` (le portefeuille ne peut pas payer les frais), `swaps.cardInactive`, `swaps.cardExpired`, `swaps.incomingSerialMismatch`, `swaps.incomingSerialRequired`, `swaps.swapAlreadyInProgress`, `swaps.feeLocked`, `swaps.invalidTransition`. Affichez au conducteur un message clair « rechargez votre portefeuille » sur `ledger.insufficientWalletBalance`.

### 5.3 Consulter les échanges
`GET /swaps` (paginé, restreint : un opérateur d'échange voit les échanges de sa station, un conducteur les siens) et `GET /swaps/:id`.

## 6. Agent : recharger un client

```
1  GET  /agents/top-up-targets?q=        chercher par téléphone ou nom  (ou)
   POST /agents/top-up-targets/nfc       trouver par jeton de carte
2  POST /agents/top-ups                  effectuer la recharge
3  GET  /agents/me/receipts/:receiptNumber    reçu (pas compté comme réimpression)
```

1. **Trouver le client.** `GET /agents/top-up-targets?q=<2 à 120 caractères>` renvoie jusqu'à 20 résultats : `kind` (`rider` ou `owner`), `name`, `walletId`, `currency`, `phoneHint` (3 derniers chiffres). Ou `POST /agents/top-up-targets/nfc` avec `{ "nfcToken": "…" }` (le POST garde le jeton hors des URL et des journaux) pour un seul résultat. Vérifiez que la `currency` de la cible est celle du float de l'agent.
2. **Recharger.** `POST /agents/top-ups` avec `walletId` (étape 1), `amount` (2 décimales max., au moins 0,01 et dans le minimum, maximum et pas configurés), et facultativement `discountCode` (40 max.), `note` (500 max.), `locale` (`fr` ou `en`, pour le reçu) et **`idempotencyKey`** (64 max.). Renvoie `{ transaction, receipt, commission }`. `commission` vaut `null` si la commission est désactivée.
3. **Reçu.** `receipt` contient le contenu imprimable du reçu 58 mm avec le numéro `TU-AAAA-NNNNNN`. Pour le réafficher : `GET /agents/me/receipts/:receiptNumber`. `GET /agents/receipts/:receiptNumber` compte comme une **réimpression** : à utiliser uniquement quand l'utilisateur appuie sur Imprimer à nouveau.

Autres appels d'agent : `GET /agents/me/receipts` (ses reçus), `GET /agents/me/transactions` (écritures `agent_topup` et `agent_commission`), `GET /agents/me/commissions?from&to` (rapport de commission), `GET /wallets` (son propre portefeuille float et son solde).

**Envoyez toujours un `idempotencyKey` pour une recharge** (un UUID neuf par tentative, réutilisé en cas de nouvel essai). Sans lui, un nouvel essai après expiration peut débiter deux fois. Avec lui, il renvoie le résultat d'origine. Réutiliser la clé pour une autre recharge renvoie 409. Les règles de montant et le flux d'argent sont dans [Agents et recharges](../guide-utilisateur/fonctionnalites/agents-et-recharges.md).

## 7. Émettre une carte NFC (bureau ou agent)
Exige `cards:write` (office, responsable, agent, admin). Le formulaire web est désactivé avec « Issue NFC cards using the app » : c'est donc une tâche mobile.

1. Lisez l'UID de la carte avec le lecteur NFC du téléphone. Utilisez-le comme `token` (6 à 200 caractères ; le serveur le compare exactement : lisez-le toujours de la même façon, par exemple en hexadécimal majuscule).
2. `POST /cards` avec `token`, `serialNumber` (3 à 120), `type` (2 à 30), `expiresAt` facultatif (ISO, dans le futur) et `userId` facultatif (un compte conducteur ou propriétaire **actif**).
3. Assignez plus tard avec `PATCH /cards/:id` `{ "userId": … }` ; `POST /cards/:id/unlink`, `/block`, `/unblock` au besoin.

Erreurs : `cards.duplicateCard` (jeton ou série existant), `cards.expiryInPast`, `users.inactiveAccount`. Utilisez le même format de jeton pour les passages dans les flux d'échange et de recharge.

## 8. Opérateur d'échange : signaler un incident de batterie
1. Photo facultative : `POST /uploads/incident-photo` (multipart `file`, exige `incidents:write`). Conservez l'URL renvoyée.
2. `POST /incidents` avec `batteryId`, `description` (2 à 4000), `image` facultatif (l'URL) et `swapTransactionId` facultatif (un échange de la même station).
3. Suivi : `GET /incidents/:id` (avec ses messages), `POST /incidents/:id/messages` `{ "body": … }` pour répondre quand le statut est `awaiting_swapper`.

Voir [Stations, entrepôts, cartes, infractions et incidents](../guide-utilisateur/fonctionnalites/reseau-et-conformite.md#6-incidents-de-batterie) pour le cycle de vie. Infractions : `POST /violations` (photo multipart via `POST /uploads/violation-photo`).

## 9. Vues du conducteur et du propriétaire
- Conducteur : `GET /wallets` (son portefeuille ; `GET /wallets/:id/transactions` pour l'historique), `GET /swaps`, `GET /stations`.
- Propriétaire : `GET /wallets` (portefeuille de flotte), `GET /bikes`, `GET /users` (conducteurs de la flotte), `GET /sales`.
- Photo de profil : `POST /uploads/profile-photo` (tout utilisateur connecté), puis `PATCH /auth/me` avec `image`.

Les listes sont restreintes par rôle côté serveur ; il n'y a pas à filtrer.

## 10. Conseils pratiques
- **Hors ligne :** toute action d'argent ou de stock exige le serveur. Ne mettez rien en file silencieusement. Sur un réseau instable, gardez la clé d'idempotence et le `swap.id` pour réessayer sans risque.
- **Photos :** compressez pour rester sous 5 Mo. Seuls JPEG, PNG, WebP et GIF sont acceptés.
- **Horloge et fuseau :** le serveur utilise UTC. Formatez les dates sur l'appareil.
- **Reçus :** la mise en page 58 mm est produite par le serveur ; l'application ne fait que l'imprimer. Une nouvelle impression enregistre un duplicata.
- **Jetons :** stockez-les dans un stockage sécurisé. Sur 401, effacez le jeton et revenez à la connexion.
- **Permissions :** masquez les écrans selon `user.permissions`, mais gérez quand même le 403.
- **Langues :** le web gère l'anglais et le français ; gardez les textes mobiles dans les deux.

## 11. Limites connues
- Pas de jeton de rafraîchissement ni de point de notification push.
- Pas de point pour retrouver une carte par jeton en simple lecture, en dehors du passage NFC d'échange et de la recherche de cible d'agent.
- Les codes d'erreur `swaps.*` n'ont pas de traduction ; l'application doit fournir les siennes.
- Pas de versionnage d'API : les routes n'ont pas de `/v1`.
- La charge entrante (`incomingSoc`) et sortante (`outgoingSoc`) sont **saisies par l'opérateur**, pas lues sur la batterie : l'application doit rendre ces champs difficiles à mal saisir.

## 12. TODO(owner)
- TODO(owner) : boutiques cibles et versions minimales d'OS.
- TODO(owner) : type de carte NFC et format de jeton utilisés sur le terrain (UID, texte NDEF, …) pour que l'application et le web concordent.
- TODO(owner) : modèle d'imprimante 58 mm et connexion de l'application.
- TODO(owner) : URL de base du staging et de la production pour les builds de l'application.
