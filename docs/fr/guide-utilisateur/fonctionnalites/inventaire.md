# Inventaire des entrepôts

> Public : utilisateurs (bureau, responsables des ventes) et développeurs. Version anglaise : [../../../en/user-guide/features/inventory.md](../../../en/user-guide/features/inventory.md)

## 1. Présentation

L'**inventaire** suit les motos et batteries qui sont **dans un entrepôt**, avant leur mise en service. Chaque article de stock est une moto ou une batterie, dans un entrepôt, avec un historique de **mouvements** (qui l'a déplacé, quand, pourquoi).

L'inventaire est le point par lequel les actifs physiques **entrent** dans le système et **reviennent**. La suite est décrite ailleurs :

- Une moto sort du stock vers un propriétaire de flotte par une **vente** : voir [Ventes de motos](ventes-de-motos.md).
- Une batterie sort du stock vers une **station** (étagère), ou sur une moto lors de la remise : voir [Batteries et motos](batteries-et-motos.md).
- Les batteries circulent ensuite par les [échanges](echanges-de-batteries.md).

```
Réception ──▶ En stock à l'entrepôt ──▶ Remise de vente (moto + batterie à un propriétaire)
                  │         └──────▶ Sortie d'une batterie vers une station
                  └─ transfert entre entrepôts
Retour à l'entrepôt ◀── moto (après un échange, sans conducteur ni batterie) / batterie
```

Un **entrepôt** est un lieu portant un code unique. Seuls les entrepôts **actifs** acceptent du stock. Les entrepôts se gèrent dans leur propre section.

## 2. Qui peut faire quoi

| Action | Permission | Rôles par défaut |
|---|---|---|
| Voir le stock, les mouvements d'un entrepôt | `inventory:read` | `office`, `office_manager`, `sales_manager`, `viewer`, `admin`. Réservé au bureau : opérateurs, agents, propriétaires et conducteurs ne voient pas l'inventaire. |
| Réceptionner, sortir une batterie vers une station, retourner, transférer, modifier les détails | `inventory:write` | `office`, `office_manager`, `admin` |
| Supprimer une fiche de stock | `inventory:delete` | `office_manager`, `admin` |

`TODO(owner): confirmer que ces rôles correspondent à votre production.`

## 3. Mode d'emploi

### 3.1 Réceptionner une moto

Choisir l'**entrepôt**, puis saisir le **numéro de châssis** (obligatoire), le **modèle** (obligatoire), la plaque (facultative), l'image et des notes. La moto est créée sans propriétaire, sans conducteur et sans batterie, statut `available`, avec une fiche d'inventaire et un mouvement `receive_bike`.

Les doublons sont refusés : deux motos ne peuvent partager ni plaque, ni numéro de châssis, ni numéro de série.

### 3.2 Réceptionner une batterie

Choisir l'entrepôt, puis saisir le **numéro de série** (obligatoire, unique) et le **modèle** (obligatoire). Facultatifs : fabricant, OEM, capacité, type (`lithium` par défaut), charge (SOC), santé (SOH), nombre de cycles, tension et notes. La batterie est créée `available` et consignée par un mouvement `receive_battery`.

### 3.3 Mettre du stock en service

- **Moto → propriétaire de flotte :** uniquement par une **vente** (Ventes → enregistrer une vente, puis remise). L'écran d'inventaire ne peut pas sortir une moto directement : il répond *« Les motos en stock vont aux propriétaires par une vente. »* À la remise, la moto, une batterie du stock et éventuellement un conducteur sont affectés ensemble, et le mouvement `issue_to_owner` enregistre la vente.
- **Batterie → station :** *Sortir vers une station* déplace une batterie du stock vers l'étagère d'une station. La batterie doit être en stock et pas hors service (défectueuse, immobilisée, en maintenance, retirée).
- **Batterie → moto :** à la remise d'une vente, ou en première installation (voir [Batteries et motos](batteries-et-motos.md#33-où-peut-être-une-batterie-et-comment-elle-circule)).

### 3.4 Retourner du stock à l'entrepôt

- **Retourner une moto :** seulement après son **enregistrement en station** : elle ne doit avoir ni conducteur ni batterie à bord, et avoir fait au moins un échange. Son propriétaire est effacé et elle redevient du stock d'entrepôt.
- **Retourner une batterie :** la batterie quitte sa station ou sa moto et devient `available` en stock. Une batterie hors service garde son statut.

### 3.5 Transférer entre entrepôts

Depuis un entrepôt, sélectionner jusqu'à **200** articles en stock et les envoyer vers un autre entrepôt **actif**, avec une note facultative. Les deux entrepôts enregistrent un mouvement (`transfer_out` et `transfer_in`). On ne peut pas transférer vers le même entrepôt, et chaque article choisi doit se trouver dans l'entrepôt source.

### 3.6 Modifier et supprimer

- **Modifier** les détails d'un article tant qu'il est en stock : notes, modèle ; pour une moto, plaque, numéro de châssis et image ; pour une batterie, numéro de série, fabricant, OEM, type, capacité et tension. L'emplacement, le statut et les affectations ne se modifient pas ici : ils passent par la réception, le transfert, la sortie et la vente.
- **Supprimer** (responsable de bureau) retire la fiche de stock **et la moto ou la batterie elle-même**, avec son historique de mouvements. Une moto qui a **une vente enregistrée** ne peut jamais être supprimée ainsi.

### 3.7 Historique des mouvements

Chaque article affiche ses mouvements, les plus récents d'abord. Chaque entrepôt a aussi son journal de mouvements. Types de mouvement rencontrés : `receive_bike`, `receive_battery`, `issue_to_owner` (avec la vente), `issue_to_station`, `transfer` (entrée et sortie), `return_to_warehouse` et `adjust` (correction des détails de l'article).

## 4. Erreurs et leur signification

| Code | Message affiché | Cause et solution |
|---|---|---|
| `inventory.warehouseNotFound` | Entrepôt introuvable | L'entrepôt n'existe pas. Choisir un entrepôt existant. |
| `inventory.warehouseInactive` | Entrepôt inactif — réception impossible | L'entrepôt est désactivé. Choisir un entrepôt actif ou le réactiver. |
| `inventory.duplicateBike` | Une moto avec cette immatriculation, ce châssis ou ce numéro de série existe déjà | Plaque, châssis ou numéro de série déjà utilisé. Vérifier les numéros. |
| `inventory.duplicateBattery` | Une batterie avec ce numéro de série existe déjà | Numéro de série déjà utilisé. Vérifier l'étiquette. |
| `inventory.notBike` | Cet enregistrement d'inventaire n'est pas une moto | La fiche est une batterie, pas une moto. Ouvrir la bonne fiche. |
| `inventory.notBattery` | Cet enregistrement d'inventaire n'est pas une batterie | La fiche est une moto, pas une batterie. Ouvrir la bonne fiche. |
| `inventory.batteryNotInStock` | Cette batterie n'est pas en stock à l'entrepôt | La batterie est en station ou sur une moto, ou hors stock. La retourner d'abord au stock, ou en choisir une autre. |
| `batteries.notAssignable` | Les batteries défectueuses, immobilisées, en maintenance ou retirées ne peuvent pas être affectées à une station ou une moto. Changez d'abord le statut. | La batterie est défectueuse, immobilisée, en maintenance ou retirée. Changer d'abord son statut. |
| `inventory.stationNotFound` | Station introuvable (id {stationId}) | La station n'existe pas. Choisir une station existante. |
| `inventory.bikeReturnRequiresStation` | Retournez une moto à l'entrepôt seulement après enregistrement en station (sans conducteur ni batterie) | La moto a encore un conducteur, ou n'a jamais fait d'échange. La faire d'abord enregistrer en station. |
| `inventory.warehouseBikeNoBattery` | Les motos en entrepôt ne peuvent pas avoir de batterie installée | La moto porte encore une batterie. Retirer d'abord la batterie. |
| `inventory.transferSameWarehouse` | Impossible de transférer le stock vers le même entrepôt | Source et destination identiques. Choisir une autre destination. |
| `inventory.transferItemNotInWarehouse` | Un ou plusieurs articles ne sont pas dans cet entrepôt | Certains articles ne sont pas dans l'entrepôt source (déjà déplacés ou sortis). Actualiser et resélectionner. |
| `inventory.bikeIssueRequiresSale` | Les motos en stock passent aux propriétaires par une vente. Enregistrez une vente et remettez la moto depuis Ventes. | Sortir une moto directement de l'inventaire n'est pas permis. Enregistrer une vente, puis faire la remise depuis Ventes. |
| `inventory.bikeHeldBySale` | Cette moto est réservée pour la vente {saleNumber} | La moto est réservée pour une vente. Annuler ou terminer d'abord cette vente. |
| `inventory.bikeHasSales` | Cette moto a une vente enregistrée ({saleNumber}) et ne peut pas être retirée | Une moto ayant une vente enregistrée ne peut pas être supprimée. La conserver pour l'historique. |
| `warehouses.hasStock` | Impossible de supprimer un entrepôt qui contient encore du stock | Suppression d'un entrepôt qui contient du stock. Transférer ou retourner d'abord le stock. |


Autres erreurs possibles :

| Statut | Message | Signification et solution |
|---|---|---|
| 403 | `Insufficient scope to read inventory` | Votre rôle ne peut pas voir l'inventaire (réservé au bureau). |
| 404 | `Inventory item with id N not found` / `Warehouse with id N not found` | Mauvais identifiant, ou l'article n'est plus en stock. |
| 400 | `warehouses.hasStock` : Impossible de supprimer un entrepôt qui contient encore du stock | Transférer d'abord le stock ailleurs. |

Voir le [catalogue des erreurs](../../reference/catalogue-erreurs.md) pour tous les codes.

## 5. Notes pour les développeurs

### Points d'accès

| Méthode et chemin | Permission | Rôle |
|---|---|---|
| `GET /inventory?kind=&warehouseId=` | `inventory:read` | Lister le stock (kind `bike` ou `battery`) |
| `GET /inventory/:id`, `GET /inventory/:id/movements` | `inventory:read` | Article et son historique |
| `POST /inventory/receive/bike` | `inventory:write` | Corps : `warehouseId`, `chassisNumber`, `model` ; facultatifs `plateNumber`, `image`, `status`, `notes` |
| `POST /inventory/receive/battery` | `inventory:write` | Corps : `warehouseId`, `serialNumber`, `model` ; facultatifs fabricant, OEM, capacité, type, SOC, SOH, cycles, tension, notes |
| `POST /inventory/:id/issue/bike` | `inventory:write` | **Toujours refusé** (`inventory.bikeIssueRequiresSale`). Utiliser la remise de vente |
| `POST /inventory/:id/issue/battery/station` | `inventory:write` | Corps : `stationId` |
| `POST /inventory/return/bike/:bikeId`, `POST /inventory/return/battery/:batteryId` | `inventory:write` | Retour en stock |
| `PATCH /inventory/:id` | `inventory:write` | Modifier les détails d'un article en stock |
| `DELETE /inventory/:id` | `inventory:delete` | Supprimer fiche et actif |
| `POST /warehouses/:id/transfer` | `warehouses:read` + `inventory:write` | Corps : `itemIds` (1 à 200), `toWarehouseId`, `notes` facultatif |
| `GET /warehouses/:id/movements` | entrepôts | Journal des mouvements, `limit` facultatif |

Documentation interactive : `/api/docs`.

### Notes

- Une moto est « en stock » quand elle n'a ni propriétaire, ni conducteur, ni batterie. Une batterie est « en stock » quand elle n'a pas de station et n'est pas montée sur une moto. La fiche d'inventaire suit automatiquement ces règles à chaque changement d'une moto ou d'une batterie.
- `POST /inventory/:id/issue/bike` existe encore dans l'API (avec son corps `ownerId`, `batteryId`, `userId`) mais ne renvoie que l'erreur « exige une vente ». Le vrai chemin est `POST /sales/:id/handover`.
- Une moto remise par une vente quitte le stock dans la même transaction que le changement de statut de la vente.

### Lacunes connues

- L'inventaire est **réservé au bureau**. Un opérateur d'échange ne voit pas le stock détenu par l'entrepôt.
- `TODO(owner): décrire votre procédure de réception (qui contrôle les numéros de série, photographies, évaluation de l'état) et votre routine d'inventaire physique.`
