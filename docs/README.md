# Mwanga documentation

Documentation of the Mwanga platform (NestJS API in `server/`, Next.js app in `web/`), in English and French. French index: [README.fr.md](README.fr.md).

Pages are written from the code. Items marked `TODO(owner)` need information only the owner has.

## User guide

| Page | Covers |
|---|---|
| [How-to guides](en/user-guide/how-to.md) | Step-by-step recipes: create a user, add a bike, sell a bike, top up |

### Features

| Page | Covers |
|---|---|
| [Users, roles and access](en/user-guide/features/users-and-roles.md) | Accounts, account types, permissions, sign-in, erasure |
| [Agents and rider top-ups](en/user-guide/features/agents-and-topups.md) | Agents, float, commission, top-ups, receipts |
| [Battery swaps](en/user-guide/features/battery-swaps.md) | Swaps, fees, refunds |
| [Batteries and bikes](en/user-guide/features/batteries-and-bikes.md) | Bike and battery records, riders, owners |
| [Stations, warehouses, cards, violations, incidents](en/user-guide/features/network-and-compliance.md) | Network, NFC cards, compliance logs |
| [Dashboard, revenue and commissions](en/user-guide/features/dashboard-revenue-commissions.md) | Reporting screens, periods, KPIs, agent statements |
| [Transaction lookup](en/user-guide/features/transaction-lookup.md) | Support search by receipt, sale, ledger or payment reference |
| [Warehouse inventory](en/user-guide/features/inventory.md) | Warehouses, stock, receiving and issuing |
| [Bike sales](en/user-guide/features/bike-sales.md) | Full and instalment sales, payments |
| [Ledger, wallets and reconciliation](en/user-guide/features/ledger-and-wallets.md) | Double-entry ledger, wallets, company accounts, reports |

## Developer guide

| Page | Covers |
|---|---|
| [Configuration reference](en/developer-guide/configuration.md) | Environment variables, deployment, CI, hosting |
| [Building the mobile client](en/developer-guide/mobile-client.md) | API call sequences: sign in, swap, top-up, cards, incidents |

## Reference

| Page | Covers |
|---|---|
| [Error catalog](en/reference/error-catalog.md) | Every API error code, with meaning and fix |

## Open TODO(owner) items

List them with `grep -rn "TODO(owner)" docs/en`. Count them per page with `grep -r "TODO(owner)" docs/en | grep -v ":#" | cut -d: -f1 | sort | uniq -c`. The French pages carry the same items.

## Security note

The configuration page refers to `infra.md` at the repo root for server credentials. Keep that file out of version control and out of any published docs.
