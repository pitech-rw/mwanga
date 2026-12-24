# Transaction lookup (support)

> Audience: support and office staff, and developers. French version: [../../../fr/guide-utilisateur/fonctionnalites/recherche-de-transaction.md](../../../fr/guide-utilisateur/fonctionnalites/recherche-de-transaction.md)

Transaction lookup lets back-office support answer "what happened to this payment?" from **one number the customer has**: a receipt, a sale number, or the reference of a mobile money, bank or cash payment. It is read-only: it changes nothing.

Related pages: [Agents and top-ups](agents-and-topups.md), [Bike sales](bike-sales.md), [Ledger, wallets and reconciliation](ledger-and-wallets.md), [Error catalog](../../reference/error-catalog.md).

## 1. Who can use it
Permission `receipts:read`. By default: **admin**, **office** and **office manager**. Menu: **Finance → Transaction lookup**.

## 2. What you can search for

| Number | Looks like | Finds |
|---|---|---|
| Top-up receipt number | `TU-2026-000026` | the agent top-up |
| Sale number | `SL-2026-000012` | the bike sale |
| Ledger reference | `ltx_…` | the ledger entry (shown as its top-up or sale when it belongs to one) |
| Payment reference | the mobile money, bank or cash receipt reference recorded with a payment | the ledger entry or sale payment it was recorded on |

Letter case does not matter for `TU`, `SL` and `ltx_`. Spaces around the number are ignored (2–100 characters). Each of these numbers is unique, so the first hit is the only one. The search tries them in this order: receipt number, sale number, ledger reference, payment reference.

## 3. How to use it
1. Open **Transaction lookup**.
2. Type the number in **Transaction number** (for example `TU-2026-000026`, `SL-…`, `ltx_…` or a payment reference).
3. Press **Search**.
4. The result shows what was **matched** ("Matched the receipt number / the sale number / the ledger reference / a payment reference") and the details below.

### 3.1 A top-up result ("Agent top-up TU-…")
| Field | Meaning |
|---|---|
| Status | **Credited**, or **Reversed** if it was undone |
| Issued | when the receipt was issued |
| Agent, Agent phone | who took the cash |
| Customer, Customer phone | who was topped up |
| Credited to wallet | the amount the customer received |
| Cash collected, Discount, Tax | what the agent collected, the discount, and tax included |
| Wallet balance | before → after the top-up, and **Balance now** |
| Wallet | the wallet's number |
| Ledger reference | the `ltx_…` entry |
| Reprints | how many times the receipt was printed again |
| Agent commission | commission paid on it |
| Reversed by | the entry that reversed it, if any |
| Receipt as printed | the receipt text |
| Wallet activity since | the first **10** wallet entries after the top-up, oldest first ("Only the first N entries are shown" when more) |

Use it to settle a dispute such as "I paid the agent but my balance did not move": the receipt, the balances before and after, and what the customer spent since are all on one screen.

### 3.2 A sale result ("Bike sale SL-…")
Status, buyer and phone, total price, paid so far, and, when you searched by a payment reference, the **matched payment** (kind, method, amount, reference, ledger reference, date received). **Open sale** goes to the sale.

### 3.3 Any other ledger entry ("Ledger entry")
Type, created time, ledger reference, external reference, method, description, the wallet holder (name and kind) of each wallet involved, **Reverses** / **Reversed by**, and, for a swap fee, the **swap** (number, status, fee), station and rider. **Ledger lines** shows the double-entry lines (see [Ledger and wallets](ledger-and-wallets.md)).

## 4. Errors

| Situation | What you see | Cause and fix |
|---|---|---|
| 404 `lookup.notFound` | "Nothing matches “{q}”. Check the number with the customer; receipt and sale numbers look like TU-2026-000026." (the server message is "No transaction has this number") | The number is wrong, has a typo, or belongs to something not recorded. Ask the customer for the receipt again. |
| 400 validation | "must be longer than or equal to 2 characters" | Type at least 2 characters (up to 100). |
| 403 | forbidden / the menu is missing | You lack `receipts:read`. |
| "The server answered with something this page can't show." | unknown result | The page and server versions differ. Reload; report it if it persists. |

## 5. Developer notes
- Endpoint: `GET /transactions/lookup?q=…`, permission `receipts:read`. The response has `kind` (`topUp`, `sale`, `ledger`), `matchedBy` (`receiptNumber`, `saleNumber`, `ledgerReference`, `externalReference`) and the matching block. Read-only.
- Code: `server/src/lookup/transaction-lookup.service.ts`; wallet activity is limited by `WALLET_ACTIVITY_LIMIT = 10`. Web: `web/app/components/panel/transaction-lookup-panel.tsx`.
- Normalisation: receipt and sale numbers are upper-cased; a ledger reference keeps a lower-case `ltx_` prefix with an upper-case body.

## 6. Known gaps
- It searches by exact number only. There is no search by phone, name or date.
- It does not list all transactions of a customer; use the wallet ledger for that.
- Agent top-ups have no reversal endpoint today (see [Agents and top-ups](agents-and-topups.md)), so **Reversed** will rarely appear.

## 7. TODO(owner)
- TODO(owner): the support procedure for a "paid but not credited" claim (what to check, who may correct it).
