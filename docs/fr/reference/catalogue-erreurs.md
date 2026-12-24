# Catalogue des erreurs

> Public : utilisateurs, support et développeurs. Version anglaise : [../../en/reference/error-catalog.md](../../en/reference/error-catalog.md)
>
> Les tableaux de la section 4 ont été générés à partir de `server/src/errors/codes.ts` et des fichiers de messages de l'application web (`web/messages/sections/errors-server-fr.ts`). Si vous ajoutez ou renommez un code, mettez les deux à jour et régénérez cette page.

## 1. Forme des erreurs

Toute erreur de l'API est un JSON de même forme :

```json
{ "statusCode": 400, "code": "receipts.amountBelowMin", "params": { "min": 1 } }
```

| Champ | Signification |
|---|---|
| `statusCode` | Statut HTTP (voir section 3). |
| `code` | Identifiant stable, `<module>.<nom>`. **S'appuyer sur lui**, jamais sur le texte. |
| `params` | Valeurs à insérer dans le message, ex. `{min}`. |
| `message` | Texte brut en anglais. Présent seulement pour les erreurs **sans** code traduit (section 2). |
| `errors` | Seulement avec `validation.failed` : une entrée par champ invalide, `{ "field": "email", "rule": "isEmail" }`. Le serveur s'arrête au **premier** champ invalide. |

L'application web transforme `code` et `params` en message dans la langue de l'utilisateur (français ou anglais). Les textes de ce catalogue sont ceux de l'application web.

## 2. Erreurs sans code

Certaines erreurs viennent des comportements par défaut du framework ou d'anciens chemins de code et ne portent qu'un `message` en anglais. L'application web ne peut pas les traduire : elle l'affiche tel quel, ou retombe sur un message générique.

| Statut | Message typique | Signification | Que faire |
|---|---|---|---|
| 401 | `Unauthorized` | Pas de jeton, jeton invalide ou expiré (durée par défaut 8 heures). | Se reconnecter. |
| 403 | `Insufficient permissions` | Votre rôle n'a pas la permission requise. | Demander à un administrateur d'ajuster votre rôle. |
| 403 | `Insufficient scope to read/list …` | Votre rôle peut utiliser la fonction, mais seulement sur vos propres données (un agent ne voit que son profil, un conducteur que ses échanges). | Utiliser un compte de portée plus large, ou ouvrir votre propre fiche. |
| 403 | `Only back-office staff may list swappers`, `Only swappers may open battery incidents`, `Only a swapper assigned to a station may start a swap` | Action réservée à un autre type d'utilisateur. | Utiliser le bon type de compte. |
| 404 | `<Objet> with id N not found` (utilisateur, moto, batterie, station, agent, propriétaire, vente, incident, échange, portefeuille, compte société, rôle, article d'inventaire, carte NFC…) | L'enregistrement n'existe pas, ou vous n'avez pas le droit de le voir. | Vérifier l'identifiant et actualiser. |
| 404 | `Receipt not found`, `No NFC card found for this token`, `No rider or owner holds this card`, `Owner wallet not found`, `Rider wallet not found`, `Resource not found` | Aucune correspondance. | Vérifier le numéro ou le jeton. |
| 409 | `Idempotency key was already used for a different top-up` / `…swap` | Une clé de nouvelle tentative a été réutilisée pour une **autre** requête. | Utiliser une nouvelle clé pour une nouvelle action. |
| 409 | `A ledger transaction with this reference already exists` | Doublon arrêté par la base (souvent une nouvelle tentative simultanée). | Recharger et vérifier si la première tentative a réussi. |
| 400 | Messages de validation des corps de requête | Voir `validation.failed` ci-dessous. | Corriger le champ indiqué. |
| 500 | `Internal server error` | Un bogue ou une dépendance indisponible, comme la base de données. | Signaler à un développeur avec l'heure de l'erreur. |

### Validation (`validation.failed`)

Renvoyée quand un champ est manquant, mal typé ou inattendu. L'application web affiche le **premier** problème sous la forme `<champ> <règle>` :

| `rule` | Message |
|---|---|
| `required` | {field} est obligatoire |
| `invalid` | {field} est invalide |
| `isEmail` | {field} doit être une adresse e-mail valide |
| `isIn`, `isEnum` | {field} a une valeur non autorisée |
| `isInt` | {field} doit être un entier |
| `isNumber` | {field} doit être un nombre |
| `isBoolean` | {field} doit être vrai ou faux |
| `isString` | {field} doit être du texte |
| `minLength` / `maxLength` | {field} est trop court / trop long |
| `min` / `max` | {field} est trop petit / trop grand |
| `whitelistValidation`, `forbidNonWhitelisted` | {field} n'est pas autorisé (champ inconnu envoyé) |

## 3. Résumé des statuts HTTP

| Statut | Usage |
|---|---|
| 200 / 201 | Succès. `auth.passwordUpdated` et `auth.passwordResetEmailSent` sont des codes de **succès** renvoyés avec 200. |
| 400 | Échec de règle métier ou de validation. **Presque toutes les erreurs codées sont en 400.** |
| 401 | Non connecté, jeton expiré ou mauvais identifiants (`auth.invalidCredentials`). |
| 403 | Permission ou portée manquante. 403 codés : `users.adminAccountRequiresAdmin`, `users.customerAccountsOnly`, `users.cannotChangeOwnType`. |
| 404 | Enregistrement introuvable, y compris `lookup.notFound`. |
| 409 | Clé d'idempotence réutilisée pour autre chose (`sales.idempotencyKeyReused` et les cas sans code des échanges/recharges), ou référence de grand livre en double. |
| 500 | Erreur serveur inattendue. |

Rappel : après un **409 sur une recharge ou un échange**, la requête refusée n'a rien créé.

## 4. Catalogue par module

**Colonne Remarques.** *Non déclenché par le code actuel* signifie que le code et le message sont définis mais qu'aucun chemin de code ne le déclenche aujourd'hui. Les lignes avec `—` dans « Message affiché » n'ont **aucune traduction dans l'application web** : l'utilisateur voit un message générique, et la colonne Remarques explique le sens de l'erreur (voir section 5).

### Authentification

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `auth.invalidResetToken` | 400 | Lien de réinitialisation invalide ou expiré. |  |
| `auth.passwordUpdated` | 200 | Mot de passe mis à jour. Vous pouvez vous connecter. | Message de succès, pas une erreur. |
| `auth.passwordResetEmailSent` | 200 | Si un compte existe pour cet e-mail, nous avons envoyé les instructions. | Message de succès, pas une erreur. |
| `auth.profileNoFields` | 400 | Indiquez au moins un champ à modifier. |  |
| `auth.profileNoPassword` | 400 | Ce compte n'a pas de mot de passe. Utilisez la procédure « mot de passe oublié ». |  |
| `auth.profileCurrentPasswordRequired` | 400 | Le mot de passe actuel est requis pour en définir un nouveau. |  |
| `auth.profileCurrentPasswordIncorrect` | 400 | Mot de passe actuel incorrect. |  |
| `auth.profileDuplicateIdentity` | 400 | Un utilisateur avec cet e-mail, identifiant ou téléphone existe déjà |  |
| `auth.invalidCredentials` | 401 | Identifiants invalides. |  |
| `auth.roleNotProvisioned` | 400 | Le rôle « {type} » n'est pas configuré. Exécutez npm run seed:permissions. |  |

### Effacement de compte

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `erasure.alreadyErased` | 400 | Ce compte a déjà été effacé |  |
| `erasure.requestNotFound` | 400 | Demande d'effacement introuvable |  |
| `erasure.requestNotConfirmable` | 400 | Cette demande d'effacement ne peut pas être confirmée |  |
| `erasure.staffRequiresApproval` | 400 | Les comptes staff doivent attendre l'approbation d'un administrateur |  |
| `erasure.confirmPasswordRequired` | 400 | Le mot de passe est requis pour confirmer l'effacement |  |
| `erasure.confirmPasswordIncorrect` | 400 | Mot de passe incorrect |  |
| `erasure.openSwapInProgress` | 400 | Terminez ou annulez les échanges en cours avant d'effacer le compte |  |
| `erasure.walletBalanceRemaining` | 400 | Le solde doit être nul ou vous devez accepter la perte du solde |  |
| `erasure.forfeitureRequired` | 400 | Acceptez la perte du solde pour continuer |  |
| `erasure.cannotApproveOwnErasure` | 400 | Vous ne pouvez pas approuver votre propre demande |  |
| `erasure.adminFourEyesRequired` | 400 | L'effacement d'un administrateur requiert un autre administrateur | *Non déclenché par le code actuel.* |
| `erasure.activeRequestExists` | 400 | Une demande d'effacement est déjà en cours |  |
| `erasure.cannotDeactivateSelf` | 400 | Vous ne pouvez pas désactiver votre propre compte de cette façon | *Non déclenché par le code actuel.* |

### Utilisateurs

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `users.riderRequiresOwner` | 400 | Les conducteurs doivent être rattachés à un propriétaire (ownerId) | *Non déclenché par le code actuel.* |
| `users.ownerNotFound` | 400 | Propriétaire introuvable (id {ownerId}) |  |
| `users.cannotDeactivateSelf` | 400 | Vous ne pouvez pas désactiver votre propre compte |  |
| `users.duplicateIdentity` | 400 | Un utilisateur avec cet e-mail, identifiant, téléphone ou NID existe déjà |  |
| `users.userNotFound` | 400 | Utilisateur introuvable (id {userId}) |  |
| `users.swapperStationOnly` | 400 | Seuls les comptes échangeur peuvent être affectés à une station |  |
| `users.stationNotFound` | 400 | Station introuvable (id {stationId}) |  |
| `users.inactiveAccount` | 400 | Le compte utilisateur est désactivé et ne peut pas être affecté (id {userId}) |  |
| `users.reactivationRequiresPassword` | 400 | Définissez un nouveau mot de passe pour réactiver un compte désactivé |  |
| `users.inactiveCannotAssignOnCreate` | 400 | Impossible de créer un compte inactif avec une affectation station ou propriétaire de flotte |  |
| `users.inactiveMustReactivateFirst` | 400 | Réactivez le compte (autoriser la connexion) avant de modifier le profil ou les affectations |  |
| `users.mustBeRider` | 400 | Seuls les comptes conducteur peuvent être enregistrés comme conducteurs |  |
| `users.riderAlreadyRegistered` | 400 | Ce conducteur est déjà enregistré |  |
| `users.adminAccountRequiresAdmin` | 403 | Seul un administrateur peut créer, promouvoir, modifier ou désactiver des comptes administrateur |  |
| `users.cannotChangeOwnType` | 403 | Vous ne pouvez pas modifier le type de votre propre compte ; demandez à un autre administrateur ou responsable de bureau |  |
| `users.customerAccountsOnly` | 403 | Un responsable des ventes ne peut créer ou modifier que des comptes propriétaire et conducteur |  |

### Propriétaires

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `owners.userNotFound` | 400 | Utilisateur introuvable (id {userId}) |  |
| `owners.portalUserMustBeOwner` | 400 | Le compte portail doit être de type propriétaire |  |
| `owners.portalUserMustNotHaveOwnerId` | 400 | Les comptes propriétaire portail ne doivent pas avoir ownerId |  |
| `owners.duplicatePortalUser` | 400 | Un propriétaire avec ce compte portail existe déjà |  |
| `owners.duplicateIdentity` | 400 | Un propriétaire avec cette identité existe déjà |  |
| `owners.riderNeedsAccount` | 400 | Seul un propriétaire disposant d'un compte de connexion peut aussi être conducteur |  |
| `owners.hasSales` | 400 | Ce propriétaire a acheté des motos (vente {saleNumber}) et ne peut pas être supprimé |  |

### Portefeuilles

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `wallets.notEmptyOrHasHistory` | 400 | Ce portefeuille ne peut pas être supprimé : il a encore un solde ou un historique |  |
| `wallets.ownerNotFound` | 400 | Propriétaire introuvable (id {ownerId}) |  |
| `wallets.walletExists` | 400 | Un portefeuille existe déjà pour ce propriétaire |  |

### Vélos

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `bikes.assignOwnerBeforeRider` | 400 | Affectez un propriétaire de flotte avant d'attribuer un conducteur |  |
| `bikes.ownerNotFound` | 400 | Propriétaire introuvable (id {ownerId}) |  |
| `bikes.warehouseNoBatteryOnCreate` | 400 | Les motos en entrepôt ne peuvent pas être créées avec une batterie installée |  |
| `bikes.warehouseNoBattery` | 400 | Les motos en entrepôt ne peuvent pas avoir de batterie installée |  |
| `bikes.duplicateIdentity` | 400 | Une moto avec cette immatriculation ou ce numéro de série existe déjà |  |
| `bikes.riderRequiresBattery` | 400 | Une batterie doit être installée sur la moto avant d'y affecter un conducteur |  |
| `bikes.batteryViaSwapOnly` | 400 | Installez ou retirez les batteries sur les motos uniquement via une opération d'échange |  |

### Batteries

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `batteries.serialQueryRequired` | 400 | Le paramètre serialNumber est requis |  |
| `batteries.duplicateSerial` | 400 | Une batterie avec ce numéro de série existe déjà |  |
| `batteries.bikeAndStation` | 400 | Une batterie ne peut pas être sur une moto et une station en même temps |  |
| `batteries.bikeHasDifferentBattery` | 400 | Cette moto a déjà une autre batterie. Retirez-la avant d'assigner ce pack. |  |
| `batteries.warehouseBikeInstall` | 400 | Impossible d'installer une batterie sur une moto encore en stock entrepôt. Sortez-la d'abord vers une flotte. |  |
| `batteries.stationRequiresInventory` | 400 | Affectez une batterie à une station uniquement lorsqu'elle est en stock entrepôt |  |
| `batteries.bikeViaSwapOnly` | 400 | Déplacez les batteries entre stations et motos uniquement via une opération d'échange |  |
| `batteries.notAssignable` | 400 | Les batteries défectueuses, immobilisées, en maintenance ou retirées ne peuvent pas être affectées à une station ou une moto. Changez d'abord le statut. |  |
| `batteries.chargingRequiresStation` | 400 | Le statut « en charge » exige une affectation à une station. |  |
| `batteries.inUseRequiresBike` | 400 | Le statut « en utilisation » exige une affectation à une moto. |  |

### Stations

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `stations.uniqueCodeFailed` | 400 | Impossible d'attribuer un code station unique ; réessayez |  |
| `stations.duplicateCode` | 400 | Une station avec ce code existe déjà |  |
| `stations.invalidUpdate` | 400 | La station n'a pas pu être mise à jour. |  |

### Entrepôts

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `warehouses.uniqueCodeFailed` | 400 | Impossible d'attribuer un code entrepôt unique ; réessayez |  |
| `warehouses.hasStock` | 400 | Impossible de supprimer un entrepôt qui contient encore du stock |  |

### Échanges

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `swaps.incomingSerialRequired` | 400 | — | Le numéro de série de la batterie rendue est vide. Le saisir. |
| `swaps.incomingSerialMismatch` | 400 | — | Le numéro de série rendu n'est pas celui de la batterie montée sur la moto. Relire l'étiquette. |
| `swaps.incomingSerialRequiredWhenMounted` | 400 | — | *Non déclenché par le code actuel.* |
| `swaps.invalidInput` | 400 | — | *Non déclenché par le code actuel.* |
| `swaps.userNotOnBike` | 400 | — | Le conducteur n'est pas l'utilisateur affecté à cette moto. Vérifier la moto ou le conducteur. |
| `swaps.bikeNoFleetOwner` | 400 | — | La moto n'a pas de propriétaire de flotte : l'échange ne peut pas être facturé. Lier la moto à un propriétaire. |
| `swaps.nfcTokenRequired` | 400 | — | Le jeton NFC est vide. Présenter à nouveau la carte. |
| `swaps.cardInactive` | 400 | — | La carte NFC est bloquée (statut différent de `active`). Le bureau doit la débloquer. |
| `swaps.cardExpired` | 400 | — | La date d'expiration de la carte NFC est dépassée. Le bureau doit la renouveler. |
| `swaps.cardUnassigned` | 400 | — | La carte NFC n'est attribuée à personne. L'attribuer d'abord à un conducteur ou propriétaire. |
| `swaps.cardUserMismatch` | 400 | — | La carte appartient à un autre utilisateur que le conducteur de cet échange. |
| `swaps.riderNoBike` | 400 | — | Le conducteur n'a pas de moto affectée. Affecter une moto d'abord. |
| `swaps.noBatteryAtStation` | 400 | — | *Non déclenché par le code actuel.* |
| `swaps.outgoingSerialRequired` | 400 | — | Le numéro de série de la batterie remise est vide. Le saisir. |
| `swaps.batteryNotAvailableAtStation` | 400 | — | Cette batterie n'est pas disponible sur l'étagère de cette station (autre station, non disponible, ou déjà attribuée). Choisir une autre batterie. |
| `swaps.outgoingIncomingSame` | 400 | — | La batterie remise et la batterie rendue sont identiques. Vérifier les deux numéros de série. |
| `swaps.bikeNoMountedPack` | 400 | — | Aucune batterie n'est enregistrée comme montée sur la moto : rien à rendre. Attacher d'abord une batterie à la moto. |
| `swaps.verificationPhotoRequired` | 400 | — | Terminer l'échange exige la photo du pourcentage de batterie. La téléverser, puis terminer. |
| `swaps.swapPhotoInvalidState` | 400 | — | L'étape photo / SOC sortant n'est permise que lorsque l'échange est `assigned`. |
| `swaps.incomingSocTooHigh` | 400 | — | La charge de la batterie rendue dépasse `SWAP_MAX_INCOMING_SOC` (20 % par défaut). Refusé. |
| `swaps.riderWalletMissing` | 400 | — | Le conducteur n'a pas de portefeuille. En créer un avant l'échange. |
| `swaps.swapFullBatteryFeeUnset` | 400 | — | Le réglage serveur `SWAP_FULL_BATTERY_FEE` est absent ou invalide. Action d'un administrateur. Voir la configuration. |
| `swaps.swapFeeQuoteInvalid` | 400 | — | Une valeur de SOC est hors de 0 à 100, aucune lecture entrante n'existe, ou `SWAP_MAX_INCOMING_SOC` est invalide. |
| `swaps.feeQuoteNotFinalized` | 400 | — | Les frais ne peuvent pas être finalisés : le pourcentage de la batterie sortante n'est pas encore enregistré. Faire d'abord l'étape photo/pourcentage. |
| `swaps.outgoingSocRequired` | 400 | — | Le pourcentage de la batterie sortante est manquant. Saisir un entier de 0 à 100. |
| `swaps.ownerWalletMissing` | 400 | — | Le propriétaire de flotte qui paie cet échange n'a pas de portefeuille. |
| `swaps.sameBatteryReturnIssue` | 400 | — | L'ancienne et la nouvelle batterie sont la même, le transfert de garde est impossible. |
| `swaps.batteryOnAnotherBike` | 400 | — | La batterie sortante est déjà montée sur une autre moto. Vérifier le numéro de série. |
| `swaps.invalidSwapOrPaymentStatus` | 400 | — | *Non déclenché par le code actuel.* |
| `swaps.createFailed` | 400 | — | L'échange n'a pas pu être créé (doublon détecté). Actualiser et chercher un échange existant. |
| `swaps.invalidSwapStatus` | 400 | — | *Non déclenché par le code actuel.* |
| `swaps.invalidPaymentStatus` | 400 | — | *Non déclenché par le code actuel.* |
| `swaps.updateFailed` | 400 | — | *Non déclenché par le code actuel.* |
| `swaps.operatorRequired` | 400 | — | Un opérateur d'échange doit être indiqué pour cette action (admin et bureau doivent fournir `swapperId`). |
| `swaps.riderUserRequired` | 400 | — | *Non déclenché par le code actuel.* |
| `swaps.swapperRequired` | 400 | — | *Non déclenché par le code actuel.* |
| `swaps.operatorInactive` | 400 | — | Le compte de l'opérateur d'échange est désactivé. |
| `swaps.operatorNotAllowed` | 400 | — | Ce type d'utilisateur ne peut pas opérer d'échanges. |
| `swaps.riderAccountRequired` | 400 | — | L'utilisateur n'est pas un compte conducteur. |
| `swaps.riderInactive` | 400 | — | Le compte du conducteur est désactivé. Le réactiver d'abord. |
| `swaps.riderNoFleetOwnerShort` | 400 | — | *Non déclenché par le code actuel.* |
| `swaps.ownerUserNotLinked` | 400 | — | L'utilisateur propriétaire n'a pas de profil propriétaire lié. |
| `swaps.cannotOperateSwap` | 400 | — | Ce type de compte ne peut pas démarrer un échange ni y participer. |
| `swaps.accountInactive` | 400 | — | Le compte du conducteur ou propriétaire (ou titulaire de la carte) est désactivé. |
| `swaps.invalidTransition` | 400 | — | L'échange n'est plus ouvert (déjà terminé, échoué, annulé ou remboursé) et ne peut plus changer. |
| `swaps.invalidAction` | 400 | — | L'action de clôture doit être `completed`, `failed` ou `cancelled`. |
| `swaps.insufficientBalanceForSwap` | 400 | — | Le portefeuille payeur ne couvre pas les frais maximaux. Recharger le portefeuille du conducteur (ou propriétaire), puis réessayer. |
| `swaps.swapAlreadyInProgress` | 400 | — | La moto ou le conducteur a déjà un échange ouvert. Le terminer ou l'annuler d'abord. |
| `swaps.wrongStation` | 400 | — | *Non déclenché par le code actuel.* |
| `swaps.operatorMismatch` | 400 | — | Un opérateur ne peut agir qu'en son nom ; le `swapperId` envoyé est celui d'un autre. |
| `swaps.feeLocked` | 400 | — | Le pourcentage sortant est déjà enregistré et ne peut plus changer (seule la même valeur peut être renvoyée, ou un admin peut forcer). |
| `swaps.notRefundable` | 400 | — | L'échange ne peut pas être remboursé : il doit être terminé, avec paiement capturé et des frais supérieurs à 0. |
| `swaps.manualCreateInitiatedOnly` | 400 | — | *Non déclenché par le code actuel.* |

### Téléversements

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `uploads.photoRequired` | 400 | Un fichier photo est requis |  |
| `uploads.photoTooLarge` | 400 | La photo doit faire 5 Mo ou moins |  |
| `uploads.photoInvalidType` | 400 | La photo doit être JPEG, PNG, WebP ou GIF |  |

### Comptes société

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `companyAccounts.duplicateAccount` | 400 | Un compte société avec ce numéro existe déjà |  |

### Infractions

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `violations.entityNotFound` | 400 | {label} introuvable (id {id}) |  |
| `violations.stationNotFound` | 400 | Station introuvable (id {id}) |  |
| `violations.duplicateTrackId` | 400 | Une infraction avec cet ID de suivi existe déjà |  |

### Inventaire

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `inventory.warehouseBikeNoBattery` | 400 | Les motos en entrepôt ne peuvent pas avoir de batterie installée |  |
| `inventory.warehouseNotFound` | 400 | Entrepôt introuvable |  |
| `inventory.warehouseInactive` | 400 | Entrepôt inactif — réception impossible |  |
| `inventory.duplicateBike` | 400 | Une moto avec cette immatriculation, ce châssis ou ce numéro de série existe déjà |  |
| `inventory.duplicateBattery` | 400 | Une batterie avec ce numéro de série existe déjà |  |
| `inventory.notBike` | 400 | Cet enregistrement d'inventaire n'est pas une moto |  |
| `inventory.ownerNotFound` | 400 | Propriétaire introuvable (id {ownerId}) | *Non déclenché par le code actuel.* |
| `inventory.notBattery` | 400 | Cet enregistrement d'inventaire n'est pas une batterie |  |
| `inventory.batteryNotInStock` | 400 | Cette batterie n'est pas en stock à l'entrepôt |  |
| `inventory.stationNotFound` | 400 | Station introuvable (id {stationId}) |  |
| `inventory.bikeReturnRequiresStation` | 400 | Retournez une moto à l'entrepôt seulement après enregistrement en station (sans conducteur ni batterie) |  |
| `inventory.transferSameWarehouse` | 400 | Impossible de transférer le stock vers le même entrepôt |  |
| `inventory.transferItemNotInWarehouse` | 400 | Un ou plusieurs articles ne sont pas dans cet entrepôt |  |
| `inventory.bikeIssueRequiresSale` | 400 | Les motos en stock passent aux propriétaires par une vente. Enregistrez une vente et remettez la moto depuis Ventes. |  |
| `inventory.bikeHeldBySale` | 400 | Cette moto est réservée pour la vente {saleNumber} |  |
| `inventory.bikeHasSales` | 400 | Cette moto a une vente enregistrée ({saleNumber}) et ne peut pas être retirée |  |

### Ventes

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `sales.ownerNotFound` | 400 | Propriétaire introuvable (id {ownerId}) |  |
| `sales.ownerInactive` | 400 | Ce propriétaire n'est pas actif |  |
| `sales.bikeNotInStock` | 400 | La moto {plateNumber} n'est pas en stock entrepôt |  |
| `sales.bikeAlreadyHeld` | 400 | Cette moto est déjà réservée pour la vente {saleNumber} |  |
| `sales.totalNotPositive` | 400 | Le prix après remise doit être supérieur à zéro |  |
| `sales.amountPrecision` | 400 | Les montants ont au plus deux décimales |  |
| `sales.instalmentTermsRequired` | 400 | Un plan échelonné nécessite un acompte, un montant d'échéance, une fréquence, un nombre et une première échéance |  |
| `sales.instalmentTermsNotAllowed` | 400 | Une vente au comptant n'a pas d'échéances |  |
| `sales.depositOutOfRange` | 400 | L'acompte doit être positif ou nul et inférieur au prix total |  |
| `sales.instalmentsDoNotCoverBalance` | 400 | Les échéances doivent couvrir le solde financé ({financed}), la dernière étant supérieure à zéro |  |
| `sales.invalidStatusTransition` | 400 | Une vente {from} ne peut pas passer à {to} |  |
| `sales.termsLockedAfterPayment` | 400 | Le prix et le plan ne peuvent plus changer après un paiement. Annulez et revendez. |  |
| `sales.paymentExceedsBalance` | 400 | Le paiement dépasse le solde restant ({outstanding}) |  |
| `sales.nothingOwed` | 400 | Rien n'est dû sur cette vente |  |
| `sales.ownerWalletMissing` | 400 | Ce propriétaire n'a pas de portefeuille |  |
| `sales.handoverPaymentShort` | 400 | La remise nécessite {required} payés ; {paid} reçus à ce jour |  |
| `sales.idempotencyKeyReused` | 409 | Cette requête a déjà servi pour une autre vente ou un autre paiement |  |
| `sales.notEditable` | 400 | Seules les ventes réservées peuvent être modifiées |  |
| `sales.closed` | 400 | Cette vente n'accepte plus de paiements ({status}) |  |
| `sales.bikeNotFound` | 400 | Moto introuvable (id {bikeId}) |  |

### Incidents

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `incidents.alreadyClosed` | 400 | Cet incident est déjà clos |  |
| `incidents.batteryNotFound` | 400 | Batterie introuvable (id {batteryId}) |  |
| `incidents.batteryWrongStation` | 400 | La batterie n'est pas à votre station assignée |  |
| `incidents.batteryAlreadyFaulty` | 400 | La batterie est déjà marquée défectueuse |  |
| `incidents.openIncidentExists` | 400 | Un incident ouvert existe déjà pour cette batterie |  |
| `incidents.swapNotFound` | 400 | Transaction d'échange introuvable (id {swapId}) |  |
| `incidents.swapWrongStation` | 400 | La transaction n'est pas à votre station |  |
| `incidents.trackIdFailed` | 400 | Impossible d'allouer un ID incident ; réessayez |  |
| `incidents.batteryMissing` | 400 | Batterie introuvable |  |
| `incidents.invalidAction` | 400 | Cette action n'est pas autorisée pour l'incident | *Non déclenché par le code actuel.* |
| `incidents.cannotPostMessage` | 400 | Vous ne pouvez pas publier de message sur cet incident dans son état actuel |  |
| `incidents.batteryLeftStation` | 400 | La batterie n'est plus à la station signalée ; impossible de marquer endommagée |  |
| `incidents.batteryMountedOnBike` | 400 | La batterie est sur une moto ; terminez l'échange avant de marquer endommagée |  |

### Grand livre

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `ledger.lineSingleAccount` | 400 | Chaque ligne doit référencer exactement un compte |  |
| `ledger.exactlyTwoLines` | 400 | Les écritures nécessitent exactement deux lignes | *Non déclenché par le code actuel.* |
| `ledger.minTwoLines` | 400 | Les transactions comptables nécessitent au moins deux lignes |  |
| `ledger.amountPrecision` | 400 | Les montants peuvent avoir au plus deux décimales |  |
| `ledger.accountCodeMissing` | 400 | Le compte de revenus « {code} » n'est pas configuré |  |
| `ledger.floatTargetMustBeAgent` | 400 | Le float de l'entreprise ne peut créditer qu'un portefeuille agent. Les propriétaires et conducteurs sont rechargés par un agent. |  |
| `ledger.agentInactive` | 400 | Le compte agent n'est pas actif |  |
| `ledger.topUpTargetInactive` | 400 | Le compte du titulaire du portefeuille n'est pas actif |  |
| `ledger.refundExceedsCapture` | 400 | Aucun prélèvement correspondant n'a été trouvé à rembourser |  |
| `ledger.positiveAmount` | 400 | Le montant de la ligne doit être positif |  |
| `ledger.debitCreditMatch` | 400 | Les montants débit et crédit doivent correspondre |  |
| `ledger.oneDebitOneCredit` | 400 | Il faut une ligne débit et une ligne crédit |  |
| `ledger.insufficientCompanyBalance` | 400 | Solde du compte société insuffisant |  |
| `ledger.insufficientWalletBalance` | 400 | Solde portefeuille insuffisant |  |
| `ledger.floatTopUpAccounts` | 400 | Le rechargement flottant doit débiter le compte société et créditer le portefeuille |  |
| `ledger.floatTopUpReferenceRequired` | 400 | Les rechargements flottants nécessitent une preuve de paiement : le numéro de reçu pour les espèces, ou la référence de la transaction |  |
| `ledger.floatTopUpPhoneRequired` | 400 | Le numéro Mobile Money utilisé est requis |  |
| `ledger.companyFloatCreditReferenceRequired` | 400 | La référence de virement est requise pour créditer le flottant |  |
| `ledger.companyFloatSourceAccountMissing` | 400 | Le compte source de flottant société n'est pas configuré. Exécutez seed:ledger-accounts. | *Non déclenché par le code actuel.* |
| `ledger.currencyMismatchCompanyRevenue` | 400 | Les devises du compte société et de la source de flottant doivent correspondre |  |
| `ledger.agentTopUpInvalid` | 400 | Écritures de rechargement agent invalides |  |
| `ledger.agentTopUpWalletPair` | 400 | Le rechargement agent doit débiter le portefeuille agent et créditer un autre portefeuille |  |
| `ledger.revenueAccountMissing` | 400 | Le compte revenus « {code} » n'est pas configuré. Exécutez seed:ledger-accounts. | *Non déclenché par le code actuel.* |
| `ledger.agentTopUpReferenceRequired` | 400 | externalReference est requis pour le rechargement agent |  |
| `ledger.swapFeeAccounts` | 400 | Les frais d'échange doivent débiter le portefeuille et créditer le compte revenus |  |
| `ledger.currencyMismatchWalletCompany` | 400 | Les devises portefeuille et compte société doivent correspondre |  |
| `ledger.topUpPositive` | 400 | Le montant du rechargement doit être positif |  |
| `ledger.sourceNotAgentFloat` | 400 | Le portefeuille source n'est pas un flottant agent |  |
| `ledger.agentFloatWrongUser` | 400 | Le flottant agent n'appartient pas à l'utilisateur actif |  |
| `ledger.topUpTargetRiderOrOwner` | 400 | La cible doit être un portefeuille conducteur ou propriétaire |  |
| `ledger.agentTargetCurrencyMismatch` | 400 | Les devises flottant et cible doivent correspondre |  |
| `ledger.transferInvalid` | 400 | Transfert entre portefeuilles invalide | *Non déclenché par le code actuel.* |
| `ledger.swapFeePositive` | 400 | Le montant des frais d'échange doit être positif |  |
| `ledger.currencyMismatchWalletRevenue` | 400 | Les devises portefeuille et revenus doivent correspondre |  |
| `ledger.salePaymentAccounts` | 400 | Comptes invalides pour un paiement de vente |  |
| `ledger.salePaymentReferenceRequired` | 400 | Les paiements en espèces nécessitent le numéro de reçu ; les paiements mobile money et virement bancaire nécessitent leur référence |  |
| `ledger.salePaymentCurrencyMismatch` | 400 | La devise du paiement ne correspond pas à la vente |  |
| `ledger.agentCommissionAccounts` | 400 | La commission agent doit débiter un compte système et créditer le flottant de l'agent |  |

### Reçus et recharges

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `receipts.amountPositive` | 400 | Le montant doit être supérieur à zéro |  |
| `receipts.amountBelowMin` | 400 | Le montant doit être au moins {min} |  |
| `receipts.amountAboveMax` | 400 | Le montant doit être au plus {max} |  |
| `receipts.amountStepInvalid` | 400 | Le montant doit être un multiple de {step} |  |
| `receipts.discountInvalid` | 400 | Le code de réduction « {code} » n'est pas valide |  |
| `receipts.walletCreditZero` | 400 | Le crédit du portefeuille doit être supérieur à zéro |  |
| `receipts.riderWalletRequired` | 400 | Les recharges ne peuvent aller qu'à un portefeuille conducteur ou propriétaire |  |
| `receipts.invalidLocale` | 400 | Langue de reçu non prise en charge | *Non déclenché par le code actuel.* |
| `receipts.receiptNotFound` | 400 | Reçu introuvable | *Non déclenché par le code actuel.* |
| `receipts.receiptAccessDenied` | 400 | Vous ne pouvez réimprimer que les reçus que vous avez émis |  |
| `receipts.commissionConfigInvalid` | 400 | Le paramètre de commission agent {setting} n'est pas valide. Demandez à un administrateur de corriger la configuration du serveur. |  |

### Agents

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `agents.floatNotEmpty` | 400 | Cet agent a encore du float dans son portefeuille ; videz-le avant de le désactiver |  |
| `agents.duplicateAgent` | 400 | Un agent avec ce compte portail ou portefeuille existe déjà |  |
| `agents.duplicatePortalUser` | 400 | Un agent avec ce compte portail existe déjà |  |
| `agents.searchTooShort` | 400 | Saisissez au moins 2 caractères |  |
| `agents.multipleNameMatches` | 400 | Plusieurs conducteurs ou propriétaires correspondent — utilisez le téléphone. | *Non déclenché par le code actuel.* |
| `agents.multipleNameMatchesNarrow` | 400 | Plusieurs correspondances — affinez la recherche ou utilisez le téléphone. | *Non déclenché par le code actuel.* |
| `agents.floatWalletMissing` | 400 | Le portefeuille flottant agent n'est pas configuré |  |
| `agents.userNotFound` | 400 | Utilisateur introuvable (id {userId}) |  |
| `agents.linkedMustBeAgent` | 400 | Le compte lié doit être de type agent |  |
| `agents.portalNoOwnerId` | 400 | Les comptes agent portail ne doivent pas avoir ownerId |  |
| `agents.profileExists` | 400 | Cet utilisateur a déjà un profil agent |  |

### Cartes NFC

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `cards.duplicateCard` | 400 | Une carte NFC avec ce jeton ou numéro de série existe déjà |  |
| `cards.cardNotLinked` | 400 | Cette carte n'est liée à aucun conducteur |  |
| `cards.expiryInPast` | 400 | La date d'expiration doit être dans le futur |  |

### Rôles

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `roles.duplicateRole` | 400 | Un rôle avec ce nom existe déjà |  |
| `roles.unknownPermission` | 400 | Permission inconnue : {names} |  |

### Validation

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `validation.failed` | 400 | Un ou plusieurs champs sont invalides. |  |

### Flotte

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `fleet.userNotFound` | 400 | Utilisateur introuvable (id {userId}) |  |
| `fleet.assignedMustBeRiderOrOwner` | 400 | L'utilisateur affecté doit être conducteur ou propriétaire |  |
| `fleet.riderWrongOwner` | 400 | Le conducteur n'appartient pas à ce propriétaire de moto |  |
| `fleet.ownerAccountMismatch` | 400 | Le compte propriétaire ne correspond pas au propriétaire de la moto |  |
| `fleet.ridersRequireOwnerId` | 400 | Les conducteurs doivent être rattachés à une flotte (ownerId) | *Non déclenché par le code actuel.* |
| `fleet.ownerPortalNoOwnerId` | 400 | Les comptes propriétaire portail ne doivent pas définir ownerId ; liez via Owner.userId |  |
| `fleet.agentNoOwnerId` | 400 | Les comptes agent ne doivent pas avoir ownerId |  |
| `fleet.onlyRidersOwnerId` | 400 | Seuls les conducteurs peuvent avoir ownerId |  |
| `fleet.riderNoFleetOwner` | 400 | Le conducteur n'est pas affecté à un propriétaire de flotte |  |
| `fleet.ownerWalletMissing` | 400 | Portefeuille propriétaire introuvable pour le paiement |  |

### Recherche

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `lookup.notFound` | 404 | Aucune transaction ne porte ce numéro |  |

### Pagination

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `pagination.invalidCursor` | 400 | — | Le paramètre `cursor` est mal formé ou expiré. Relancer la liste sans lui. |

### Commun

| Code | HTTP | Message affiché | Remarques |
|---|---|---|---|
| `unknown` | 400 | — | Code de repli pour les erreurs sans code propre (voir la section 2). |

## 5. Lacunes relevées en rédigeant ce catalogue (pour les développeurs)

Rien n'a été modifié dans le code. Ces points sont consignés pour que l'équipe décide.

1. **55 codes sur 259 n'ont aucune traduction dans l'application web**, ni en français ni en anglais : **les 53 codes `swaps.*`**, plus `pagination.invalidCursor` et `unknown`. Cela inclut les plus courants comme `swaps.insufficientBalanceForSwap`, `swaps.incomingSocTooHigh` et `swaps.swapAlreadyInProgress`. Un opérateur d'échange qui en rencontre un voit le message générique au lieu de la raison. Les explications de la colonne Remarques ont été rédigées d'après le code.
2. **26 codes sont définis mais jamais déclenchés** (signalés *Non déclenché par le code actuel*). À supprimer ou à brancher : par exemple `agents.multipleNameMatches`, `ledger.exactlyTwoLines`, `receipts.receiptNotFound` (le code utilise un 404 sans code), `receipts.invalidLocale` (le DTO la rejette d'abord comme erreur de validation).
3. **Beaucoup d'erreurs n'ont pas de code** (section 2), surtout les `NotFoundException` et les contrôles de portée 403. Elles s'affichent toujours en anglais, même dans l'interface française.
4. **Les codes de succès cohabitent avec les erreurs** dans le même catalogue (`auth.passwordUpdated`, `auth.passwordResetEmailSent`).
5. **`validation.failed` ne signale que le premier champ invalide** (`stopAtFirstError`) : un formulaire avec plusieurs fautes demande plusieurs essais.
6. **Les conflits d'idempotence sont incohérents** : les ventes utilisent un 409 codé (`sales.idempotencyKeyReused`), les échanges et recharges un 409 sans code.
