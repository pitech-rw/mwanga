# Agents and rider top-ups

> Audience: end users (agents, office staff) and developers. French version: [../../../fr/guide-utilisateur/fonctionnalites/agents-et-recharges.md](../../../fr/guide-utilisateur/fonctionnalites/agents-et-recharges.md)

## 1. Overview

An **agent** is a field user who holds a **float**: a prepaid wallet of money. When a rider (or a fleet owner) pays cash, the agent **tops up** that person's wallet from the float. The system then:

1. moves the money in the ledger (agent float → rider/owner wallet),
2. issues a numbered **receipt** (58 mm text slip, default French or English),
3. credits the agent a **commission** on the cash collected.

Riders then spend their wallet balance on battery swaps and possibly on sales if they are also owners.

**Settings that control this feature** (min/max amount, tax, discount codes, commission rate and cap, receipt text) are documented in [configuration](../../developer-guide/configuration.md#34-agent-top-ups-commission-and-receipts) as:`AGENT_COMMISSION_RATE_BPS, AGENT_COMMISSION_MAX, TOPUP_MIN, TOPUP_MAX, TOPUP_STEP, TOPUP_TAX_RATE_BPS`.

## 2. Who can do what

| Action | Permission | Roles that have it by default |
|---|---|---|
| Top up a wallet, find targets, view/reprint own receipts, see own commission | `wallets:agent-topup` | `agent` |
| List/view agents | `agents:read` | `agent` (sees only their own profile), plus back-office roles |
| Create/edit agents | `agents:write` | `office`, `office_manager` |
| Deactivate an agent | `agents:delete` | `office_manager` |
| Add money to an agent's float | `wallets:credit` | `office_manager`  |
| List/view all receipts | `receipts:read` | `office`, `office_manager` |
| View own ledger entries | `wallets:read` | `agent` |

Roles and permissions are managed in the web app and synced at server startup. `admin` bypasses all checks. 

## 3. How to use it

### 3.1 Set up a new agent

1. **Create the user account** with type **agent** (Users section).
2. **Create the agent profile**, linking that user (under agents section) the user at this point should have a phone number and national id. If Any of these is missing, head over to the profile tab to add it. The system creates the agent's **float wallet** with a zero balance. The agent's name, email and phone are copied from the user account. The wallet currency is the system default, which is **USD** in the current code.
3. **Fund the float**: credit the agent's wallet from a verified company payment. You need the company account, the funding method (`bank_transfer`, `mobile_money` or `cash`), a proof-of-payment reference (bank/mobile transaction id, or the receipt number for cash), and the payer's phone for mobile money.
4. The agent can now sign in and top up.

### 3.1.1 Float request and approval
1. A verified agent acount shall send money to one of the pre-shared bank account then share the receipt with an office manager.
2. Once an office manager confirms the funds, they can now initiate a funds transfer to the agent wallet
3. For now, there are no daily limits or cut-off applied to agents.

### 3.2 Top up a rider or owner (agent)

1. **Find the customer** by either:
   - **Search** with at least 2 characters. Matches an exact phone number, or the words of a name (`doe jo` finds *John Doe*). Returns up to 20 results, exact phone matches first. Each result shows the name, wallet id, currency and the **last 3 digits** of the phone to tell namesakes apart.
   - **NFC card tap** : the card's token returns the holder's wallet directly. The card must be active, not expired, and assigned to an active rider or owner.
2. **Enter the amount** and, optionally, a **discount code**, a note and the receipt language (`fr` or `en`). Amounts have at most 2 decimals and must respect the configured minimum, maximum and step.
3. **Confirm.** The agent hands over a receipt and the rider's balance is updated immediately.
4. **Collect the right cash.** The cash to collect is the amount **minus any discount**. The agent's float is debited by that cash amount, and the rider's wallet is credited the **full** amount.
5. The agent's wallet is credited a commission on the transaction denoted by the  AGENT_COMMISSION_RATE_BPS value.
**Worked example** (commission 2%, no tax):

| Item | Value |
|---|---|
| Amount requested (wallet credit) | 10,000 |
| Discount code `WELCOME` (5 off in this example) | −5 |
| **Cash the agent collects** | **9,995** |
| Agent float debited | 9,995 |
| Rider wallet credited | 10,000 |
| Company promo expense (absorbs the discount) | 5 |
| Agent commission (2% of 9,995, rounded down) | 199.90 |

The commission is paid on the cash actually collected, never on the company-funded discount. If the rate is `0`, no commission is posted. If a cap is set, the commission never exceeds it.

If a tax rate is configured, it is **included** in the amount (it is not added), and is shown on the receipt.

### 3.3 For Developers (Avoid double top-ups - idempotency key)

Send an `idempotencyKey` (up to 64 characters, unique per intended top-up) with each request. If the connection drops and the app retries with the **same key**, the system returns the original result instead of charging twice. Keys are private to each agent.

**Note**: Reusing a key for a **different** wallet or amount is rejected with a conflict (HTTP 409). `TODO(owner): confirm whether the mobile/web app always sends a key, and whether agents can see it.`

### 3.4 Receipts


An agent can only open **their own** receipts. Admins can reprint any receipt. Numbers look like `TU-2026-000123` (prefix, year, sequence). The receipt is a **snapshot**: it keeps the values and language from the moment it was issued, even if settings change later. The office receipt list returns the newest 500 receipts in the chosen date range and says when it was truncated.

| Need | How | Counted as reprint? |
|---|---|---|
| See a receipt I issued | `GET /agents/me/receipts/{receiptNumber}` | No |
| List my receipts | `GET /agents/me/receipts` | n/a |
| Reprint a receipt (paper copy) | `GET /agents/receipts/{receiptNumber}` | **Yes**, the count goes up and the slip is marked as a reprint |
| Browse all receipts (office) | `GET /receipts`, `GET /receipts/{receiptNumber}` | n/a |


### 3.5 My transactions and commission (agent)

- **My transactions** : Under your account, the transaction tab lists ledger entries for the top-ups made and the commission received, newest first.
- **My commissions** : Under your account, the commisions tab lists totals for the period (number of top-ups, cash collected, commission) and one row per top-up (newest 500, with a `truncated` flag if there are more). Each row shows the rate that applied at the time. The top-level `rateBps` is today's rate.

### 3.6 Edit or deactivate an agent (office / admin)

- **Edit** : The edit row action shows name, email, phone, status or the linked user.
- **Deactivate** (`DELETE /agents/{id}`): this does **not** erase anything. The agent becomes `inactive` so receipts and float history stay. It is refused while the float balance is not zero. Empty the float first. `TODO(owner): describe how leftover float is returned or settled with the company.`
- An **inactive** agent cannot top up.

Agents only ever see their own profile in lists. Other agents' profiles return "not found" or "forbidden".

## 4. Errors and what they mean

Errors are returned as JSON: `{ "statusCode": 400, "code": "receipts.amountBelowMin", "params": { "min": 1 } }`. The `code` is stable. The web app shows a translated message from it.

### 4.1 Top-up

| Code | Message shown | When it happens | What to do |
|---|---|---|---|
| `receipts.amountPositive` | Amount must be greater than zero | Amount is 0, negative or not a number | Enter a positive amount. |
| `receipts.amountBelowMin` | Amount must be at least {min} | Below `TOPUP_MIN` | Increase the amount. |
| `receipts.amountAboveMax` | Amount must be at most {max} | Above `TOPUP_MAX` | Lower the amount or split per policy. |
| `receipts.amountStepInvalid` | Amount must be a multiple of {step} | Not a multiple of `TOPUP_STEP` | Round to the step. |
| `receipts.discountInvalid` | Discount code "{code}" is not valid | Unknown code | Check the code; codes are not case-sensitive. |
| `receipts.walletCreditZero` | The wallet credit must be greater than zero | Discount leaves nothing to collect | Use a smaller discount or larger amount. |
| `receipts.riderWalletRequired` | Top-ups can only go to a rider or owner wallet | Target wallet is not a rider/owner wallet | Search again and pick a customer from the results. |
| `receipts.invalidLocale` | Unsupported receipt language | Language other than `fr`/`en` | Use `fr` or `en`. |
| `receipts.commissionConfigInvalid` | The agent commission setting {setting} is invalid… | Server commission setting is wrong | Report to an administrator. **All top-ups fail** until fixed. See configuration. |
| `ledger.insufficientWalletBalance` | Insufficient wallet balance | Agent float is lower than the cash to collect | Ask the office to credit the float. |
| `ledger.agentInactive` | The agent account is not active | Agent profile is `inactive` | Contact the office. |
| `ledger.topUpTargetInactive` | The wallet holder's account is not active | Rider/owner account is deactivated | Reactivate the account in the office, or refuse. |
| `ledger.agentTargetCurrencyMismatch` | Agent float and target wallet currency must match | Different currencies | Contact an administrator. |
| `ledger.agentFloatWrongUser` | Agent float does not belong to the acting user | Wallet/agent mismatch | Contact an administrator. |
| `ledger.sourceNotAgentFloat` | Source wallet is not an agent float | Wrong source wallet | Contact an administrator. |
| `ledger.topUpTargetRiderOrOwner` | Top-up target must be a rider or owner wallet | Target is an agent or company wallet | Pick a rider or owner. |
| `ledger.topUpPositive`, `ledger.agentTopUpInvalid` | Top-up amount must be positive / entries are invalid | Amount or discount combination is invalid | Check the amount and discount. |
| `agents.floatWalletMissing` | Agent float wallet is not set up | Signed-in user has no agent profile or wallet | Office must create the agent profile. |
| HTTP 409 | Idempotency key was already used for a different top-up | Same key, different wallet or amount | Use a new key for a new top-up. |
| HTTP 404 | Wallet {id} not found | Wallet does not exist | Search again. |

### 4.2 Finding a customer

| Code / status | Message | Meaning | What to do |
|---|---|---|---|
| `agents.searchTooShort` | Enter at least 2 characters | Query shorter than 2 characters | Type more. |
| 404 | No NFC card found for this token | Unknown card | Check the card or use search. |
| 404 | No rider or owner holds this card | Card unassigned to a rider/owner, or the holder was erased | Use search. |
| `swaps.cardInactive` | *(none, generic message)* | Card is blocked: status is not `active` | Office must unblock it. |
| `swaps.cardExpired` | *(none, generic message)* | Expiry date has passed | Office must renew it. |
| `swaps.cardUnassigned` | *(none, generic message)* | Card has no holder | Assign it to a rider first. |
| `swaps.accountInactive` | *(none, generic message)* | The holder is deactivated | Reactivate the account. |
| `swaps.nfcTokenRequired` | *(none, generic message)* | Empty token | Tap the card again. |

The `swaps.*` codes have no translation in the web app yet, so the screen shows a generic error. The meaning in the table is what to tell the agent. See the [error catalog](../../reference/error-catalog.md).

### 4.3 Receipts

| Code / status | Message | Meaning | What to do |
|---|---|---|---|
| `receipts.receiptAccessDenied` | You can only reprint receipts you issued | Receipt belongs to another agent | Ask that agent or an admin. |
| 404 | Receipt not found | Wrong number | Check the number. |

### 4.4 Managing agents

| Code | Message | Meaning | What to do |
|---|---|---|---|
| `agents.userNotFound` | User with id {userId} not found | The user id does not exist | Create the user first. |
| `agents.linkedMustBeAgent` | Linked account must have type agent | User has another type | Use a user of type agent. |
| `agents.portalNoOwnerId` | Agent portal users must not have ownerId set | User is attached to an owner | Use an agent account with no owner. |
| `agents.profileExists` | This user already has an agent profile | One profile per user | Edit the existing agent. |
| `agents.duplicateAgent` | An agent with this portal user or wallet already exists | Duplicate created at the same time | Refresh the list. |
| `agents.duplicatePortalUser` | An agent with this portal user already exists | Linking a user used by another agent | Choose another user. |
| `agents.floatNotEmpty` | This agent still has float in their wallet; empty it before deactivating | Balance is not zero | Settle the float, then deactivate. |
| 404 | Agent with id {id} not found | Missing, or not visible to you | Check the id. |

Common to all endpoints: **401** (not signed in or token expired, tokens last 8 hours by default), **403** (missing permission), **400 with `validation.failed`** (a field has the wrong type or length; the `errors` list names the fields).

> Note for developers: the codes `agents.multipleNameMatches` and `agents.multipleNameMatchesNarrow` exist in the error catalog and translations, but the current search code never raises them. It returns up to 20 matches instead.

## 5. Developer notes

### 5.1 Endpoints

| Method and path | Permission | Purpose |
|---|---|---|
| `GET /agents/top-up-targets?q=` | `wallets:agent-topup` | Search riders/owners |
| `POST /agents/top-up-targets/nfc` | `wallets:agent-topup` | Find by NFC token (POST keeps tokens out of URLs and logs) |
| `POST /agents/top-ups` | `wallets:agent-topup` | Perform a top-up. Body: `walletId`, `amount`, optional `idempotencyKey`, `discountCode`, `note`, `locale` |
| `GET /agents/receipts/:receiptNumber` | `wallets:agent-topup` | Reprint (counted) |
| `GET /agents/me/receipts` | `wallets:agent-topup` | List own receipts |
| `GET /agents/me/receipts/:receiptNumber` | `wallets:agent-topup` | View own receipt (not counted) |
| `GET /agents/me/transactions` | `wallets:read` | Own ledger entries (`agent_topup`, `agent_commission`) |
| `GET /agents/me/commissions` | `wallets:agent-topup` | Commission report for a date range |
| `GET/POST/PATCH/DELETE /agents`, `/agents/:id` | `agents:read/write/delete` | Agent management (DELETE deactivates) |
| `POST /wallets/:id/float-credit` | `wallets:credit` | Fund a float from a company payment |
| `GET /receipts`, `/receipts/:receiptNumber` | `receipts:read` | Office view of receipts |

Interactive Swagger documentation: is configured in `server/src/configure-swagger.ts`. and available at `/api/docs`

### 5.2 How a top-up is processed

All steps run in **one database transaction**: either everything is saved or nothing.

1. Read the commission setting (a bad value fails here, before money moves).
2. Price the amount (min/max/step, discount, tax).
3. If the idempotency key was seen: return the earlier result, or fail with 409 if it does not match.
4. Check the target wallet is a rider or owner wallet.
5. Allocate the receipt number.
6. Post the ledger transaction: debit agent float by the cash collected, credit the target wallet, and debit the promo expense account for any discount. Checks: agent is active and owns the float, target holder is active, same currency, float is sufficient (row-locked, so concurrent top-ups cannot overdraw).
7. Post the commission (idempotency key `agent-commission:<topUpTransactionId>`), when above zero.
8. Store the receipt snapshot.

### 5.3 Ledger kinds and accounts

- `agent_topup`: the money movement.
- `agent_commission`: credit to the agent float, debit to the system expense account `agent_commissions`.
- Discounts debit the system promo expense account.
- All amounts are handled in integer cents internally.

### 5.4 Things to know

- Commission is rounded **down** to the cent.
- Float is a normal wallet: the agent cannot go below zero.
- Deleting an agent is a soft deactivation, by design, to keep receipts and history.
- **refunds or corrections** policies are still in development. As of now, a wrong top-up cannot be reversed from the app.
