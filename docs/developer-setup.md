# Developer Setup — Admin Service

How to run `cce-admin-service` and the admin console `cce-admin-ui` on your machine.

## Contents

- [Prerequisites](#prerequisites)
- [1. Local environment](#1-local-environment)
- [2. Backend — `cce-admin-service`](#2-backend--cce-admin-service)
- [3. Frontend — `cce-admin-ui`](#3-frontend--cce-admin-ui)
- [4. Tests](#4-tests)

## Prerequisites

- Java 21 (Gradle comes with the repository: use `./gradlew`, no separate install)
- Node 20+, npm 10+
- Docker (for the shared local Postgres and Keycloak)
- Python 3 (for the realm setup script)

## 1. Local environment

Use the platform's shared local stack; do not start a separate one. `deploy-scripts/local/docker-compose.yml` runs Postgres 16
and Keycloak 26.5.4 (and the other platform infrastructure) for every service in the workspace:

```bash
cd deploy-scripts/local
cp .env.example .env
docker compose up -d
./scripts/setup.sh    # imports the cce realm and seeds the gateway permissions; safe to re-run
```

| What | Address | Credentials |
|---|---|---|
| PostgreSQL | `localhost:5432`, db `ccedb` (container `cce-local-postgres`) | `cce_user` / `cce_pass` |
| Keycloak | `http://localhost:8081` | `admin` / `admin` (realm `master`); realm `cce` imported by `setup.sh` |

`cce-admin-service` uses the same `ccedb` database as every other service. The Keycloak realm needs a few things the stack does
not create:

1. A **public** client `cce-admin-ui` in realm `cce`, redirect URI `http://localhost:3002/*`.
2. The realm's user attributes, the `cce-profile` client scope and each console's menus mapper. Run `python3 -I scripts/setup-realm-attributes.py`
   (safe to re-run). This is required: Keycloak refuses undeclared attributes. A local realm that still has the old
   `menu-<key>` client roles also needs the steps in
   [deployment-guide.md, Moving menus from client roles to attributes](deployment-guide.md#moving-menus-from-client-roles-to-attributes).
3. Optional locally: a **confidential** service-account client `cce-admin-service` with the `realm-management` roles `view-users`,
   `manage-users`, `view-realm`, `manage-clients`, plus `manage-realm` when roles are realm roles (the local default). Without it
   the service signs in as the Keycloak `admin` (the local defaults). To use it, set `KEYCLOAK_ADMIN_CLIENT_ID=cce-admin-service`
   and `KEYCLOAK_ADMIN_CLIENT_SECRET`, and restart the service after changing its roles.

The realm seed (`deploy-scripts/k8s/seeds/cce-realm.json`) does not contain these two clients; create them in the Keycloak admin
console at `http://localhost:8081`.

Check: `psql -h localhost -U cce_user -d ccedb -c '\dt'` lists the platform's tables, including `api_permissions`.

## 2. Backend — `cce-admin-service`

```bash
./gradlew bootRun
```

Runs the Flyway migrations against the configured database, then serves on port `8085` under `/admin/v1`.

- Health: `http://localhost:8085/admin/v1/health` (no token needed)
- Metrics: `http://localhost:8085/actuator/prometheus` (no token needed)
- API: described in [api-reference.md](api-reference.md); call it with any HTTP client that sends a Bearer token

| Env var | Default | Notes |
|---|---|---|
| `SERVER_PORT` | `8085` | |
| `DATABASE_URL` | `jdbc:postgresql://localhost:5432/ccedb` | Flyway migrates whatever this points at |
| `DATABASE_USERNAME` / `DATABASE_PASSWORD` | `cce_user` / `cce_pass` | Local defaults only |
| `JWT_ISSUER` | `http://localhost:8081/realms/cce` | Must match gateway-service |
| `JWT_ROLES_CLAIM_PATH` | `realm_access.roles` | Must match gateway-service. `realm_access.roles` or `resource_access.<client>.roles`; anything else stops startup |
| `KEYCLOAK_*` | see the deployment guide | Locally the defaults sign in as the Keycloak `admin` user in realm `master` |
| `MENU_SYNC_INTERVAL` | `5m` | How often every user's menu copy is re-synced |
| `SPRING_PROFILES_ACTIVE` | *(unset)* | Leave unset locally. With `prod` the service refuses to start unless `KEYCLOAK_ADMIN_CLIENT_SECRET` is set |

The full list, with the Keycloak and invitation settings, is in
[deployment-guide.md](deployment-guide.md#configuration).

> **Use your own database when working on a branch.** Flyway migrates whatever `DATABASE_URL` points at, and the shared `ccedb`
> is the demo database. Work on a copy (for example `createdb -T ccedb ccedb_mybranch`) and set
> `DATABASE_URL=jdbc:postgresql://localhost:5432/ccedb_mybranch` for the service **and for `./gradlew test`**.

**Who may call what.** On every request the service reads the caller's roles from Keycloak (by the token's `sub`, in the place
`JWT_ROLES_CLAIM_PATH` names). Everything under `/admin/v1` except `/health` needs
`SUPER_ADMIN`. A user without it gets `403` on `/admin/v1/users` and `/roles` even when calling the service
directly, past the gateway.

Package layout and testing approach: [architecture-overview.md](architecture-overview.md).

### First admin (once per environment)

After `setup-realm-attributes.py` has run (so `cce_system` is declared), create a user in realm `cce` in Keycloak, then:

```bash
scripts/bootstrap-admin.sh testadmin@example.com
```

The script:

- creates the role `SUPER_ADMIN` if missing, flagged as a console role and system role (attributes `cce_console_role`,
  `cce_system`), in the place `JWT_ROLES_CLAIM_PATH` names (realm roles by default, or client roles on the named client);
- assigns it to that user, **enables** the account, and sets the attribute `cce_system=true`, which makes it a **system account**
  (read-only in the console: no user can deactivate or edit it).

It talks only to Keycloak and is safe to re-run, so it is also the recovery tool if that admin is ever disabled. Env overrides:
`KC_URL`, `KC_REALM`, `KC_ADMIN`, `KC_ADMIN_PASSWORD`, `JWT_ROLES_CLAIM_PATH` (see the script header).

`SUPER_ADMIN`'s `api_permissions` rows come from the Flyway seed, so start the service once as well. At startup it also flags a
`SUPER_ADMIN` role that exists without the flags.

## 3. Frontend — `cce-admin-ui`

```bash
npm run dev    # port 3002
```

The Vite dev server forwards `/admin/v1/*` to the service on `localhost:8085`, and `/v1/protocol/*` to the local gateway on
`localhost:8090`.

| Env var | Default | Notes |
|---|---|---|
| `VITE_KEYCLOAK_URL` | `${origin}/auth` | Keycloak base URL |
| `VITE_KEYCLOAK_REALM` | required | Same realm as the service and `cce-insights-ui` |
| `VITE_KEYCLOAK_CLIENT_ID` | `cce-admin-ui` | Its own client, separate from `cce-insights-ui` |
| `VITE_API_BASE_URL` | `""` | Prefixed to `/admin/v1/*` and `/v1/protocol/*` |
| `ADMIN_SERVICE_URL` | `http://localhost:8085` | Dev server only: where `/admin/v1` is forwarded. Set to `http://localhost:8090` to go through the gateway |
| `PORT` | `3002` | Dev server only |

`VITE_*` values are inlined at build time, so each environment needs its own build. The console does not use runtime config
injection (`window._env_`).

Scripts: `npm run dev`, `build` (`tsc -b` then Vite), `test`, `test:ci`, `lint`.

There is no optimistic UI: every change waits for the server, and queries are refreshed on success. A broken local Keycloak shows
up at once as a button stuck in "pending".

### Local email for user invitations

Creating a user makes **Keycloak** email them a verify-email and set-password link. The local realm has no SMTP, so without this
every creation succeeds with the warning "Invitation email could not be sent".

```bash
scripts/setup-local-mail.sh       # starts Mailpit on the compose network and points realm cce's SMTP at it
```

Then open **http://localhost:8025**: every email Keycloak sends appears there with its link. Following it walks through verify
email → set password, after which the user can sign in. Dev only; never run it against a shared realm.

**Real inboxes instead of Mailpit.** Mailpit never delivers outside your machine. To send to a real mailbox, point the realm at a
real SMTP server. Your credentials stay in your own shell:

```bash
SMTP_HOST=smtp.gmail.com SMTP_PORT=587 SMTP_USER=you@gmail.com SMTP_PASSWORD='app-password' \
SMTP_FROM=you@gmail.com scripts/setup-realm-smtp.sh        # Gmail needs an app password, not your login password
```

Every user you create then gets a real email, so only use addresses you own. Switch back with `scripts/setup-local-mail.sh`.
Other providers are listed in the script header.

### Running the gateway locally

You only need the gateway to try gateway-level permissions or the Protocols page. This service never calls it.

When you save a role's permissions, the service writes only the `api_permissions` rows. The gateway re-reads them on its own
timer (`PERMISSIONS_REFRESH_INTERVAL`), so no restart is needed.

`gateway-service` is not in the compose stack, and its defaults point at another database and Keycloak. Build it once
(`cd ../gateway-service && ./gradlew bootJar`), then:

```bash
scripts/run-gateway-local.sh      # foreground, :8090, against local ccedb and Keycloak realm cce
```

Overrides: `GATEWAY_JAR` (path to the jar), `DATABASE_URL`, `JWT_ISSUER`, `KEYCLOAK_*`, `ADMIN_SERVICE_URI`
(default `http://localhost:8085`), `PROTOCOL_SERVICE_URI`, `ALLOWED_ORIGINS`.

The script routes `/admin/**` to this service and `/v1/protocol/**` to the protocol service, so the Protocols page works through
the gateway as it does in a real environment. Run `cce-protocol-service` on **8091** (8090 is the gateway), against the same
`ccedb`:

```bash
cd ../cce-protocol-service && SERVER_PORT=8091 ./gradlew bootRun
```

The script sets the gateway's `ALLOWED_ORIGINS` to `http://localhost:3000,http://localhost:3002`. A browser sends `Origin` on
every `POST`; without `:3002` in that list, upload and retire fail with an empty `403` while list and detail still work.

Testing upload: `emr-service-protocol.json` is usually already loaded locally, so upload a **copy with a different `version`**,
and retire only that copy (retiring the real one stops it matching events).

## 4. Tests

Unit and integration tests:

```bash
DATABASE_URL=jdbc:postgresql://localhost:5432/<your own database> ./gradlew test
```

Stop any service you started on the same port first. The tests need Postgres but not Keycloak: they use an in-memory Keycloak
(`testsupport/FakeRealm`, `FakeKeycloak`, `FakeIdentityDirectory`). Make a caller with `testsupport/TestAccounts`
(`superAdmin(...)` and `tokenFor(...)`); a token's subject is the user's Keycloak id.
