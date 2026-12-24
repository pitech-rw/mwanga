# Batteries and bikes

> Audience: end users (office staff, swappers, fleet owners) and developers. French version: [../../../fr/guide-utilisateur/fonctionnalites/batteries-et-motos.md](../../../fr/guide-utilisateur/fonctionnalites/batteries-et-motos.md)

Related: [Warehouse inventory](inventory.md) (how bikes and batteries enter stock) and [Bike sales](bike-sales.md).

## 1. Overview

**Bikes** and **batteries** (packs) are the two physical assets of the service. The system always knows where each one is:

- A **bike** is in the **warehouse**, with a **fleet owner**, or ridden by a **rider**.
- A **battery** is in the **warehouse**, at a **station**, or **mounted on a bike**.

Most movements are not done by hand. Stock comes in and goes out through **inventory**, and batteries change hands between stations and bikes through **swaps** (see [Battery swaps](battery-swaps.md)). This page explains the records, their statuses, and the few things you can edit directly.

## 2. Bikes

### 2.1 Status follows who holds the bike

You do not choose a bike's status normally. It follows the owner and rider fields:

| Situation | Status |
|---|---|
| No owner (warehouse stock) | `available` |
| Issued to a fleet owner, no rider yet | `reserved` |
| Assigned to a rider | `active` |

### 2.2 What a bike record holds

Plate number, chassis number (optional), serial number, model, image, owner, rider, and the battery currently mounted. **Plate and serial number must be unique.**

### 2.3 Rules

1. **A rider needs an owner first.** Issue the bike to a fleet owner, then attach a rider. The rider must belong to **that same owner's fleet**. An owner-type user can ride a bike of their own fleet. The rider account must be active.
2. **A rider needs a battery on the bike.** A bike cannot be given to a rider until it has a battery installed.
3. **Warehouse bikes carry no battery.** A bike with no owner cannot have a battery.
4. **One bike per rider.** Putting a rider on a bike automatically releases whatever other bike they had, back to that bike's owner (status becomes `reserved`).
5. **The battery on a bike changes only through a swap** once the bike is in service. You cannot swap packs by editing the bike. See section 3.3 for the one exception, the first installation.
6. **A bike cannot go back to the warehouse** while a rider is assigned or a battery is installed, and only if it has been through at least one swap. `TODO(owner): confirm this return-to-warehouse rule matches your operations.`

### 2.4 Typical life of a bike

1. **Receive** the bike into the warehouse (Inventory). It is `available`.
2. **Issue** it to a fleet owner (this is tied to a sale in the current process). It becomes `reserved`.
3. **Install a first battery** on it (section 3.3).
4. **Assign a rider.** It becomes `active`.
5. From then on, battery changes happen through swaps.

### 2.5 Who can do what (bikes)

| Action | Permission | Roles by default |
|---|---|---|
| View bikes | `bikes:read` | Back-office roles (all bikes); `owner` (their fleet's bikes); `swapper` (bikes they or their station have served); `agent` (only a bike assigned to them) |
| Edit a bike | `bikes:write` | `office`, `office_manager` |
| Delete a bike | `bikes:delete` | `office_manager` |
| Create a bike directly | admin only | `admin`. Normally bikes enter through **Inventory → receive**. |

`TODO(owner): confirm these roles match your production setup.`

### 2.6 Errors (bikes)

| Code | Message shown | Cause and fix |
|---|---|---|
| `bikes.assignOwnerBeforeRider` | Assign a fleet owner before attaching a rider | A rider was set on a bike with no owner. Issue the bike to a fleet owner first. |
| `bikes.ownerNotFound` | Owner with id {ownerId} not found | The owner id does not exist. Check the owner. |
| `bikes.warehouseNoBatteryOnCreate` | Warehouse bikes cannot be created with a battery installed | Tried to create an owner-less bike with a battery. Create it without a battery. |
| `bikes.warehouseNoBattery` | Warehouse bikes cannot have a battery installed | The edit would leave a bike with no owner holding a battery. Remove the battery first (through a swap or return). |
| `bikes.duplicateIdentity` | A bike with this plate or serial already exists | Plate or serial number already used by another bike. Check the plate and serial number. |
| `bikes.riderRequiresBattery` | A bike must have a battery installed before assigning a rider | A rider is being attached to a bike with no battery. Install the first battery, then assign the rider. |
| `bikes.batteryViaSwapOnly` | Install or remove batteries on bikes only through a swap transaction | The battery field was changed on the bike. Use the battery's own edit for the first installation, then swaps. |
| `fleet.riderWrongOwner` | Rider does not belong to this bike owner | The rider belongs to a different fleet, or to none. Pick a rider of this owner's fleet. |
| `fleet.ownerAccountMismatch` | Owner account does not match this bike owner | The owner-type user is not this bike's owner. Use the bike's own owner account. |
| `fleet.assignedMustBeRiderOrOwner` | Assigned user must be a rider or owner account | The assigned user is neither a rider nor an owner. Choose a rider or owner account. |
| `users.inactiveAccount` | User account is deactivated and cannot be assigned (id {userId}) | The user account is deactivated. Reactivate it first. |


## 3. Batteries

### 3.1 Statuses

| Status | Meaning | Rule |
|---|---|---|
| `available` | In stock or on a station shelf, charged. | At a station, a pack is available when its charge is **above 80%**. |
| `charging` | At a station, not yet charged enough. | **Requires a station.** |
| `in_use` | Mounted on a bike, or reserved at a station for an open swap. | **Requires a bike** (or an open swap). |
| `faulty` | Out of service. | Cannot be placed on a station or bike. |
| `grounded` | Out of service. | Same. |
| `maintenance` | Out of service. | Same. |
| `retired` | Permanently out of service. | Same. |

When a pack at a station has its charge updated, the system sets `available` or `charging` itself by the 80% rule, unless it is `in_use` or out of service. To put a pack back into use, first change its status to something other than the out-of-service ones.

### 3.2 What a battery record holds

Serial number (**unique**), manufacturer, OEM, model, capacity, type (default `lithium`), status, state of charge (SOC, 0 to 100, default 100), state of health (SOH, 0 to 100, default 100), cycle count, voltage, and where it is (station or bike). The cycle count goes up by one each time a swap puts the pack on a bike.

### 3.3 Where a battery can be, and how it moves

```
Warehouse ──(station assignment)──▶ Station shelf ──(swap)──▶ On a bike ──(swap)──▶ Station shelf
Warehouse ──(first installation, before any swap on that bike)──▶ On a bike
```

- **Warehouse → station:** allowed **only while the pack is in warehouse stock**, and only if its status is not out of service.
- **Warehouse → bike (first installation):** allowed only for a bike that already has an **owner**, has **no other battery**, and has **never completed a swap**. The pack must be in warehouse stock (not at a station).
- **Everything after that** (station ⇄ bike) happens **through swaps only**. Editing a battery to move it between a station and a bike is refused.
- A battery cannot be on a bike and at a station at once.
- **Return to warehouse:** the pack leaves the station or bike and becomes `available`; an out-of-service pack keeps its status.

### 3.4 Finding a battery

By **serial number**, which is what the swapper uses at a station. A swapper can see packs at their own station, packs that are `in_use`, and packs on bikes served at their station. Any other pack is reported as "not found".

### 3.5 Who can do what (batteries)

| Action | Permission | Roles by default |
|---|---|---|
| View batteries | `batteries:read` | Back-office roles (all); `swapper` (their station's, plus the scope above). Owners, agents and riders cannot list batteries. |
| Edit a battery | `batteries:write` | `office`, `office_manager` |
| Delete a battery | `batteries:delete` | `office_manager` |
| Create a battery directly | admin only | `admin`. Normally batteries enter through **Inventory → receive**. A new battery is `available`, and cannot be created `charging`, `in_use` or already at a station. |

### 3.6 Errors (batteries)

| Code | Message shown | Cause and fix |
|---|---|---|
| `batteries.serialQueryRequired` | serialNumber query is required | The serial search was empty. Enter or scan the serial number. |
| `batteries.duplicateSerial` | A battery with this serial number already exists | Serial number already used. Check the label. |
| `batteries.bikeAndStation` | A battery cannot be attached to a bike and a station at the same time | Both a bike and a station were sent. Send only one. |
| `batteries.bikeHasDifferentBattery` | That bike already has a different battery installed. Remove it before assigning this pack. | The bike already has another pack, or the pack is on another bike. Remove the other pack first. |
| `batteries.warehouseBikeInstall` | Cannot install a battery on a bike that is still in warehouse stock. Issue the bike to a fleet owner first. | The bike has no owner (warehouse stock). Issue the bike to a fleet owner first. |
| `batteries.stationRequiresInventory` | Assign a battery to a station only while it is in warehouse inventory | The pack is not in warehouse stock (already on a station or bike). Return it to the warehouse first. |
| `batteries.bikeViaSwapOnly` | Move batteries between stations and bikes only through a swap transaction | Moving a pack between a station and a bike by edit, or installing on a bike that already swapped. Use a swap. |
| `batteries.notAssignable` | Faulty, grounded, maintenance or retired batteries cannot be assigned to a station or bike. Set another status first. | The pack's status is faulty, grounded, maintenance or retired. Change the status first. |
| `batteries.chargingRequiresStation` | Charging status requires a station assignment. | Status `charging` set on a pack with no station. Assign a station, or use another status. |
| `batteries.inUseRequiresBike` | In use status requires a bike assignment. | Status `in_use` set on a pack not on a bike or reserved by a swap. Mount it on a bike, or use another status. |


## 4. Other errors you may meet

| Status | Message | Meaning and fix |
|---|---|---|
| 403 | `Insufficient scope to read batteries` / `…to list bikes` | Your role can use the feature but not on this data (for example an owner listing batteries). |
| 403 | `Swapper is not assigned to a station` | A swapper account without a station cannot read batteries or bikes. Ask the office to assign one. |
| 404 | `Bike with id N not found` / `Battery with id N not found` | Wrong id, or not visible to you. |
| 404 | `No battery found with this serial number` | Check the serial. Packs not at your station and not on a visible bike also show as not found. |
| 400 | `validation.failed` | A field is invalid (for example SOC outside 0 to 100). |

See the [error catalog](../../reference/error-catalog.md) for every code.

## 5. Developer notes

### Endpoints

| Method and path | Permission | Purpose |
|---|---|---|
| `GET /bikes`, `GET /bikes/:id` | `bikes:read` | List (paged, scoped) and read |
| `POST /bikes` | `system:admin` | Create. Cannot be created with a rider or a battery |
| `PATCH /bikes/:id` | `bikes:write` | Edit. Owner/rider changes recompute the status |
| `DELETE /bikes/:id` | `bikes:delete` | Hard delete (the stored image is removed too) |
| `GET /batteries`, `GET /batteries/:id` | `batteries:read` | List (paged, scoped) and read |
| `GET /batteries/serial/:serial` | `batteries:read` | Find by serial (used at the start of a swap) |
| `POST /batteries` | `system:admin` | Create (warehouse) |
| `PATCH /batteries/:id` | `batteries:write` | Edit fields, status, SOC; `stationId` moves to or from a station; `bikeId` mounts (non-null) or detaches (null) |
| `DELETE /batteries/:id` | `batteries:delete` | Hard delete |

Interactive documentation: `/api/docs`.

### Notes

- In `PATCH /batteries/:id`, sending a non-null `bikeId` and a non-null `stationId` together is refused. Omit both to leave the location unchanged.
- Changing a battery's location or status keeps the warehouse **inventory record** in step (a pack in stock has an inventory item; leaving stock closes it).
- A bike without an owner, rider or battery is considered warehouse stock.
- Lists are cursor-paged. Swapper bike lists are merged from two queries and paged in memory.
- Setting `bikes.currentBatteryId` directly is refused unless unchanged: use a battery `PATCH` for the first installation and swaps afterwards.

### Known gaps

- `POST /bikes` cannot create a bike with a rider (it needs a battery, and batteries cannot be installed at creation). This is consistent with the intake flow but surprising if you try it by hand.
- `TODO(owner): describe your physical tagging practice (how serial numbers and plates are labelled and checked at intake).`
