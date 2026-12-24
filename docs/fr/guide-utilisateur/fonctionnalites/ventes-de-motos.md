# Ventes de motos

> Public : utilisateurs (responsables des ventes, responsables de bureau, propriétaires de flotte) et développeurs. Version anglaise : [../../../en/user-guide/features/bike-sales.md](../../../en/user-guide/features/bike-sales.md)

## 1. Présentation

Une **vente** est le moyen par lequel une moto passe du stock d'entrepôt à un **propriétaire de flotte**. Un **responsable des ventes** enregistre la vente, encaisse les paiements de l'acheteur, et **remet la moto** une fois assez payé. L'acheteur peut payer comptant, ou verser un **acompte** puis le reste en **échéances**.

La vente garde la moto **réservée** (personne d'autre ne peut la vendre) jusqu'à la remise. À la remise, la moto sort du stock, une batterie du stock y est montée, et éventuellement un conducteur lui est affecté.

Chaque vente porte un numéro du type `SL-2026-000001` (préfixe `SALE_PREFIX`, année, séquence). Les montants sont dans la devise du système, qui est **USD** dans le code actuel. `TODO(owner): confirmer la devise de vente.`

Voir aussi : [Inventaire des entrepôts](inventaire.md), [Batteries et motos](batteries-et-motos.md), [Agents et recharges](agents-et-recharges.md) (comment le portefeuille d'un propriétaire est alimenté).

## 2. Cycle de vie

```
reserved ──(remise, acompte/total payé)──▶ delivered ──(dernier paiement)──▶ paid_off
    │            └──(remise, déjà entièrement payée)──────────────────────────▶ paid_off
    └──(annulation, avant la remise uniquement)──▶ cancelled
```

| Statut | Signification |
|---|---|
| `reserved` | Enregistrée ; la moto en stock est réservée pour cet acheteur. Les paiements sont acceptés. Prix, plan, conducteur, garantie et notes sont encore modifiables (voir 4.3). |
| `delivered` | Moto remise ; des échéances restent dues. Les paiements sont acceptés. |
| `paid_off` | Entièrement payée et remise. |
| `cancelled` | Abandonnée avant la remise ; la moto est libérée et retourne au stock. |

Une vente **ne peut pas être annulée après la remise**.

## 3. Qui peut faire quoi

| Action | Permission | Rôles par défaut |
|---|---|---|
| Voir les ventes | `sales:read` | `sales_manager`, `office`, `office_manager`, `viewer`, `admin` (toutes) ; `owner` (seulement les ventes de sa flotte) |
| Enregistrer ou modifier une vente, enregistrer un paiement | `sales:write` | `sales_manager`, `office_manager` |
| Remettre une moto | `sales:handover` | `sales_manager`, `office_manager` |
| Annuler une vente | `sales:cancel` | `sales_manager`, `office_manager` |

`TODO(owner): confirmer que ces rôles correspondent à votre production.`

## 4. Mode d'emploi

### 4.1 Enregistrer une vente

1. Choisir l'**acheteur**, un propriétaire de flotte **actif**.
2. Choisir la **moto**. Elle doit être **en stock d'entrepôt** et **pas déjà réservée** par une autre vente.
3. Saisir le **prix catalogue** et une **remise** facultative. Le prix après remise doit être supérieur à zéro. Les montants ont 2 décimales au plus.
4. Choisir le **plan de paiement** :
   - **Comptant :** tout le prix est dû avant la remise. Laisser vides l'acompte et les champs d'échéances.
   - **Échéances :** saisir un **acompte** (de 0 jusqu'au total exclu), le **montant d'une échéance**, la **fréquence** (quotidienne, hebdomadaire ou mensuelle), le **nombre d'échéances** (1 à 1000) et la **date de première échéance**. Les échéances doivent couvrir exactement le solde financé (total − acompte) : la dernière prend ce qui reste et doit être supérieure à zéro.
5. Facultativement : le **conducteur prévu** (un conducteur de la flotte du propriétaire, ou l'utilisateur du propriétaire lui-même s'il conduit la moto), une **garantie** (0 à 120 mois à partir de la remise) et des notes (1000 caractères au plus).
6. Enregistrer. La moto est réservée, la vente est `reserved`, et vous êtes enregistré comme responsable des ventes.

**Exemple : plan à échéances.** Prix catalogue 1 500, remise 100, donc total 1 400. Acompte 200, donc 1 200 financés. Échéances de 500, mensuelles, 3 au total, première le 1er mars : 500, 500 et 200 (la dernière prend le reste), dues les 1er mars, 1er avril et 1er mai.

### 4.2 Enregistrer un paiement

Saisir le **montant** (2 décimales au plus) et le **mode** :

| Mode | Référence exigée | Effet |
|---|---|---|
| `cash` (espèces) | Le numéro de reçu | Enregistré dans le grand livre comme paiement de vente |
| `mobile_money` | La référence de transaction du prestataire | Idem |
| `bank_transfer` (virement) | La référence bancaire | Idem |
| `wallet` (portefeuille) | Aucune | Débite le **portefeuille de flotte du propriétaire** (celui que les agents rechargent). Il doit contenir assez d'argent. |

Règles :
- Les paiements sont acceptés tant que la vente est `reserved` ou `delivered`.
- Un paiement **ne peut pas dépasser ce qui reste dû** (total − déjà payé).
- Quand une vente **remise** est entièrement payée, elle passe automatiquement à `paid_off`.
- Si la même requête est renvoyée avec la même clé, la vente revient inchangée et rien n'est débité deux fois.

### 4.3 Modifier une vente

Seulement tant qu'elle est `reserved` :
- **Prix et plan** modifiables **jusqu'au premier paiement**. Ensuite ils sont verrouillés : annuler et revendre.
- **Conducteur, garantie et notes** modifiables jusqu'à la remise.

### 4.4 Remettre la moto

La remise exige :
- que le **paiement requis pour la remise** soit reçu : le **prix complet** (plan comptant) ou l'**acompte** (plan à échéances). Sinon le système indique le montant requis et le montant reçu ;
- une **batterie du stock d'entrepôt** à monter sur la moto (elle reste un actif de la société) ;
- éventuellement un **conducteur** (par défaut celui prévu à la vente ; on peut n'en choisir aucun).

En une seule opération, le système : rattache la moto au propriétaire (statut de moto `reserved`, ou `active` si un conducteur est affecté), monte la batterie, affecte le conducteur (en libérant l'autre moto qu'il avait), et consigne un mouvement `issue_to_owner` lié à la vente. La vente devient `delivered`, ou `paid_off` si elle était déjà entièrement payée.

**Propriétaire qui conduit.** Si le conducteur est l'utilisateur du propriétaire lui-même, le propriétaire est marqué propriétaire-exploitant : les **échanges sont alors facturés au portefeuille de flotte** (voir [Échanges de batteries](echanges-de-batteries.md)).

### 4.5 Annuler une vente

Seulement avant la remise. Saisir un **motif** (3 à 500 caractères). Cocher **remboursement** pour annuler **chaque paiement** dans le grand livre (le montant payé de la vente revient à 0). Sans cette option, la vente est annulée mais les paiements restent enregistrés comme encaissés. La moto est libérée et retourne au stock.

`TODO(owner): indiquer votre politique sur les acomptes des ventes annulées (remboursement total, partiel, conservé) et qui l'autorise.`

### 4.6 Retards et impayés

Pour les ventes à échéances, le système **calcule** ce qui aurait dû être payé à ce jour (acompte + échéances échues) et le compare à ce qui a été payé :

- *Dû à ce jour*, *solde*, *montant en retard*, *prochaine échéance* et *jours de retard* figurent sur la vente.
- **Rien n'est en retard avant la remise** : jusque-là, l'acompte est une condition de la remise, pas une dette.
- La liste peut être filtrée sur les ventes **en retard** (remises, avec des échéances dépassées).

Le détail de la vente montre aussi le calendrier complet des échéances, les paiements et remboursements, et les mouvements de remise.

`TODO(owner): décrire le suivi des impayés (relances, délai de grâce, reprise de la moto).`

## 5. Erreurs et leur signification

| Code | Message affiché | Cause et solution |
|---|---|---|
| `sales.ownerNotFound` | Propriétaire introuvable (id {ownerId}) | L'acheteur n'existe pas. Choisir un propriétaire existant. |
| `sales.ownerInactive` | Ce propriétaire n'est pas actif | Le propriétaire est désactivé. Le réactiver d'abord. |
| `sales.bikeNotFound` | Moto introuvable (id {bikeId}) | La moto n'existe pas. |
| `sales.bikeNotInStock` | La moto {plateNumber} n'est pas en stock entrepôt | La moto est déjà chez un propriétaire ou hors entrepôt. Choisir une moto en stock. |
| `sales.bikeAlreadyHeld` | Cette moto est déjà réservée pour la vente {saleNumber} | Une autre vente réservée détient cette moto. Annuler cette vente ou choisir une autre moto. |
| `sales.totalNotPositive` | Le prix après remise doit être supérieur à zéro | La remise égale ou dépasse le prix catalogue. Réduire la remise. |
| `sales.amountPrecision` | Les montants ont au plus deux décimales | Un montant a plus de 2 décimales. L'arrondir. |
| `sales.instalmentTermsRequired` | Un plan échelonné nécessite un acompte, un montant d'échéance, une fréquence, un nombre et une première échéance | Un plan à échéances manque de : acompte, montant d'échéance, fréquence, nombre, première échéance. Tout renseigner. |
| `sales.instalmentTermsNotAllowed` | Une vente au comptant n'a pas d'échéances | Des champs d'échéances ont été envoyés sur une vente comptant. Les retirer. |
| `sales.depositOutOfRange` | L'acompte doit être positif ou nul et inférieur au prix total | Acompte négatif, ou pas inférieur au total (plan à échéances), ou différent du total (plan comptant). Corriger l'acompte. |
| `sales.instalmentsDoNotCoverBalance` | Les échéances doivent couvrir le solde financé ({financed}), la dernière étant supérieure à zéro | Montant × nombre d'échéances ne couvre pas le solde financé, ou il y en a trop et la dernière serait nulle. Ajuster le montant ou le nombre. |
| `sales.invalidStatusTransition` | Une vente {from} ne peut pas passer à {to} | L'action n'est pas permise dans le statut actuel de la vente (par exemple annuler après remise). Vérifier le statut. |
| `sales.notEditable` | Seules les ventes réservées peuvent être modifiées | Modification d'une vente qui n'est plus `reserved`. Seules les ventes réservées sont modifiables. |
| `sales.termsLockedAfterPayment` | Le prix et le plan ne peuvent plus changer après un paiement. Annulez et revendez. | Prix ou plan modifié après un paiement. Annuler (avec remboursement si besoin) et enregistrer une nouvelle vente. |
| `sales.paymentExceedsBalance` | Le paiement dépasse le solde restant ({outstanding}) | Le paiement dépasse ce qui reste dû. Saisir au plus le solde restant. |
| `sales.nothingOwed` | Rien n'est dû sur cette vente | La vente est déjà entièrement payée. |
| `sales.closed` | Cette vente n'accepte plus de paiements ({status}) | Paiement sur une vente annulée. Les paiements ne sont plus acceptés. |
| `sales.handoverPaymentShort` | La remise nécessite {required} payés ; {paid} reçus à ce jour | Pas assez payé pour la remise (prix complet, ou acompte pour les échéances). Enregistrer le paiement manquant. |
| `sales.ownerWalletMissing` | Ce propriétaire n'a pas de portefeuille | Paiement par portefeuille alors que le propriétaire n'en a pas. Utiliser un autre mode ou créer le portefeuille. |
| `ledger.salePaymentReferenceRequired` | Les paiements en espèces nécessitent le numéro de reçu ; les paiements mobile money et virement bancaire nécessitent leur référence | Aucune référence sur un paiement espèces, mobile money ou virement. Saisir le numéro de reçu ou la référence du prestataire. |
| `ledger.salePaymentCurrencyMismatch` | La devise du paiement ne correspond pas à la vente | La devise du paiement diffère de celle de la vente. Contacter un administrateur. |
| `ledger.insufficientWalletBalance` | Solde portefeuille insuffisant | Paiement par portefeuille mais le portefeuille de flotte est insuffisant. Le recharger (agents) ou utiliser un autre mode. |
| `sales.idempotencyKeyReused` | Cette requête a déjà servi pour une autre vente ou un autre paiement | Une clé de nouvelle tentative a été réutilisée avec d'autres données (HTTP 409). Utiliser une nouvelle clé. |


Autres erreurs possibles :

| Statut | Message | Signification et solution |
|---|---|---|
| 403 | `Insufficient scope to read sales` | Votre rôle ne peut pas voir les ventes. |
| 404 | `Sale with id N not found` | Mauvais identifiant, ou elle appartient à une autre flotte (un propriétaire ne voit que les siennes). |
| 409 | `sales.idempotencyKeyReused` | Une clé de nouvelle tentative a été réutilisée pour une autre vente ou un autre paiement. Utiliser une nouvelle clé. |

Voir le [catalogue des erreurs](../../reference/catalogue-erreurs.md) pour tous les codes.

## 6. Notes pour les développeurs

### Points d'accès

| Méthode et chemin | Permission | Rôle |
|---|---|---|
| `GET /sales` | `sales:read` | Liste, plus récentes d'abord. Filtres : `status`, `ownerId`, `salesManagerId`, `bikeId`, `overdue=true`. Les propriétaires sont limités à leur flotte. |
| `GET /sales/:id` | `sales:read` | Vente avec paiements, calendrier, retards et mouvements de remise |
| `POST /sales` | `sales:write` | Corps : `ownerId`, `bikeId`, `paymentPlan`, `listPrice` ; facultatifs `discountAmount`, `depositAmount`, `instalmentAmount`, `instalmentFrequency`, `instalmentCount`, `firstDueDate`, `warrantyMonths`, `notes`, `riderUserId`, `idempotencyKey` (100 caractères au plus) |
| `PATCH /sales/:id` | `sales:write` | Modifier une vente `reserved` |
| `POST /sales/:id/payments` | `sales:write` | Corps : `amount`, `method`, `reference`, `idempotencyKey` facultatif |
| `POST /sales/:id/handover` | `sales:handover` | Corps : `batteryId`, `riderUserId` facultatif (`null` = pas de conducteur) |
| `POST /sales/:id/cancel` | `sales:cancel` | Corps : `reason`, `refund` facultatif |

Documentation interactive : `/api/docs`.

### Notes

- **Idempotence.** La création et le paiement acceptent une clé client, propre à chaque utilisateur connecté. Une nouvelle tentative renvoie le résultat d'origine ; réutiliser une clé avec une autre moto/propriétaire ou un autre montant/mode renvoie **409** `sales.idempotencyKeyReused`.
- **Concurrence.** Créer une vente verrouille la ligne de stock de la moto : deux ventes en concurrence pour la même moto ne peuvent pas réussir toutes les deux. Paiements et remise verrouillent la ligne de la vente.
- **Grand livre.** Un paiement enregistre une transaction `bike_sale_payment` créditée au compte de revenu **Bike Sales** (ou débitée du portefeuille du propriétaire pour les paiements `wallet`). Un remboursement annule chaque paiement dans sa propre transaction et ajoute une ligne de paiement `refund`. Les espèces exigent un numéro de reçu, mobile money et virement exigent leur référence (`ledger.salePaymentReferenceRequired`).
- **Les retards sont calculés, pas stockés.** Le filtre des retards s'exécute donc en mémoire sur les ventes remises.
- **Calendrier.** Les échéances mensuelles se calent sur le dernier jour du mois (31 janvier + 1 mois = 28/29 février). Les dates sont en UTC.
- **Règles de modification.** Passer une vente au plan comptant supprime les champs d'échéances et fixe l'acompte au total.

### Lacunes connues

- Il n'existe pas de point d'accès pour **reprendre une moto remise** ni pour la reprise en cas d'impayé. Une moto remise ne retourne au stock que par le retour d'inventaire, qui exige l'absence de conducteur et de batterie.
- Annuler sans `refund` laisse le montant payé sur la vente et l'argent en comptabilité. Le code ne dit pas où il doit aller.
