# Dashboard, swap revenue and agent commissions

> Audience: end users (managers, office staff, agents) and developers. French version: [../../../fr/guide-utilisateur/fonctionnalites/tableau-de-bord-revenus-commissions.md](../../../fr/guide-utilisateur/fonctionnalites/tableau-de-bord-revenus-commissions.md)

This page explains the reporting screens: the **Overview** (dashboard), **Revenue**, **Agent commissions** (for staff) and **My commissions** and **My transactions** (for agents). All figures come from the swap records, the receipts and the [ledger](ledger-and-wallets.md).

Related pages: [Battery swaps](battery-swaps.md), [Agents and top-ups](agents-and-topups.md), [Bike sales](bike-sales.md), [Ledger, wallets and reconciliation](ledger-and-wallets.md).

## 1. Who sees what

| Screen | Menu | Needs | Default roles |
|---|---|---|---|
| Dashboard: Overview, Riders, Stations & batteries | Overview (top of the menu) | `dashboard:read` | admin, office, office manager, viewer |
| Dashboard: Finance & agents | Overview | `reconciliation:read` | admin, office manager |
| Dashboard: Sales & financing | Overview | `sales:read`, and a back-office account type | admin, office, office manager, sales manager, viewer. **Owners are refused**, although they hold `sales:read` |
| Revenue | Finance → Revenue | `reconciliation:read` | admin, office manager |
| Agent commissions | Finance → Agent commissions | `reconciliation:read` | admin, office manager |
| My commissions, My transactions | agent menu | agent permissions | agent |

Without `reconciliation:read`, money figures (net revenue) are **left out** (shown empty) on the Overview and Stations tabs. A sales manager has no `dashboard:read`, so they see only the Sales tab.

## 2. Choosing a period

Every report has a **Period** row: **Today, Yesterday, This week, This month, Last month, All time**.
- Periods use **your browser's local time**. Weeks start on **Monday**.
- A running period (today, this week, this month) stops at "so far". Nothing is counted in the future.
- Each figure shows a comparison with the same stretch of the period before ("Same time yesterday", "Same time last week", "Same time last month"). A finished period (yesterday, last month) is compared with the whole period before it. **All time** has no comparison.
- The tab and period are kept in the web address (`?tab=riders&period=week`), so you can share or reload a view.
- Days are counted in your browser time zone, which is sent to the server.

## 3. Dashboard

The dashboard has up to five tabs. "Now" blocks show the state **at this moment**, not the period.

### 3.1 Overview
Swap performance for the period: completed swaps a day, **active riders**, **completion rate** (failed and cancelled shown), charge delivered per swap (kWh when pack capacities are recorded, otherwise percentage points), **time to swap** (median, from assigning a pack to completing), and **net swap revenue** (money users only). Charts: completed swaps per day, and swaps by hour of day.
**Now / Needs attention:** ready packs and readiness (ready ÷ (ready + charging)), swaps in progress, open battery incidents, and lists of:
- active stations with fewer than **2** ready packs,
- packs charging with no update for **4 hours** (probably charged but not marked ready),
- swaps open longer than **30 minutes**,
- packs out of service.

### 3.2 Riders
Active riders in the period and over the last 1, 7 and 30 days, **stickiness** (today's riders ÷ the last 30 days' riders), new riders and how many have swapped since, days from sign-up to first swap, wallet top-ups, swap-frequency buckets and rider segments (independent, fleet, owners who ride).
**Now:** prepaid balance, the balance one swap needs, bikes on the road. Lists: riders who **lapsed** (no swap in 7 days after swapping in the last 30), active riders who **cannot pay** their next swap, bikes idle for 7 days, riders with a bike but **no usable card**, cards expiring within 30 days.

### 3.3 Stations & batteries
Per station: swaps and share, completion rate, minutes from assignment to completion (median and 90th percentile), swappers, refunds, charge in and out, net revenue (money users only). Battery incidents per 1,000 swaps, overall and by pack model. **Now:** shelf stock per station, packs by status and place, pack health (state of health) and charge-cycle buckets, and a replacement watchlist for packs under **75%** health.

### 3.4 Finance & agents
Net swap revenue and VAT, refunds and refund rate, revenue per active rider, top-up cash, wallet credit, promotions and commission, agent activity and the top agents by cash collected, bike-sale payments by method. **Now:** customer prepaid balance and the days of swaps it covers, agent float, company account balances ("float cash, not profit"), ledger health (balanced or not). Lists: unbalanced ledger transactions, swaps whose payment status does not match a fee entry, agents whose receipts do not match their float, and agents with less float than a day of their cash collected.

### 3.5 Sales & financing
Sales booked (value, discount, plan mix), bikes handed over, paid off, collections by method. **Credit portfolio now:** outstanding balance, collection rate (paid ÷ due to date), **PAR1 / PAR7 / PAR30** (share of the outstanding balance more than 1, 7 or 30 days late), aging buckets, and instalments due in the next **7** days. Pipeline: reserved, delivered and paying, paid off, bikes in stock and how many are held by reservations. List: credit buyers whose bike has not swapped for 7 days.

### 3.6 Reading the lists
Each "needs attention" list shows the first **50** rows; the count beside it is never capped ("Showing the first 50 of N"). The thresholds (2 packs, 4 hours, 30 minutes, 7 and 30 days, 75% health) are echoed by the server, so the labels always match what was counted. A ratio with nothing to divide by shows as unknown, not 0.

## 4. Revenue

**Finance → Revenue** shows swap revenue per day for the chosen period, in your time zone.

| Column | Meaning |
|---|---|
| Date | the day |
| Swaps | swaps with a fee captured that day |
| Fees | fees captured, **net of VAT** |
| VAT | VAT collected |
| Refunded | fees refunded that day |
| Net | fees minus refunds |

Totals sit above the table: **Net swap fees**, **VAT collected**, **Swaps**. The figures come from the ledger (`swap_fee` and `swap_refund` transactions), not from the swap table.

**Mismatch warning:** "N swaps whose payment status does not match a fee ledger entry." This lists swaps marked as paid but with no fee transaction, or the reverse. It covers **all history**, not just the period. Ask a developer to investigate: the ledger is the reference.

## 5. Agent commissions

### 5.1 Staff view (Finance → Agent commissions)
For the period: **commission paid**, **top-ups**, **cash collected**, and the number of **agents with top-ups**. The table lists every agent (including those with no top-ups, at zero) with status, top-ups, cash collected, commission and **float on hand**. Open an agent to see their **statement**:

| Line | Meaning |
|---|---|
| Float bought | money put into the agent's float |
| Cash collected | cash taken from customers (from receipts) |
| Commission earned | commission credited to the float |
| Other movements | anything else on the float |
| Float on hand now | current balance |
| Credited to wallets, Discounts paid by the company | what customers received and what the company absorbed |
| Checks | **Cash on receipts = float paid out**, **Commission on receipts = commission credited**, and **Float reconciles** |

The statement shows full checks for **All time** only ("Shown for All time only" otherwise). A **Mismatch** means receipts and the ledger disagree: send it to a developer.

### 5.2 Agent view
- **My commissions:** commission earned, top-ups and cash collected for the period, plus a list of your top-ups with receipt, customer, cash collected, rate and commission. Search by receipt or customer. Only your **most recent top-ups** are listed when there are many; the totals cover the whole period. The caption says "You earn {rate} of the cash you collect on every top-up. It is added to your float as soon as the top-up goes through." If commission is switched off, it says so and still shows what you already earned.
- **My transactions:** the top-ups you sent from your float to rider and owner wallets, with the commission paid into your float for each. You can open a receipt and **print** it. Printing again records a duplicate. On a standard printer, change the paper size from A4 to a small one such as Index 3x5.
- After each top-up, a notice shows "Commission +amount" and "Commission this month".

The commission rate is `AGENT_COMMISSION_RATE_BPS` (see [Agents and top-ups](agents-and-topups.md) and [Configuration](../../developer-guide/configuration.md)). It is paid on the cash actually collected, not on discounts.

## 6. Errors you may meet

| Situation | What you see | Fix |
|---|---|---|
| 403 on a tab or page | Forbidden / the tab is missing | You lack `dashboard:read`, `reconciliation:read` or `sales:read`. Ask for the right role. |
| Sales tab refused for an owner | Forbidden | Owners read only their own sales. Use the Sales screen. |
| Net revenue shows empty | no figure | Money figures need `reconciliation:read`. |
| "No swap revenue in this period." | empty table | No fee was captured in the period. |
| "No completed swaps in this period." | empty charts | Pick another period. |
| Invalid range or time zone | 400 validation error | `from` and `to` must be ISO dates, and `tz` an IANA name such as `Africa/Kigali`. |

The generic codes are in the [error catalog](../../reference/error-catalog.md).

## 7. Developer notes
- Dashboard: `GET /dashboard/overview`, `/riders`, `/stations`, `/finance`, `/sales`. Query: `from`, `to` (`[from, to)`), `tz`, `live` (default true; `false` omits the "now" block and is used for comparison fetches). Every response includes `thresholds`.
- Revenue: `GET /reconciliation/swap-revenue`. Commissions: `GET /reconciliation/agent-commissions` and `GET /reconciliation/agents/:agentId/statement`. All need `reconciliation:read`.
- Code: `server/src/dashboard/` (one service per tab, cut-offs in `dashboard-thresholds.ts`, day counting in `dashboard-window.ts`) and `server/src/reconciliation/`. Web: `web/app/components/panel/dashboard/`, `revenue-panel.tsx`, `commissions-panel.tsx`, `agent-commissions-panel.tsx`, `web/lib/periods.ts`.
- A day under way counts as a day once 2 hours of it have passed (so "this week" on Wednesday afternoon is three days).

## 8. Known gaps
- There is no export (CSV or PDF) of these reports.
- The thresholds are fixed in code, not settings.
- The revenue mismatch check scans all history on every load, so it may slow down as data grows.
- The agent statement's checks work only for All time.

## 9. TODO(owner)
- TODO(owner): which figures leadership reviews, and when (daily, weekly).
- TODO(owner): targets (for example completion rate, PAR30, readiness) to compare the dashboard against.
- TODO(owner): who investigates a revenue mismatch or a "Mismatch" on an agent statement, and how fast.
