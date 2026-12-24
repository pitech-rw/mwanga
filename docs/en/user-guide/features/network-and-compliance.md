# Stations, warehouses, NFC cards, violations and incidents

> Audience: end users (office staff, swappers, agents) and developers. French version: [../../../fr/guide-utilisateur/fonctionnalites/reseau-et-conformite.md](../../../fr/guide-utilisateur/fonctionnalites/reseau-et-conformite.md)

This page covers the network (stations and warehouses), rider NFC cards, and the two compliance logs (violations and battery incidents).

Related pages: [Battery swaps](battery-swaps.md), [Warehouse inventory](inventory.md), [Batteries and bikes](batteries-and-bikes.md), [Users, roles and access](users-and-roles.md), [Error catalog](../../reference/error-catalog.md).

## 1. Who can do what

Permissions are `stations`, `warehouses`, `cards`, `violations` and `incidents` with `:read`, `:write`, `:delete`. Incidents also have `incidents:review`.

| Role | Stations | Warehouses | Cards | Violations | Incidents |
|---|---|---|---|---|---|
| admin | all | all | all | all | all |
| office | read, write | read, write | read, write | read, write | read |
| office_manager | + delete | + delete | + delete | + delete | read, **review** |
| swapper | read | no | read | read, write | read, **write** (open and reply) |
| agent | read | no | read, write | read, write | no |
| viewer | read | read | read | read | read |
| rider | read | no | no | only as reporter or offender | no |
| owner | no | no | no | only as reporter or offender | no |

Lists are **scoped**: a swapper sees the violations and incidents of their own station, and the ones they reported. Riders and owners (who have no violations permission by default) would see only what concerns them.

## 2. Stations

A **station** is a swap point with batteries, a charging capacity and swapper operators.

### 2.1 Add a station
Permission `stations:write`. **Network → Stations → Add station.**
- **Name** (2–120 characters, required). Optional: address (500), charging capacity (0 or more), model, photo, latitude and longitude.
- The **code** is assigned automatically in the form `CO-SS-0001`, `CO-SS-0002`, … (maximum 9999). The next code can be previewed.
- Status is `active` unless set otherwise.
- You may assign a swapper at the same time (Assign swapper tab). A swapper is assigned from the station or from their user record, and one swapper works at one station. If a swapper already works at another station, the screen asks you to confirm the move.

### 2.2 Edit, deactivate, delete
Edit name, address, position, capacity, model, photo or status (`active` / `inactive`). Delete needs `stations:delete`. TODO(owner): confirm what should happen to a station that already has swaps. The code has no check, so the database may refuse the delete.

### 2.3 Batteries at a station
Batteries are attached to a station from the Batteries list or from Inventory (see [Warehouse inventory](inventory.md)). A swapper sees which batteries are *available* at their station when running a swap.

## 3. Warehouses

A **warehouse** is a stock location for bikes and batteries (see [Warehouse inventory](inventory.md) for stock).

- **Add** (`warehouses:write`): **Fleet & inventory → Warehouses → Add warehouse.** Name (2–120, required), optional address, phone (40), notes (2000), latitude, longitude, status `active` or `inactive`. The code is automatic: `WH-0001`, `WH-0002`, …
- **Edit:** any of those fields.
- **Inactive warehouses** cannot receive stock or be a transfer destination.
- **Delete** (`warehouses:delete`): only when **empty**. Otherwise you get "Cannot delete a warehouse that still holds stock". Transfer the stock first.
- **Movement history** of a warehouse: open the warehouse (needs `warehouses:read` and `inventory:read`). **Transfer** moves in-stock items to another active warehouse (needs `inventory:write`).

## 4. NFC cards

A card lets a rider (or owner who rides) identify themselves at a swap, and lets an agent find their wallet by tap.

### 4.1 States
A card is usable only when **status is `active`** and it is **not expired**. A blocked or expired card is refused at a swap.

### 4.2 Operations (`cards:write`)
| Action | What it does |
|---|---|
| Issue a card | **People & access → Cards → Issue NFC card**: token (6–200 characters), serial number (3–120), type (2–30), optional expiry (must be in the future), optional rider. The web form is disabled with the hint "Issue NFC cards using the app", so cards are issued from the mobile app. |
| Assign rider / Re-assign | Link the card to an active rider or owner account. |
| Unlink rider | Detach the card from its holder. Refused if it is not linked. |
| Block / Unblock | Switch the status. Use it for lost or stolen cards. |
| Edit | Change token, serial, type, status, expiry (set it to null to remove the expiry), holder. |
| Delete (`cards:delete`) | Remove the card. |

Block, unblock and unlink are written to the audit log.
A card with the same **token** or **serial number** as another cannot be created.

## 5. Violations

A **violation** is a compliance or safety record about a person, optionally at a station.

### 5.1 Log a violation
Permission `violations:write`. **Violations** (at the bottom of the menu) **→ Log violation.**

| Field | Rule |
|---|---|
| Track ID | required, 2–80 characters, unique |
| Title | required, 2–160 characters |
| Reason | required, 2–2000 characters |
| Occurred at | required date and time |
| Reporter user ID | required, an existing user |
| Offender user ID | required, an existing user |
| Station ID | optional, an existing station |
| Severity | `low`, `medium` (default), `high`, `critical` |
| Status | `open` (default), `under_review`, `resolved`, `dismissed` |
| Photo | optional |

### 5.2 Follow up
Edit a violation to change its status, severity or any field (`violations:write`). Delete needs `violations:delete`. TODO(owner): define who decides sanctions and what happens to the offender (the system only records; it does not block or fine anyone).

## 6. Battery incidents

An **incident** is a report that a battery at a station is faulty or damaged. A swapper opens it. A reviewer (office manager or admin) asks questions, then confirms the damage or dismisses it.

### 6.1 Lifecycle

| Status | Meaning | Next step |
|---|---|---|
| `open` | Just reported | Reviewer asks a question, marks damaged or dismisses |
| `awaiting_swapper` | Reviewer asked a question | The reporting swapper replies |
| `awaiting_review` | Swapper replied | Reviewer asks again, marks damaged or dismisses |
| `damaged` | Reviewer confirmed damage (closed) | The pack is moved to the warehouse |
| `dismissed` | Reviewer closed it with no damage (closed) | The pack is released |

### 6.2 Open an incident (swapper)
Only a **swapper assigned to a station** can open one. **Battery incidents** (at the bottom of the menu) **→ Report battery incident.**
1. Choose the battery. It must be at **your** station, not already faulty, and have no open incident.
2. Describe the problem (2–4000 characters). Add a photo.
3. Optionally link a swap done at your station, if the damage was noticed at a handover.
4. Submit.

If the pack was *available* or *charging*, it is set to **faulty** at once, so it cannot be issued.

### 6.3 Review (office manager, admin)
Needs `incidents:review`.
- **Post a question:** allowed when the incident is `open` or `awaiting_review`. It moves to `awaiting_swapper`.
- **Mark damaged:** the pack is set to faulty and returned to the warehouse as stock, the incident is closed with a resolution note. Refused if the pack has left the station or is mounted on a bike (finish the swap first).
- **Dismiss:** closes the incident with an optional note (up to 4000 characters). A pack still faulty at the station goes back to a normal status based on its charge.

### 6.4 Reply (swapper)
When the status is `awaiting_swapper`, the **reporting** swapper posts a reply (1–4000 characters). The status goes to `awaiting_review`. Nobody can post once the incident is closed.

## 7. Expected errors

| Code | Message | Cause and fix |
|---|---|---|
| `stations.uniqueCodeFailed` | Could not assign a unique station code; try again | Two stations were created at the same time. Retry. |
| `stations.duplicateCode` | A station with this code already exists | Duplicate code on edit. |
| `stations.invalidUpdate` | Station could not be updated. | The update was rejected. Check the values. |
| `warehouses.uniqueCodeFailed` | Could not assign a unique warehouse code; try again | Retry. |
| `warehouses.hasStock` | Cannot delete a warehouse that still holds stock | Transfer or remove the stock first. |
| `cards.duplicateCard` | An NFC card with this token or serial number already exists | Use the existing card. |
| `cards.cardNotLinked` | This card is not linked to a rider | Nothing to unlink. |
| `cards.expiryInPast` | The expiry date must be in the future | Choose a later date. |
| `users.inactiveAccount` | User account is deactivated and cannot be assigned (id {userId}) | Reactivate the user before assigning a card. |
| `violations.entityNotFound` | {label} with id {id} not found | Reporter or offender ID does not exist. |
| `violations.stationNotFound` | Station with id {id} not found | Wrong station ID. |
| `violations.duplicateTrackId` | A violation with this track ID already exists | Choose another track ID. |
| `incidents.batteryNotFound` | Battery with id {batteryId} not found | Wrong battery ID. |
| `incidents.batteryWrongStation` | Battery is not at your assigned station | Report only packs at your station. |
| `incidents.batteryAlreadyFaulty` | Battery is already marked faulty | Nothing to report. |
| `incidents.openIncidentExists` | An open incident already exists for this battery | Reply to the existing incident. |
| `incidents.swapNotFound` / `incidents.swapWrongStation` | Swap transaction with id {swapId} not found / Swap transaction is not at your station | Pick a swap done at your station. |
| `incidents.trackIdFailed` | Could not allocate incident track ID; retry | Retry. |
| `incidents.alreadyClosed` | This incident is already closed | No more action possible. |
| `incidents.cannotPostMessage` | You cannot post a message on this incident in its current state | Not your turn (see 6.1). |
| `incidents.batteryLeftStation` | Battery is no longer at the reporting station; cannot mark damaged | Dismiss instead, or bring the pack back. |
| `incidents.batteryMountedOnBike` | Battery is mounted on a bike; complete the swap before marking damaged | Finish the swap first. |
| `incidents.batteryMissing` | Battery not found | The battery record is gone. |
| 403, uncoded | Only swappers may open battery incidents / Swapper is not assigned to a station / Insufficient permissions … | Use a swapper account assigned to a station, or a reviewer for review actions. |
| 404, uncoded | Station / Warehouse / NFC card / Violation / Incident with id … not found | Wrong ID, or not visible to you. |

## 8. Developer notes
- Stations: `GET /stations`, `GET /stations/next-code`, `GET /stations/:id`, `GET /stations/:id/available-batteries` (`swaps:operate`), `POST`, `PATCH /:id`, `DELETE /:id`.
- Warehouses: `GET /warehouses`, `/next-code`, `/:id`, `/:id/movements`, `POST /:id/transfer`, `POST`, `PATCH`, `DELETE`.
- Cards: `GET /cards`, `/:id`, `POST`, `PATCH`, `POST /:id/block`, `/unblock`, `/unlink`, `DELETE`. Usability rule: `cards/card-usability.ts` (`assertCardUsable`).
- Violations: `GET /violations`, `/:id`, `POST`, `PATCH`, `DELETE`.
- Incidents: `GET /incidents`, `/:id`, `POST`, `POST /:id/messages`, `POST /:id/mark-damaged`, `POST /:id/dismiss`.
- Read scopes (`auth/read-scope.ts`): swappers are limited to their station, participants to their own records.
- Station status in the app is `active` or `inactive`, but the server accepts any text up to 20 characters.

## 9. Known gaps
- Cards cannot be issued from the web form (mobile only).
- Station delete has no business check.
- The server accepts any station status text; the web uses only `active` / `inactive`.
- A violation records a reporter and offender by numeric ID, which is awkward to fill by hand.
- Violations have no workflow beyond the status field.

## 10. TODO(owner)
- TODO(owner): policy for lost or stolen cards and card expiry (default validity).
- TODO(owner): who reviews incidents and the expected response time.
- TODO(owner): process for violations: severity guide and sanctions.
- TODO(owner): what to do with a station that closes permanently.
