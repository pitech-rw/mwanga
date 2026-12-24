# Bike sales

> Audience: end users (sales managers, office managers, fleet owners) and developers. French version: [../../../fr/guide-utilisateur/fonctionnalites/ventes-de-motos.md](../../../fr/guide-utilisateur/fonctionnalites/ventes-de-motos.md)

## 1. Overview

A **sale** is how a bike goes from warehouse stock to a **fleet owner**. A **sales manager** records the sale, takes the buyer's payments, and **hands the bike over** once enough has been paid. The buyer can pay in full, or pay a **deposit** and the rest in **instalments**.

The sale keeps the bike **reserved** (so nobody else can sell it) until handover. At handover the bike leaves stock, a battery from stock is mounted on it, and optionally a rider is put on it.

Each sale has a number like `SL-2026-000001` (prefix `SALE_PREFIX`, year, sequence). Amounts are in the system currency, which is **USD** in the current code. `TODO(owner): confirm the currency you sell in.`

Related: [Warehouse inventory](inventory.md), [Batteries and bikes](batteries-and-bikes.md), [Agents and top-ups](agents-and-topups.md) (how an owner's wallet is funded).

## 2. Lifecycle

```
reserved ──(handover, deposit/total paid)──▶ delivered ──(last payment)──▶ paid_off
    │            └──(handover, already fully paid)──────────────────────────▶ paid_off
    └──(cancel, before handover only)──▶ cancelled
```

| Status | Meaning |
|---|---|
| `reserved` | Recorded; the stock bike is held for this buyer. Payments are accepted. Price, plan, rider, warranty and notes can still be edited (see 3.3). |
| `delivered` | Bike handed over; instalments still owed. Payments accepted. |
| `paid_off` | Fully paid and handed over. |
| `cancelled` | Abandoned before handover; the bike is released back to stock. |

A sale **cannot be cancelled after handover**.

## 3. Who can do what

| Action | Permission | Roles by default |
|---|---|---|
| View sales | `sales:read` | `sales_manager`, `office`, `office_manager`, `viewer`, `admin` (all sales); `owner` (only sales to their own fleet) |
| Record or edit a sale, record a payment | `sales:write` | `sales_manager`, `office_manager` |
| Hand a bike over | `sales:handover` | `sales_manager`, `office_manager` |
| Cancel a sale | `sales:cancel` | `sales_manager`, `office_manager` |

`TODO(owner): confirm these roles match your production setup.`

## 4. How to use it

### 4.1 Record a sale

1. Choose the **buyer**, an **active** fleet owner.
2. Choose the **bike**. It must be **in warehouse stock** and **not already reserved** by another sale.
3. Enter the **list price** and an optional **discount**. The price after discount must be above zero. Amounts take at most 2 decimals.
4. Choose the **payment plan**:
   - **Full:** the whole price is due before handover. Leave the deposit and instalment fields empty.
   - **Instalment:** enter a **deposit** (from 0 up to, but not including, the total), the **instalment amount**, the **frequency** (daily, weekly or monthly), the **number of instalments** (1 to 1000) and the **first due date**. The instalments must cover exactly the financed balance (total − deposit): the last instalment takes whatever remains, and must be above zero.
5. Optionally set the **intended rider** (a rider of the owner's fleet, or the owner's own user if the buyer rides the bike), a **warranty** (0 to 120 months from handover) and notes (up to 1000 characters).
6. Save. The bike is now reserved, the sale is `reserved`, and you are recorded as the sales manager.

**Example: instalment plan.** List price 1,500, discount 100, so total 1,400. Deposit 200, so 1,200 is financed. Instalments of 500, monthly, 3 of them, first due 1 March: instalments of 500, 500 and 200 (the last takes the remainder), due 1 March, 1 April and 1 May.

### 4.2 Record a payment

Enter the **amount** (up to 2 decimals) and the **method**:

| Method | Reference required | What happens |
|---|---|---|
| `cash` | The receipt number | Recorded in the ledger as a sale payment |
| `mobile_money` | The provider's transaction reference | Same |
| `bank_transfer` | The bank reference | Same |
| `wallet` | None | Debits the **owner's fleet wallet** (the one agents top up). The wallet must hold enough money. |

Rules:
- Payments are accepted while the sale is `reserved` or `delivered`.
- A payment **cannot exceed what is still owed** (total − already paid).
- When a **handed-over** sale is fully paid, it becomes `paid_off` automatically.
- If the same request is retried with the same key, the sale comes back unchanged and nothing is charged twice.

### 4.3 Edit a sale

Only while `reserved`:
- **Price and plan** can change **until the first payment**. After that, they are locked: cancel and sell again instead.
- **Rider, warranty and notes** can change until handover.

### 4.4 Hand the bike over

Handover needs:
- the **payment required for handover** to be in: the **full price** (full plan) or the **deposit** (instalment plan). Otherwise the system shows how much is required and how much has been received;
- a **battery from warehouse stock** to mount on the bike (it stays a company asset);
- optionally a **rider** (defaults to the sale's intended rider; you can choose none).

In one step the system then: puts the bike under the owner (status `reserved` as a bike, or `active` if a rider is set), mounts the battery, assigns the rider (releasing any other bike that rider had), and logs an `issue_to_owner` movement linked to the sale. The sale becomes `delivered`, or `paid_off` if it was already fully paid.

**Owner who rides.** If the rider is the owner's own user, the owner is marked as an owner-operator, so **swaps are billed to the fleet wallet** (see [Battery swaps](battery-swaps.md)).

### 4.5 Cancel a sale

Only before handover. Enter a **reason** (3 to 500 characters). Tick **refund** to reverse **every payment** in the ledger (the sale's paid amount goes back to 0). Without the refund option, the sale is cancelled but the payments stay on record as taken. The bike is released back to stock.

`TODO(owner): state your policy for deposits on cancelled sales (full refund, partial, retained) and who authorises it.`

### 4.6 Arrears and overdue sales

For instalment sales, the system **calculates** what should have been paid by today (deposit + instalments due) and compares with what was paid:

- *Amount due to date*, *balance*, *overdue amount*, *next due date* and *days overdue* appear on the sale.
- **Nothing is overdue before handover**: until then the deposit is a condition of handover, not a debt.
- The list can be filtered to **overdue** sales (handed over, with instalments past due).

The sale detail also shows the full instalment schedule, the payments and refunds, and the handover movements.

`TODO(owner): describe how overdue accounts are followed up (reminders, grace period, repossession).`

## 5. Errors and what they mean

| Code | Message shown | Cause and fix |
|---|---|---|
| `sales.ownerNotFound` | Owner with id {ownerId} not found | The buyer id does not exist. Choose an existing owner. |
| `sales.ownerInactive` | This owner is not active | The owner is deactivated. Reactivate the owner first. |
| `sales.bikeNotFound` | Bike with id {bikeId} not found | The bike id does not exist. |
| `sales.bikeNotInStock` | Bike {plateNumber} is not in warehouse stock | The bike is already with an owner or not in a warehouse. Pick a stock bike. |
| `sales.bikeAlreadyHeld` | This bike is already reserved for sale {saleNumber} | Another reserved sale holds this bike. Cancel that sale or pick another bike. |
| `sales.totalNotPositive` | The price after discount must be above zero | The discount is as large as the list price (or larger). Lower the discount. |
| `sales.amountPrecision` | Amounts can have at most two decimals | An amount has more than 2 decimals. Round it. |
| `sales.instalmentTermsRequired` | An instalment plan needs a deposit, instalment amount, frequency, count and first due date | An instalment plan is missing one of: deposit, instalment amount, frequency, count, first due date. Fill them all. |
| `sales.instalmentTermsNotAllowed` | A full-payment sale has no instalments | Instalment fields were sent on a full-payment sale. Remove them. |
| `sales.depositOutOfRange` | The deposit must be at least zero and below the total price | Deposit is negative, or not below the total (instalment plan), or not equal to the total (full plan). Correct the deposit. |
| `sales.instalmentsDoNotCoverBalance` | The instalments must add up to the financed balance ({financed}), with a last instalment above zero | Instalment amount × count does not cover the financed balance, or there are too many so the last would be zero. Adjust the amount or the count. |
| `sales.invalidStatusTransition` | A {from} sale cannot become {to} | The action is not allowed in the sale's current status (for example cancelling after handover). Check the status. |
| `sales.notEditable` | Only reserved sales can be edited | Editing a sale that is no longer `reserved`. Only reserved sales can be edited. |
| `sales.termsLockedAfterPayment` | Price and plan cannot change once a payment is recorded. Cancel and sell again instead. | Price or plan edited after a payment. Cancel (with refund if needed) and record a new sale. |
| `sales.paymentExceedsBalance` | The payment is more than the outstanding balance ({outstanding}) | The payment is larger than what is still owed. Enter at most the outstanding amount. |
| `sales.nothingOwed` | Nothing is owed on this sale | The sale is already fully paid. |
| `sales.closed` | This sale no longer accepts payments ({status}) | Payment on a cancelled sale. Payments are no longer accepted. |
| `sales.handoverPaymentShort` | Handover needs {required} paid; {paid} received so far | Not enough paid for handover (full price, or deposit for instalments). Record the missing payment. |
| `sales.ownerWalletMissing` | This owner has no wallet | A wallet payment but the owner has no wallet. Use another method or create the wallet. |
| `ledger.salePaymentReferenceRequired` | Cash payments need the receipt number; mobile money and bank transfer payments need their reference | No reference on a cash, mobile money or bank transfer payment. Enter the receipt number or the provider reference. |
| `ledger.salePaymentCurrencyMismatch` | The payment currency does not match the sale | The payment currency differs from the sale's. Contact an administrator. |
| `ledger.insufficientWalletBalance` | Insufficient wallet balance | Wallet payment but the owner's fleet wallet is too low. Top it up (agents) or use another method. |
| `sales.idempotencyKeyReused` | This request was already used for a different sale or payment | A retry key was reused with different data (HTTP 409). Use a new key. |


Other errors you may meet:

| Status | Message | Meaning and fix |
|---|---|---|
| 403 | `Insufficient scope to read sales` | Your role cannot view sales. |
| 404 | `Sale with id N not found` | Wrong id, or it belongs to another fleet (owners see only their own). |
| 409 | `sales.idempotencyKeyReused` | A retry key was reused for a different sale or payment. Use a new key. |

See the [error catalog](../../reference/error-catalog.md) for every code.

## 6. Developer notes

### Endpoints

| Method and path | Permission | Purpose |
|---|---|---|
| `GET /sales` | `sales:read` | List, newest first. Filters: `status`, `ownerId`, `salesManagerId`, `bikeId`, `overdue=true`. Owners are limited to their fleet. |
| `GET /sales/:id` | `sales:read` | Sale with payments, schedule, arrears and handover movements |
| `POST /sales` | `sales:write` | Body: `ownerId`, `bikeId`, `paymentPlan`, `listPrice`; optional `discountAmount`, `depositAmount`, `instalmentAmount`, `instalmentFrequency`, `instalmentCount`, `firstDueDate`, `warrantyMonths`, `notes`, `riderUserId`, `idempotencyKey` (up to 100 characters) |
| `PATCH /sales/:id` | `sales:write` | Edit a `reserved` sale |
| `POST /sales/:id/payments` | `sales:write` | Body: `amount`, `method`, `reference`, optional `idempotencyKey` |
| `POST /sales/:id/handover` | `sales:handover` | Body: `batteryId`, optional `riderUserId` (`null` = no rider) |
| `POST /sales/:id/cancel` | `sales:cancel` | Body: `reason`, optional `refund` |

Interactive documentation: `/api/docs`.

### Notes

- **Idempotency.** Create and payment accept a client key, scoped per signed-in user. A retry returns the original result; reusing a key with a different bike/owner or amount/method returns **409** `sales.idempotencyKeyReused`.
- **Concurrency.** Creating a sale locks the bike's stock row, so two sales racing for the same bike cannot both succeed. Payments and handover lock the sale row.
- **Ledger.** A payment posts a `bike_sale_payment` transaction credited to the **Bike Sales** revenue account (or debited from the owner's wallet for `wallet` payments). A refund reverses each payment in its own ledger transaction and adds a `refund` payment row. Cash needs a receipt number, mobile money and bank transfer need their reference (`ledger.salePaymentReferenceRequired`).
- **Arrears are derived, not stored.** The overdue filter therefore runs in memory over handed-over sales.
- **Schedule.** Monthly instalments clamp to the month's last day (31 January + 1 month = 28/29 February). Due dates use UTC.
- **Edit rules.** Switching a sale to the full plan drops the instalment fields and sets the deposit to the total.

### Known gaps

- There is no endpoint to **return a delivered bike** or to repossess for non-payment. A handed-over bike returns to stock only through the inventory return flow, which requires no rider and no battery.
- Cancelling without `refund` leaves the paid amount on the sale and the money in the books. The code does not say where it should go.
