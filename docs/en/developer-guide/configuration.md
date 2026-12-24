# Configuration reference

> Audience: developers and DevOps. French version: [../../fr/guide-developpeur/configuration.md](../../fr/guide-developpeur/configuration.md)

Mwanga is configured entirely through environment variables. The **server** reads them at runtime. The **web app** reads a few at **build time**, so they are added into the image.

## 1. How configuration is loaded

### Server

The server loads files by `NODE_ENV` (default `development`), see `server/src/load-env.ts`:

| Order of precedence | Source | Use |
|---|---|---|
| 1 (wins) | Real environment variables (Compose `environment`, CI, shell) | Per-container overrides |
| 2 | `.env.<NODE_ENV>` (e.g. `.env.staging`, `.env.production`) | Values for one environment |
| 3 | `.env` | Defaults shared by every environment |

- Missing files are skipped. A container that gets all its variables from Compose loads no file at all.
- Start from the template: `cp server/.env.example server/.env`.

### On a deployed host

`docker-compose.yml` passes `.env` and then `.env.${NODE_ENV}` (optional) to the server. The host's `.env` **must** contain `NODE_ENV=staging` or `NODE_ENV=production`. `scripts/deploy-remote.sh` refuses to deploy otherwise. The same `.env` is also given to the web container, which overrides `PORT`, `NODE_ENV` and `HOSTNAME` itself.

### Web app

`NEXT_PUBLIC_*` variables are inlined into the JavaScript bundle at build time. Changing them on a running host has **no effect**. CI builds one web image per environment (`<sha>-staging`, `<sha>-production`). See [section 4](#4-web-app-variables).

## 2. Environments at a glance

| | development | staging | production |
|---|---|---|---|
| `NODE_ENV` | unset / `development` | `staging` | `production` |
| Database | Compose `db` container (`docker-compose-dev.yml`) | Bundled container (`COMPOSE_PROFILES=local-db`) or external | External Postgres (Supabase). `local-db` is rejected by the deploy script |
| Image storage | Local `uploads/` or R2 (`STAGING_STORAGE_*`) | R2 (`STAGING_STORAGE_*`) | R2 (`STORAGE_*`) required, unless `ALLOW_LOCAL_UPLOADS=true` |
| Server port | 3005 | 3005 (bound to 127.0.0.1) | 3005 (bound to 127.0.0.1) |
| Web port | 5000 | 3000 (bound to 127.0.0.1) | 3000 (bound to 127.0.0.1) |

## 3. Server variables

Legend. **Req** = required. Unless stated otherwise, the server starts without optional values and uses the default shown.

### 3.1 Core

| Variable | Req | Default | Description |
|---|---|---|---|
| `NODE_ENV` | host `.env`: yes | `development` | Picks `.env.<NODE_ENV>`, the web image tag, and the storage variable set. Values: `development`, `staging`, `production`. |
| `PORT` | no | `3005` | HTTP port. The server listens on `0.0.0.0`. |
| `DATABASE_URL` | **yes** | none | PostgreSQL connection string (PostgreSQL 15 or later). Used by the app and by migrations. |
| `JWT_SECRET` | **yes** | none | Signing key for login tokens. The server fails to start without it. Use a long random string, different per environment. Changing it logs everyone out. |
| `JWT_EXPIRES_IN` | no | `8h` | Token lifetime, in [`ms`](https://github.com/vercel/ms) format (`15m`, `8h`, `7d`). |

**`DATABASE_URL` notes**

- Production uses Supabase. Take the **session pooler** (port `5432`) or the **direct** connection, with `?sslmode=require`.
- **Do not use the transaction pooler (port `6543`).** Migrations need a real session.
- With the bundled Postgres container the host is **postgres**, not **localhost**: `postgresql://<user>:<password>@postgres:5432/<db>?schema=public`.
- With the bundled container you must also set `POSTGRES_USER`, `POSTGRES_PASSWORD` and `POSTGRES_DB` in `.env`.

**CORS.** The API currently accepts requests from **any origin** (`origin: true`, with credentials). There is no allow-list variable. 

### 3.2 Email (password reset)

The server picks a transport in this order: **SMTP** (Zoho) if `SMTP_HOST`, `SMTP_USER` and `SMTP_PASS` are all set, otherwise **Resend** if `RESEND_API_KEY` is set, otherwise **none** (no email is sent).

| Variable | Req | Default | Description |
|---|---|---|---|
| `SMTP_HOST` | for SMTP | none | e.g. `smtppro.zoho.com` |
| `SMTP_PORT` | no | `465` | |
| `SMTP_SECURE` | no | `true` | Any value except `false` means TLS. Use `false` for STARTTLS ports such as 587. |
| `SMTP_USER` | for SMTP | none | Login. Also used to build the sender when `MAIL_FROM` is unset. |
| `SMTP_PASS` | for SMTP | none | Use an app-specific password if the provider has 2FA. |
| `MAIL_FROM` | no | `Mwanga <SMTP_USER>` | Sender: `Mwanga <support@mwanga.app>`. |
| `RESEND_API_KEY` | for Resend | none | Fallback transport. |
| `RESEND_FROM_EMAIL` | no | `Mwanga <onboarding@resend.dev>` | Sender when using Resend. Use a verified domain in production. |
| `NEXT_PUBLIC_API_URL` (server side) | **yes in staging/prod** | `http://localhost:5000` | **Current behaviour:** the server builds the reset link as `<NEXT_PUBLIC_API_URL>/reset-password?token=…` (token valid 1 hour). 

### 3.3 Image storage (Cloudflare R2)

Set **all four** `*_STORAGE_`* values of your environment, or **none**. A partial set stops the server at startup.

| Environment | Variables |
|---|---|
| development, staging | `STAGING_STORAGE_BUCKET`, `STAGING_STORAGE_ID`, `STAGING_STORAGE_SECRET`, `STAGING_STORAGE_PUBLIC_BASE_URL` |
| production | `STORAGE_BUCKET`, `STORAGE_ID`, `STORAGE_SECRET`, `STORAGE_PUBLIC_BASE_URL` |

| Value | Format |
|---|---|
| `…_BUCKET` | `https://<account>.r2.cloudflarestorage.com/<bucket>`. The bucket name must be the first path segment. |
| `…_ID` / `…_SECRET` | R2 access key id and secret. |
| `…_PUBLIC_BASE_URL` | Public URL images are served from (`https://pub-xxxx.r2.dev` or a custom domain). Absolute URL. |

Behaviour when storage is **not** configured:

- **Development/staging:** images are stored on local disk under `uploads/`.
- **Production:** the server **refuses to start**, because local files are lost when the container is replaced and only the replica that saved them can serve them. To accept local disk on a single host with a persistent `uploads/` volume, set `ALLOW_LOCAL_UPLOADS=true`.

### 3.4 Agent top-ups, commission and receipts

These settings drive the agent flow: an agent tops up a rider's wallet, a receipt is printed, and the agent earns a commission.

| Variable | Req | Default | Description |
|---|---|---|---|
| `TOPUP_MIN` | no | `0.01` | Smallest top-up amount. |
| `TOPUP_MAX` | no | `1000000` | Largest top-up amount. |
| `TOPUP_STEP` | no | none | If set, top-up amounts must be a multiple of this value (validated, positive). |
| `TOPUP_TAX_RATE_BPS` | no | `0` | Tax rate in basis points (`1800` = 18%). The tax is **inclusive**: it is extracted from the wallet credit (`amount × bps / (10000 + bps)`), not added on top. |
| `TOPUP_DISCOUNT_JSON` | no | none (no codes) | Discount codes, e.g. `{"WELCOME":{"amountOff":5}}`. Codes are matched upper-case. A discount reduces the cash the rider pays, not the wallet credit, and must leave a cash amount above 0. **Malformed JSON, or entries with a non-positive `amountOff`, are silently ignored.** Check the value after editing. |
| `AGENT_COMMISSION_RATE_BPS` | no | `200` | Commission as basis points of the cash the agent collected (`200` = 2%, `0` = off). Integer 0 to 10000. |
| `AGENT_COMMISSION_MAX` | no | no cap | Cap on the commission for **one** top-up, in currency units, at most 2 decimals, greater than 0. Recommended, since `TOPUP_MAX` allows very large top-ups. |

**How commission works.** The base is the cash the agent actually collected (after any discount). It is credited to the agent's float in the same ledger transaction as the top-up, rounded **down** to the cent, then capped by `AGENT_COMMISSION_MAX` (if it exists). An invalid rate or cap **fails the top-up** with a `commissionConfigInvalid` error instead of paying a wrong commission, so a typo here blocks all top-ups until fixed.

> 1 basis point (bps) = 0.01%. `100 bps = 1%`.

Receipt (58 mm text slip, 32 columns) and numbering:

| Variable | Default | Description |
|---|---|---|
| `RECEIPT_MERCHANT_NAME` | `Kivu Energy` | Name printed in the header. |
| `RECEIPT_MERCHANT_TIN` | empty | Tax identification number. |
| `RECEIPT_MERCHANT_ADDRESS` | empty | Address line(s). |
| `RECEIPT_SUPPORT_PHONE` | empty | Printed in the footer when set, e.g. `+243 738 000 000`. |
| `RECEIPT_PREFIX` | `TU` | Prefix of top-up receipt numbers. |
| `SALE_PREFIX` | `SL` | Prefix of sale numbers, e.g. `SL-2026-000001`. |
| `RECEIPT_DEFAULT_LOCALE` | `fr` | Receipt language when none is requested. `fr` or `en`. |
| `RECEIPT_TIMEZONE` | `Africa/Kigali` | IANA time zone used for dates on receipts. |

> Changing `RECEIPT_PREFIX` or `SALE_PREFIX` only affects numbers issued after the change. Existing documents keep their number.

### 3.5 Battery swaps

| Variable | Req | Default | Description |
|---|---|---|---|
| `SWAP_FULL_BATTERY_FEE` | **yes** | none | Price of a 100% charged pack. Must be greater than 0. If unset or invalid, swap fee calculation fails with `swapFullBatteryFeeUnset`. |
| `SWAP_MAX_INCOMING_SOC` | no | `20` | Highest state of charge (%) accepted on the **returned** pack, 0 to 100. Above this, assigning a pack is rejected. |
| `SWAP_FEE_VAT_RATE_BPS` | no | `0` | Inclusive VAT rate in basis points on swap fees. The fee is split into `swap_fees` revenue and `tax_payable`. **Not listed in `.env.example`.** |

**Fee formula.** `fee = max(0, outgoingValue − incomingValue)`, where `value = SOC% × SWAP_FULL_BATTERY_FEE`. The rider wallet is charged when the swap is completed. Example with a fee of 100: a rider returns a pack at 15% and receives one at 95%, so the fee is 95 − 15 = **80**.

### 3.6 First administrator (bootstrap)

On an empty database no one can log in. Create the first user once with `npm run bootstrap:admin`. The command **refuses to run once any user exists**, so it is safe to leave in place.

| Variable | Req | Default | Description |
|---|---|---|---|
| `BOOTSTRAP_ADMIN_PASSWORD` | **yes** | none | At least 8 characters. |
| `BOOTSTRAP_ADMIN_USERNAME` | no | `admin` | |
| `BOOTSTRAP_ADMIN_EMAIL` | no | `admin@mwanga.local` | Stored lower-case. |
| `BOOTSTRAP_ADMIN_FIRST_NAME` | no | `Admin` | |
| `BOOTSTRAP_ADMIN_LAST_NAME` | no | `User` | |
| `BOOTSTRAP_ADMIN_ROLE` | no | `admin` | Must be a valid user type name, otherwise the command exits with an error. |

Please remove `BOOTSTRAP_ADMIN_PASSWORD` from the environment after use.

### 3.7 Container-only variables

| Variable | Default | Description |
|---|---|---|
| `RUN_MIGRATIONS` | `true` | Set by Compose. The `migrate` one-shot service sets `true`, API replicas set `false`, so replicas never race on migrations. |
| `MIGRATION_ATTEMPTS` | `3` | Retries when a migration fails (for example when another runner applied the plan first). |
| `IMAGE_TAG` | none (required) | Full 40-character commit SHA to deploy. Passed by `scripts/deploy.sh`. |
| `COMPOSE_PROFILES` | none | Set to `local-db` to run the bundled Postgres container (staging/dev only). |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | none | Credentials for the bundled Postgres container. |

## 4. Web app variables

Defined in `web/.env` for local development. In CI they are passed as Docker build arguments.

| Variable | Req | Where it is set in CI | Description |
|---|---|---|---|
| `NEXT_PUBLIC_API_URL` | **yes (build fails without it)** | GitHub Environment variable, one per environment (`staging`, `production`) | Public URL of the API. Default for local dev: `http://localhost:3005`. |
| `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` | **yes (build fails without it)** | Repository variable (same for all environments) | Google Maps key for place search and maps. Restrict it by HTTP referrer in Google Cloud, because it ships to browsers. |
| `NEXT_PUBLIC_DEFAULT_PASSWORD` | no | not set by CI | Password pre-filled on user-creation forms. Default `change-me`. Visible to every browser, so treat it as a convenience, not as a secret. |

## 5. CI/CD variables and secrets

| Name | Type | Scope | Used by |
|---|---|---|---|
| `DOCKERHUB_USERNAME` | secret | repository | Docker Hub login and image namespace |
| `DOCKERHUB_TOKEN` | secret | repository | Docker Hub login |
| `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` | variable | repository | web image build |
| `NEXT_PUBLIC_API_URL` | variable | environments `staging` and `production` | web image build |

Deploy script variables (run from a developer machine, see `scripts/deploy.sh`):

| Variable | Req | Description |
|---|---|---|
| `DEPLOY_HOST` | yes | Server hostname or IP. |
| `DEPLOY_PATH` | yes | Directory on the server holding `docker-compose.yml`, `.env` and `.env.<NODE_ENV>`. |
| `DEPLOY_USER` | no | SSH user. |
| `SSH_IDENTITY` | no | Path to the SSH private key. |
| `IMAGE_TAG` | yes | Full commit SHA to deploy. |

## 6. Startup errors and what they mean

| Message (abridged) | Cause | Fix |
|---|---|---|
| `Configuration key "JWT_SECRET" does not exist` | `JWT_SECRET` missing | Set it in the environment's `.env` file. |
| `Object storage is partly configured: missing …` | Only some of the four storage values are set | Set all four, or none. |
| `Object storage (R2) is not configured. In production…` | `NODE_ENV=production` without R2 | Set the `STORAGE_*` values, or `ALLOW_LOCAL_UPLOADS=true` on a single host with a persistent volume. |
| `… must be an absolute URL, got "…"` | Bucket or public URL is not a full URL | Include `https://`. |
| `STORAGE_BUCKET URL must include bucket name as the first path segment` | Bucket URL has no bucket | Use `https://<account>.r2.cloudflarestorage.com/<bucket>`. |
| `set NODE_ENV (staging or production) in .env` | Host `.env` lacks `NODE_ENV` | Add `NODE_ENV=staging` or `production`. |
| `set IMAGE_TAG to the commit SHA to deploy` | Compose run without `IMAGE_TAG` | Run `IMAGE_TAG=<sha> ./scripts/deploy.sh`. |
| `DATABASE_URL points at the postgres container but COMPOSE_PROFILES=local-db is not set` | Mismatch between URL and profile | Add `COMPOSE_PROFILES=local-db` or point the URL at the real database. |
| `production must use the external database` | `local-db` enabled in production | Remove `local-db` from `COMPOSE_PROFILES`. |
| `Database migrations failed after N attempt(s)` | Migration error or unreachable database | Check `DATABASE_URL`, the port (use 5432, not 6543), and the `migrate` service logs. |
| `MARKER_ORIGIN_MISMATCH` (in retries) | Two runners migrated at once | Normal: the retry re-plans and finishes. Make sure only `migrate` runs migrations. |
| `Set BOOTSTRAP_ADMIN_PASSWORD (min 8 characters)` | Bootstrap without a password | Set it, then re-run `npm run bootstrap:admin`. |
| `BOOTSTRAP_ADMIN_ROLE must be one of: …` | Unknown role name | Use one of the listed names. |

### Errors returned by the API because of configuration

| Code | Meaning | Fix |
|---|---|---|
| `commissionConfigInvalid` (with `setting`) | `AGENT_COMMISSION_RATE_BPS` or `AGENT_COMMISSION_MAX` is invalid. Every top-up fails. | Correct the named setting and restart the server. |
| `swapFullBatteryFeeUnset` | `SWAP_FULL_BATTERY_FEE` is missing, not a number, or not above 0. | Set it and restart. |
| `swapFeeQuoteInvalid` | An SOC value is outside 0 to 100, or `SWAP_MAX_INCOMING_SOC` is invalid. | Check the operator's SOC input and the setting. |

Environment variables are read when the process starts for most settings, so **restart the server after changing them**. Commission and swap-fee settings are re-read on each request, but restart anyway so every replica agrees.

## 7. Pre-deploy checklist


- [ ] `NODE_ENV` is set in the host `.env` (`staging` or `production`).
- [ ] `DATABASE_URL` uses the session pooler or direct connection with `sslmode=require` (production).
- [ ] `JWT_SECRET` is long, random and unique to this environment.
- [ ] Reset-link base: `NEXT_PUBLIC_API_URL` in the server env points to the public **web** URL.
- [ ] Email transport configured (SMTP or Resend) and a reset email was received in a test.
- [ ] R2 `STORAGE_*` set (production) and the public URL opens an uploaded image.
- [ ] `SWAP_FULL_BATTERY_FEE`, `AGENT_COMMISSION_RATE_BPS`, `AGENT_COMMISSION_MAX` reviewed with the business.
- [ ] Receipt merchant name, TIN, address and support phone filled in.
- [ ] `NEXT_PUBLIC_API_URL` of the matching GitHub Environment points at this environment's API.
- [ ] First admin created with `npm run bootstrap:admin`, then `BOOTSTRAP_ADMIN_PASSWORD` removed.

## 8. HOSTING

The hosting provider current used is Contabo. There are currently two servers running, one for Staging and the other for Production. The apps are hosted in EU region. The app runs as containers pulled from docker hub. The staging servers uses 3 containers (server, web, postgres) while the production server uses spins 2 containers (server, web) and the database used is on Supabase. See `infra.md` for credentials and how to connect to these servers.
