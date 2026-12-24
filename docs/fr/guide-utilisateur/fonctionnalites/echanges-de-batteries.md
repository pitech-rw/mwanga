# Échanges de batteries

> Public : utilisateurs (opérateurs d'échange, personnel de bureau, conducteurs) et développeurs. Version anglaise : [../../../en/user-guide/features/battery-swaps.md](../../../en/user-guide/features/battery-swaps.md)

## 1. Présentation

Un **échange** remplace la batterie déchargée de la moto d'un conducteur par une batterie chargée prise sur l'étagère d'une station. Un **opérateur d'échange** (`swapper` ; certains écrans disent « échangeur ») le réalise depuis l'application web. Le conducteur, ou le propriétaire de flotte pour les comptes propriétaires, paie des **frais** depuis son portefeuille. Ces frais dépendent de l'écart de charge entre la nouvelle batterie et celle rendue.

Pour chaque échange, le système enregistre : le conducteur, la moto, la station, l'opérateur, la carte NFC, la batterie rendue et celle remise, les deux niveaux de charge, une photo de vérification, les frais, le paiement et une piste d'audit complète.

Le portefeuille doit d'abord être alimenté. Voir [Agents et recharges des conducteurs](agents-et-recharges.md).

## 2. Cycle de vie

```
assigned ──▶ completed ──▶ reversed   (remboursement uniquement)
    ├──────▶ failed
    └──────▶ cancelled
initiated ──▶ assigned | cancelled    (enregistrements manuels uniquement)
```

| Statut | Signification |
|---|---|
| `assigned` | Batterie réservée pour le conducteur ; frais pas encore prélevés. Un échange lancé par le parcours normal commence ici. |
| `completed` | Batteries échangées, frais prélevés. |
| `failed` / `cancelled` | Rien n'est prélevé ; la batterie réservée retourne sur l'étagère. Définitif. |
| `reversed` | Échange terminé dont les frais ont été remboursés. Définitif. |
| `initiated` | Réservé aux échanges créés à la main au bureau. Aucun effet sur l'argent ni les batteries. |

Un conducteur et une moto ne peuvent avoir chacun qu'**un seul échange ouvert à la fois** (`initiated` ou `assigned`). Un enregistrement manuel `initiated` oublié **bloque** donc le prochain échange de ce conducteur et de cette moto tant qu'il n'est pas annulé.

## 3. Qui peut faire quoi

| Action | Permission | Rôles par défaut |
|---|---|---|
| Réaliser un échange (lecture NFC, attribution, photo, terminer/échouer/annuler) | `swaps:operate` | `swapper`, qui doit être **affecté à une station** et ne travaille qu'à cette station |
| Voir les échanges | `swaps:read` | `swapper` (ceux de sa station), `rider` et `owner` (les leurs), rôles de bureau (tous) |
| Créer ou modifier un échange à la main | `swaps:write` | `office_manager` |
| Annuler un échange ouvert depuis le bureau | `swaps:delete` | `office_manager` |
| Rembourser un échange terminé | `swaps:override` | `office_manager` |

`admin` contourne ces contrôles, y compris la restriction de station. `TODO(owner): confirmer que ces rôles correspondent à votre production.`

## 4. Réaliser un échange (opérateur)

**Avant de commencer**, vérifier que le conducteur a une carte NFC active et une moto avec une batterie enregistrée, et que le portefeuille contient assez d'argent (voir le *contrôle du pire cas* plus bas).

1. **Lire la carte NFC du conducteur.** L'application affiche le conducteur, la moto et la batterie actuellement montée, avec son numéro de série. La carte doit être active, non expirée, et attribuée à un conducteur (ou propriétaire) actif.
2. **Choisir la batterie à remettre** parmi les batteries disponibles de la station. Une batterie présente à la station est disponible quand sa charge est **supérieure à 80 %**. Les autres apparaissent comme en charge.
3. **Saisir la charge de la batterie rendue** (lue sur l'afficheur de la moto ou sur l'étiquette) comme **% entrant**, et confirmer son numéro de série. Elle doit être inférieure ou égale au maximum autorisé, **20 % par défaut** (`SWAP_MAX_INCOMING_SOC`).
4. **Attribuer.** Le système contrôle le conducteur, la moto, la carte et le portefeuille, puis **réserve** la batterie choisie. Des frais provisoires s'affichent. Ils deviennent définitifs à l'étape 6.
5. **Effectuer l'échange physique.**
6. **Photographier l'afficheur de la nouvelle batterie et saisir sa charge (% sortant).** Cette étape est obligatoire avant de terminer. Le système calcule alors les **frais définitifs** et les verrouille.
7. **Terminer.** Les frais sont prélevés sur le portefeuille, la nouvelle batterie est enregistrée sur la moto, et la batterie rendue est placée sur l'étagère de la station. Si l'échange n'a pas eu lieu, choisir **failed** ou **cancelled** : rien n'est prélevé et la batterie réservée retourne sur l'étagère.

`TODO(owner): décrire la procédure en station pour un conducteur sans carte fonctionnelle, ou dont la moto n'a pas de batterie enregistrée.`

### Calcul des frais

```
valeur d'une batterie = charge % × SWAP_FULL_BATTERY_FEE
frais                 = max(0, valeur de la batterie remise − valeur de la batterie rendue)
```

Exemple avec `SWAP_FULL_BATTERY_FEE` = 100. Le conducteur rend une batterie à 15 % et en reçoit une à 95 %. Les frais sont 95 − 15 = **80**.

**Contrôle du pire cas à l'attribution.** Avant de remettre une batterie, le système vérifie que le portefeuille pourrait payer si la nouvelle batterie était à 100 % : 100 − 15 = **85**. Si le solde est inférieur, l'échange est refusé avec `swaps.insufficientBalanceForSwap`, qui indique le montant requis et le solde. Recharger d'abord.

Si les frais sont de 0, par exemple parce que la nouvelle batterie n'est pas plus chargée que celle rendue, l'échange se termine sans prélèvement.

**Qui paie.** Un conducteur paie depuis son propre portefeuille. Pour un compte propriétaire, c'est le **portefeuille de la flotte (propriétaire)** qui paie. Si un taux de TVA est configuré (`SWAP_FEE_VAT_RATE_BPS`), il est **inclus** dans les frais et enregistré séparément en comptabilité.

Le tarif et la charge entrante sont **figés** sur l'échange à l'attribution. Modifier les réglages ensuite ne change pas un échange en cours.

## 5. Après l'échange

- **Retrouver les échanges.** Les pages de liste et de détail montrent le statut, les frais, le paiement et la photo. Un opérateur voit les échanges de sa station. Les conducteurs et propriétaires voient les leurs.
- **Remboursement** (responsable de bureau). Rend la **totalité** des frais d'un échange *terminé* au portefeuille du payeur et marque l'échange `reversed`. Possible seulement si le paiement a été encaissé et que les frais dépassent 0. Les batteries ne sont **pas** remises en place. Un motif facultatif (500 caractères au plus) est enregistré.
- **Annulation depuis le bureau** (responsable de bureau). Annule un échange ouvert et remet la batterie réservée sur l'étagère. Les échanges ne sont jamais supprimés : l'historique est conservé.
- **Modification** (responsable de bureau). Seules les notes et l'opérateur peuvent changer, et seulement tant que l'échange est ouvert. Le statut et l'argent ne changent que par le parcours.

`TODO(owner): indiquer qui peut approuver un remboursement, les éventuelles limites, et comment un conducteur conteste des frais.`

## 6. Erreurs et leur signification

Chaque erreur porte un `code`. **Aucun code d'échange n'a encore de message traduit dans l'application web** : l'écran affiche une erreur générique. Utiliser les tableaux ci-dessous pour dire à l'opérateur quoi faire. Voir aussi le [catalogue des erreurs](../../reference/catalogue-erreurs.md).

### Démarrage : lecture de la carte NFC

| Code | Message affiché | Signification et solution |
|---|---|---|
| `swaps.nfcTokenRequired` | *(aucun, message générique)* | Le jeton NFC est vide. Présenter à nouveau la carte. |
| `swaps.cardInactive` | *(aucun, message générique)* | La carte NFC est bloquée (statut différent de `active`). Le bureau doit la débloquer. |
| `swaps.cardExpired` | *(aucun, message générique)* | La date d'expiration de la carte NFC est dépassée. Le bureau doit la renouveler. |
| `swaps.cardUnassigned` | *(aucun, message générique)* | La carte NFC n'est attribuée à personne. L'attribuer d'abord à un conducteur ou propriétaire. |
| `swaps.accountInactive` | *(aucun, message générique)* | Le compte du conducteur ou propriétaire (ou titulaire de la carte) est désactivé. |
| `swaps.cannotOperateSwap` | *(aucun, message générique)* | Ce type de compte ne peut pas démarrer un échange ni y participer. |
| `swaps.ownerUserNotLinked` | *(aucun, message générique)* | L'utilisateur propriétaire n'a pas de profil propriétaire lié. |
| `swaps.riderNoBike` | *(aucun, message générique)* | Le conducteur n'a pas de moto affectée. Affecter une moto d'abord. |
| `swaps.bikeNoMountedPack` | *(aucun, message générique)* | Aucune batterie n'est enregistrée comme montée sur la moto : rien à rendre. Attacher d'abord une batterie à la moto. |

### Attribution d'une batterie

| Code | Message affiché | Signification et solution |
|---|---|---|
| `swaps.operatorRequired` | *(aucun, message générique)* | Un opérateur d'échange doit être indiqué pour cette action (admin et bureau doivent fournir `swapperId`). |
| `swaps.operatorMismatch` | *(aucun, message générique)* | Un opérateur ne peut agir qu'en son nom ; le `swapperId` envoyé est celui d'un autre. |
| `swaps.operatorInactive` | *(aucun, message générique)* | Le compte de l'opérateur d'échange est désactivé. |
| `swaps.operatorNotAllowed` | *(aucun, message générique)* | Ce type d'utilisateur ne peut pas opérer d'échanges. |
| `swaps.incomingSerialRequired` | *(aucun, message générique)* | Le numéro de série de la batterie rendue est vide. Le saisir. |
| `swaps.outgoingSerialRequired` | *(aucun, message générique)* | Le numéro de série de la batterie remise est vide. Le saisir. |
| `swaps.outgoingIncomingSame` | *(aucun, message générique)* | La batterie remise et la batterie rendue sont identiques. Vérifier les deux numéros de série. |
| `swaps.incomingSerialMismatch` | *(aucun, message générique)* | Le numéro de série rendu n'est pas celui de la batterie montée sur la moto. Relire l'étiquette. |
| `swaps.userNotOnBike` | *(aucun, message générique)* | Le conducteur n'est pas l'utilisateur affecté à cette moto. Vérifier la moto ou le conducteur. |
| `swaps.bikeNoFleetOwner` | *(aucun, message générique)* | La moto n'a pas de propriétaire de flotte : l'échange ne peut pas être facturé. Lier la moto à un propriétaire. |
| `swaps.cardUserMismatch` | *(aucun, message générique)* | La carte appartient à un autre utilisateur que le conducteur de cet échange. |
| `swaps.incomingSocTooHigh` | *(aucun, message générique)* | La charge de la batterie rendue dépasse `SWAP_MAX_INCOMING_SOC` (20 % par défaut). Refusé. |
| `swaps.swapFullBatteryFeeUnset` | *(aucun, message générique)* | Le réglage serveur `SWAP_FULL_BATTERY_FEE` est absent ou invalide. Action d'un administrateur. Voir la configuration. |
| `swaps.swapAlreadyInProgress` | *(aucun, message générique)* | La moto ou le conducteur a déjà un échange ouvert. Le terminer ou l'annuler d'abord. |
| `swaps.insufficientBalanceForSwap` | *(aucun, message générique)* | Le portefeuille payeur ne couvre pas les frais maximaux. Recharger le portefeuille du conducteur (ou propriétaire), puis réessayer. |
| `swaps.riderWalletMissing` | *(aucun, message générique)* | Le conducteur n'a pas de portefeuille. En créer un avant l'échange. |
| `swaps.ownerWalletMissing` | *(aucun, message générique)* | Le propriétaire de flotte qui paie cet échange n'a pas de portefeuille. |
| `swaps.batteryNotAvailableAtStation` | *(aucun, message générique)* | Cette batterie n'est pas disponible sur l'étagère de cette station (autre station, non disponible, ou déjà attribuée). Choisir une autre batterie. |
| `swaps.createFailed` | *(aucun, message générique)* | L'échange n'a pas pu être créé (doublon détecté). Actualiser et chercher un échange existant. |

### Photo et pourcentage sortant

| Code | Message affiché | Signification et solution |
|---|---|---|
| `uploads.photoRequired` | Un fichier photo est requis |  |
| `uploads.photoTooLarge` | La photo doit faire 5 Mo ou moins |  |
| `uploads.photoInvalidType` | La photo doit être JPEG, PNG, WebP ou GIF |  |
| `swaps.outgoingSocRequired` | *(aucun, message générique)* | Le pourcentage de la batterie sortante est manquant. Saisir un entier de 0 à 100. |
| `swaps.swapFeeQuoteInvalid` | *(aucun, message générique)* | Une valeur de SOC est hors de 0 à 100, aucune lecture entrante n'existe, ou `SWAP_MAX_INCOMING_SOC` est invalide. |
| `swaps.swapPhotoInvalidState` | *(aucun, message générique)* | L'étape photo / SOC sortant n'est permise que lorsque l'échange est `assigned`. |
| `swaps.feeLocked` | *(aucun, message générique)* | Le pourcentage sortant est déjà enregistré et ne peut plus changer (seule la même valeur peut être renvoyée, ou un admin peut forcer). |

### Clôture : terminé, échoué ou annulé

| Code | Message affiché | Signification et solution |
|---|---|---|
| `swaps.invalidAction` | *(aucun, message générique)* | L'action de clôture doit être `completed`, `failed` ou `cancelled`. |
| `swaps.invalidTransition` | *(aucun, message générique)* | L'échange n'est plus ouvert (déjà terminé, échoué, annulé ou remboursé) et ne peut plus changer. |
| `swaps.verificationPhotoRequired` | *(aucun, message générique)* | Terminer l'échange exige la photo du pourcentage de batterie. La téléverser, puis terminer. |
| `swaps.feeQuoteNotFinalized` | *(aucun, message générique)* | Les frais ne peuvent pas être finalisés : le pourcentage de la batterie sortante n'est pas encore enregistré. Faire d'abord l'étape photo/pourcentage. |
| `ledger.insufficientWalletBalance` | Solde portefeuille insuffisant |  |
| `swaps.sameBatteryReturnIssue` | *(aucun, message générique)* | L'ancienne et la nouvelle batterie sont la même, le transfert de garde est impossible. |
| `swaps.batteryOnAnotherBike` | *(aucun, message générique)* | La batterie sortante est déjà montée sur une autre moto. Vérifier le numéro de série. |

### Remboursement

| Code | Message affiché | Signification et solution |
|---|---|---|
| `swaps.notRefundable` | *(aucun, message générique)* | L'échange ne peut pas être remboursé : il doit être terminé, avec paiement capturé et des frais supérieurs à 0. |

Autres erreurs possibles :

| Statut | Message | Signification et solution |
|---|---|---|
| 403 | `Only a swapper assigned to a station may start a swap` | L'utilisateur connecté n'est pas un opérateur affecté à une station. Demander au bureau de vous affecter à une station. |
| 403 | `You may only operate swaps at your assigned station` | L'échange appartient à une autre station. |
| 404 | `No NFC card found for this token` | Carte inconnue. Vérifier la carte. |
| 404 | `Swap transaction with id N not found` | Mauvais identifiant, ou non visible pour vous. |
| 409 | `Idempotency key was already used for a different swap` | Une clé de nouvelle tentative a été réutilisée avec d'autres données. Utiliser une nouvelle clé. |

## 7. Notes pour les développeurs

### Points d'accès

| Méthode et chemin | Permission | Rôle |
|---|---|---|
| `POST /swaps/nfc-tap` | `swaps:operate` | Étape 1. Jeton de carte → conducteur, moto, batterie montée, carte. |
| `GET /stations/:id/available-batteries` | | Étape 2. Batteries sur l'étagère. |
| `POST /swaps/assign` | `swaps:operate` | Étape 3. Réserve une batterie. Corps : `userId`, `stationId`, `bikeId`, `cardId`, `incomingBatterySerialNumber`, `outgoingBatterySerialNumber`, `incomingSoc` ; facultatifs `swapperId` (admin seulement), `notes`, `idempotencyKey`. |
| `POST /swaps/:id/battery-percentage` | `swaps:operate` | Étape 4. Multipart : `file` (image jusqu'à 5 Mo : JPEG, PNG, WebP ou GIF) et `outgoingSoc` (entier de 0 à 100). Finalise les frais. |
| `POST /swaps/:id/complete/:action` | `swaps:operate` | `action` vaut `completed`, `failed` ou `cancelled`. |
| `POST /swaps/:id/refund` | `swaps:override` | Corps facultatif `reason`. |
| `GET /swaps`, `GET /swaps/:id` | `swaps:read` | Lecture, limitée selon le rôle. |
| `POST /swaps`, `PATCH /swaps/:id` | `swaps:write` | Enregistrement manuel (statut `initiated`, non payé, sans effet sur le grand livre ni les batteries). Modification des notes et de l'opérateur. |
| `DELETE /swaps/:id` | `swaps:delete` | Annule un échange ouvert. |

Documentation interactive : `/api/docs`.

### Nouvelles tentatives et idempotence

- **Attribution.** Envoyer `idempotencyKey` (64 caractères au plus). Une nouvelle tentative avec la même clé renvoie l'échange d'origine au lieu de `swaps.swapAlreadyInProgress`. Réutiliser la clé avec un autre conducteur, moto, station, carte, batterie ou `incomingSoc` renvoie **409**.
- **Étape photo.** Une fois les frais définitifs, un renvoi par un non-admin avec le **même** `outgoingSoc` renvoie le résultat enregistré et écarte le nouveau fichier. Une valeur différente est refusée avec `swaps.feeLocked`. Les admins peuvent la refaire.
- **Clôture.** Répéter l'action dans laquelle l'échange se trouve déjà le renvoie inchangé. Les frais ne sont **jamais prélevés deux fois** (clé de grand livre `swap-fee:<swapId>`).

### Ce qui change dans les données

| Étape | Effet |
|---|---|
| Attribution | Échange créé `assigned`, paiement `pending`, frais 0. Le tarif et la charge entrante sont figés dessus. Une lecture est enregistrée pour la batterie rendue. La batterie choisie passe à `in_use` (réservée). Entrée d'audit `battery_assigned`. |
| Photo | Photo stockée, `fee` renseigné, lecture sortante enregistrée, entrée d'audit. |
| Terminé | Frais prélevés dans le grand livre (`swap_fee` : débit du portefeuille, crédit du revenu `swap_fees` et de `tax_payable`). Paiement `captured`, solde du portefeuille enregistré. La moto porte désormais la nouvelle batterie (cycles +1, la batterie quitte la station). La batterie rendue va à la station avec la charge entrante : `available` au-dessus de 80 %, sinon `charging`. Avec des frais de 0, la référence de paiement est `NOFEE-<swapId>`. |
| Échoué / annulé | Aucun paiement. La batterie réservée retourne sur l'étagère (`available` ou `charging` selon sa charge). |
| Remboursement | Transaction de grand livre inverse (`swap_refund`). L'échange et le paiement passent à `reversed`. La garde des batteries ne change pas. |

Chaque changement d'état écrit une entrée dans le journal d'audit. Chaque étape s'exécute dans une seule transaction de base de données avec verrous de ligne : des requêtes simultanées ne peuvent ni prélever deux fois ni attribuer deux fois.

### Réglages

`SWAP_FULL_BATTERY_FEE` (obligatoire), `SWAP_MAX_INCOMING_SOC` (20 par défaut) et `SWAP_FEE_VAT_RATE_BPS` (0 par défaut). Voir la [configuration](../../guide-developpeur/configuration.md#35-échanges-de-batteries).

### Lacunes connues

- Les codes d'erreur des échanges n'ont pas de traduction (section 6).
- `swaps.invalidTransition` est aussi déclenché quand la batterie montée sur la moto a changé entre l'attribution et la clôture. Dans ce cas, il signifie que la moto ne porte plus la batterie rendue.
- Un remboursement ne remet pas les batteries en place. La correction physique est manuelle.
