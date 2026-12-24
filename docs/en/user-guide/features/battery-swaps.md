# Battery swaps

> Audience: end users (station swappers, office staff, riders) and developers. French version: [../../../fr/guide-utilisateur/fonctionnalites/echanges-de-batteries.md](../../../fr/guide-utilisateur/fonctionnalites/echanges-de-batteries.md)

## 1. Overview

A **swap** replaces the discharged battery on a rider's bike with a charged one from a station's shelf. A **swapper** (station operator) runs it from the web app. The rider, or the fleet owner for owner accounts, pays a **fee** from their wallet. The fee depends on how much more charge the new battery has than the one returned.

For every swap the system records: the rider, bike, station, swapper, NFC card, the battery returned and the one given out, both charge readings, a verification photo, the fee, the payment and a full audit trail.

The wallet must be funded first. See [Agents and rider top-ups](agents-and-topups.md).

## 2. Lifecycle

```
assigned ──▶ completed ──▶ reversed   (refund only)
    ├──────▶ failed
    └──────▶ cancelled
initiated ──▶ assigned | cancelled    (manual records only)
```

| Status | Meaning |
|---|---|
| `assigned` | Pack reserved for the rider; fee not yet charged. A swap started through the normal workflow begins here. |
| `completed` | Batteries exchanged, fee charged. |
| `failed` / `cancelled` | Nothing charged; the reserved pack returns to the shelf. Final. |
| `reversed` | A completed swap whose fee was refunded. Final. |
| `initiated` | Only for swaps created by hand in the back office. No money or battery effect. |

A rider and a bike can each have **one open swap at a time** (`initiated` or `assigned`). A forgotten manual `initiated` record therefore **blocks** the next swap for that rider and bike until it is cancelled.

## 3. Who can do what

| Action | Permission | Roles by default |
|---|---|---|
| Run a swap (NFC tap, assign, photo, complete/fail/cancel) | `swaps:operate` | `swapper`, who must be **assigned to a station** and can only work at that station |
| View swaps | `swaps:read` | `swapper` (their station's swaps), `rider` and `owner` (their own), back-office roles (all) |
| Create or edit a swap by hand | `swaps:write` | `office_manager` |
| Cancel an open swap from the back office | `swaps:delete` | `office_manager` |
| Refund a completed swap | `swaps:override` | `office_manager` |

`admin` bypasses these checks, including the station restriction. `TODO(owner): confirm these roles match your production setup.`

## 4. How to run a swap (swapper)

**Before you start**, check that the rider has an active NFC card and a bike with a battery recorded on it, and that the wallet has enough money (see *worst-case check* below).

1. **Tap the rider's NFC card.** The app shows the rider, the bike and the battery currently on it, with its serial number. The card must be active, not expired, and assigned to an active rider (or owner).
2. **Choose the battery to give out** from the station's available batteries. A pack at the station counts as available when its charge is **above 80%**. Lower ones show as charging.
3. **Enter the charge of the returned battery** (read it from the bike display or the label) as the **incoming %**, and confirm its serial number. It must be at or below the allowed maximum, **20% by default** (`SWAP_MAX_INCOMING_SOC`).
4. **Assign.** The system checks the rider, bike, card and wallet, then **reserves** the chosen pack. A provisional fee is shown. It becomes final at step 6.
5. **Do the physical exchange.**
6. **Photograph the new battery's display and enter its charge (outgoing %).** This step is required before completing. The system now calculates the **final fee** and locks it.
7. **Complete.** The fee is taken from the wallet, the new battery is recorded on the bike, and the returned battery goes onto the station shelf. If the swap did not happen, choose **failed** or **cancelled** instead. Nothing is charged and the reserved pack goes back to the shelf.

`TODO(owner): describe your station procedure for riders without a working card, or with a bike that has no battery recorded.`

### How the fee is calculated

```
value of a pack = charge % × SWAP_FULL_BATTERY_FEE
fee             = max(0, value of pack given out − value of pack returned)
```

Example with `SWAP_FULL_BATTERY_FEE` = 100. The rider returns a pack at 15% and receives one at 95%. The fee is 95 − 15 = **80**.

**Worst-case check at assign.** Before handing over a pack, the system checks the wallet could pay if the new pack turned out to be at 100%: 100 − 15 = **85**. If the balance is lower, the swap is refused with `swaps.insufficientBalanceForSwap`, which reports the amount required and the balance. Top up first.

If the fee is 0, for example because the new pack is no more charged than the returned one, the swap completes with no charge.

**Who pays.** A rider pays from their own wallet. For an owner account, the **fleet (owner) wallet** pays. If a VAT rate is configured (`SWAP_FEE_VAT_RATE_BPS`), it is **included** in the fee and recorded separately in the accounts.

The rate and the incoming charge are **frozen** on the swap at assign. Changing settings later does not change a swap in progress.

## 5. After the swap

- **Finding swaps.** The swaps list and detail pages show status, fee, payment and the photo. Swappers see their station's swaps. Riders and owners see their own.
- **Refund** (office manager). Returns the **full** fee of a *completed* swap to the payer's wallet and marks the swap `reversed`. It is only possible when the payment was captured and the fee is above 0. The batteries are **not** moved back. An optional reason (up to 500 characters) is recorded.
- **Cancel from the office** (office manager). Cancels an open swap and returns the reserved pack to the shelf. Swaps are never deleted, so the history is kept.
- **Edit** (office manager). Only the notes and the swapper can be changed, and only while the swap is open. Status and money change only through the workflow.

`TODO(owner): state who may approve a refund, any limits, and how a rider disputes a fee.`

## 6. Errors and what they mean

Every error carries a `code`. **None of the swap codes has a translated message in the web app yet**, so the screen shows a generic error. Use the tables below to tell the swapper what to do. See also the [error catalog](../../reference/error-catalog.md).

### Starting: NFC tap

| Code | Message shown | Meaning and fix |
|---|---|---|
| `swaps.nfcTokenRequired` | *(none, generic message)* | The NFC token is empty. Tap the card again. |
| `swaps.cardInactive` | *(none, generic message)* | The NFC card is blocked (status is not `active`). The office must unblock it. |
| `swaps.cardExpired` | *(none, generic message)* | The NFC card's expiry date has passed. The office must renew it. |
| `swaps.cardUnassigned` | *(none, generic message)* | The NFC card is not assigned to anyone. Assign it to a rider or owner first. |
| `swaps.accountInactive` | *(none, generic message)* | The rider or owner account (or the card holder) is deactivated. |
| `swaps.cannotOperateSwap` | *(none, generic message)* | This account type cannot start or take part in a swap. |
| `swaps.ownerUserNotLinked` | *(none, generic message)* | The owner user has no owner profile linked. |
| `swaps.riderNoBike` | *(none, generic message)* | The rider has no bike assigned. Assign a bike first. |
| `swaps.bikeNoMountedPack` | *(none, generic message)* | The bike has no battery recorded as mounted, so there is nothing to return. Attach a battery to the bike first. |

### Assigning a battery

| Code | Message shown | Meaning and fix |
|---|---|---|
| `swaps.operatorRequired` | *(none, generic message)* | A swapper must be specified for this action (admin and office actions need `swapperId`). |
| `swaps.operatorMismatch` | *(none, generic message)* | A swapper may only act as themselves; the `swapperId` sent is someone else's. |
| `swaps.operatorInactive` | *(none, generic message)* | The swapper account is deactivated. |
| `swaps.operatorNotAllowed` | *(none, generic message)* | This user type may not operate swaps. |
| `swaps.incomingSerialRequired` | *(none, generic message)* | The returned battery serial number is empty. Enter it. |
| `swaps.outgoingSerialRequired` | *(none, generic message)* | The serial number of the battery given out is empty. Enter it. |
| `swaps.outgoingIncomingSame` | *(none, generic message)* | The battery given out and the one returned are the same. Check both serials. |
| `swaps.incomingSerialMismatch` | *(none, generic message)* | The returned serial is not the battery currently mounted on the bike. Re-read the label. |
| `swaps.userNotOnBike` | *(none, generic message)* | The rider is not the user assigned to this bike. Check the bike or the rider. |
| `swaps.bikeNoFleetOwner` | *(none, generic message)* | The bike has no fleet owner, so the swap cannot be billed. Link the bike to an owner. |
| `swaps.cardUserMismatch` | *(none, generic message)* | The card belongs to a different user than the rider of this swap. |
| `swaps.incomingSocTooHigh` | *(none, generic message)* | The returned battery's charge is above `SWAP_MAX_INCOMING_SOC` (default 20%). Rejected. |
| `swaps.swapFullBatteryFeeUnset` | *(none, generic message)* | Server setting `SWAP_FULL_BATTERY_FEE` is missing or invalid. Administrator action. See configuration. |
| `swaps.swapAlreadyInProgress` | *(none, generic message)* | The bike or the rider already has an open swap. Finish or cancel it first. |
| `swaps.insufficientBalanceForSwap` | *(none, generic message)* | The payer wallet cannot cover the worst-case fee. Top up the rider (or owner) wallet, then retry. |
| `swaps.riderWalletMissing` | *(none, generic message)* | The rider has no wallet. Create one before swapping. |
| `swaps.ownerWalletMissing` | *(none, generic message)* | The fleet owner who pays for this swap has no wallet. |
| `swaps.batteryNotAvailableAtStation` | *(none, generic message)* | That battery is not available on this station's shelf (wrong station, not charged/available, or already allocated). Choose another pack. |
| `swaps.createFailed` | *(none, generic message)* | The swap could not be created (a duplicate was detected). Refresh and check for an existing swap. |

### Photo and outgoing percentage

| Code | Message shown | Meaning and fix |
|---|---|---|
| `uploads.photoRequired` | A photo file is required |  |
| `uploads.photoTooLarge` | Photo must be 5 MB or smaller |  |
| `uploads.photoInvalidType` | Photo must be a JPEG, PNG, WebP, or GIF image |  |
| `swaps.outgoingSocRequired` | *(none, generic message)* | The outgoing battery percentage is missing. Enter an integer 0 to 100. |
| `swaps.swapFeeQuoteInvalid` | *(none, generic message)* | An SOC value is outside 0 to 100, no incoming reading exists, or `SWAP_MAX_INCOMING_SOC` is invalid. |
| `swaps.swapPhotoInvalidState` | *(none, generic message)* | The photo/outgoing-SOC step is only allowed while the swap is `assigned`. |
| `swaps.feeLocked` | *(none, generic message)* | The outgoing percentage was already recorded and cannot be changed (only the same value may be resent, or an admin may override). |

### Completing, failing or cancelling

| Code | Message shown | Meaning and fix |
|---|---|---|
| `swaps.invalidAction` | *(none, generic message)* | The completion action must be `completed`, `failed` or `cancelled`. |
| `swaps.invalidTransition` | *(none, generic message)* | The swap is no longer open (already completed, failed, cancelled or reversed), so it cannot change. |
| `swaps.verificationPhotoRequired` | *(none, generic message)* | Completing the swap requires the battery-percentage photo. Upload it, then complete. |
| `swaps.feeQuoteNotFinalized` | *(none, generic message)* | The fee cannot be completed: the outgoing battery percentage has not been recorded yet. Submit the photo/percentage step first. |
| `ledger.insufficientWalletBalance` | Insufficient wallet balance |  |
| `swaps.sameBatteryReturnIssue` | *(none, generic message)* | The old and new battery are the same pack, so custody cannot be transferred. |
| `swaps.batteryOnAnotherBike` | *(none, generic message)* | The outgoing battery is already mounted on a different bike. Check the serial. |

### Refund

| Code | Message shown | Meaning and fix |
|---|---|---|
| `swaps.notRefundable` | *(none, generic message)* | The swap cannot be refunded: it must be completed, with payment captured and a fee above 0. |

Other errors you may meet:

| Status | Message | Meaning and fix |
|---|---|---|
| 403 | `Only a swapper assigned to a station may start a swap` | The signed-in user is not a swapper with a station. Ask the office to assign you to a station. |
| 403 | `You may only operate swaps at your assigned station` | The swap belongs to another station. |
| 404 | `No NFC card found for this token` | Unknown card. Check the card. |
| 404 | `Swap transaction with id N not found` | Wrong id, or not visible to you. |
| 409 | `Idempotency key was already used for a different swap` | A retry key was reused with different data. Use a new key. |

## 7. Developer notes

### Endpoints

| Method and path | Permission | Purpose |
|---|---|---|
| `POST /swaps/nfc-tap` | `swaps:operate` | Step 1. Card token → rider, bike, mounted pack, card. |
| `GET /stations/:id/available-batteries` | | Step 2. Shelf packs. |
| `POST /swaps/assign` | `swaps:operate` | Step 3. Reserves a pack. Body: `userId`, `stationId`, `bikeId`, `cardId`, `incomingBatterySerialNumber`, `outgoingBatterySerialNumber`, `incomingSoc`; optional `swapperId` (admin only), `notes`, `idempotencyKey`. |
| `POST /swaps/:id/battery-percentage` | `swaps:operate` | Step 4. Multipart: `file` (image up to 5 MB: JPEG, PNG, WebP or GIF) and `outgoingSoc` (integer 0 to 100). Finalizes the fee. |
| `POST /swaps/:id/complete/:action` | `swaps:operate` | `action` is `completed`, `failed` or `cancelled`. |
| `POST /swaps/:id/refund` | `swaps:override` | Optional body `reason`. |
| `GET /swaps`, `GET /swaps/:id` | `swaps:read` | Read, scoped by role. |
| `POST /swaps`, `PATCH /swaps/:id` | `swaps:write` | Manual record (status `initiated`, unpaid, no ledger or battery effects). Edit notes and swapper. |
| `DELETE /swaps/:id` | `swaps:delete` | Cancels an open swap. |

Interactive documentation: `/api/docs`.

### Retries and idempotency

- **Assign.** Send `idempotencyKey` (up to 64 characters). A retry with the same key returns the original swap instead of `swaps.swapAlreadyInProgress`. Reusing the key with a different rider, bike, station, card, pack or `incomingSoc` returns **409**.
- **Photo step.** Once the fee is final, a non-admin resend with the **same** `outgoingSoc` returns the stored result and discards the new file. A different value is refused with `swaps.feeLocked`. Admins can redo it.
- **Complete.** Repeating the action the swap is already in returns it unchanged. The fee is **never captured twice** (ledger key `swap-fee:<swapId>`).

### What changes in the data

| Step | Effect |
|---|---|
| Assign | Swap created as `assigned`, payment `pending`, fee 0. The rate and incoming charge are frozen on it. A reading is recorded for the returned pack. The chosen pack becomes `in_use` (reserved). Audit entry `battery_assigned`. |
| Photo | Photo stored, `fee` set, outgoing reading recorded, audit entry. |
| Completed | Fee captured in the ledger (`swap_fee`: wallet debit, credit to `swap_fees` revenue and `tax_payable`). Payment `captured`, wallet balance recorded. The bike now holds the new pack (cycle count +1, pack leaves the station). The returned pack goes to the station with the incoming charge: `available` above 80%, otherwise `charging`. With a fee of 0 the payment reference is `NOFEE-<swapId>`. |
| Failed / cancelled | No payment. The reserved pack returns to the shelf (`available` or `charging` by its charge). |
| Refund | Reversing ledger transaction (`swap_refund`). Swap and payment become `reversed`. Battery custody is unchanged. |

Every state change writes an audit log entry. Each step runs in one database transaction with row locks, so concurrent requests cannot double-charge or double-assign.

### Settings

`SWAP_FULL_BATTERY_FEE` (required), `SWAP_MAX_INCOMING_SOC` (default 20) and `SWAP_FEE_VAT_RATE_BPS` (default 0). See [configuration](../../developer-guide/configuration.md#35-battery-swaps).

### Known gaps

- The swap error codes have no translation (section 6).
- `swaps.invalidTransition` is also raised when the bike's mounted pack changed between assign and complete. In that case it means the bike no longer holds the returned pack.
- A refund does not return the batteries. Physical correction is manual.
