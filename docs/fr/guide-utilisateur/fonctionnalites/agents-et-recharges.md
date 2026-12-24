# Agents et recharges des conducteurs

> Public : utilisateurs (agents, personnel de bureau) et développeurs. Version anglaise : [../../../en/user-guide/features/agents-and-topups.md](../../../en/user-guide/features/agents-and-topups.md)

## 1. Présentation

Un **agent** est un utilisateur de terrain qui détient un **float** : un portefeuille de monnaie prépayé. Quand un conducteur (ou un propriétaire de flotte) paie en espèces, l'agent **recharge** son portefeuille depuis le float. Le système :

1. enregistre le mouvement d'argent dans le grand livre (float de l'agent → portefeuille du conducteur/propriétaire),
2. émet un **reçu** numéroté (ticket texte 58 mm, en français par défaut ou en anglais),
3. crédite l'agent d'une **commission** sur l'argent encaissé.

Le conducteur dépense ensuite son solde pour les échanges de batteries, et éventuellement pour des achats s'il est aussi propriétaire.

**Les paramètres de cette fonctionnalité** (montants min/max, taxe, codes de remise, taux et plafond de commission, texte du reçu) sont décrits dans la [configuration](../../guide-developpeur/configuration.md#34-recharges-des-agents-commission-et-reçus) : `AGENT_COMMISSION_RATE_BPS, AGENT_COMMISSION_MAX, TOPUP_MIN, TOPUP_MAX, TOPUP_STEP, TOPUP_TAX_RATE_BPS`.

## 2. Qui peut faire quoi

| Action | Permission | Rôles qui l'ont par défaut |
|---|---|---|
| Recharger un portefeuille, chercher une cible, voir/réimprimer ses reçus, voir sa commission | `wallets:agent-topup` | `agent` |
| Lister/voir les agents | `agents:read` | `agent` (ne voit que son propre profil), et les rôles de bureau |
| Créer/modifier des agents | `agents:write` | `office`, `office_manager` |
| Désactiver un agent | `agents:delete` | `office_manager` |
| Ajouter de l'argent au float d'un agent | `wallets:credit` | `office_manager` |
| Lister/voir tous les reçus | `receipts:read` | `office`, `office_manager` |
| Voir ses propres écritures du grand livre | `wallets:read` | `agent` |

Les rôles et permissions se gèrent dans l'application web et sont synchronisés au démarrage du serveur. `admin` contourne toutes les vérifications.

## 3. Mode d'emploi

### 3.1 Mettre en place un nouvel agent

1. **Créer le compte utilisateur** de type **agent** (section Utilisateurs).
2. **Créer le profil agent** en liant cet utilisateur (dans la section Agents). À ce stade, l'utilisateur doit avoir un numéro de téléphone et une pièce d'identité nationale ; s'il en manque un, aller dans l'onglet profil pour l'ajouter. Le système crée le **portefeuille float** de l'agent avec un solde nul. Le nom, le courriel et le téléphone sont copiés du compte utilisateur. La devise du portefeuille est la devise par défaut du système, qui est **USD** dans le code actuel.
3. **Alimenter le float** : créditer le portefeuille de l'agent à partir d'un paiement vérifié de la société. Il faut le compte société, le mode de financement (`bank_transfer`, `mobile_money` ou `cash`), une référence de preuve de paiement (identifiant de transaction bancaire/mobile, ou numéro de reçu pour les espèces) et le téléphone du payeur pour le mobile money.
4. L'agent peut alors se connecter et recharger.

### 3.1.1 Demande et approbation du float

1. Un compte agent vérifié envoie de l'argent sur l'un des comptes bancaires communiqués au préalable, puis transmet le reçu à un responsable de bureau.
2. Une fois les fonds confirmés, le responsable de bureau peut lancer le transfert vers le portefeuille de l'agent.
3. Pour l'instant, aucune limite quotidienne ni heure limite n'est appliquée aux agents.

### 3.2 Recharger un conducteur ou un propriétaire (agent)

1. **Trouver le client** par :
   - **Recherche** : au moins 2 caractères. Correspond à un numéro de téléphone exact, ou aux mots d'un nom (`doe jo` trouve *John Doe*). Renvoie 20 résultats au plus, les téléphones exacts d'abord. Chaque résultat montre le nom, l'identifiant du portefeuille, la devise et les **3 derniers chiffres** du téléphone pour distinguer les homonymes.
   - **Carte NFC** : le jeton de la carte renvoie directement le portefeuille du titulaire. La carte doit être active, non expirée, et attribuée à un conducteur ou propriétaire actif.
2. **Saisir le montant** et, facultativement, un **code de remise**, une note et la langue du reçu (`fr` ou `en`). Le montant a 2 décimales au plus et respecte le minimum, le maximum et le pas configurés.
3. **Confirmer.** L'agent remet un reçu et le solde du conducteur est mis à jour immédiatement.
4. **Encaisser le bon montant.** L'argent à encaisser est le montant **moins la remise éventuelle**. Le float de l'agent est débité de ce montant encaissé, et le portefeuille du conducteur est crédité du montant **complet**.
5. Le portefeuille de l'agent est crédité d'une commission sur la transaction, selon la valeur de `AGENT_COMMISSION_RATE_BPS`.

**Exemple chiffré** (commission 2 %, sans taxe) :

| Élément | Valeur |
|---|---|
| Montant demandé (crédit du portefeuille) | 10 000 |
| Code `WELCOME` (5 de remise dans cet exemple) | −5 |
| **Argent encaissé par l'agent** | **9 995** |
| Float de l'agent débité | 9 995 |
| Portefeuille du conducteur crédité | 10 000 |
| Charge promotionnelle de la société (absorbe la remise) | 5 |
| Commission de l'agent (2 % de 9 995, arrondie à l'inférieur) | 199,90 |

La commission porte sur l'argent réellement encaissé, jamais sur la remise financée par la société. Si le taux vaut `0`, aucune commission n'est enregistrée. Si un plafond est défini, la commission ne le dépasse jamais.

Si un taux de taxe est configuré, il est **inclus** dans le montant (il n'est pas ajouté) et figure sur le reçu.

### 3.3 Pour les développeurs : éviter les doubles recharges (clé d'idempotence)

Envoyer un `idempotencyKey` (64 caractères au plus, unique pour chaque recharge voulue) avec chaque requête. Si la connexion coupe et que l'application réessaie avec la **même clé**, le système renvoie le résultat d'origine au lieu de débiter deux fois. Les clés sont propres à chaque agent.

**Note** : réutiliser une clé pour un **autre** portefeuille ou montant est refusé par un conflit (HTTP 409). `TODO(owner): confirmer si l'application mobile/web envoie toujours une clé, et si les agents peuvent la voir.`

### 3.4 Reçus

Un agent ne peut ouvrir que **ses propres** reçus. Les admins peuvent réimprimer n'importe quel reçu. Les numéros ressemblent à `TU-2026-000123` (préfixe, année, séquence). Le reçu est un **instantané** : il garde les valeurs et la langue du moment de l'émission, même si les réglages changent ensuite. La liste du bureau renvoie les 500 reçus les plus récents de la période choisie et indique si elle a été tronquée.

| Besoin | Comment | Compté comme réimpression ? |
|---|---|---|
| Voir un reçu que j'ai émis | `GET /agents/me/receipts/{receiptNumber}` | Non |
| Lister mes reçus | `GET /agents/me/receipts` | sans objet |
| Réimprimer un reçu (copie papier) | `GET /agents/receipts/{receiptNumber}` | **Oui** : le compteur augmente et le ticket est marqué comme réimpression |
| Parcourir tous les reçus (bureau) | `GET /receipts`, `GET /receipts/{receiptNumber}` | sans objet |

### 3.5 Mes transactions et ma commission (agent)

- **Mes transactions** : dans votre compte, l'onglet transactions liste les écritures du grand livre pour les recharges effectuées et la commission reçue, les plus récentes d'abord.
- **Mes commissions** : dans votre compte, l'onglet commissions affiche les totaux de la période (nombre de recharges, argent encaissé, commission) et une ligne par recharge (500 plus récentes, avec l'indicateur `truncated` s'il y en a plus). Chaque ligne indique le taux appliqué à l'époque. Le `rateBps` global est le taux d'aujourd'hui.

### 3.6 Modifier ou désactiver un agent (bureau / admin)

- **Modifier** : l'action de ligne « modifier » permet de changer le nom, le courriel, le téléphone, le statut ou l'utilisateur lié.
- **Désactiver** (`DELETE /agents/{id}`) : cela n'**efface** rien. L'agent passe à `inactive`, ce qui conserve reçus et historique du float. C'est refusé tant que le solde du float n'est pas nul : vider d'abord le float. `TODO(owner): décrire comment le float restant est restitué ou réglé avec la société.`
- Un agent **inactif** ne peut plus recharger.

Dans les listes, un agent ne voit que son propre profil. Les profils des autres renvoient « introuvable » ou « interdit ».

## 4. Erreurs et leur signification

Les erreurs sont renvoyées en JSON : `{ "statusCode": 400, "code": "receipts.amountBelowMin", "params": { "min": 1 } }`. Le `code` est stable. L'application web affiche un message traduit à partir de lui.

### 4.1 Recharge

| Code | Message affiché | Quand | Que faire |
|---|---|---|---|
| `receipts.amountPositive` | Le montant doit être supérieur à zéro | Montant nul, négatif ou non numérique | Saisir un montant positif. |
| `receipts.amountBelowMin` | Le montant doit être au moins {min} | Inférieur à `TOPUP_MIN` | Augmenter le montant. |
| `receipts.amountAboveMax` | Le montant doit être au plus {max} | Supérieur à `TOPUP_MAX` | Réduire le montant ou fractionner selon la politique. |
| `receipts.amountStepInvalid` | Le montant doit être un multiple de {step} | Pas un multiple de `TOPUP_STEP` | Arrondir au pas. |
| `receipts.discountInvalid` | Le code de réduction « {code} » n'est pas valide | Code inconnu | Vérifier le code ; il n'est pas sensible à la casse. |
| `receipts.walletCreditZero` | Le crédit du portefeuille doit être supérieur à zéro | La remise ne laisse rien à encaisser | Remise plus faible ou montant plus grand. |
| `receipts.riderWalletRequired` | Les recharges ne peuvent aller qu'à un portefeuille conducteur ou propriétaire | Le portefeuille cible n'est pas celui d'un conducteur/propriétaire | Refaire la recherche et choisir un client dans les résultats. |
| `receipts.invalidLocale` | Langue de reçu non prise en charge | Langue autre que `fr`/`en` | Utiliser `fr` ou `en`. |
| `receipts.commissionConfigInvalid` | Le paramètre de commission agent {setting} n'est pas valide… | Réglage de commission du serveur erroné | Prévenir un administrateur. **Toutes les recharges échouent** tant que ce n'est pas corrigé. Voir la configuration. |
| `ledger.insufficientWalletBalance` | Solde portefeuille insuffisant | Le float de l'agent est inférieur à l'argent à encaisser | Demander au bureau de créditer le float. |
| `ledger.agentInactive` | Le compte agent n'est pas actif | Profil agent `inactive` | Contacter le bureau. |
| `ledger.topUpTargetInactive` | Le compte du titulaire du portefeuille n'est pas actif | Compte conducteur/propriétaire désactivé | Le réactiver au bureau, ou refuser. |
| `ledger.agentTargetCurrencyMismatch` | Les devises flottant et cible doivent correspondre | Devises différentes | Contacter un administrateur. |
| `ledger.agentFloatWrongUser` | Le flottant agent n'appartient pas à l'utilisateur actif | Portefeuille et agent incohérents | Contacter un administrateur. |
| `ledger.sourceNotAgentFloat` | Le portefeuille source n'est pas un flottant agent | Mauvais portefeuille source | Contacter un administrateur. |
| `ledger.topUpTargetRiderOrOwner` | La cible doit être un portefeuille conducteur ou propriétaire | La cible est un portefeuille d'agent ou de société | Choisir un conducteur ou un propriétaire. |
| `ledger.topUpPositive`, `ledger.agentTopUpInvalid` | Le montant du rechargement doit être positif / écritures invalides | Montant ou remise incohérents | Vérifier le montant et la remise. |
| `agents.floatWalletMissing` | Le portefeuille flottant agent n'est pas configuré | L'utilisateur connecté n'a pas de profil ou de portefeuille agent | Le bureau doit créer le profil agent. |
| HTTP 409 | Idempotency key was already used for a different top-up | Même clé, autre portefeuille ou montant | Utiliser une nouvelle clé pour une nouvelle recharge. |
| HTTP 404 | Wallet {id} not found | Le portefeuille n'existe pas | Refaire la recherche. |

### 4.2 Trouver un client

| Code / statut | Message | Signification | Que faire |
|---|---|---|---|
| `agents.searchTooShort` | Saisissez au moins 2 caractères | Requête de moins de 2 caractères | Saisir davantage. |
| 404 | No NFC card found for this token | Carte inconnue | Vérifier la carte ou utiliser la recherche. |
| 404 | No rider or owner holds this card | Carte non attribuée à un conducteur/propriétaire, ou titulaire effacé | Utiliser la recherche. |
| `swaps.cardInactive` | *(aucun, message générique)* | Carte bloquée : statut différent de `active` | Le bureau doit la débloquer. |
| `swaps.cardExpired` | *(aucun, message générique)* | Date d'expiration dépassée | Le bureau doit la renouveler. |
| `swaps.cardUnassigned` | *(aucun, message générique)* | La carte n'a pas de titulaire | L'attribuer d'abord à un conducteur. |
| `swaps.accountInactive` | *(aucun, message générique)* | Le titulaire est désactivé | Réactiver le compte. |
| `swaps.nfcTokenRequired` | *(aucun, message générique)* | Jeton vide | Présenter à nouveau la carte. |

Les codes `swaps.*` n'ont pas encore de traduction dans l'application web : l'écran affiche une erreur générique. La signification du tableau est ce qu'il faut dire à l'agent. Voir le [catalogue des erreurs](../../reference/catalogue-erreurs.md).

### 4.3 Reçus

| Code / statut | Message | Signification | Que faire |
|---|---|---|---|
| `receipts.receiptAccessDenied` | Vous ne pouvez réimprimer que les reçus que vous avez émis | Le reçu appartient à un autre agent | Demander à cet agent ou à un admin. |
| 404 | Reçu introuvable | Mauvais numéro | Vérifier le numéro. |

### 4.4 Gestion des agents

| Code | Message | Signification | Que faire |
|---|---|---|---|
| `agents.userNotFound` | Utilisateur introuvable (id {userId}) | L'identifiant n'existe pas | Créer d'abord l'utilisateur. |
| `agents.linkedMustBeAgent` | Le compte lié doit être de type agent | L'utilisateur a un autre type | Utiliser un utilisateur de type agent. |
| `agents.portalNoOwnerId` | Les comptes agent portail ne doivent pas avoir ownerId | L'utilisateur est rattaché à un propriétaire | Utiliser un compte agent sans propriétaire. |
| `agents.profileExists` | Cet utilisateur a déjà un profil agent | Un seul profil par utilisateur | Modifier l'agent existant. |
| `agents.duplicateAgent` | Un agent avec ce compte portail ou portefeuille existe déjà | Doublon créé au même moment | Actualiser la liste. |
| `agents.duplicatePortalUser` | Un agent avec ce compte portail existe déjà | Lier un utilisateur déjà pris par un autre agent | Choisir un autre utilisateur. |
| `agents.floatNotEmpty` | Cet agent a encore du float dans son portefeuille ; videz-le avant de le désactiver | Le solde n'est pas nul | Régler le float, puis désactiver. |
| 404 | Agent with id {id} not found | Absent, ou non visible pour vous | Vérifier l'identifiant. |

Communs à tous les points d'accès : **401** (non connecté ou jeton expiré ; les jetons durent 8 heures par défaut), **403** (permission manquante), **400 avec `validation.failed`** (un champ a un mauvais type ou une mauvaise longueur ; la liste `errors` nomme les champs).

> Note pour les développeurs : les codes `agents.multipleNameMatches` et `agents.multipleNameMatchesNarrow` existent dans le catalogue d'erreurs et les traductions, mais la recherche actuelle ne les déclenche jamais. Elle renvoie jusqu'à 20 résultats.

## 5. Notes pour les développeurs

### 5.1 Points d'accès

| Méthode et chemin | Permission | Rôle |
|---|---|---|
| `GET /agents/top-up-targets?q=` | `wallets:agent-topup` | Rechercher conducteurs/propriétaires |
| `POST /agents/top-up-targets/nfc` | `wallets:agent-topup` | Trouver par jeton NFC (le POST garde les jetons hors des URL et des journaux) |
| `POST /agents/top-ups` | `wallets:agent-topup` | Effectuer une recharge. Corps : `walletId`, `amount`, facultatifs `idempotencyKey`, `discountCode`, `note`, `locale` |
| `GET /agents/receipts/:receiptNumber` | `wallets:agent-topup` | Réimpression (comptée) |
| `GET /agents/me/receipts` | `wallets:agent-topup` | Lister ses reçus |
| `GET /agents/me/receipts/:receiptNumber` | `wallets:agent-topup` | Voir son reçu (non compté) |
| `GET /agents/me/transactions` | `wallets:read` | Ses écritures (`agent_topup`, `agent_commission`) |
| `GET /agents/me/commissions` | `wallets:agent-topup` | Rapport de commission sur une période |
| `GET/POST/PATCH/DELETE /agents`, `/agents/:id` | `agents:read/write/delete` | Gestion des agents (DELETE désactive) |
| `POST /wallets/:id/float-credit` | `wallets:credit` | Alimenter un float depuis un paiement de la société |
| `GET /receipts`, `/receipts/:receiptNumber` | `receipts:read` | Vue bureau des reçus |

Documentation Swagger interactive : configurée dans `server/src/configure-swagger.ts` et disponible sur `/api/docs`.

### 5.2 Déroulement d'une recharge

Toutes les étapes s'exécutent dans **une seule transaction de base de données** : tout est enregistré, ou rien.

1. Lire le réglage de commission (une mauvaise valeur échoue ici, avant tout mouvement d'argent).
2. Calculer le prix du montant (min/max/pas, remise, taxe).
3. Si la clé d'idempotence est déjà connue : renvoyer le résultat précédent, ou échouer en 409 s'il ne correspond pas.
4. Vérifier que la cible est un portefeuille de conducteur ou de propriétaire.
5. Attribuer le numéro de reçu.
6. Enregistrer la transaction de grand livre : débiter le float de l'agent de l'argent encaissé, créditer le portefeuille cible, et débiter le compte de charge promotionnelle pour toute remise. Contrôles : l'agent est actif et possède le float, le titulaire cible est actif, même devise, float suffisant (ligne verrouillée : des recharges simultanées ne peuvent pas le mettre à découvert).
7. Enregistrer la commission (clé d'idempotence `agent-commission:<topUpTransactionId>`), si elle est supérieure à zéro.
8. Stocker l'instantané du reçu.

### 5.3 Types d'écritures et comptes

- `agent_topup` : le mouvement d'argent.
- `agent_commission` : crédit du float de l'agent, débit du compte système de charge `agent_commissions`.
- Les remises débitent le compte système de charge promotionnelle.
- Tous les montants sont traités en centimes entiers en interne.

### 5.4 À savoir

- La commission est arrondie **à l'inférieur** au centime.
- Le float est un portefeuille normal : l'agent ne peut pas passer sous zéro.
- Supprimer un agent est une désactivation, par conception, pour conserver reçus et historique.
- Les politiques de **remboursement ou de correction** sont encore en cours de développement. Pour l'instant, une recharge erronée ne peut pas être annulée depuis l'application.
