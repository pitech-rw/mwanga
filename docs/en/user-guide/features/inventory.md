# Warehouse inventory

> Audience: end users (office staff, sales managers) and developers. French version: [../../../fr/guide-utilisateur/fonctionnalites/inventaire.md](../../../fr/guide-utilisateur/fonctionnalites/inventaire.md)

## 1. Overview

**Inventory** tracks the bikes and batteries that are **in a warehouse**, before they go into service. Every stock item is one bike or one battery, in one warehouse, with a history of **movements** (who moved it, when, why).

Inventory is where physical assets **enter** the system and where they **return** to. What happens after that is covered elsewhere:

- A bike leaves stock to a fleet owner through a **sale**: see [Bike sales](bike-sales.md).
- A battery leaves stock to a **station** (shelf), or onto a bike at handover: see [Batteries and bikes](batteries-and-bikes.md).
- Batteries then circulate through [swaps](battery-swaps.md).

```
Receive ──▶ In warehouse stock ──▶ Sale handover (bike + battery to an owner)
                │         └──────▶ Issue battery to a station
                └─ transfer between warehouses
Return to warehouse ◀── bike (after a swap, no rider, no battery) / battery
```

A **warehouse** is a place with a unique code. Only **active** warehouses accept stock. Warehouses are managed in their own section.

## 2. Who can do what

| Action | Permission | Roles by default |
|---|---|---|
| View stock, warehouse movements | `inventory:read` | `office`, `office_manager`, `sales_manager`, `viewer`, `admin`. Back-office only: swappers, agents, owners and riders cannot view inventory. |
| Receive, issue a battery to a station, return, transfer, edit details | `inventory:write` | `office`, `office_manager`, `admin` |
| Delete a stock record | `inventory:delete` | `office_manager`, `admin` |

`TODO(owner): confirm these roles match your production setup.`

## 3. How to use it

### 3.1 Receive a bike

Choose the **warehouse**, then enter the **chassis number** (required), **model** (required), plate number (optional), image and notes. The bike is created with no owner, no rider and no battery, status `available`, and an inventory record with a `receive_bike` movement.

Duplicates are refused: no two bikes may share a plate, chassis number or serial number.

### 3.2 Receive a battery

Choose the warehouse, then enter the **serial number** (required, unique) and **model** (required). Optional: manufacturer, OEM, capacity, type (default `lithium`), charge (SOC), health (SOH), cycle count, voltage and notes. The pack is created `available` and logged with a `receive_battery` movement.

### 3.3 Put stock into service

- **Bike → fleet owner:** only through a **sale** (Sales → record a sale, then hand over). The inventory screen cannot issue a bike directly: it answers *"Stock bikes go to owners through a sale."* At handover, the bike, a battery from stock and optionally a rider are assigned together, and the movement `issue_to_owner` records the sale.
- **Battery → station:** *Issue to station* moves a pack from stock onto a station's shelf. The pack must be in stock and not out of service (faulty, grounded, maintenance, retired).
- **Battery → bike:** at sale handover, or as the first installation (see [Batteries and bikes](batteries-and-bikes.md#33-where-a-battery-can-be-and-how-it-moves)).

### 3.4 Return stock to the warehouse

- **Return a bike:** only after it has been **checked in at a station**: it must have no rider, no battery on board, and have been through at least one swap. Its owner is cleared and it becomes warehouse stock again.
- **Return a battery:** the pack leaves its station or bike and becomes `available` in stock. An out-of-service pack keeps its status.

### 3.5 Transfer between warehouses

From a warehouse, select up to **200** in-stock items and send them to another **active** warehouse, with an optional note. Both warehouses record a movement (`transfer_out` and `transfer_in`). You cannot transfer to the same warehouse, and every selected item must be in the source warehouse.

### 3.6 Edit and delete

- **Edit** an item's details while it is in stock: notes, model, and for a bike its plate, chassis number and image; for a battery its serial number, manufacturer, OEM, type, capacity and voltage. Location, status and assignment cannot be edited here. They move through receive, transfer, issue and sale.
- **Delete** (office manager) removes the stock record **and the bike or battery itself**, with its movement history. A bike that has **any sale on record** can never be deleted this way.

### 3.7 Movement history

Each item shows its movements, newest first. Each warehouse also has a movement log. Movement types you will see: `receive_bike`, `receive_battery`, `issue_to_owner` (with the sale), `issue_to_station`, `transfer` (in and out), `return_to_warehouse` and `adjust` (a correction of the item's details).

## 4. Errors and what they mean

| Code | Message shown | Cause and fix |
|---|---|---|
| `inventory.warehouseNotFound` | Warehouse not found | The warehouse id does not exist. Choose an existing warehouse. |
| `inventory.warehouseInactive` | Warehouse is inactive and cannot accept stock | The warehouse is deactivated. Pick an active warehouse or reactivate it. |
| `inventory.duplicateBike` | A bike with this plate number, chassis number, or serial already exists | Plate, chassis or serial already used. Check the numbers. |
| `inventory.duplicateBattery` | A battery with this serial number already exists | Serial number already used. Check the label. |
| `inventory.notBike` | This inventory record is not a bike | The record is a battery, not a bike. Open the right record. |
| `inventory.notBattery` | This inventory record is not a battery | The record is a bike, not a battery. Open the right record. |
| `inventory.batteryNotInStock` | That battery is not in warehouse stock | The battery is on a station or bike, or not in stock. Return it to stock first, or pick another. |
| `batteries.notAssignable` | Faulty, grounded, maintenance or retired batteries cannot be assigned to a station or bike. Set another status first. | The pack is faulty, grounded, in maintenance or retired. Change its status first. |
| `inventory.stationNotFound` | Station with id {stationId} not found | The station id does not exist. Choose an existing station. |
| `inventory.bikeReturnRequiresStation` | Return a bike to warehouse only after it has been checked in at a station (no rider, no battery onboard) | The bike still has a rider, or never went through a swap. Check it in at a station first. |
| `inventory.warehouseBikeNoBattery` | Warehouse bikes cannot have a battery installed | The bike still carries a battery. Remove the battery first. |
| `inventory.transferSameWarehouse` | Cannot transfer stock to the same warehouse | Source and destination are the same. Pick a different destination. |
| `inventory.transferItemNotInWarehouse` | One or more items are not in this warehouse | Some selected items are not in the source warehouse (already moved or issued). Refresh and reselect. |
| `inventory.bikeIssueRequiresSale` | Stock bikes go to owners through a sale. Record a sale and hand the bike over from Sales. | Issuing a bike straight from inventory is not allowed. Record a sale, then hand over from Sales. |
| `inventory.bikeHeldBySale` | This bike is reserved for sale {saleNumber} | The bike is reserved for a sale. Cancel or complete that sale first. |
| `inventory.bikeHasSales` | This bike has a sale on record ({saleNumber}) and cannot be removed | A bike with any sale on record cannot be deleted. Keep it for the history. |
| `warehouses.hasStock` | Cannot delete a warehouse that still holds stock | Deleting a warehouse that still holds stock. Transfer or return the stock first. |


Other errors you may meet:

| Status | Message | Meaning and fix |
|---|---|---|
| 403 | `Insufficient scope to read inventory` | Your role cannot view inventory (only back-office roles can). |
| 404 | `Inventory item with id N not found` / `Warehouse with id N not found` | Wrong id, or the item is no longer in stock. |
| 400 | `warehouses.hasStock`: Cannot delete a warehouse that still holds stock | Transfer the stock out first. |

See the [error catalog](../../reference/error-catalog.md) for every code.

## 5. Developer notes

### Endpoints

| Method and path | Permission | Purpose |
|---|---|---|
| `GET /inventory?kind=&warehouseId=` | `inventory:read` | List stock (kind `bike` or `battery`) |
| `GET /inventory/:id`, `GET /inventory/:id/movements` | `inventory:read` | Item and its history |
| `POST /inventory/receive/bike` | `inventory:write` | Body: `warehouseId`, `chassisNumber`, `model`; optional `plateNumber`, `image`, `status`, `notes` |
| `POST /inventory/receive/battery` | `inventory:write` | Body: `warehouseId`, `serialNumber`, `model`; optional manufacturer, OEM, capacity, type, SOC, SOH, cycle count, voltage, notes |
| `POST /inventory/:id/issue/bike` | `inventory:write` | **Always refused** (`inventory.bikeIssueRequiresSale`). Use the sale handover |
| `POST /inventory/:id/issue/battery/station` | `inventory:write` | Body: `stationId` |
| `POST /inventory/return/bike/:bikeId`, `POST /inventory/return/battery/:batteryId` | `inventory:write` | Return to stock |
| `PATCH /inventory/:id` | `inventory:write` | Edit details of an in-stock item |
| `DELETE /inventory/:id` | `inventory:delete` | Delete record and asset |
| `POST /warehouses/:id/transfer` | `warehouses:read` + `inventory:write` | Body: `itemIds` (1 to 200), `toWarehouseId`, optional `notes` |
| `GET /warehouses/:id/movements` | warehouses | Movement log, optional `limit` |

Interactive documentation: `/api/docs`.

### Notes

- A bike is "in stock" when it has no owner, no rider and no battery. A battery is "in stock" when it has no station and is not mounted on a bike. The inventory record follows these rules automatically whenever a bike or battery changes.
- `POST /inventory/:id/issue/bike` still exists in the API (with its `ownerId`, `batteryId`, `userId` body) but only returns the "requires a sale" error. The real path is `POST /sales/:id/handover`.
- A bike delivered through a sale handover leaves stock in the same transaction as the sale status change.

### Known gaps

- Inventory is **back-office only**. A station swapper cannot see what stock the warehouse holds.
- `TODO(owner): describe your intake procedure (who checks serial numbers, photographs, condition grading) and your stock-count routine.`
