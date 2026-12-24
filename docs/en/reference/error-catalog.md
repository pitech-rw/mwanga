# Error catalog

> Audience: end users, support staff and developers. French version: [../../fr/reference/catalogue-erreurs.md](../../fr/reference/catalogue-erreurs.md)
>
> The tables in section 4 were generated from `server/src/errors/codes.ts` and the web app's message files (`web/messages/sections/errors-server-en.ts`). If you add or rename a code, update both and regenerate this page.

## 1. How errors look

Every API error is JSON with the same shape:

```json
{ "statusCode": 400, "code": "receipts.amountBelowMin", "params": { "min": 1 } }
```

| Field | Meaning |
|---|---|
| `statusCode` | HTTP status (see section 3). |
| `code` | Stable identifier, `<module>.<name>`. **Match on this**, never on the text. |
| `params` | Values to fill into the message, e.g. `{min}`. |
| `message` | Plain English text. Present only for errors **without** a translated code (section 2). |
| `errors` | Only with `validation.failed`: one entry per bad field, `{ "field": "email", "rule": "isEmail" }`. The server stops at the **first** invalid field. |

The web app turns `code` and `params` into a message in the user's language (English or French). Texts in this catalog are the web app's.

## 2. Errors that have no code

Some errors come from framework defaults or older code paths and carry only an English `message`. The web app cannot translate them, so it shows it as-is, or falls back to a generic message.

| Status | Typical message | Meaning | What to do |
|---|---|---|---|
| 401 | `Unauthorized` | No token, bad token, or token expired (default lifetime 8 hours). | Sign in again. |
| 403 | `Insufficient permissions` | Your role lacks the permission this action needs. | Ask an administrator to adjust your role. |
| 403 | `Insufficient scope to read/list …` | Your role can use the feature but only on your own data (for example an agent sees only their own profile, a rider only their own swaps). | Use an account with wider scope, or open your own record. |
| 403 | `Only back-office staff may list swappers`, `Only swappers may open battery incidents`, `Only a swapper assigned to a station may start a swap` | The action is reserved for another user type. | Use the right account type. |
| 404 | `<Thing> with id N not found` (user, bike, battery, station, agent, owner, sale, incident, swap, wallet, company account, role, inventory item, NFC card…) | The record does not exist, or you are not allowed to see it. | Check the id and refresh. |
| 404 | `Receipt not found`, `No NFC card found for this token`, `No rider or owner holds this card`, `Owner wallet not found`, `Rider wallet not found`, `Resource not found` | Nothing matches. | Check the number or token. |
| 409 | `Idempotency key was already used for a different top-up` / `…swap` | A retry key was reused for a **different** request. | Use a new key for a new action. |
| 409 | `A ledger transaction with this reference already exists` | Duplicate posting caught by the database (usually a concurrent retry). | Reload and check whether the first attempt succeeded. |
| 400 | Messages from validation of request bodies | See `validation.failed` below. | Fix the named field. |
| 500 | `Internal server error` | A bug or an unavailable dependency such as the database. | Report to a developer with the time of the error. |

### Validation (`validation.failed`)

Returned when a request has a missing, mistyped or unexpected field. The web app shows the **first** problem as `<field> <rule>`:

| `rule` | Message |
|---|---|
| `required` | {field} is required |
| `invalid` | {field} is invalid |
| `isEmail` | {field} must be a valid email |
| `isIn`, `isEnum` | {field} has an invalid value |
| `isInt` | {field} must be an integer |
| `isNumber` | {field} must be a number |
| `isBoolean` | {field} must be true or false |
| `isString` | {field} must be text |
| `minLength` / `maxLength` | {field} is too short / too long |
| `min` / `max` | {field} is too small / too large |
| `whitelistValidation`, `forbidNonWhitelisted` | {field} is not allowed (unknown field sent) |

## 3. HTTP status summary

| Status | Used for |
|---|---|
| 200 / 201 | Success. `auth.passwordUpdated` and `auth.passwordResetEmailSent` are **success** codes returned with 200. |
| 400 | Business-rule or validation failure. **Almost every coded error is 400.** |
| 401 | Not signed in, token expired, or wrong credentials (`auth.invalidCredentials`). |
| 403 | Missing permission or scope. Coded 403s: `users.adminAccountRequiresAdmin`, `users.customerAccountsOnly`, `users.cannotChangeOwnType`. |
| 404 | Record not found, including `lookup.notFound`. |
| 409 | Idempotency key reused for something different (`sales.idempotencyKeyReused` and the uncoded swap/top-up cases), or a duplicate ledger reference. |
| 500 | Unexpected server error. |

Reminder: after a **409 on a top-up or swap**, nothing was created by the rejected request.

## 4. Catalog by module

**Notes column.** *Not raised by the current code* means the code and message are defined but no code path raises it today. Entries with `—` in "Message shown" have **no translation in the web app**: the user sees a generic message instead, and the Notes column says what the error means (see section 5).

### Authentication

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `auth.invalidResetToken` | 400 | Invalid or expired reset link. |  |
| `auth.passwordUpdated` | 200 | Password updated. You can sign in now. | Success message, not an error. |
| `auth.passwordResetEmailSent` | 200 | If an account exists for that email, we sent password reset instructions. | Success message, not an error. |
| `auth.profileNoFields` | 400 | Provide at least one field to update. |  |
| `auth.profileNoPassword` | 400 | This account has no password set. Use the forgot-password flow. |  |
| `auth.profileCurrentPasswordRequired` | 400 | Current password is required to set a new password. |  |
| `auth.profileCurrentPasswordIncorrect` | 400 | Current password is incorrect. |  |
| `auth.profileDuplicateIdentity` | 400 | A user with this email, username, or phone already exists |  |
| `auth.invalidCredentials` | 401 | Invalid credentials. |  |
| `auth.roleNotProvisioned` | 400 | Role "{type}" is not provisioned. Run npm run seed:permissions. |  |

### Account erasure

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `erasure.alreadyErased` | 400 | This account has already been erased |  |
| `erasure.requestNotFound` | 400 | Erasure request not found |  |
| `erasure.requestNotConfirmable` | 400 | This erasure request cannot be confirmed or processed |  |
| `erasure.staffRequiresApproval` | 400 | Staff accounts must wait for administrator approval |  |
| `erasure.confirmPasswordRequired` | 400 | Password is required to confirm erasure |  |
| `erasure.confirmPasswordIncorrect` | 400 | Password is incorrect |  |
| `erasure.openSwapInProgress` | 400 | Finish or cancel open swaps before erasing your account |  |
| `erasure.walletBalanceRemaining` | 400 | Wallet balance must be zero or you must acknowledge forfeiture |  |
| `erasure.forfeitureRequired` | 400 | Acknowledge wallet balance forfeiture to continue |  |
| `erasure.cannotApproveOwnErasure` | 400 | You cannot approve your own erasure request |  |
| `erasure.adminFourEyesRequired` | 400 | Administrator erasure requires another administrator | *Not raised by the current code.* |
| `erasure.activeRequestExists` | 400 | An erasure request is already in progress |  |
| `erasure.cannotDeactivateSelf` | 400 | You cannot deactivate your own account this way | *Not raised by the current code.* |

### Users

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `users.riderRequiresOwner` | 400 | Riders must be assigned to an owner (ownerId) | *Not raised by the current code.* |
| `users.ownerNotFound` | 400 | Owner with id {ownerId} not found |  |
| `users.cannotDeactivateSelf` | 400 | You cannot deactivate your own account |  |
| `users.duplicateIdentity` | 400 | A user with this email, username, phone, or national ID already exists |  |
| `users.userNotFound` | 400 | User with id {userId} not found |  |
| `users.swapperStationOnly` | 400 | Only swapper users can be assigned to a station |  |
| `users.stationNotFound` | 400 | Station with id {stationId} not found |  |
| `users.inactiveAccount` | 400 | User account is deactivated and cannot be assigned (id {userId}) |  |
| `users.reactivationRequiresPassword` | 400 | Set a new password when reactivating a deactivated account |  |
| `users.inactiveCannotAssignOnCreate` | 400 | Inactive accounts cannot be created with station or fleet owner assignment |  |
| `users.inactiveMustReactivateFirst` | 400 | Enable sign-in (reactivate) before changing this account or its assignments |  |
| `users.mustBeRider` | 400 | Only rider accounts can be registered as riders |  |
| `users.riderAlreadyRegistered` | 400 | This rider is already registered |  |
| `users.adminAccountRequiresAdmin` | 403 | Only an administrator can create, promote, edit or deactivate administrator accounts |  |
| `users.cannotChangeOwnType` | 403 | You can't change your own account type; ask another administrator or office manager |  |
| `users.customerAccountsOnly` | 403 | Sales managers can only create or edit owner and rider accounts |  |

### Owners

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `owners.userNotFound` | 400 | User with id {userId} not found |  |
| `owners.portalUserMustBeOwner` | 400 | Portal user must have type owner |  |
| `owners.portalUserMustNotHaveOwnerId` | 400 | Owner portal users must not have ownerId set |  |
| `owners.duplicatePortalUser` | 400 | An owner with this portal user already exists |  |
| `owners.duplicateIdentity` | 400 | An owner with this identity already exists |  |
| `owners.riderNeedsAccount` | 400 | Only an owner with a sign-in account can also be a rider |  |
| `owners.hasSales` | 400 | This owner has bought bikes (sale {saleNumber}) and cannot be deleted |  |

### Wallets

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `wallets.notEmptyOrHasHistory` | 400 | This wallet cannot be deleted: it still has a balance or ledger history |  |
| `wallets.ownerNotFound` | 400 | Owner with id {ownerId} not found |  |
| `wallets.walletExists` | 400 | A wallet already exists for this owner |  |

### Bikes

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `bikes.assignOwnerBeforeRider` | 400 | Assign a fleet owner before attaching a rider |  |
| `bikes.ownerNotFound` | 400 | Owner with id {ownerId} not found |  |
| `bikes.warehouseNoBatteryOnCreate` | 400 | Warehouse bikes cannot be created with a battery installed |  |
| `bikes.warehouseNoBattery` | 400 | Warehouse bikes cannot have a battery installed |  |
| `bikes.duplicateIdentity` | 400 | A bike with this plate or serial already exists |  |
| `bikes.riderRequiresBattery` | 400 | A bike must have a battery installed before assigning a rider |  |
| `bikes.batteryViaSwapOnly` | 400 | Install or remove batteries on bikes only through a swap transaction |  |

### Batteries

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `batteries.serialQueryRequired` | 400 | serialNumber query is required |  |
| `batteries.duplicateSerial` | 400 | A battery with this serial number already exists |  |
| `batteries.bikeAndStation` | 400 | A battery cannot be attached to a bike and a station at the same time |  |
| `batteries.bikeHasDifferentBattery` | 400 | That bike already has a different battery installed. Remove it before assigning this pack. |  |
| `batteries.warehouseBikeInstall` | 400 | Cannot install a battery on a bike that is still in warehouse stock. Issue the bike to a fleet owner first. |  |
| `batteries.stationRequiresInventory` | 400 | Assign a battery to a station only while it is in warehouse inventory |  |
| `batteries.bikeViaSwapOnly` | 400 | Move batteries between stations and bikes only through a swap transaction |  |
| `batteries.notAssignable` | 400 | Faulty, grounded, maintenance or retired batteries cannot be assigned to a station or bike. Set another status first. |  |
| `batteries.chargingRequiresStation` | 400 | Charging status requires a station assignment. |  |
| `batteries.inUseRequiresBike` | 400 | In use status requires a bike assignment. |  |

### Stations

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `stations.uniqueCodeFailed` | 400 | Could not assign a unique station code; try again |  |
| `stations.duplicateCode` | 400 | A station with this code already exists |  |
| `stations.invalidUpdate` | 400 | Station could not be updated. |  |

### Warehouses

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `warehouses.uniqueCodeFailed` | 400 | Could not assign a unique warehouse code; try again |  |
| `warehouses.hasStock` | 400 | Cannot delete a warehouse that still holds stock |  |

### Swaps

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `swaps.incomingSerialRequired` | 400 | — | The returned battery serial number is empty. Enter it. |
| `swaps.incomingSerialMismatch` | 400 | — | The returned serial is not the battery currently mounted on the bike. Re-read the label. |
| `swaps.incomingSerialRequiredWhenMounted` | 400 | — | *Not raised by the current code.* |
| `swaps.invalidInput` | 400 | — | *Not raised by the current code.* |
| `swaps.userNotOnBike` | 400 | — | The rider is not the user assigned to this bike. Check the bike or the rider. |
| `swaps.bikeNoFleetOwner` | 400 | — | The bike has no fleet owner, so the swap cannot be billed. Link the bike to an owner. |
| `swaps.nfcTokenRequired` | 400 | — | The NFC token is empty. Tap the card again. |
| `swaps.cardInactive` | 400 | — | The NFC card is blocked (status is not `active`). The office must unblock it. |
| `swaps.cardExpired` | 400 | — | The NFC card's expiry date has passed. The office must renew it. |
| `swaps.cardUnassigned` | 400 | — | The NFC card is not assigned to anyone. Assign it to a rider or owner first. |
| `swaps.cardUserMismatch` | 400 | — | The card belongs to a different user than the rider of this swap. |
| `swaps.riderNoBike` | 400 | — | The rider has no bike assigned. Assign a bike first. |
| `swaps.noBatteryAtStation` | 400 | — | *Not raised by the current code.* |
| `swaps.outgoingSerialRequired` | 400 | — | The serial number of the battery given out is empty. Enter it. |
| `swaps.batteryNotAvailableAtStation` | 400 | — | That battery is not available on this station's shelf (wrong station, not charged/available, or already allocated). Choose another pack. |
| `swaps.outgoingIncomingSame` | 400 | — | The battery given out and the one returned are the same. Check both serials. |
| `swaps.bikeNoMountedPack` | 400 | — | The bike has no battery recorded as mounted, so there is nothing to return. Attach a battery to the bike first. |
| `swaps.verificationPhotoRequired` | 400 | — | Completing the swap requires the battery-percentage photo. Upload it, then complete. |
| `swaps.swapPhotoInvalidState` | 400 | — | The photo/outgoing-SOC step is only allowed while the swap is `assigned`. |
| `swaps.incomingSocTooHigh` | 400 | — | The returned battery's charge is above `SWAP_MAX_INCOMING_SOC` (default 20%). Rejected. |
| `swaps.riderWalletMissing` | 400 | — | The rider has no wallet. Create one before swapping. |
| `swaps.swapFullBatteryFeeUnset` | 400 | — | Server setting `SWAP_FULL_BATTERY_FEE` is missing or invalid. Administrator action. See configuration. |
| `swaps.swapFeeQuoteInvalid` | 400 | — | An SOC value is outside 0 to 100, no incoming reading exists, or `SWAP_MAX_INCOMING_SOC` is invalid. |
| `swaps.feeQuoteNotFinalized` | 400 | — | The fee cannot be completed: the outgoing battery percentage has not been recorded yet. Submit the photo/percentage step first. |
| `swaps.outgoingSocRequired` | 400 | — | The outgoing battery percentage is missing. Enter an integer 0 to 100. |
| `swaps.ownerWalletMissing` | 400 | — | The fleet owner who pays for this swap has no wallet. |
| `swaps.sameBatteryReturnIssue` | 400 | — | The old and new battery are the same pack, so custody cannot be transferred. |
| `swaps.batteryOnAnotherBike` | 400 | — | The outgoing battery is already mounted on a different bike. Check the serial. |
| `swaps.invalidSwapOrPaymentStatus` | 400 | — | *Not raised by the current code.* |
| `swaps.createFailed` | 400 | — | The swap could not be created (a duplicate was detected). Refresh and check for an existing swap. |
| `swaps.invalidSwapStatus` | 400 | — | *Not raised by the current code.* |
| `swaps.invalidPaymentStatus` | 400 | — | *Not raised by the current code.* |
| `swaps.updateFailed` | 400 | — | *Not raised by the current code.* |
| `swaps.operatorRequired` | 400 | — | A swapper must be specified for this action (admin and office actions need `swapperId`). |
| `swaps.riderUserRequired` | 400 | — | *Not raised by the current code.* |
| `swaps.swapperRequired` | 400 | — | *Not raised by the current code.* |
| `swaps.operatorInactive` | 400 | — | The swapper account is deactivated. |
| `swaps.operatorNotAllowed` | 400 | — | This user type may not operate swaps. |
| `swaps.riderAccountRequired` | 400 | — | The user is not a rider account. |
| `swaps.riderInactive` | 400 | — | The rider account is deactivated. Reactivate it first. |
| `swaps.riderNoFleetOwnerShort` | 400 | — | *Not raised by the current code.* |
| `swaps.ownerUserNotLinked` | 400 | — | The owner user has no owner profile linked. |
| `swaps.cannotOperateSwap` | 400 | — | This account type cannot start or take part in a swap. |
| `swaps.accountInactive` | 400 | — | The rider or owner account (or the card holder) is deactivated. |
| `swaps.invalidTransition` | 400 | — | The swap is no longer open (already completed, failed, cancelled or reversed), so it cannot change. |
| `swaps.invalidAction` | 400 | — | The completion action must be `completed`, `failed` or `cancelled`. |
| `swaps.insufficientBalanceForSwap` | 400 | — | The payer wallet cannot cover the worst-case fee. Top up the rider (or owner) wallet, then retry. |
| `swaps.swapAlreadyInProgress` | 400 | — | The bike or the rider already has an open swap. Finish or cancel it first. |
| `swaps.wrongStation` | 400 | — | *Not raised by the current code.* |
| `swaps.operatorMismatch` | 400 | — | A swapper may only act as themselves; the `swapperId` sent is someone else's. |
| `swaps.feeLocked` | 400 | — | The outgoing percentage was already recorded and cannot be changed (only the same value may be resent, or an admin may override). |
| `swaps.notRefundable` | 400 | — | The swap cannot be refunded: it must be completed, with payment captured and a fee above 0. |
| `swaps.manualCreateInitiatedOnly` | 400 | — | *Not raised by the current code.* |

### Uploads

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `uploads.photoRequired` | 400 | A photo file is required |  |
| `uploads.photoTooLarge` | 400 | Photo must be 5 MB or smaller |  |
| `uploads.photoInvalidType` | 400 | Photo must be a JPEG, PNG, WebP, or GIF image |  |

### Company accounts

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `companyAccounts.duplicateAccount` | 400 | A company account with this account number already exists |  |

### Violations

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `violations.entityNotFound` | 400 | {label} with id {id} not found |  |
| `violations.stationNotFound` | 400 | Station with id {id} not found |  |
| `violations.duplicateTrackId` | 400 | A violation with this track ID already exists |  |

### Inventory

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `inventory.warehouseBikeNoBattery` | 400 | Warehouse bikes cannot have a battery installed |  |
| `inventory.warehouseNotFound` | 400 | Warehouse not found |  |
| `inventory.warehouseInactive` | 400 | Warehouse is inactive and cannot accept stock |  |
| `inventory.duplicateBike` | 400 | A bike with this plate number, chassis number, or serial already exists |  |
| `inventory.duplicateBattery` | 400 | A battery with this serial number already exists |  |
| `inventory.notBike` | 400 | This inventory record is not a bike |  |
| `inventory.ownerNotFound` | 400 | Owner with id {ownerId} not found | *Not raised by the current code.* |
| `inventory.notBattery` | 400 | This inventory record is not a battery |  |
| `inventory.batteryNotInStock` | 400 | That battery is not in warehouse stock |  |
| `inventory.stationNotFound` | 400 | Station with id {stationId} not found |  |
| `inventory.bikeReturnRequiresStation` | 400 | Return a bike to warehouse only after it has been checked in at a station (no rider, no battery onboard) |  |
| `inventory.transferSameWarehouse` | 400 | Cannot transfer stock to the same warehouse |  |
| `inventory.transferItemNotInWarehouse` | 400 | One or more items are not in this warehouse |  |
| `inventory.bikeIssueRequiresSale` | 400 | Stock bikes go to owners through a sale. Record a sale and hand the bike over from Sales. |  |
| `inventory.bikeHeldBySale` | 400 | This bike is reserved for sale {saleNumber} |  |
| `inventory.bikeHasSales` | 400 | This bike has a sale on record ({saleNumber}) and cannot be removed |  |

### Sales

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `sales.ownerNotFound` | 400 | Owner with id {ownerId} not found |  |
| `sales.ownerInactive` | 400 | This owner is not active |  |
| `sales.bikeNotInStock` | 400 | Bike {plateNumber} is not in warehouse stock |  |
| `sales.bikeAlreadyHeld` | 400 | This bike is already reserved for sale {saleNumber} |  |
| `sales.totalNotPositive` | 400 | The price after discount must be above zero |  |
| `sales.amountPrecision` | 400 | Amounts can have at most two decimals |  |
| `sales.instalmentTermsRequired` | 400 | An instalment plan needs a deposit, instalment amount, frequency, count and first due date |  |
| `sales.instalmentTermsNotAllowed` | 400 | A full-payment sale has no instalments |  |
| `sales.depositOutOfRange` | 400 | The deposit must be at least zero and below the total price |  |
| `sales.instalmentsDoNotCoverBalance` | 400 | The instalments must add up to the financed balance ({financed}), with a last instalment above zero |  |
| `sales.invalidStatusTransition` | 400 | A {from} sale cannot become {to} |  |
| `sales.termsLockedAfterPayment` | 400 | Price and plan cannot change once a payment is recorded. Cancel and sell again instead. |  |
| `sales.paymentExceedsBalance` | 400 | The payment is more than the outstanding balance ({outstanding}) |  |
| `sales.nothingOwed` | 400 | Nothing is owed on this sale |  |
| `sales.ownerWalletMissing` | 400 | This owner has no wallet |  |
| `sales.handoverPaymentShort` | 400 | Handover needs {required} paid; {paid} received so far |  |
| `sales.idempotencyKeyReused` | 409 | This request was already used for a different sale or payment |  |
| `sales.notEditable` | 400 | Only reserved sales can be edited |  |
| `sales.closed` | 400 | This sale no longer accepts payments ({status}) |  |
| `sales.bikeNotFound` | 400 | Bike with id {bikeId} not found |  |

### Incidents

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `incidents.alreadyClosed` | 400 | This incident is already closed |  |
| `incidents.batteryNotFound` | 400 | Battery with id {batteryId} not found |  |
| `incidents.batteryWrongStation` | 400 | Battery is not at your assigned station |  |
| `incidents.batteryAlreadyFaulty` | 400 | Battery is already marked faulty |  |
| `incidents.openIncidentExists` | 400 | An open incident already exists for this battery |  |
| `incidents.swapNotFound` | 400 | Swap transaction with id {swapId} not found |  |
| `incidents.swapWrongStation` | 400 | Swap transaction is not at your station |  |
| `incidents.trackIdFailed` | 400 | Could not allocate incident track ID; retry |  |
| `incidents.batteryMissing` | 400 | Battery not found |  |
| `incidents.invalidAction` | 400 | This action is not allowed for the incident | *Not raised by the current code.* |
| `incidents.cannotPostMessage` | 400 | You cannot post a message on this incident in its current state |  |
| `incidents.batteryLeftStation` | 400 | Battery is no longer at the reporting station; cannot mark damaged |  |
| `incidents.batteryMountedOnBike` | 400 | Battery is mounted on a bike; complete the swap before marking damaged |  |

### Ledger

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `ledger.lineSingleAccount` | 400 | Each ledger line must reference exactly one account |  |
| `ledger.exactlyTwoLines` | 400 | Ledger transactions require exactly two lines | *Not raised by the current code.* |
| `ledger.minTwoLines` | 400 | Ledger transactions require at least two lines |  |
| `ledger.amountPrecision` | 400 | Amounts can have at most two decimal places |  |
| `ledger.accountCodeMissing` | 400 | Revenue account "{code}" is not configured |  |
| `ledger.floatTargetMustBeAgent` | 400 | Company float can only be credited to an agent wallet. Owners and riders are topped up by an agent. |  |
| `ledger.agentInactive` | 400 | The agent account is not active |  |
| `ledger.topUpTargetInactive` | 400 | The wallet holder's account is not active |  |
| `ledger.refundExceedsCapture` | 400 | No matching fee charge was found to refund |  |
| `ledger.positiveAmount` | 400 | Ledger line amount must be positive |  |
| `ledger.debitCreditMatch` | 400 | Debit and credit amounts must match |  |
| `ledger.oneDebitOneCredit` | 400 | Ledger transactions require one debit and one credit line |  |
| `ledger.insufficientCompanyBalance` | 400 | Insufficient company account balance |  |
| `ledger.insufficientWalletBalance` | 400 | Insufficient wallet balance |  |
| `ledger.floatTopUpAccounts` | 400 | Float top-up must debit company account and credit wallet |  |
| `ledger.floatTopUpReferenceRequired` | 400 | Float top-ups need proof of payment: the receipt number for cash, or the transaction reference |  |
| `ledger.floatTopUpPhoneRequired` | 400 | The mobile money number used is required |  |
| `ledger.companyFloatCreditReferenceRequired` | 400 | Bank transfer reference is required to credit wallet float |  |
| `ledger.companyFloatSourceAccountMissing` | 400 | Company float source account is not configured. Run seed:ledger-accounts. | *Not raised by the current code.* |
| `ledger.currencyMismatchCompanyRevenue` | 400 | Company account and float source currency must match |  |
| `ledger.agentTopUpInvalid` | 400 | Agent top-up entries are invalid |  |
| `ledger.agentTopUpWalletPair` | 400 | Agent top-up must debit the agent wallet and credit a different wallet |  |
| `ledger.revenueAccountMissing` | 400 | Revenue account "{code}" is not configured. Run seed:ledger-accounts. | *Not raised by the current code.* |
| `ledger.agentTopUpReferenceRequired` | 400 | externalReference is required for agent top-up |  |
| `ledger.swapFeeAccounts` | 400 | Swap fee must debit wallet and credit revenue account |  |
| `ledger.currencyMismatchWalletCompany` | 400 | Wallet and company account currency must match |  |
| `ledger.topUpPositive` | 400 | Top-up amount must be positive |  |
| `ledger.sourceNotAgentFloat` | 400 | Source wallet is not an agent float |  |
| `ledger.agentFloatWrongUser` | 400 | Agent float does not belong to the acting user |  |
| `ledger.topUpTargetRiderOrOwner` | 400 | Top-up target must be a rider or owner wallet |  |
| `ledger.agentTargetCurrencyMismatch` | 400 | Agent float and target wallet currency must match |  |
| `ledger.transferInvalid` | 400 | Transfer between wallets is invalid | *Not raised by the current code.* |
| `ledger.swapFeePositive` | 400 | Swap fee amount must be positive |  |
| `ledger.currencyMismatchWalletRevenue` | 400 | Wallet and revenue account currency must match |  |
| `ledger.salePaymentAccounts` | 400 | Invalid accounts for a sale payment |  |
| `ledger.salePaymentReferenceRequired` | 400 | Cash payments need the receipt number; mobile money and bank transfer payments need their reference |  |
| `ledger.salePaymentCurrencyMismatch` | 400 | The payment currency does not match the sale |  |
| `ledger.agentCommissionAccounts` | 400 | Agent commission must debit a system account and credit the agent's float |  |

### Receipts and top-ups

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `receipts.amountPositive` | 400 | Amount must be greater than zero |  |
| `receipts.amountBelowMin` | 400 | Amount must be at least {min} |  |
| `receipts.amountAboveMax` | 400 | Amount must be at most {max} |  |
| `receipts.amountStepInvalid` | 400 | Amount must be a multiple of {step} |  |
| `receipts.discountInvalid` | 400 | Discount code "{code}" is not valid |  |
| `receipts.walletCreditZero` | 400 | The wallet credit must be greater than zero |  |
| `receipts.riderWalletRequired` | 400 | Top-ups can only go to a rider or owner wallet |  |
| `receipts.invalidLocale` | 400 | Unsupported receipt language | *Not raised by the current code.* |
| `receipts.receiptNotFound` | 400 | Receipt not found | *Not raised by the current code.* |
| `receipts.receiptAccessDenied` | 400 | You can only reprint receipts you issued |  |
| `receipts.commissionConfigInvalid` | 400 | The agent commission setting {setting} is invalid. Ask an administrator to fix the server configuration. |  |

### Agents

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `agents.floatNotEmpty` | 400 | This agent still has float in their wallet; empty it before deactivating |  |
| `agents.duplicateAgent` | 400 | An agent with this portal user or wallet already exists |  |
| `agents.duplicatePortalUser` | 400 | An agent with this portal user already exists |  |
| `agents.searchTooShort` | 400 | Enter at least 2 characters |  |
| `agents.multipleNameMatches` | 400 | Multiple riders or owners match that name — use phone instead. | *Not raised by the current code.* |
| `agents.multipleNameMatchesNarrow` | 400 | Multiple riders or owners match that name — narrow the search or use phone. | *Not raised by the current code.* |
| `agents.floatWalletMissing` | 400 | Agent float wallet is not set up |  |
| `agents.userNotFound` | 400 | User with id {userId} not found |  |
| `agents.linkedMustBeAgent` | 400 | Linked account must have type agent |  |
| `agents.portalNoOwnerId` | 400 | Agent portal users must not have ownerId set |  |
| `agents.profileExists` | 400 | This user already has an agent profile |  |

### NFC cards

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `cards.duplicateCard` | 400 | An NFC card with this token or serial number already exists |  |
| `cards.cardNotLinked` | 400 | This card is not linked to a rider |  |
| `cards.expiryInPast` | 400 | The expiry date must be in the future |  |

### Roles

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `roles.duplicateRole` | 400 | A role with this name already exists |  |
| `roles.unknownPermission` | 400 | Unknown permission: {names} |  |

### Validation

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `validation.failed` | 400 | One or more fields are invalid. |  |

### Fleet

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `fleet.userNotFound` | 400 | User with id {userId} not found |  |
| `fleet.assignedMustBeRiderOrOwner` | 400 | Assigned user must be a rider or owner account |  |
| `fleet.riderWrongOwner` | 400 | Rider does not belong to this bike owner |  |
| `fleet.ownerAccountMismatch` | 400 | Owner account does not match this bike owner |  |
| `fleet.ridersRequireOwnerId` | 400 | Riders must be assigned to an owner fleet (ownerId) | *Not raised by the current code.* |
| `fleet.ownerPortalNoOwnerId` | 400 | Owner portal accounts must not set ownerId; link via Owner.userId |  |
| `fleet.agentNoOwnerId` | 400 | Agent accounts must not have ownerId set |  |
| `fleet.onlyRidersOwnerId` | 400 | Only riders may have ownerId set |  |
| `fleet.riderNoFleetOwner` | 400 | Rider is not assigned to a fleet owner |  |
| `fleet.ownerWalletMissing` | 400 | Owner wallet not found for payment capture |  |

### Lookup

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `lookup.notFound` | 404 | No transaction has this number |  |

### Pagination

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `pagination.invalidCursor` | 400 | — | The `cursor` parameter is malformed or expired. Restart the list without it. |

### Common

| Code | HTTP | Message shown | Notes |
|---|---|---|---|
| `unknown` | 400 | — | Fallback code for errors that carry no code of their own (see section 2). |

## 5. Gaps found while writing this catalog (for developers)

Nothing was changed in the code. These are recorded for the team to decide on.

1. **55 of 259 codes have no translation in the web app**, in English or French: **all 53 `swaps.*` codes**, plus `pagination.invalidCursor` and `unknown`. This includes common ones such as `swaps.insufficientBalanceForSwap`, `swaps.incomingSocTooHigh` and `swaps.swapAlreadyInProgress`. A station operator hitting one of them sees the generic fallback message instead of the reason. The explanations in the Notes column were written from the code.
2. **26 codes are defined but never raised** (flagged *Not raised by the current code*). Candidates for removal or for wiring up: for example `agents.multipleNameMatches`, `ledger.exactlyTwoLines`, `receipts.receiptNotFound` (the code uses an uncoded 404 instead), `receipts.invalidLocale` (the DTO rejects it first as a validation error).
3. **Many errors are uncoded** (section 2), mainly `NotFoundException` messages and the 403 scope checks. They always show in English, even in the French interface.
4. **Success codes live in the same catalog** as errors (`auth.passwordUpdated`, `auth.passwordResetEmailSent`).
5. **`validation.failed` reports only the first invalid field** (`stopAtFirstError`), so a form with several mistakes needs several attempts.
6. **Idempotency conflicts are inconsistent**: sales use a coded 409 (`sales.idempotencyKeyReused`), swaps and top-ups use an uncoded 409.
