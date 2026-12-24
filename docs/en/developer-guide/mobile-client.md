# Building the mobile client

> Audience: developers building a mobile app (the repo has an unfinished Expo starter in `misc/mwanga-mobile`). French version: [../../fr/guide-developpeur/client-mobile.md](../../fr/guide-developpeur/client-mobile.md)

This page lists the API calls a mobile app needs for its jobs: sign in, run a swap (swapper), top up a customer (agent), issue a card, report a battery incident, and the rider's own views. It is written from the server code. Request and response shapes are summarised; the full schemas are in the interactive docs at **`/api/docs`** (JSON: `/api/docs-json`).

Related pages: [Battery swaps](../user-guide/features/battery-swaps.md), [Agents and top-ups](../user-guide/features/agents-and-topups.md), [Users, roles and access](../user-guide/features/users-and-roles.md), [Error catalog](../reference/error-catalog.md), [Configuration](configuration.md).

## 1. State of the repo

`misc/mwanga-mobile` contains only a welcome screen (Expo SDK 57, Expo Router, React Native 0.86). Nothing below is implemented in it yet. Everything below is what the **server already supports**, not what the app does.

## 2. Conventions

| Topic | Rule |
|---|---|
| Base URL | The API host. Local default: `http://localhost:3005` (`PORT`, default 3005). **No `/api` prefix**: routes are `/auth/login`, `/swaps/assign`, … The prefix `api/docs` is only for the documentation. |
| Auth | `Authorization: Bearer <accessToken>`. Tokens last 8 hours by default (`JWT_EXPIRES_IN`). There is **no refresh endpoint**: when you get 401, sign in again. |
| Format | JSON, except photo uploads (multipart). |
| Validation | Unknown fields are **rejected** (`forbidNonWhitelisted`) and fields are validated one at a time (first error only). Send only documented fields. |
| Errors | `{ "statusCode", "code", "params", "message", "errors" }`. **Branch on `code`**, never on `message`. Full list in the [error catalog](../reference/error-catalog.md). |
| Translation | The server does not translate. The web app maps `code` to English or French (`web/messages/sections/errors-server-*.ts`); a mobile app needs its own table, or can reuse those files. |
| Pagination | Optional on some lists: `limit` and `cursor` query parameters; the next cursor is returned in the `X-Next-Cursor` response header. |
| CORS | Open to any origin. This does not affect a native app. |
| Money | Amounts are decimals with at most 2 digits in the API (`amount: 12.50`). |
| Time | ISO 8601 strings, UTC. |

## 3. Which user types the mobile app serves

| Type | Mobile job |
|---|---|
| `swapper` | Run swaps at the assigned station; report battery incidents. |
| `agent` | Find a customer, top up their wallet, print receipts, see commission. |
| `rider` | See own swaps and wallet. |
| `owner` | See own fleet wallet, bikes and riders. |

After login, read `user.type` and `user.permissions` and show only the screens the user can use. The server enforces the same rules (a missing permission gives 403).

## 4. Sign in

| Call | Notes |
|---|---|
| `POST /auth/login` `{ identifier, password }` | `identifier` is the username **or** email (up to 255 characters); password 8–128. Public. Returns `{ accessToken, tokenType: "Bearer", user }`. Wrong credentials, a deactivated or an erased account all return 401 `auth.invalidCredentials`. |
| `GET /auth/me` | Current user with `permissions`. Add `?view=full` for the complete profile. Call it on app start to check the token. |
| `PATCH /auth/me` | Edit own profile. Changing the password needs `currentPassword`. |
| `POST /auth/signup` | Public self sign-up. Creates a **rider** account and signs in. The rider then still needs registering by the office. |
| `POST /auth/forgot-password` `{ email }`, `POST /auth/reset-password` | Always answers the same message, so email existence is not revealed. The reset link opens the **web** app. |
| `POST /auth/erasure-request` (and `/confirm`, `GET`) | Account erasure from the app, which store policies often require. See [Users and roles](../user-guide/features/users-and-roles.md#7-erasure-of-an-account-right-to-be-forgotten). |

The token payload carries `sub` (user id), `type`, `roleId`, `stationId` (for swappers) and `adminBypass`. Treat it as opaque; use `/auth/me`.

## 5. Swapper: run a swap

A swapper must have a **station assigned** (`user.stationId`). Without it the swap calls return 403 "Only a swapper assigned to a station may start a swap".

```
1  POST /swaps/nfc-tap                       tap card  -> rider, bike, mounted pack, card
2  GET  /batteries/serial/:serial            (optional) confirm the pack on the bike by barcode
3  GET  /stations/:stationId/available-batteries   choose the outgoing pack
4  POST /swaps/assign                        reserve the pack (provisional fee)
5  POST /swaps/:id/battery-percentage        photo + outgoing charge (final fee)
6  POST /swaps/:id/complete/completed        capture the fee (or failed / cancelled)
```

1. **NFC tap.** `POST /swaps/nfc-tap` with `{ "nfcToken": "<token read from the card>" }`. Returns the pack mounted on the rider's bike (id, `serialNumber`, `status`, `soc`, …), with `rider` (id, name, wallet), `bike` (id, plate, owner) and `card` (`id`, `serialNumber`, `type`, `status`, `expiresAt`). Keep `rider.id`, `bike.id`, `card.id` and the pack `serialNumber` for step 4. Errors: 404 "No NFC card found for this token", `swaps.cardInactive`, `swaps.cardExpired`, `swaps.cardUnassigned`.
2. **Shelf packs.** `GET /stations/:stationId/available-batteries` (use the swapper's `stationId`). Each pack has `id`, `serialNumber`, `soc`, `soh`, `voltage`, `cycleCount`. Show them and let the operator scan or pick one. The `soc` here is informational only.
3. **Assign.** `POST /swaps/assign` with:

| Field | Value |
|---|---|
| `userId` | rider id from the tap |
| `stationId` | the swapper's station |
| `bikeId` | bike id from the tap |
| `cardId` | `card.id` from the tap |
| `incomingBatterySerialNumber` | serial of the pack on the bike (must match the bike's current pack) |
| `outgoingBatterySerialNumber` | serial of the chosen shelf pack |
| `incomingSoc` | integer 0–100 **read by the operator** on the bike display, not from the battery. Must be at most `SWAP_MAX_INCOMING_SOC` (default 20) |
| `idempotencyKey` | recommended: a UUID, up to 64 characters |
| `notes` | optional, up to 500 characters |

   Do **not** send `swapperId` (it is only for admins). The response contains `assignment` and `swap` (id, status `assigned`, provisional fee). Keep `swap.id`.
4. **Photo and outgoing charge.** `POST /swaps/:id/battery-percentage` as **multipart/form-data** with `file` (image, up to 5 MB; JPEG, PNG, WebP or GIF) and `outgoingSoc` (integer 0–100, read from the new pack's display in the photo). Returns the `swap` with the **final fee** and a `feeQuote` (`fullBatteryFee`, `incomingValue`, `outgoingValue`, `fee`, `feeFinalized`, `currency`). Show the fee to the rider before completing.
5. **Complete.** `POST /swaps/:id/complete/completed` charges the rider's (or owner's) wallet and moves the packs. Use `failed` or `cancelled` to abort: the reserved pack goes back to the shelf and nothing is charged. The body is empty for a swapper; only an admin may send `swapperId`.

Statuses: `initiated` → `assigned` → `completed`, or `failed` / `cancelled`; `reversed` after a refund.

### 5.1 Make it retry-safe
- **Assign** with `idempotencyKey`: if the request times out, send it again with the **same** key and you get the original swap back instead of `swaps.swapAlreadyInProgress`. Reusing a key with different values returns 409. The key is scoped to the signed-in user.
- **Photo step:** resending with the **same** `outgoingSoc` returns the stored result; a different value is refused with `swaps.feeLocked` (admins can redo it).
- **Complete:** repeating the same action returns the swap unchanged and never charges twice.
- Store the `swap.id` locally as soon as step 4 returns, so a crash or lost connection can resume at step 5 or 6.

### 5.2 Errors the app should expect
`swaps.*` codes have **no translated text** today (see the catalog), so the mobile app needs its own messages. Common ones: `ledger.insufficientWalletBalance` (the wallet cannot pay the fee), `swaps.cardInactive`, `swaps.cardExpired`, `swaps.incomingSerialMismatch`, `swaps.incomingSerialRequired`, `swaps.swapAlreadyInProgress`, `swaps.feeLocked`, `swaps.invalidTransition`. Show the rider a clear "top up your wallet" message on `ledger.insufficientWalletBalance`.

### 5.3 See swaps
`GET /swaps` (paginated, scoped: a swapper sees their station's swaps, a rider their own) and `GET /swaps/:id`.

## 6. Agent: top up a customer

```
1  GET  /agents/top-up-targets?q=        search by phone or name  (or)
   POST /agents/top-up-targets/nfc       find by card token
2  POST /agents/top-ups                  perform the top-up
3  GET  /agents/me/receipts/:receiptNumber    receipt (not counted as a reprint)
```

1. **Find the customer.** `GET /agents/top-up-targets?q=<2–120 chars>` returns up to 20 matches: `kind` (`rider` or `owner`), `name`, `walletId`, `currency`, `phoneHint` (last 3 digits). Or `POST /agents/top-up-targets/nfc` with `{ "nfcToken": "…" }` (POST keeps the token out of URLs and logs) to get one match. Check that the target's `currency` equals the agent's float currency.
2. **Top up.** `POST /agents/top-ups` with `walletId` (from step 1), `amount` (max 2 decimals, at least 0.01 and within the configured minimum, maximum and step), and optional `discountCode` (up to 40), `note` (up to 500), `locale` (`fr` or `en`, for the receipt) and **`idempotencyKey`** (up to 64). Returns `{ transaction, receipt, commission }`. `commission` is `null` when commission is off.
3. **Receipt.** `receipt` holds the printable 58 mm receipt content with number `TU-YYYY-NNNNNN`. To show it again use `GET /agents/me/receipts/:receiptNumber`. `GET /agents/receipts/:receiptNumber` counts as a **reprint**, so use it only when the user taps Print again.

Other agent calls: `GET /agents/me/receipts` (own receipts), `GET /agents/me/transactions` (ledger entries `agent_topup` and `agent_commission`), `GET /agents/me/commissions?from&to` (commission report), `GET /wallets` (the agent's own float wallet and balance).

**Always send an `idempotencyKey` for a top-up** (a fresh UUID per attempt, reused on retry). Without it, a retry after a timeout can charge twice. With it, the retry returns the original result. Reusing the key for a different top-up returns 409. Amount rules and money flow are in [Agents and top-ups](../user-guide/features/agents-and-topups.md).

## 7. Issue an NFC card (office or agent)
Needs `cards:write` (office, office manager, agent, admin). The web form is disabled with "Issue NFC cards using the app", so this is a mobile job.

1. Read the card's UID with the phone's NFC reader. Use it as `token` (6–200 characters; the server compares it exactly, so read it the same way every time, for example upper-case hex).
2. `POST /cards` with `token`, `serialNumber` (3–120), `type` (2–30), optional `expiresAt` (ISO, must be in the future) and optional `userId` (an **active** rider or owner account).
3. Assign later with `PATCH /cards/:id` `{ "userId": … }`; `POST /cards/:id/unlink`, `/block`, `/unblock` as needed.

Errors: `cards.duplicateCard` (token or serial exists), `cards.expiryInPast`, `users.inactiveAccount`. Use the same token format for taps in the swap and top-up flows.

## 8. Swapper: report a battery incident
1. Optional photo: `POST /uploads/incident-photo` (multipart `file`, needs `incidents:write`). Keep the returned URL.
2. `POST /incidents` with `batteryId`, `description` (2–4000), optional `image` (the URL) and optional `swapTransactionId` (a swap at the same station).
3. Follow up: `GET /incidents/:id` (with its messages), `POST /incidents/:id/messages` `{ "body": … }` to reply when the status is `awaiting_swapper`.

See [Stations, warehouses, cards, violations and incidents](../user-guide/features/network-and-compliance.md#6-battery-incidents) for the lifecycle. Violations: `POST /violations` (multipart photo via `POST /uploads/violation-photo`).

## 9. Rider and owner views
- Rider: `GET /wallets` (own wallet; `GET /wallets/:id/transactions` for history), `GET /swaps`, `GET /stations`.
- Owner: `GET /wallets` (fleet wallet), `GET /bikes`, `GET /users` (fleet riders), `GET /sales`.
- Profile photo: `POST /uploads/profile-photo` (any signed-in user), then `PATCH /auth/me` with `image`.

Lists are scoped by role on the server; you do not need to filter.

## 10. Practical advice
- **Offline:** every money or stock action needs the server. Queue nothing silently. For a flaky network, keep the idempotency key and the `swap.id` so you can safely retry.
- **Photos:** compress to stay under 5 MB. Only JPEG, PNG, WebP and GIF are accepted.
- **Clock and time zone:** the server uses UTC. Format dates on the device.
- **Receipts:** the 58 mm layout is produced by the server; the app only prints it. Printing again records a duplicate.
- **Tokens:** store them in secure storage, not plain storage. On 401, clear the token and return to sign-in.
- **Permissions:** hide screens by `user.permissions`, but handle 403 anyway.
- **Languages:** the web supports English and French; keep the mobile strings in both.

## 11. Known gaps
- No refresh token and no push notification endpoints.
- No endpoint to look up a card by token for a read-only check, outside the swap tap and the agent target lookup.
- `swaps.*` error codes have no translations; the app must provide its own.
- No API versioning: routes have no `/v1`.
- The incoming charge (`incomingSoc`) and outgoing charge (`outgoingSoc`) are **typed by the operator**, not read from the battery, so the app should make the fields hard to mistype.

## 12. TODO(owner)
- TODO(owner): which store distribution and minimum OS versions are targeted.
- TODO(owner): which NFC card type and token format are used in the field (UID, NDEF text, …) so the app and the web agree.
- TODO(owner): printer model for 58 mm receipts and how the app connects to it.
- TODO(owner): the base URLs of staging and production for the app builds.
