# How-to guides

> Audience: end users of the web app. French version: [../../fr/guide-utilisateur/guides-pratiques.md](../../fr/guide-utilisateur/guides-pratiques.md)

Short step-by-step recipes for the most common jobs. Each recipe says who can do it, the steps, and what to check. For the rules, limits and every error, follow the link to the feature page.

The web app shows these recipes, and a few more, under **User guide** at the bottom of its menu. Each person sees only the recipes for the work their account can do.

Menu names are the ones in the web app's side menu. Button and field names are the English labels. Some screens (such as the agent Top up screen) are only available in English.

| Recipe | Who |
|---|---|
| [1. Create a user](#1-create-a-user) | admin, office, office manager; sales manager for owner and rider accounts only |
| [2. Register a rider](#2-register-a-rider) | office, office manager, sales manager, agent, admin |
| [3. Register a fleet owner](#3-register-a-fleet-owner) | office, office manager, sales manager, agent, admin |
| [4. Add a bike to the stock](#4-add-a-bike-to-the-stock) | office, office manager, admin |
| [5. Add a battery and put it in place](#5-add-a-battery-and-put-it-in-place) | office, office manager, admin |
| [6. Sell a bike to an owner](#6-sell-a-bike-to-an-owner) | sales manager, office manager, admin |
| [7. Record a payment on a sale](#7-record-a-payment-on-a-sale) | same |
| [8. Hand over a sold bike](#8-hand-over-a-sold-bike) | same |
| [9. Set up an agent and fund their float](#9-set-up-an-agent-and-fund-their-float) | office or office manager registers; **only the office manager** (or admin) funds the float |
| [10. Top up a rider or owner (agent)](#10-top-up-a-rider-or-owner-agent) | agent |
| [11. Deactivate a user](#11-deactivate-a-user) | admin deactivates; office, office manager or admin reactivates |

---

## 1. Create a user
**Menu:** People & access → **Users** → **Add user**.
1. Choose the **type**, then fill in username, first and last name, email, password (8 characters or more) and, if you have it, the phone.
2. For a swapper you may pick a station on the **Station** tab. Address, national ID and photo are added later (with **Edit**, or on the **Profile** tab when the person is registered).
3. Press **Create user**.

**Check:** the person can sign in with the username or email.
**Next:** an owner, rider or agent account is only a sign-in account. It still needs registering (recipes 2, 3 and 9).
More: [Users, roles and access](features/users-and-roles.md).

## 2. Register a rider
Prerequisite: the rider has a user account of type **rider** (recipe 1), and a fleet owner exists (recipe 3).
**Menu:** People & access → **Riders** → **Register rider**. (Agents: **Riders** in the agent menu.)
1. On the **Assignment** tab, choose the rider's account (**Find rider**) and the fleet owner (**Find owner**).
2. On the **Profile** tab complete missing phone, national ID, address or photo (they are pre-filled when already on the account).
3. Check the details.
4. Press **Register rider**.

**Result:** the rider is linked to the owner and has a wallet at 0.
**If the rider owns their bike:** do not register them here. Register them as an owner and tick **Also rides their bike** (recipe 3).
More: [Users, roles and access, section 3](features/users-and-roles.md#3-register-a-rider).

## 3. Register a fleet owner
Prerequisite: a user account of type **owner** (recipe 1).
**Menu:** People & access → **Owners** → **Register owner**. (Agents: **Owners** in the agent menu.)
1. On the **Owner details** tab choose the owner's account (**Find account**).
2. Complete the **Profile** tab.
3. Tick **Also rides their bike** if the owner rides one of their own bikes.
4. On the **Fleet bikes** tab, leave **Register fleet bikes for this owner** off unless you are entering bikes the owner already holds. If you turn it on, give each bike a chassis number and a model.
5. Press **Create owner**.

**Result:** the owner record and the fleet wallet (balance 0) exist.
More: [Batteries and bikes](features/batteries-and-bikes.md), [Ledger and wallets](features/ledger-and-wallets.md).

## 4. Add a bike to the stock
Bikes are not created on the Bikes screen. They are **received into a warehouse**.
Prerequisite: a warehouse exists (Fleet & inventory → **Warehouses** → **Add warehouse**).
**Menu:** Fleet & inventory → **Inventory** → **Receive into warehouse**.
1. Choose **Asset type: Bike**.
2. Select the warehouse.
3. Enter the **chassis number** and **model** (required) and the **plate number** if it has one. Add a photo and notes if you like.
4. Keep the bike **in the warehouse** and press **Receive**.

**Result:** the bike is in stock and available for a sale.
**Do not** choose "Fleet owner" at the attach step for a bike: stock bikes go to owners only through a sale (recipe 6), so that step fails with a message telling you to record a sale. The bike stays received in the warehouse.
More: [Warehouse inventory](features/inventory.md), [Batteries and bikes](features/batteries-and-bikes.md).

## 5. Add a battery and put it in place
**Menu:** Fleet & inventory → **Inventory** → **Receive into warehouse** (batteries are not created on the Batteries screen).
1. Choose **Asset type: Battery**, the warehouse, the **serial number** and **model**. Add manufacturer, capacity and state of charge if known.
2. Choose where the pack goes: **Keep in warehouse**, a **Station** (picked on the **Attach to** tab), or a **Fleet bike** (a bike with no pack yet).
3. Press **Receive**.

**Rules:** a *charging* pack must go to a station; an *in use* pack must be on a bike; faulty, grounded, maintenance and retired packs stay in the warehouse.
**Later:** from the Batteries list use **Attach to station** or **Attach to bike**; from Inventory use **Issue from warehouse**.
More: [Warehouse inventory](features/inventory.md), [Batteries and bikes](features/batteries-and-bikes.md).

## 6. Sell a bike to an owner
Prerequisites: the buyer is a registered owner (recipe 3) and a bike is in warehouse stock (recipe 4).
**Menu:** Finance → **Sales** → **New sale**.
1. **Buyer (owner)**: select the owner. A new buyer? Add them under Owners first.
2. **Bike from stock**: select the bike. Only unreserved warehouse bikes appear.
3. **Payment plan**: full payment, or instalments.
4. Enter the **list price** and any **discount**. The total is shown.
5. For instalments, enter the **deposit**, the **instalment amount**, the **number of instalments**, the **frequency** and the **first instalment due** date. The screen previews the schedule and warns if the instalments do not cover the balance.
6. Choose **who will ride it**: decide at handover, or the buyer rides it themselves (the buyer needs a sign-in account).
7. Optionally set the **warranty (months)** and notes, then press **Record sale**.

**Result:** sale `SL-YYYY-NNNNNN` is recorded and the bike is reserved. It leaves stock only at handover.
More: [Bike sales](features/bike-sales.md).

## 7. Record a payment on a sale
**Menu:** Finance → **Sales** → the sale's **Record payment**.
1. Enter the **amount** and the **method**.
2. Enter the **reference** (the receipt number is required for cash).
3. Press **Record payment**.

Paying from the owner's fleet wallet debits that wallet, which agents top up. The sale shows the new paid amount and balance.
More: [Bike sales, section 4.2](features/bike-sales.md).

## 8. Hand over a sold bike
Prerequisite: the deposit (or full price) is paid. The screen tells you how much more is needed.
**Menu:** Finance → **Sales** → the sale's **Hand over**.
1. Select the **battery from stock**. It remains a company asset and is swapped at stations.
2. Select the **rider**, or leave **No rider yet**.
3. Press **Hand over bike**.

**Result:** the bike leaves stock and belongs to the owner's fleet.
To stop a sale instead, use **Cancel sale**, give a reason and decide whether to refund payments. The bike goes back to stock.
More: [Bike sales](features/bike-sales.md).

## 9. Set up an agent and fund their float
1. Create a user of type **agent** (recipe 1).
2. **Menu:** Fleet & inventory → **Agents** → **Register agent**. Choose the account, complete the profile (phone and national ID are needed), press **Create agent**. The float wallet starts at 0.
3. Receive the agent's payment into a company bank account. Check it is real.
4. **Menu:** Fleet & inventory → **Agents** → the agent's row → **Add float** (or Finance → **Wallets** → the agent's row → **Top up**). This needs `wallets:credit`: by default only the office manager and admin.
5. Choose the **Company account**, the **Payment method** (bank transfer, mobile money or cash), then the **Payment reference** (or **Receipt number** for cash, or the **Number used** for mobile money). Enter the **Amount to add** and press **Apply top-up**.

**Result:** the agent's float rises and the company account falls by the same amount.
If the company account has too little money, credit it first from **Company accounts**.
More: [Agents and top-ups](features/agents-and-topups.md), [Ledger and wallets](features/ledger-and-wallets.md).

## 10. Top up a rider or owner (agent)
**Menu:** **Top up** (first item of the agent menu).
1. Type the customer's phone or name in **Phone or name** and press **Find wallet**. (Or tap the customer's NFC card in the mobile app.)
2. If several people match, choose the right one. Check the name and the last digits of the phone.
3. Enter the **Amount** (the currency must match your float).
4. Add a note if useful, then press **Apply top-up**.
5. A **Top-up complete** window opens with the receipt. Print it for the customer.

**Cash to collect:** the amount minus any discount. Your float is debited by that cash amount and the customer's wallet is credited the full amount.
**Check your day:** **My transactions** and **My commissions** in the same menu.
More: [Agents and top-ups, section 3.2](features/agents-and-topups.md).

## 11. Deactivate a user
**Menu:** People & access → **Users** → the user's row → **Deactivate**, then confirm. This needs `users:delete`, which by default only admins hold. The web edit form has no Active switch.
- They can no longer sign in. Their password is removed and any station is cleared.
- You cannot deactivate yourself, and only an administrator can deactivate an admin.
- To bring them back: the user's row → **Edit** → under **Sign-in** choose **Enable sign-in (reactivate account)** **and set a new password**, then **Save changes**.

More: [Users, roles and access, section 4](features/users-and-roles.md#4-edit-deactivate-and-reactivate).

---

## TODO(owner)
- TODO(owner): walk through the app to confirm the button names. Menu paths follow the menu definition in `web/lib/nav.ts`; button and field names come from the message files, not from using the screens.
- TODO(owner): add screenshots.
