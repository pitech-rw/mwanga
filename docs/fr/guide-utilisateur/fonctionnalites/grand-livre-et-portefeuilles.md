# Grand livre, portefeuilles et rapprochement

> Public : utilisateurs (responsables de bureau, finance) et développeurs. Version anglaise : [../../../en/user-guide/features/ledger-and-wallets.md](../../../en/user-guide/features/ledger-and-wallets.md)

Chaque mouvement d'argent dans Mwanga (rechargements de float, ventes de crédit par les agents, frais d'échange, paiements de ventes de motos, commissions) est enregistré dans un **grand livre en partie double**. Cette page explique les comptes, les types de transactions, l'entrée de l'argent de la société, les rapports de rapprochement et les erreurs possibles.

Pages liées : [Agents et recharges](agents-et-recharges.md), [Échanges de batteries](echanges-de-batteries.md), [Ventes de motos](ventes-de-motos.md), [Catalogue d'erreurs](../../reference/catalogue-erreurs.md).

## 1. Concepts

| Terme | Signification |
|---|---|
| **Portefeuille** | Solde détenu par un conducteur, un propriétaire (portefeuille de flotte) ou un agent (float). |
| **Compte société** | Compte bancaire ou de caisse réel de la société (nom, banque, numéro). |
| **Compte système** | Compte interne fixe (revenu, TVA, charge, compensation), créé automatiquement au démarrage. |
| **Transaction du grand livre** | Un mouvement d'argent d'au moins deux lignes. Total des débits = total des crédits. |
| **Solde en cache** | Solde stocké sur chaque portefeuille/compte, mis à jour à chaque transaction. |

Les montants sont stockés en centimes entiers, avec au plus 2 décimales. La devise par défaut est l'USD.

### Comptes système

| Code | Nom / rôle | Type |
|---|---|---|
| `swap_fees` | Revenus des échanges | revenu |
| `tax_payable` | TVA collectée sur les frais d'échange | passif |
| `promo_expense` | Remises de recharge supportées par la société | charge |
| `agent_commissions` | Commissions versées aux agents | charge |
| `forfeited_balances` | Soldes des comptes effacés | revenu |
| `company_float_source` | Compensation des dépôts bancaires | compensation |
| `bike_sales` | Revenus des ventes de motos | revenu |
| `bike_sales_collections` | Compensation des encaissements de ventes | compensation |

Les comptes de charge et de compensation affichent des soldes **négatifs** : c'est normal.

## 2. Types de transactions

| Type | Créé par | Mouvement |
|---|---|---|
| `adjustment` | Crédit d'un compte société (3.1) | Compensation dépôts → compte société |
| `float_topup` | Crédit du float d'un agent (3.2) | Compte société → portefeuille float de l'agent |
| `agent_topup` | Recharge d'un conducteur/propriétaire par un agent | Float de l'agent → portefeuille (remise via `promo_expense`) |
| `agent_commission` | Recharge par agent | `agent_commissions` → float de l'agent |
| `swap_fee` | Échange avec frais | Portefeuille → `swap_fees` (+ TVA vers `tax_payable`) |
| `swap_refund` | Remboursement de frais | Inverse de `swap_fee` |
| `bike_sale_payment` | Paiement d'une [vente de moto](ventes-de-motos.md) | Compensation encaissements → `bike_sales` |
| `bike_sale_refund` | Remboursement d'une vente | Inverse du paiement |
| `forfeiture` | Effacement d'un compte avec solde | Portefeuille → `forfeited_balances` |

Chaque transaction reçoit une `reference` générée. Celles issues d'un paiement externe portent aussi une **référence externe** (numéro de reçu ou ID de transaction bancaire/Mobile Money). Elle est unique : une même preuve de paiement ne peut être enregistrée qu'une fois.

## 3. Utilisation

### 3.1 Créditer un compte société (dépôt bancaire)
Permission : `companyAccounts:credit`.
1. Ouvrez le compte société (créez-le d'abord via `POST /company-accounts`, permission `companyAccounts:write` : nom de 2 à 120 caractères, banque et numéro facultatifs).
2. Saisissez le montant, la référence de la transaction bancaire et une description facultative.
3. Validez. Le solde société augmente ; la compensation des dépôts diminue du même montant.

### 3.2 Créditer le float d'un agent
Permission : `wallets:credit`. Point d'accès `POST /wallets/:id/float-credit`.
- Choisissez le **compte société** qui reçoit l'argent, le **mode de financement** (`bank_transfer`, `mobile_money`, `cash`) et la **référence externe** (2 à 120 caractères ; numéro de reçu pour les espèces).
- Pour `mobile_money`, le **téléphone du payeur** (6 à 32 caractères) est obligatoire.
- La cible doit être le portefeuille d'un agent actif, dans la même devise que le compte société, et ce compte doit avoir un solde suffisant.

### 3.3 Portefeuilles de propriétaires
`POST /wallets` (`wallets:write`) avec `ownerId` crée le portefeuille de flotte d'un propriétaire à 0. Un seul par propriétaire. `DELETE /wallets/:id` (`wallets:delete`) n'est possible que si le solde est 0 **et** que le portefeuille n'a jamais eu de ligne au grand livre.

### 3.4 Qui voit quoi
- Les administrateurs et détenteurs de la permission de lecture voient tous les portefeuilles.
- Un propriétaire voit son portefeuille de flotte, un conducteur le sien, un agent son float.
- Les portefeuilles des utilisateurs effacés sont masqués.
- Historique : `GET /wallets/:id/transactions` (`wallets:read`) et `GET /company-accounts/:id/transactions` (`companyAccounts:read`).

### 3.5 Rôles
Dans les rôles par défaut, le **responsable de bureau** (`office_manager`) a `wallets:credit`, `companyAccounts:write`, `companyAccounts:credit` et `reconciliation:read`. `admin` contourne toutes les vérifications.

## 4. Rapports de rapprochement
Permission : `reconciliation:read`. Les plages utilisent `from` (inclus) et `to` (exclu), en dates ISO.

| Point d'accès | Réponse |
|---|---|
| `GET /reconciliation/summary` | Pour chaque portefeuille et compte : solde stocké vs net de ses lignes, et l'écart. Le `ledgerTotal` global doit valoir 0. Un écart non nul sur un compte indique un solde d'ouverture jamais comptabilisé, ou un bug. Liste aussi les transactions déséquilibrées. |
| `GET /reconciliation/agent-commissions` | Par agent : recharges, espèces collectées, commission gagnée sur la plage, float actuel. |
| `GET /reconciliation/agents/:agentId/statement` | Float acheté, espèces collectées, promo absorbée, commission, float actuel d'un agent. `reconciled` est vrai si les chiffres concordent. |
| `GET /reconciliation/swap-revenue` | Frais, TVA, remboursements et revenu net quotidiens, selon le fuseau `tz` (IANA, ex. `Africa/Kigali`, UTC par défaut). `mismatches` liste les échanges marqués encaissés sans transaction, ou l'inverse. |

## 5. Erreurs attendues

Messages tels qu'affichés dans l'application web (français). Toutes en HTTP 400 sauf indication. Liste complète des codes `ledger.*` dans le [catalogue d'erreurs](../../reference/catalogue-erreurs.md).

| Code | Message | Cause et solution |
|---|---|---|
| `ledger.insufficientCompanyBalance` | Solde du compte société insuffisant | Le compte deviendrait négatif. Créditez-le d'abord (3.1). |
| `ledger.insufficientWalletBalance` | Solde portefeuille insuffisant | Le portefeuille payeur deviendrait négatif. Rechargez-le. |
| `ledger.floatTopUpReferenceRequired` | Les rechargements flottants nécessitent une preuve de paiement… | Renseignez la référence externe. |
| `ledger.floatTopUpPhoneRequired` | Le numéro Mobile Money utilisé est requis | Ajoutez le téléphone du payeur pour `mobile_money`. |
| `ledger.floatTopUpAccounts` | Le rechargement flottant doit débiter le compte société et créditer le portefeuille | Erreur interne de structure ; signalez un bug. |
| `ledger.debitCreditMatch` | Les montants débit et crédit doivent correspondre | Interne ; signalez un bug. |
| `ledger.agentInactive` | Le compte agent n'est pas actif | Réactivez l'agent. |
| `ledger.refundExceedsCapture` | Aucun prélèvement correspondant n'a été trouvé à rembourser | Les frais n'ont pas été prélevés, ou déjà remboursés. |
| `wallets.walletExists` | Un portefeuille existe déjà pour ce propriétaire | Utilisez le portefeuille existant. |
| `wallets.ownerNotFound` | Propriétaire introuvable (id {ownerId}) | Vérifiez l'ID du propriétaire. |
| `wallets.notEmptyOrHasHistory` | Ce portefeuille ne peut pas être supprimé : il a encore un solde ou un historique | Un portefeuille avec solde ou historique ne peut pas être supprimé. |
| `companyAccounts.duplicateAccount` | Un compte société avec ce numéro existe déjà | Utilisez le compte existant. |
| 409, sans code | A ledger transaction with this reference already exists | Cette référence externe est déjà enregistrée (message en anglais). Ne réessayez pas ; consultez la transaction existante. |
| 404, sans code | Wallet / Company account … not found | Mauvais ID (message en anglais). |

## 6. Notes pour les développeurs
- Toutes les écritures passent par `LedgerService.postTransaction` : au moins 2 lignes, montants positifs à ≤ 2 décimales, un compte par ligne, Σdébit = Σcrédit, au moins un débit et un crédit, plus des règles de forme par type.
- Les soldes sont mis à jour par deltas signés sous verrou de ligne (`forNoKeyUpdate`), dans un ordre déterministe pour éviter les interblocages. Les soldes société/portefeuille négatifs sont refusés.
- Chaque transaction enregistre l'utilisateur, une clé d'idempotence facultative et une référence externe unique facultative.
- Les comptes système sont créés au démarrage (`ensureSystemLedgerAccounts`) ; l'absence de l'un d'eux lève `ledger.accountCodeMissing`.
- La TVA des frais d'échange vient de `SWAP_FEE_VAT_RATE_BPS` (voir [Configuration](../../guide-developpeur/configuration.md)).

## 7. Limites connues
- Les portefeuilles float sont toujours créés dans la devise par défaut (USD).
- Aucun point d'accès n'annule une recharge d'agent ou un crédit société ; les corrections passent par un développeur.
- Aucun point d'accès ne crée d'ajustement manuel entre comptes arbitraires.
- Plusieurs erreurs sans code (404, 409) sont en anglais uniquement.

## 8. TODO(owner)
- TODO(owner) : lister les vrais comptes bancaires/caisses de la société et lequel reçoit quel mode de financement.
- TODO(owner) : qui exécute les rapports de rapprochement, à quelle fréquence, et que faire si l'écart n'est pas 0.
- TODO(owner) : politique de correction (mauvaise recharge, mauvaise référence).
