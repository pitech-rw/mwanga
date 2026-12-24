# Users, roles and access

> Audience: end users (administrators, office staff, sales managers) and developers. French version: [../../../fr/guide-utilisateur/fonctionnalites/utilisateurs-et-roles.md](../../../fr/guide-utilisateur/fonctionnalites/utilisateurs-et-roles.md)

This page explains who can sign in to Mwanga, how accounts are created and changed, what each role can do, and how an account is deactivated or erased. In the web app the screens are **Users**, **Roles** and **Erasure requests**, all in the **People & access** menu group.

Related pages: [Agents and top-ups](agents-and-topups.md), [Batteries and bikes](batteries-and-bikes.md), [Bike sales](bike-sales.md), [Error catalog](../../reference/error-catalog.md).

## 1. Concepts

- A **user** is a sign-in account. Its **type** (admin, office, rider, …) decides its **role**, and the role decides its **permissions**. The type and the role always have the same name.
- A **permission** is a string like `bikes:write` (`resource:action`). Actions: `read` (list and view), `write` (create and edit), `delete`, plus special ones (`credit`, `operate`, `override`, `handover`, `cancel`, `review`).
- The **admin** role holds `system:admin`, which bypasses every check.
- Some account types have a related record created elsewhere: an **owner** account becomes a fleet owner when it is registered under Owners, a **rider** becomes usable once registered (it then gets a wallet), and an **agent** gets a float wallet through Agents.

### Account types and default permissions

| Type | Who | What they can do (default) |
|---|---|---|
| `admin` | System administrators | Everything. |
| `office` | Back-office staff | Read everything; create and edit riders, owners, agents, bikes, cards, batteries, stations, warehouses, wallets, violations, inventory; create and edit users (never admins); read top-up receipts. No deletes. |
| `office_manager` | Office lead | Everything `office` can, plus: delete most records, credit float and company accounts, read reconciliation, manage swaps (edit, delete, override), review incidents, record and cancel sales and hand over bikes. Can view roles (not edit). |
| `sales_manager` | Sales | Record sales, take payments, hand over bikes, cancel sales; read and write owners and riders; create and edit **owner and rider accounts only**; read bikes, batteries, inventory, warehouses, wallets. |
| `swapper` | Station operator | Run swaps at the assigned station; read riders, bikes, cards, batteries, stations, wallets; record violations and incidents. |
| `agent` | Field agent | Own float wallet and rider/owner top-ups; register riders and owners; read bikes, cards, batteries, stations. |
| `rider` | Rider (mobile app) | See own swaps, wallet and stations. |
| `owner` | Fleet owner | See own fleet wallet, bikes, riders and purchases. |
| `viewer` | Read-only | Read every list and the dashboard; no changes. |

In the app the types are labelled: Admin, Office Support (`office`), Manager (`office_manager`), Sales Manager, Swapper Executive (`swapper`), Field Agent (`agent`), Rider, Fleet Owner (`owner`), Read-only Viewer (`viewer`).

Riders, owners and agents are **scoped**: they only ever see their own data (an owner sees their fleet), whatever the permissions say.

> The permission lists above are the **defaults** from `server/src/auth/permission-catalog.ts`. They are written only for a role that has no permissions yet; after that the database (the Roles screen) is authoritative. The real permissions of a role may therefore differ from this table. See section 5.

## 2. Create a user

Permission: `users:write` (admin, office, office_manager; sales_manager for owner and rider accounts only).

1. Open **Users** and choose to add a user.
2. Fill in:

| Field | Rule |
|---|---|
| Username | 2–40 characters, unique |
| First name, Last name | 2–80 characters each |
| Email | valid address, unique (stored in lower case) |
| Password | 8–128 characters |
| Type | one of the account types above |
| Phone | optional, up to 30 characters, unique if given |
| Address | optional, up to 200 characters |
| National ID | optional, up to 40 characters, unique if given |
| Photo | optional |
| Active | defaults to yes |
| Station | **swappers only**, optional: the station they work at |
| Owner (fleet) | **riders only**, optional: the fleet owner |

3. Save. The person can now sign in with the username or email and the password.

The table lists what the server accepts. The web **Add user** form asks only for the type, username, names, email, password and phone, plus the station for a swapper (**Station** tab). Address, national ID and photo are added later with **Edit**, or on the **Profile** tab when the person is registered as a rider, owner or agent. A rider's fleet owner is set when the rider is registered, or with **Assign fleet owner** on the Users list.

Rules to know:
- Only an **administrator** can create an admin.
- A **sales manager** can create only `owner` and `rider` accounts.
- An **owner** or **agent** account cannot be linked to a fleet owner; only a rider can.
- An **inactive** account cannot be created with a station or fleet owner.
- Creating an owner account does **not** create the fleet owner record or its wallet. Register the owner afterwards under **Owners**.
- Creating a rider account does **not** open the rider's wallet. Register the rider (section 3).

## 3. Register a rider
A rider account must be *registered* before it can be topped up or used in swaps. Registration links the rider to a fleet owner and opens the rider's wallet.
- Permission `riders:write`. Choose the rider account and the fleet owner.
- Only rider-type accounts, active, not yet registered. Each rider is registered once.
- To list riders still waiting, filter Users by type rider and "awaiting registration".

## 4. Edit, deactivate and reactivate

**Edit** (`users:write`): change any field of section 2, including the type (which changes the role) and the password.
- You **cannot change your own type**. Ask another administrator or office manager.
- Changing a user to a non-swapper type clears their station. Only riders can have a fleet owner.
- Only an administrator can edit, promote to, or deactivate an admin.

**Deactivate** (in the web app: the **Deactivate** action on the user's row, which needs `users:delete`, by default held only by admins; the web edit form has no Active switch, although the API also accepts `isActive: false` with `users:write`): the user can no longer sign in. Their password is removed and their station assignment is cleared. Data is kept. You cannot deactivate yourself.

**Reactivate**: **Edit** the user, choose **Enable sign-in (reactivate account)** under **Sign-in** **and set a new password** in the same save. While an account is deactivated you can change nothing else about it until it is reactivated.

> Deactivation is not erasure. For a person's right to be forgotten see section 7.

## 5. Roles screen
Permission `roles:read` to view, `roles:write` to edit, `roles:delete` to delete. By default only administrators hold these (office managers can view).

- **Create a role**: a name of 2–50 characters, unique.
- **Set permissions**: replaces the whole permission list of a role from the catalog of known permissions. An unknown permission is refused.
- **Rename / delete** a role.

Important limits, from the code:
- A user's account type must be one of the **built-in** types (admin, office, office_manager, sales_manager, swapper, agent, rider, owner, viewer). A new custom role can hold permissions but **cannot be given to a user through the type field**, so custom roles have no effect today.
- At server start, a built-in role that has **no permissions at all** receives its defaults. A role that already has any permission is left untouched, so edits made on the Roles screen survive restarts. The command `npm run seed:permissions` is destructive: it force-replaces the permissions of every built-in role with the defaults, discarding edits made on the Roles screen.

## 6. Sign in, password and profile

| Action | How |
|---|---|
| Sign in | Username **or** email, plus password (8–128 characters). Deactivated or erased accounts get the same "Invalid credentials" message. The session token lasts 8 hours by default (`JWT_EXPIRES_IN`). |
| Self sign-up | Public. Creates a **rider** account and signs in. The rider still needs registration (section 3). |
| Forgot password | Enter your email. The reply is always "If an account exists for that email, we sent password reset instructions", so nobody can test whether an email exists. The link is valid for 1 hour and needs email to be configured ([Configuration](../../developer-guide/configuration.md)). |
| Reset password | Open the link, enter a new password. |
| Edit my profile | Name, username, email, phone, address, photo. Changing the password also requires the **current password**. You cannot change your own type or role. |

## 7. Erasure of an account (right to be forgotten)
A signed-in user can ask for their account to be erased. Erased people disappear from lists; their records stay for ledger integrity and are anonymised.

1. The user opens **Account** and requests erasure (optionally with a reason).
2. **Riders, owners, agents and viewers:** confirm with their password and it runs at once.
3. **Staff** (admin, office, office manager, sales manager, swapper): the request waits in **Erasure requests** for an administrator to approve or reject. You cannot approve your own, and an **admin's** erasure needs a second administrator.
4. Blocks: an open swap (finish or cancel it first), or a wallet balance. A non-zero balance must be acknowledged as **forfeited** (it goes to the company's forfeited-balances account, see [Ledger](ledger-and-wallets.md)).

## 8. Expected errors

| Code | Message | Cause and fix |
|---|---|---|
| `auth.invalidCredentials` (401) | Invalid credentials. | Wrong username/email or password, or the account is deactivated or erased. |
| `auth.invalidResetToken` | Invalid or expired reset link. | Request a new link (valid 1 hour). |
| `auth.profileCurrentPasswordRequired` | Current password is required to set a new password. | Fill the current password. |
| `auth.profileCurrentPasswordIncorrect` | Current password is incorrect. | Retype it, or use forgot password. |
| `auth.profileNoFields` | Provide at least one field to update. | Change something before saving. |
| `auth.profileNoPassword` | This account has no password set. Use the forgot-password flow. | Reset the password by email. |
| `auth.profileDuplicateIdentity` | A user with this email, username, or phone already exists | Choose other values. |
| `auth.roleNotProvisioned` | Role "{type}" is not provisioned. Run npm run seed:permissions. | Developer: run the seed (section 9). |
| `users.duplicateIdentity` | A user with this email, username, phone, or national ID already exists | Find the existing user, or change the value. |
| `users.adminAccountRequiresAdmin` (403) | Only an administrator can create, promote, edit or deactivate administrator accounts | Ask an administrator. |
| `users.customerAccountsOnly` (403) | Sales managers can only create or edit owner and rider accounts | Ask an office manager. |
| `users.cannotChangeOwnType` (403) | You can't change your own account type; ask another administrator or office manager | Ask someone else. |
| `users.cannotDeactivateSelf` | You cannot deactivate your own account | Ask someone else. |
| `users.inactiveMustReactivateFirst` | Enable sign-in (reactivate) before changing this account or its assignments | Reactivate, with a new password. |
| `users.reactivationRequiresPassword` | Set a new password when reactivating a deactivated account | Add a password in the same save. |
| `users.inactiveCannotAssignOnCreate` | Inactive accounts cannot be created with station or fleet owner assignment | Create it active, or drop the assignment. |
| `users.inactiveAccount` | User account is deactivated and cannot be assigned (id {userId}) | Reactivate the user first. |
| `users.swapperStationOnly` | Only swapper users can be assigned to a station | Change the type to swapper. |
| `users.stationNotFound` | Station with id {stationId} not found | Pick an existing station. |
| `users.ownerNotFound` | Owner with id {ownerId} not found | Register the owner first. |
| `users.userNotFound` | User with id {userId} not found | Wrong ID. |
| `users.mustBeRider` | Only rider accounts can be registered as riders | Use a rider-type account. |
| `users.riderAlreadyRegistered` | This rider is already registered | Nothing to do. |
| `users.riderRequiresOwner` | Riders must be assigned to an owner (ownerId) | Choose a fleet owner. |
| `fleet.ownerPortalNoOwnerId` | Owner portal accounts must not set ownerId; link via Owner.userId | Remove the fleet owner from an owner account. |
| `fleet.agentNoOwnerId` | Agent accounts must not have ownerId set | Same, for agents. |
| `fleet.onlyRidersOwnerId` | Only riders may have ownerId set | Same, for other types. |
| `roles.duplicateRole` | A role with this name already exists | Pick another name. |
| `roles.unknownPermission` | Unknown permission: {names} | Use only names from the catalog. |
| `erasure.activeRequestExists` | An erasure request is already in progress | Wait for it to finish. |
| `erasure.staffRequiresApproval` | Staff accounts must wait for administrator approval | An administrator must approve. |
| `erasure.confirmPasswordRequired` / `erasure.confirmPasswordIncorrect` | Password is required to confirm erasure / Password is incorrect | Enter your password. |
| `erasure.openSwapInProgress` | Finish or cancel open swaps before erasing your account | Close the swap first. |
| `erasure.walletBalanceRemaining` / `erasure.forfeitureRequired` | Wallet balance must be zero or you must acknowledge forfeiture / Acknowledge wallet balance forfeiture to continue | Spend the balance or accept the forfeiture. |
| `erasure.cannotApproveOwnErasure` | You cannot approve your own erasure request | Another administrator must approve. |
| `erasure.adminFourEyesRequired` | Administrator erasure requires another administrator | Same. |
| `erasure.alreadyErased` | This account has already been erased | Nothing to do. |
| `erasure.requestNotFound` / `erasure.requestNotConfirmable` | Erasure request not found / This erasure request cannot be confirmed or processed | The request is already treated or does not exist. |
| 403, uncoded | Insufficient permission, or "Only back-office staff may list swappers" | Ask for a role with the permission. |

## 9. Developer notes
- Auth: JWT bearer token. `POST /auth/login`, `/auth/signup`, `/auth/forgot-password`, `/auth/reset-password` are public; `GET`/`PATCH /auth/me` for the profile; `/auth/erasure-request` (create, confirm, read) and `/admin/erasure-requests` (admin list, `:id/approve`, `:id/reject`).
- Users: `GET /users` (paged: `limit`, `cursor`; filters `type`, `activeOnly`, `registered`), `GET /users/:id`, `POST /users`, `PATCH /users/:id`, `DELETE /users/:id` (deactivate), `POST /users/riders`, `GET /users/riders`, `GET /users/swappers`. Interactive docs at `/api/docs`.
- Roles: `GET /roles`, `GET /roles/permission-catalog`, `POST /roles`, `PATCH /roles/:id`, `PUT /roles/:id/permissions`, `DELETE /roles/:id`.
- Defaults live in `server/src/auth/permission-catalog.ts` (`DEFAULT_ROLE_PERMISSIONS`) and are applied at boot only to roles with no permissions (`default-role-permissions.seed.ts`, `bootstrapDefaultRolePermissions`).
- Guards: `JwtAuthGuard` then `PermissionsGuard`, with `@RequirePermissions(...)`. Read scoping for riders, owners and agents is in `auth/read-scope.ts`. Account-type guards are in `users/admin-account-guard.ts`.
- Passwords are hashed; the API never returns the hash (`presentSafeUser`). Erased users are filtered out by `VISIBLE_USER_WHERE`.
- Create the first administrator with `npm run bootstrap:admin` ([Configuration](../../developer-guide/configuration.md)).

## 10. Known gaps
- A custom role cannot be assigned to a user (the account type is limited to the built-in names).
- Deactivation wipes the password, so reactivation always needs a new one.
- "Riders" permissions are marked deprecated in the code but still used.
- No sign-in lockout or rate limit was found in the code. TODO(owner): confirm whether the host or proxy limits attempts.

## 11. TODO(owner)
- TODO(owner): who may hold admin, and the process to grant it.
- TODO(owner): password policy beyond 8 characters, if any.
- TODO(owner): staff onboarding and offboarding checklist.
