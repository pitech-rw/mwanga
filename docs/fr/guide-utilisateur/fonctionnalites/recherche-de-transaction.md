# Recherche de transaction (support)

> Public : support et bureau, et développeurs. Version anglaise : [../../../en/user-guide/features/transaction-lookup.md](../../../en/user-guide/features/transaction-lookup.md)

La recherche de transaction permet au support de répondre à « que s'est-il passé avec ce paiement ? » à partir d'**un seul numéro que le client possède** : un reçu, un numéro de vente, ou la référence d'un paiement Mobile Money, bancaire ou en espèces. Elle est en lecture seule : elle ne modifie rien.

Pages liées : [Agents et recharges](agents-et-recharges.md), [Ventes de motos](ventes-de-motos.md), [Grand livre, portefeuilles et rapprochement](grand-livre-et-portefeuilles.md), [Catalogue d'erreurs](../../reference/catalogue-erreurs.md).

## 1. Qui peut l'utiliser
Permission `receipts:read`. Par défaut : **admin**, **office** et **responsable de bureau**. Menu : **Finance → Recherche de transaction**.

## 2. Que peut-on chercher

| Numéro | Ressemble à | Trouve |
|---|---|---|
| Numéro de reçu de recharge | `TU-2026-000026` | la recharge par agent |
| Numéro de vente | `SL-2026-000012` | la vente de moto |
| Référence du grand livre | `ltx_…` | l'écriture (affichée comme recharge ou vente quand elle y appartient) |
| Référence de paiement | la référence du reçu Mobile Money, bancaire ou espèces enregistrée avec un paiement | l'écriture ou le paiement de vente concerné |

La casse n'a pas d'importance pour `TU`, `SL` et `ltx_`. Les espaces autour du numéro sont ignorés (2 à 100 caractères). Chacun de ces numéros est unique : le premier résultat est le seul. La recherche les essaie dans cet ordre : numéro de reçu, numéro de vente, référence du grand livre, référence de paiement.

## 3. Utilisation
1. Ouvrez **Recherche de transaction**.
2. Saisissez le numéro dans **Numéro de transaction** (par exemple `TU-2026-000026`, `SL-…`, `ltx_…` ou une référence de paiement).
3. Cliquez sur **Rechercher**.
4. Le résultat indique ce qui a **correspondu** (numéro de reçu, numéro de vente, référence du grand livre ou référence de paiement) et les détails dessous.

### 3.1 Résultat d'une recharge (« Recharge agent TU-… »)
| Champ | Sens |
|---|---|
| Statut | **Crédité**, ou **Annulé** si elle a été défaite |
| Émise | date d'émission du reçu |
| Agent, Téléphone de l'agent | qui a pris les espèces |
| Client, Téléphone du client | qui a été rechargé |
| Créditée au portefeuille | le montant reçu par le client |
| Espèces encaissées, Remise, Taxe | ce que l'agent a encaissé, la remise et la taxe incluse |
| Solde du portefeuille | avant → après la recharge, et **Solde actuel** |
| Portefeuille | numéro du portefeuille |
| Référence du grand livre | l'écriture `ltx_…` |
| Réimpressions | nombre de nouvelles impressions du reçu |
| Commission de l'agent | commission versée |
| Annulée par | l'écriture qui l'a annulée, le cas échéant |
| Reçu tel qu'imprimé | le texte du reçu |
| Activité du portefeuille depuis | les **10** premières écritures du portefeuille après la recharge, de la plus ancienne à la plus récente (« Seules les N premières écritures sont affichées » s'il y en a plus) |

Utile pour régler un litige du type « j'ai payé l'agent mais mon solde n'a pas bougé » : le reçu, les soldes avant et après, et ce que le client a dépensé depuis sont sur un seul écran.

### 3.2 Résultat d'une vente (« Vente de moto SL-… »)
Statut, acheteur et téléphone, prix total, payé à ce jour et, si vous avez cherché par référence de paiement, le **paiement correspondant** (type, moyen, montant, référence, référence du grand livre, date de réception). **Ouvrir la vente** mène à la vente.

### 3.3 Toute autre écriture (« Écriture du registre »)
Type, date de création, référence du grand livre, référence externe, moyen, description, titulaire (nom et type) de chaque portefeuille concerné, **Annule** / **Annulée par**, et, pour des frais d'échange, l'**échange** (numéro, statut, frais), la station et le conducteur. **Lignes du registre** affiche les lignes en partie double (voir [Grand livre et portefeuilles](grand-livre-et-portefeuilles.md)).

## 4. Erreurs

| Situation | Ce que vous voyez | Cause et solution |
|---|---|---|
| 404 `lookup.notFound` | « Aucun résultat pour « {q} ». Vérifiez le numéro avec le client ; les numéros de reçu et de vente ressemblent à TU-2026-000026. » (message serveur : « Aucune transaction ne porte ce numéro ») | Numéro erroné, faute de frappe, ou rien d'enregistré. Redemandez le reçu au client. |
| 400 validation | longueur minimale non respectée | Saisissez au moins 2 caractères (100 au plus). |
| 403 | interdit / menu absent | Il vous manque `receipts:read`. |
| « Le serveur a renvoyé une réponse que cette page ne sait pas afficher. » | résultat inconnu | Les versions de la page et du serveur diffèrent. Rechargez ; signalez si cela persiste. |

## 5. Notes pour les développeurs
- Point d'accès : `GET /transactions/lookup?q=…`, permission `receipts:read`. La réponse contient `kind` (`topUp`, `sale`, `ledger`), `matchedBy` (`receiptNumber`, `saleNumber`, `ledgerReference`, `externalReference`) et le bloc correspondant. Lecture seule.
- Code : `server/src/lookup/transaction-lookup.service.ts` ; l'activité du portefeuille est limitée par `WALLET_ACTIVITY_LIMIT = 10`. Web : `web/app/components/panel/transaction-lookup-panel.tsx`.
- Normalisation : les numéros de reçu et de vente sont mis en majuscules ; une référence du grand livre garde `ltx_` en minuscules avec un corps en majuscules.

## 6. Limites connues
- Recherche par numéro exact uniquement. Pas de recherche par téléphone, nom ou date.
- Elle ne liste pas toutes les transactions d'un client ; utilisez le grand livre du portefeuille.
- Les recharges d'agent n'ont pas de point d'annulation aujourd'hui (voir [Agents et recharges](agents-et-recharges.md)) : **Annulé** apparaîtra rarement.

## 7. TODO(owner)
- TODO(owner) : la procédure du support pour une réclamation « payé mais non crédité » (quoi vérifier, qui peut corriger).
