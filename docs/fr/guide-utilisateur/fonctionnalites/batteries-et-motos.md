# Batteries et motos

> Public : utilisateurs (bureau, opérateurs d'échange, propriétaires de flotte) et développeurs. Version anglaise : [../../../en/user-guide/features/batteries-and-bikes.md](../../../en/user-guide/features/batteries-and-bikes.md)

Liens : [Inventaire des entrepôts](inventaire.md) (entrée des motos et batteries en stock) et [Ventes de motos](ventes-de-motos.md).

## 1. Présentation

Les **motos** (bikes) et les **batteries** (packs) sont les deux actifs physiques du service. Le système sait toujours où se trouve chacun :

- Une **moto** est à l'**entrepôt**, chez un **propriétaire de flotte**, ou utilisée par un **conducteur**.
- Une **batterie** est à l'**entrepôt**, dans une **station**, ou **montée sur une moto**.

La plupart des mouvements ne se font pas à la main. Le stock entre et sort par l'**inventaire**, et les batteries passent entre stations et motos par les **échanges** (voir [Échanges de batteries](echanges-de-batteries.md)). Cette page décrit les fiches, leurs statuts, et le peu de choses que l'on peut modifier directement.

## 2. Motos

### 2.1 Le statut suit celui qui détient la moto

On ne choisit normalement pas le statut d'une moto. Il suit les champs propriétaire et conducteur :

| Situation | Statut |
|---|---|
| Pas de propriétaire (stock entrepôt) | `available` |
| Remise à un propriétaire de flotte, pas encore de conducteur | `reserved` |
| Affectée à un conducteur | `active` |

### 2.2 Contenu d'une fiche moto

Immatriculation, numéro de châssis (facultatif), numéro de série, modèle, image, propriétaire, conducteur, et batterie actuellement montée. **L'immatriculation et le numéro de série doivent être uniques.**

### 2.3 Règles

1. **Un conducteur exige d'abord un propriétaire.** Remettre la moto à un propriétaire de flotte, puis lui affecter un conducteur. Le conducteur doit appartenir à **la flotte de ce même propriétaire**. Un utilisateur de type propriétaire peut conduire une moto de sa propre flotte. Le compte du conducteur doit être actif.
2. **Un conducteur exige une batterie sur la moto.** On ne peut pas donner une moto à un conducteur tant qu'elle n'a pas de batterie installée.
3. **Les motos en entrepôt n'ont pas de batterie.** Une moto sans propriétaire ne peut pas avoir de batterie.
4. **Une moto par conducteur.** Affecter un conducteur à une moto libère automatiquement l'autre moto qu'il avait, qui retourne à son propriétaire (statut `reserved`).
5. **La batterie d'une moto en service ne change que par un échange.** On ne remplace pas une batterie en modifiant la moto. Voir la section 3.3 pour la seule exception, la première installation.
6. **Une moto ne peut pas retourner à l'entrepôt** tant qu'un conducteur lui est affecté ou qu'une batterie y est installée, et seulement si elle a déjà fait au moins un échange. `TODO(owner): confirmer que cette règle de retour à l'entrepôt correspond à votre exploitation.`

### 2.4 Vie typique d'une moto

1. **Réceptionner** la moto à l'entrepôt (Inventaire). Elle est `available`.
2. La **remettre** à un propriétaire de flotte (lié à une vente dans le processus actuel). Elle devient `reserved`.
3. **Installer une première batterie** (section 3.3).
4. **Affecter un conducteur.** Elle devient `active`.
5. Ensuite, les changements de batterie se font par échanges.

### 2.5 Qui peut faire quoi (motos)

| Action | Permission | Rôles par défaut |
|---|---|---|
| Voir les motos | `bikes:read` | Rôles de bureau (toutes) ; `owner` (les motos de sa flotte) ; `swapper` (motos qu'il ou sa station ont servies) ; `agent` (seulement une moto qui lui est affectée) |
| Modifier une moto | `bikes:write` | `office`, `office_manager` |
| Supprimer une moto | `bikes:delete` | `office_manager` |
| Créer une moto directement | admin uniquement | `admin`. Normalement, les motos entrent par **Inventaire → réception**. |

`TODO(owner): confirmer que ces rôles correspondent à votre production.`

### 2.6 Erreurs (motos)

| Code | Message affiché | Cause et solution |
|---|---|---|
| `bikes.assignOwnerBeforeRider` | Affectez un propriétaire de flotte avant d'attribuer un conducteur | Un conducteur a été affecté à une moto sans propriétaire. Sortir d'abord la moto vers un propriétaire de flotte. |
| `bikes.ownerNotFound` | Propriétaire introuvable (id {ownerId}) | Le propriétaire n'existe pas. Vérifier le propriétaire. |
| `bikes.warehouseNoBatteryOnCreate` | Les motos en entrepôt ne peuvent pas être créées avec une batterie installée | Création d'une moto sans propriétaire avec une batterie. La créer sans batterie. |
| `bikes.warehouseNoBattery` | Les motos en entrepôt ne peuvent pas avoir de batterie installée | La modification laisserait une moto sans propriétaire avec une batterie. Retirer d'abord la batterie (échange ou retour). |
| `bikes.duplicateIdentity` | Une moto avec cette immatriculation ou ce numéro de série existe déjà | Immatriculation ou numéro de série déjà utilisé par une autre moto. Vérifier l'immatriculation et le numéro de série. |
| `bikes.riderRequiresBattery` | Une batterie doit être installée sur la moto avant d'y affecter un conducteur | Un conducteur est affecté à une moto sans batterie. Installer la première batterie, puis affecter le conducteur. |
| `bikes.batteryViaSwapOnly` | Installez ou retirez les batteries sur les motos uniquement via une opération d'échange | Le champ batterie de la moto a été modifié. Utiliser la modification de la batterie pour la première installation, puis les échanges. |
| `fleet.riderWrongOwner` | Le conducteur n'appartient pas à ce propriétaire de moto | Le conducteur appartient à une autre flotte, ou à aucune. Choisir un conducteur de la flotte de ce propriétaire. |
| `fleet.ownerAccountMismatch` | Le compte propriétaire ne correspond pas au propriétaire de la moto | L'utilisateur de type propriétaire n'est pas le propriétaire de cette moto. Utiliser le compte du propriétaire de la moto. |
| `fleet.assignedMustBeRiderOrOwner` | L'utilisateur affecté doit être conducteur ou propriétaire | L'utilisateur affecté n'est ni conducteur ni propriétaire. Choisir un compte conducteur ou propriétaire. |
| `users.inactiveAccount` | Le compte utilisateur est désactivé et ne peut pas être affecté (id {userId}) | Le compte utilisateur est désactivé. Le réactiver d'abord. |


## 3. Batteries

### 3.1 Statuts

| Statut | Signification | Règle |
|---|---|---|
| `available` | En stock ou sur l'étagère d'une station, chargée. | En station, une batterie est disponible quand sa charge est **supérieure à 80 %**. |
| `charging` | En station, pas encore assez chargée. | **Exige une station.** |
| `in_use` | Montée sur une moto, ou réservée en station pour un échange ouvert. | **Exige une moto** (ou un échange ouvert). |
| `faulty` | Hors service. | Ne peut pas être placée en station ni sur une moto. |
| `grounded` | Hors service. | Idem. |
| `maintenance` | Hors service. | Idem. |
| `retired` | Définitivement hors service. | Idem. |

Quand la charge d'une batterie en station est mise à jour, le système fixe lui-même `available` ou `charging` selon la règle des 80 %, sauf si elle est `in_use` ou hors service. Pour remettre en service une batterie, changer d'abord son statut pour un statut autre que les statuts hors service.

### 3.2 Contenu d'une fiche batterie

Numéro de série (**unique**), fabricant, OEM, modèle, capacité, type (`lithium` par défaut), statut, état de charge (SOC, 0 à 100, 100 par défaut), état de santé (SOH, 0 à 100, 100 par défaut), nombre de cycles, tension, et emplacement (station ou moto). Le nombre de cycles augmente de un chaque fois qu'un échange place la batterie sur une moto.

### 3.3 Où peut être une batterie, et comment elle circule

```
Entrepôt ──(affectation à une station)──▶ Étagère de station ──(échange)──▶ Sur une moto ──(échange)──▶ Étagère de station
Entrepôt ──(première installation, avant tout échange sur cette moto)──▶ Sur une moto
```

- **Entrepôt → station :** permis **seulement tant que la batterie est en stock entrepôt**, et si son statut n'est pas hors service.
- **Entrepôt → moto (première installation) :** permis seulement pour une moto qui a déjà un **propriétaire**, n'a **aucune autre batterie** et n'a **jamais terminé d'échange**. La batterie doit être en stock entrepôt (pas en station).
- **Tout le reste** (station ⇄ moto) se fait **uniquement par échanges**. Modifier une batterie pour la déplacer entre une station et une moto est refusé.
- Une batterie ne peut pas être à la fois sur une moto et dans une station.
- **Retour à l'entrepôt :** la batterie quitte la station ou la moto et devient `available` ; une batterie hors service garde son statut.

### 3.4 Retrouver une batterie

Par **numéro de série**, ce qu'utilise l'opérateur en station. Un opérateur voit les batteries de sa station, celles qui sont `in_use`, et celles montées sur des motos servies à sa station. Toute autre batterie est signalée comme introuvable.

### 3.5 Qui peut faire quoi (batteries)

| Action | Permission | Rôles par défaut |
|---|---|---|
| Voir les batteries | `batteries:read` | Rôles de bureau (toutes) ; `swapper` (celles de sa station, dans la portée ci-dessus). Propriétaires, agents et conducteurs ne peuvent pas lister les batteries. |
| Modifier une batterie | `batteries:write` | `office`, `office_manager` |
| Supprimer une batterie | `batteries:delete` | `office_manager` |
| Créer une batterie directement | admin uniquement | `admin`. Normalement, les batteries entrent par **Inventaire → réception**. Une nouvelle batterie est `available` et ne peut pas être créée `charging`, `in_use` ni déjà en station. |

### 3.6 Erreurs (batteries)

| Code | Message affiché | Cause et solution |
|---|---|---|
| `batteries.serialQueryRequired` | Le paramètre serialNumber est requis | La recherche par numéro de série est vide. Saisir ou scanner le numéro de série. |
| `batteries.duplicateSerial` | Une batterie avec ce numéro de série existe déjà | Numéro de série déjà utilisé. Vérifier l'étiquette. |
| `batteries.bikeAndStation` | Une batterie ne peut pas être sur une moto et une station en même temps | Une moto et une station ont été envoyées ensemble. N'en envoyer qu'une. |
| `batteries.bikeHasDifferentBattery` | Cette moto a déjà une autre batterie. Retirez-la avant d'assigner ce pack. | La moto a déjà une autre batterie, ou la batterie est sur une autre moto. Retirer d'abord l'autre batterie. |
| `batteries.warehouseBikeInstall` | Impossible d'installer une batterie sur une moto encore en stock entrepôt. Sortez-la d'abord vers une flotte. | La moto n'a pas de propriétaire (stock entrepôt). Sortir d'abord la moto vers une flotte. |
| `batteries.stationRequiresInventory` | Affectez une batterie à une station uniquement lorsqu'elle est en stock entrepôt | La batterie n'est pas en stock entrepôt (déjà en station ou sur une moto). La retourner d'abord à l'entrepôt. |
| `batteries.bikeViaSwapOnly` | Déplacez les batteries entre stations et motos uniquement via une opération d'échange | Déplacement d'une batterie entre station et moto par modification, ou installation sur une moto ayant déjà fait un échange. Passer par un échange. |
| `batteries.notAssignable` | Les batteries défectueuses, immobilisées, en maintenance ou retirées ne peuvent pas être affectées à une station ou une moto. Changez d'abord le statut. | Le statut de la batterie est défectueux, immobilisé, maintenance ou retiré. Changer d'abord le statut. |
| `batteries.chargingRequiresStation` | Le statut « en charge » exige une affectation à une station. | Statut `charging` sur une batterie sans station. Affecter une station, ou choisir un autre statut. |
| `batteries.inUseRequiresBike` | Le statut « en utilisation » exige une affectation à une moto. | Statut `in_use` sur une batterie ni montée ni réservée. La monter sur une moto, ou choisir un autre statut. |


## 4. Autres erreurs possibles

| Statut | Message | Signification et solution |
|---|---|---|
| 403 | `Insufficient scope to read batteries` / `…to list bikes` | Votre rôle peut utiliser la fonction mais pas sur ces données (par exemple un propriétaire qui liste les batteries). |
| 403 | `Swapper is not assigned to a station` | Un compte opérateur sans station ne peut pas lire batteries ni motos. Demander au bureau de lui en affecter une. |
| 404 | `Bike with id N not found` / `Battery with id N not found` | Mauvais identifiant, ou non visible pour vous. |
| 404 | `No battery found with this serial number` | Vérifier le numéro de série. Les batteries hors de votre station et non montées sur une moto visible apparaissent aussi comme introuvables. |
| 400 | `validation.failed` | Un champ est invalide (par exemple un SOC hors de 0 à 100). |

Voir le [catalogue des erreurs](../../reference/catalogue-erreurs.md) pour tous les codes.

## 5. Notes pour les développeurs

### Points d'accès

| Méthode et chemin | Permission | Rôle |
|---|---|---|
| `GET /bikes`, `GET /bikes/:id` | `bikes:read` | Liste (paginée, limitée selon le rôle) et lecture |
| `POST /bikes` | `system:admin` | Création. Impossible avec un conducteur ou une batterie |
| `PATCH /bikes/:id` | `bikes:write` | Modification. Un changement de propriétaire/conducteur recalcule le statut |
| `DELETE /bikes/:id` | `bikes:delete` | Suppression définitive (l'image stockée est aussi supprimée) |
| `GET /batteries`, `GET /batteries/:id` | `batteries:read` | Liste (paginée, limitée selon le rôle) et lecture |
| `GET /batteries/serial/:serial` | `batteries:read` | Recherche par numéro de série (début d'un échange) |
| `POST /batteries` | `system:admin` | Création (entrepôt) |
| `PATCH /batteries/:id` | `batteries:write` | Modifie champs, statut, SOC ; `stationId` déplace vers ou depuis une station ; `bikeId` monte (non nul) ou détache (nul) |
| `DELETE /batteries/:id` | `batteries:delete` | Suppression définitive |

Documentation interactive : `/api/docs`.

### Notes

- Dans `PATCH /batteries/:id`, envoyer ensemble un `bikeId` non nul et un `stationId` non nul est refusé. Omettre les deux laisse l'emplacement inchangé.
- Changer l'emplacement ou le statut d'une batterie garde la **fiche d'inventaire** de l'entrepôt synchronisée (une batterie en stock a un article d'inventaire ; en sortir le clôt).
- Une moto sans propriétaire, conducteur ni batterie est considérée comme du stock d'entrepôt.
- Les listes sont paginées par curseur. Les listes de motos d'un opérateur sont fusionnées depuis deux requêtes et paginées en mémoire.
- Modifier directement `bikes.currentBatteryId` est refusé sauf s'il est inchangé : utiliser un `PATCH` de la batterie pour la première installation, puis les échanges.

### Lacunes connues

- `POST /bikes` ne peut pas créer une moto avec un conducteur (il faudrait une batterie, et on ne peut pas installer de batterie à la création). C'est cohérent avec le flux de réception, mais surprenant si on essaie à la main.
- `TODO(owner): décrire votre pratique d'étiquetage physique (comment les numéros de série et plaques sont étiquetés et vérifiés à la réception).`
