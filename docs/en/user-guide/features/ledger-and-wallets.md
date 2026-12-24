# Ledger, wallets and reconciliation

> Audience: end users (office managers, finance staff) and developers. French version: [../../../fr/guide-utilisateur/fonctionnalites/grand-livre-et-portefeuilles.md](../../../fr/guide-utilisateur/fonctionnalites/grand-livre-et-portefeuilles.md)

Every movement of money in Mwanga (float top-ups, agent sales of credit, swap fees, bike-sale payments, commissions) is recorded in one **double-entry ledger**. This page explains the accounts, the transaction kinds, how company money gets into the system, the reconciliation reports, and the errors you can meet.

Related pages: [Agents and top-ups](agents-and-topups.md), [Battery swaps](battery-swaps.md), [Bike sales](bike-sales.md), [Error catalog](../../reference/error-catalog.md).

## 1. Concepts

| Term | Meaning |
|---|---|
| **Wallet** | A balance held by a rider, an owner (fleet wallet) or an agent (float). |
| **Company account** | A real bank or cash account of the company (name, bank, account number). |
| **System account** | A fixed internal account (revenue, VAT, expense, clearing). Created automatically at startup. |
| **Ledger transaction** | One money movement with at least two lines. Total debits always equal total credits. |
| **Cached balance** | The balance stored on each wallet/account, updated with every transaction. |

All amounts are stored as integer cents and shown with at most 2 decimals. The default currency is USD.

### System accounts

| Code | Name / role | Type |
|---|---|---|
| `swap_fees` | Swap revenue | revenue |
| `tax_payable` | VAT collected on swap fees | liability |
| `promo_expense` | Top-up discounts absorbed by the company | expense |
| `agent_commissions` | Commission paid to agents | expense |
| `forfeited_balances` | Balances of erased accounts | revenue |
| `company_float_source` | Bank Deposits Clearing | clearing |
| `bike_sales` | Bike sale revenue | revenue |
| `bike_sales_collections` | Sales Collections Clearing | clearing |

Expense and clearing accounts show **negative** cached balances. This is expected, not a fault.

## 2. Transaction kinds

| Kind | Created by | Money moves |
|---|---|---|
| `adjustment` | Crediting a company account (section 3.1) | Bank Deposits Clearing → company account |
| `float_topup` | Crediting an agent wallet (section 3.2) | Company account → agent float wallet |
| `agent_topup` | An agent tops up a rider/owner | Agent float → rider/owner wallet (promo discount from `promo_expense`) |
| `agent_commission` | Agent top-up | `agent_commissions` → agent float |
| `swap_fee` | A swap with a fee | Rider/owner wallet → `swap_fees` (+ VAT to `tax_payable`) |
| `swap_refund` | A swap fee refund | Reverse of `swap_fee` |
| `bike_sale_payment` | A payment on a [bike sale](bike-sales.md) | Collections clearing → `bike_sales` |
| `bike_sale_refund` | A refund on a sale | Reverse of the payment |
| `forfeiture` | Erasure of an account with a balance | Wallet → `forfeited_balances` |

Each transaction gets a generated `reference`. Transactions that come from an outside payment also carry an **external reference** (receipt number or bank/mobile-money transaction ID). It is unique: the same proof of payment can be recorded only once.

## 3. How to use

### 3.1 Credit a company account (bank deposit)
Permission: `companyAccounts:credit`.
1. Open the company account (`POST /company-accounts` first if it does not exist; permission `companyAccounts:write`, fields: name 2–120 characters, optional bank name and account number).
2. Enter the amount, the bank transaction reference and an optional description.
3. Submit. The company balance rises; Bank Deposits Clearing falls by the same amount.

### 3.2 Credit an agent's float
Permission: `wallets:credit`. Endpoint `POST /wallets/:id/float-credit`.
- Choose the **company account** that receives the money, the **funding method** (`bank_transfer`, `mobile_money`, `cash`) and the **external reference** (2–120 characters; the receipt number for cash).
- For `mobile_money`, the **payer phone** (6–32 characters) is required.
- The target must be an active agent wallet in the same currency as the company account, and the company account must hold enough balance.

### 3.3 Owner wallets
`POST /wallets` (`wallets:write`) with `ownerId` creates the fleet wallet of an owner at balance 0. There is one per owner. `DELETE /wallets/:id` (`wallets:delete`) works only when the balance is 0 **and** the wallet has never had a ledger line.

### 3.4 Who sees what
- Administrators and holders of the read permission see all wallets.
- An owner sees their fleet wallet, a rider their own wallet, an agent their own float.
- Wallets of erased users are hidden.
- Transaction history: `GET /wallets/:id/transactions` (`wallets:read`) and `GET /company-accounts/:id/transactions` (`companyAccounts:read`).

### 3.5 Roles
In the default roles the **office manager** has `wallets:credit`, `companyAccounts:write`, `companyAccounts:credit` and `reconciliation:read`. `admin` bypasses all checks.

## 4. Reconciliation reports
Permission: `reconciliation:read`. Date ranges use `from` (inclusive) and `to` (exclusive), as ISO dates.

| Endpoint | Answers |
|---|---|
| `GET /reconciliation/summary` | For every wallet and account: stored balance vs the net of its ledger lines, and the drift. The overall `ledgerTotal` must be 0. A non-zero drift on one account means an opening balance that was never posted, or a bug. Also lists unbalanced transactions. |
| `GET /reconciliation/agent-commissions` | Per agent: top-ups, cash collected, commission earned in the range, float on hand now. |
| `GET /reconciliation/agents/:agentId/statement` | One agent's float bought, cash collected, promo absorbed, commission, float on hand. `reconciled` is true when the figures add up. |
| `GET /reconciliation/swap-revenue` | Daily fees, VAT, refunds and net swap revenue, in time zone `tz` (IANA, e.g. `Africa/Kigali`, default UTC). `mismatches` lists swaps marked captured with no ledger transaction, or the reverse. |

## 5. Expected errors

Messages are the ones shown in the web app (English). All are HTTP 400 unless noted. The full list of `ledger.*` codes is in the [error catalog](../../reference/error-catalog.md).

| Code | Message | Cause and fix |
|---|---|---|
| `ledger.insufficientCompanyBalance` | Insufficient company account balance | The company account would go negative. Credit it first (3.1). |
| `ledger.insufficientWalletBalance` | Insufficient wallet balance | The payer wallet would go negative. Top it up first. |
| `ledger.floatTopUpReferenceRequired` | Float top-ups need proof of payment… | Fill the external reference. |
| `ledger.floatTopUpPhoneRequired` | The mobile money number used is required | Add the payer phone for `mobile_money`. |
| `ledger.floatTopUpAccounts` | Float top-up must debit company account and credit wallet | Internal shape error; report as a bug. |
| `ledger.debitCreditMatch` | Debit and credit amounts must match | Internal; report as a bug. |
| `ledger.agentInactive` | The agent account is not active | Reactivate the agent first. |
| `ledger.refundExceedsCapture` | No matching fee charge was found to refund | The swap fee was not charged, or was already refunded. |
| `wallets.walletExists` | A wallet already exists for this owner | Use the existing wallet. |
| `wallets.ownerNotFound` | Owner with id {ownerId} not found | Check the owner ID. |
| `wallets.notEmptyOrHasHistory` | This wallet cannot be deleted: it still has a balance or ledger history | A wallet with a balance or any history cannot be deleted. |
| `companyAccounts.duplicateAccount` | A company account with this account number already exists | Use the existing account. |
| 409, uncoded | A ledger transaction with this reference already exists | This external reference was already recorded. Do not retry; check the existing transaction. |
| 404, uncoded | Wallet / Company account … not found | Wrong ID. |

## 6. Developer notes
- All postings go through `LedgerService.postTransaction`: at least 2 lines, positive amounts with ≤ 2 decimals, one account per line, Σdebit = Σcredit, at least one debit and one credit, plus per-kind account-shape rules.
- Balances are updated with signed deltas under row locks (`forNoKeyUpdate`) in a deterministic order, to avoid deadlocks. Negative company or wallet balances are refused.
- Each transaction records the acting user, an optional idempotency key and an optional unique external reference.
- System accounts are created idempotently at boot (`ensureSystemLedgerAccounts`); a missing one raises `ledger.accountCodeMissing`.
- Swap-fee VAT is read from `SWAP_FEE_VAT_RATE_BPS` (see [Configuration](../../developer-guide/configuration.md)).

## 7. Known gaps
- Float wallets are always created in the default currency (USD).
- There is no endpoint to reverse an agent top-up or a company credit; corrections need a new `adjustment`-style entry done by a developer.
- No endpoint creates a manual adjustment between arbitrary accounts.
- Several uncoded errors (404, 409) are in English only.

## 8. TODO(owner)
- TODO(owner): list the real company bank/cash accounts and which one receives which funding method.
- TODO(owner): who runs the reconciliation reports, how often, and what to do when the drift is not 0.
- TODO(owner): policy for corrections (wrong top-up, wrong reference).
