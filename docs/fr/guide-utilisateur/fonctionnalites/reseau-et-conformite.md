# Stations, entrepôts, cartes NFC, infractions et incidents

> Public : utilisateurs (bureau, opérateurs d'échange, agents) et développeurs. Version anglaise : [../../../en/user-guide/features/network-and-compliance.md](../../../en/user-guide/features/network-and-compliance.md)

Cette page couvre le réseau (stations et entrepôts), les cartes NFC des conducteurs et les deux registres de conformité (infractions et incidents de batterie).

Pages liées : [Échanges de batteries](echanges-de-batteries.md), [Inventaire des entrepôts](inventaire.md), [Batteries et motos](batteries-et-motos.md), [Utilisateurs, rôles et accès](utilisateurs-et-roles.md), [Catalogue d'erreurs](../../reference/catalogue-erreurs.md).

## 1. Qui peut faire quoi

Les permissions sont `stations`, `warehouses`, `cards`, `violations` et `incidents` avec `:read`, `:write`, `:delete`. Les incidents ont aussi `incidents:review`.

| Rôle | Stations | Entrepôts | Cartes | Infractions | Incidents |
|---|---|---|---|---|---|
| admin | tout | tout | tout | tout | tout |
| office | lire, écrire | lire, écrire | lire, écrire | lire, écrire | lire |
| office_manager | + supprimer | + supprimer | + supprimer | + supprimer | lire, **examiner** |
| swapper | lire | non | lire | lire, écrire | lire, **écrire** (ouvrir et répondre) |
| agent | lire | non | lire, écrire | lire, écrire | non |
| viewer | lire | lire | lire | lire | lire |
| rider | lire | non | non | seulement comme déclarant ou auteur | non |
| owner | non | non | non | seulement comme déclarant ou auteur | non |

Les listes sont **restreintes** : un opérateur d'échange voit les infractions et incidents de sa station et ceux qu'il a déclarés. Les conducteurs et propriétaires (qui n'ont aucune permission sur les infractions par défaut) ne verraient que ce qui les concerne.

## 2. Stations

Une **station** est un point d'échange avec des batteries, une capacité de charge et des opérateurs d'échange.

### 2.1 Ajouter une station
Permission `stations:write`. **Réseau → Stations → Ajouter une station.**
- **Nom** (2 à 120 caractères, obligatoire). Facultatifs : adresse (500), capacité de charge (0 ou plus), modèle, photo, latitude et longitude.
- Le **code** est attribué automatiquement sous la forme `CO-SS-0001`, `CO-SS-0002`, … (maximum 9999). Le prochain code peut être prévisualisé.
- Le statut est `active` par défaut.
- Vous pouvez affecter un opérateur d'échange en même temps (onglet **Affecter échangeur**). Un opérateur d'échange est affecté depuis la station ou depuis sa fiche utilisateur, et il ne travaille que dans une station. S'il travaille déjà ailleurs, l'écran demande de confirmer le déplacement.

### 2.2 Modifier, désactiver, supprimer
Modifiez nom, adresse, position, capacité, modèle, photo ou statut (`active` / `inactive`). La suppression exige `stations:delete`. TODO(owner) : préciser ce qui doit arriver à une station qui a déjà des échanges. Le code ne contrôle rien ; la base de données peut refuser la suppression.

### 2.3 Batteries d'une station
Les batteries sont rattachées à une station depuis la liste Batteries ou depuis l'Inventaire (voir [Inventaire des entrepôts](inventaire.md)). Un opérateur d'échange voit les batteries *disponibles* de sa station pendant un échange.

## 3. Entrepôts

Un **entrepôt** est un lieu de stock de motos et de batteries (voir [Inventaire des entrepôts](inventaire.md)).

- **Ajouter** (`warehouses:write`) : **Flotte et inventaire → Entrepôts → Ajouter un entrepôt.** Nom (2 à 120, obligatoire), adresse, téléphone (40), notes (2000), latitude, longitude, statut `active` ou `inactive` facultatifs. Le code est automatique : `WH-0001`, `WH-0002`, …
- **Modifier** : n'importe lequel de ces champs.
- Un entrepôt **inactif** ne peut ni recevoir de stock ni être destination d'un transfert.
- **Supprimer** (`warehouses:delete`) : uniquement s'il est **vide**. Sinon : « Impossible de supprimer un entrepôt qui contient encore du stock ». Transférez d'abord le stock.
- **Historique des mouvements** : ouvrez l'entrepôt (exige `warehouses:read` et `inventory:read`). **Transférer** déplace des articles en stock vers un autre entrepôt actif (exige `inventory:write`).

## 4. Cartes NFC

Une carte permet à un conducteur (ou propriétaire qui conduit) de s'identifier à un échange, et à un agent de retrouver son portefeuille en la passant.

### 4.1 États
Une carte n'est utilisable que si son **statut est `active`** et qu'elle n'est **pas expirée**. Une carte bloquée ou expirée est refusée à l'échange.

### 4.2 Opérations (`cards:write`)
| Action | Effet |
|---|---|
| Émettre une carte | **Personnes et accès → Cartes → Émettre une carte NFC** : jeton (6 à 200 caractères), numéro de série (3 à 120), type (2 à 30), expiration facultative (dans le futur), conducteur facultatif. Le formulaire web est désactivé avec l'indication « Issue NFC cards using the app » : les cartes s'émettent depuis l'application mobile. |
| Assigner / Réassigner un conducteur | Lie la carte à un compte conducteur ou propriétaire actif. |
| Délier le conducteur | Détache la carte de son titulaire. Refusé si elle n'est pas liée. |
| Bloquer / Débloquer | Change le statut. À utiliser pour une carte perdue ou volée. |
| Modifier | Change jeton, série, type, statut, expiration (mettre null supprime l'expiration), titulaire. |
| Supprimer (`cards:delete`) | Retire la carte. |

Bloquer, débloquer et délier sont inscrits dans le journal d'audit.
Deux cartes ne peuvent pas avoir le même **jeton** ou **numéro de série**.

## 5. Infractions

Une **infraction** est un enregistrement de conformité ou de sécurité sur une personne, éventuellement à une station.

### 5.1 Enregistrer une infraction
Permission `violations:write`. **Infractions** (en bas du menu) **→ Enregistrer une infraction.**

| Champ | Règle |
|---|---|
| ID de suivi (Track ID) | obligatoire, 2 à 80 caractères, unique |
| Titre | obligatoire, 2 à 160 caractères |
| Motif | obligatoire, 2 à 2000 caractères |
| Survenue le | date et heure obligatoires |
| ID utilisateur déclarant | obligatoire, utilisateur existant |
| ID utilisateur auteur | obligatoire, utilisateur existant |
| ID station | facultatif, station existante |
| Gravité | `low`, `medium` (défaut), `high`, `critical` |
| Statut | `open` (défaut), `under_review`, `resolved`, `dismissed` |
| Photo | facultative |

### 5.2 Suivi
Modifiez une infraction pour changer son statut, sa gravité ou tout autre champ (`violations:write`). La suppression exige `violations:delete`. TODO(owner) : définir qui décide des sanctions et ce qui arrive à l'auteur (le système enregistre seulement ; il ne bloque ni ne sanctionne personne).

## 6. Incidents de batterie

Un **incident** est un signalement qu'une batterie d'une station est défectueuse ou endommagée. Un opérateur d'échange l'ouvre. Un examinateur (responsable ou admin) pose des questions, puis confirme le dommage ou classe l'incident.

### 6.1 Cycle de vie

| Statut | Sens | Étape suivante |
|---|---|---|
| `open` | Vient d'être signalé | L'examinateur pose une question, marque endommagée ou classe |
| `awaiting_swapper` | L'examinateur a posé une question | L'opérateur d'échange déclarant répond |
| `awaiting_review` | L'opérateur d'échange a répondu | L'examinateur redemande, marque endommagée ou classe |
| `damaged` | Dommage confirmé (clos) | Le pack est renvoyé à l'entrepôt |
| `dismissed` | Classé sans dommage (clos) | Le pack est libéré |

### 6.2 Ouvrir un incident (opérateur d'échange)
Seul un **opérateur d'échange affecté à une station** peut en ouvrir un. **Incidents batterie** (en bas du menu) **→ Signaler un incident batterie.**
1. Choisissez la batterie. Elle doit être à **votre** station, pas déjà défectueuse, et sans incident ouvert.
2. Décrivez le problème (2 à 4000 caractères). Ajoutez une photo.
3. Au besoin, liez un échange fait à votre station, si le dommage a été remarqué à une remise.
4. Envoyez.

Si le pack était *disponible* ou *en charge*, il passe tout de suite à **défectueux** : il ne peut plus être délivré.

### 6.3 Examen (responsable, admin)
Exige `incidents:review`.
- **Poser une question** : possible quand l'incident est `open` ou `awaiting_review`. Il passe à `awaiting_swapper`.
- **Marquer endommagée** : le pack est mis en défectueux et renvoyé à l'entrepôt comme stock, l'incident est clos avec une note de résolution. Refusé si le pack a quitté la station ou est monté sur une moto (terminez d'abord l'échange).
- **Classer** : clôt l'incident avec une note facultative (4000 caractères max.). Un pack encore défectueux à la station retrouve un statut normal selon sa charge.

### 6.4 Réponse (opérateur d'échange)
Quand le statut est `awaiting_swapper`, l'opérateur d'échange **déclarant** publie une réponse (1 à 4000 caractères). Le statut passe à `awaiting_review`. Personne ne peut publier une fois l'incident clos.

## 7. Erreurs attendues

| Code | Message | Cause et solution |
|---|---|---|
| `stations.uniqueCodeFailed` | Impossible d'attribuer un code station unique ; réessayez | Deux stations créées en même temps. Réessayez. |
| `stations.duplicateCode` | Une station avec ce code existe déjà | Code en double à la modification. |
| `stations.invalidUpdate` | La station n'a pas pu être mise à jour. | Mise à jour rejetée. Vérifiez les valeurs. |
| `warehouses.uniqueCodeFailed` | Impossible d'attribuer un code entrepôt unique ; réessayez | Réessayez. |
| `warehouses.hasStock` | Impossible de supprimer un entrepôt qui contient encore du stock | Transférez ou retirez le stock. |
| `cards.duplicateCard` | Une carte NFC avec ce jeton ou numéro de série existe déjà | Utilisez la carte existante. |
| `cards.cardNotLinked` | Cette carte n'est liée à aucun conducteur | Rien à délier. |
| `cards.expiryInPast` | La date d'expiration doit être dans le futur | Choisissez une date ultérieure. |
| `users.inactiveAccount` | Le compte utilisateur est désactivé et ne peut pas être affecté (id {userId}) | Réactivez l'utilisateur avant d'assigner une carte. |
| `violations.entityNotFound` | {label} introuvable (id {id}) | L'ID du déclarant ou de l'auteur n'existe pas. |
| `violations.stationNotFound` | Station introuvable (id {id}) | Mauvais ID de station. |
| `violations.duplicateTrackId` | Une infraction avec cet ID de suivi existe déjà | Choisissez un autre ID de suivi. |
| `incidents.batteryNotFound` | Batterie introuvable (id {batteryId}) | Mauvais ID de batterie. |
| `incidents.batteryWrongStation` | La batterie n'est pas à votre station assignée | Ne signalez que les packs de votre station. |
| `incidents.batteryAlreadyFaulty` | La batterie est déjà marquée défectueuse | Rien à signaler. |
| `incidents.openIncidentExists` | Un incident ouvert existe déjà pour cette batterie | Répondez à l'incident existant. |
| `incidents.swapNotFound` / `incidents.swapWrongStation` | Transaction d'échange introuvable (id {swapId}) / La transaction n'est pas à votre station | Choisissez un échange fait à votre station. |
| `incidents.trackIdFailed` | Impossible d'allouer un ID incident ; réessayez | Réessayez. |
| `incidents.alreadyClosed` | Cet incident est déjà clos | Plus aucune action possible. |
| `incidents.cannotPostMessage` | Vous ne pouvez pas publier de message sur cet incident dans son état actuel | Ce n'est pas votre tour (voir 6.1). |
| `incidents.batteryLeftStation` | La batterie n'est plus à la station signalée ; impossible de marquer endommagée | Classez l'incident, ou ramenez le pack. |
| `incidents.batteryMountedOnBike` | La batterie est sur une moto ; terminez l'échange avant de marquer endommagée | Terminez l'échange. |
| `incidents.batteryMissing` | Batterie introuvable | La fiche de la batterie a disparu. |
| 403, sans code | « Only swappers may open battery incidents » / « Swapper is not assigned to a station » / « Insufficient permissions … » (en anglais) | Utilisez un compte opérateur d'échange affecté à une station, ou un examinateur pour l'examen. |
| 404, sans code | Station / Warehouse / NFC card / Violation / Incident with id … not found (en anglais) | Mauvais ID, ou non visible pour vous. |

## 8. Notes pour les développeurs
- Stations : `GET /stations`, `GET /stations/next-code`, `GET /stations/:id`, `GET /stations/:id/available-batteries` (`swaps:operate`), `POST`, `PATCH /:id`, `DELETE /:id`.
- Entrepôts : `GET /warehouses`, `/next-code`, `/:id`, `/:id/movements`, `POST /:id/transfer`, `POST`, `PATCH`, `DELETE`.
- Cartes : `GET /cards`, `/:id`, `POST`, `PATCH`, `POST /:id/block`, `/unblock`, `/unlink`, `DELETE`. Règle d'usage : `cards/card-usability.ts` (`assertCardUsable`).
- Infractions : `GET /violations`, `/:id`, `POST`, `PATCH`, `DELETE`.
- Incidents : `GET /incidents`, `/:id`, `POST`, `POST /:id/messages`, `POST /:id/mark-damaged`, `POST /:id/dismiss`.
- Portées de lecture (`auth/read-scope.ts`) : les opérateurs d'échange sont limités à leur station, les participants à leurs propres enregistrements.
- Le statut d'une station est `active` ou `inactive` dans l'application, mais le serveur accepte tout texte de 20 caractères maximum.

## 9. Limites connues
- Les cartes ne peuvent pas être émises depuis le formulaire web (mobile uniquement).
- La suppression d'une station n'a aucun contrôle métier.
- Le serveur accepte n'importe quel texte de statut de station ; le web n'utilise que `active` / `inactive`.
- Une infraction désigne le déclarant et l'auteur par ID numérique, peu pratique à saisir à la main.
- Les infractions n'ont pas de flux de traitement au-delà du champ statut.

## 10. TODO(owner)
- TODO(owner) : politique pour les cartes perdues ou volées et durée de validité par défaut.
- TODO(owner) : qui examine les incidents et quel délai de réponse.
- TODO(owner) : processus des infractions : barème de gravité et sanctions.
- TODO(owner) : que faire d'une station qui ferme définitivement.
