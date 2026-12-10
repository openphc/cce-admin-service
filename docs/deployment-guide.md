# Deployment Guide — Admin Service

How to deploy `cce-admin-service` (and the console that uses it, `cce-admin-ui`) to an environment.

## Contents

- [Images](#images)
- [Network](#network)
- [Protocol management](#protocol-management)
- [Configuration](#configuration)
- [Gateway reload](#gateway-reload)
- [Health checks & monitoring](#health-checks--monitoring)
- [CI](#ci)
- [Database](#database)
- [First deploy to a new environment](#first-deploy-to-a-new-environment)
- [Upgrading a database that ran an older version](#upgrading-a-database-that-ran-an-older-version)
- [Moving menus from client roles to attributes](#moving-menus-from-client-roles-to-attributes)

## Images

| Component | Build | Port |
|---|---|---|
| `cce-admin-service` | `./gradlew build` → `build/libs/cce-admin-service-0.1.0-SNAPSHOT.jar` (Spring Boot 4.2.0, Java 21), run with `java -jar` | `8085` |
| `cce-admin-ui` | `npm run build` (`tsc -b` then Vite) → static assets | `3002` in dev |

This repository has no Dockerfile; the container image is built by the platform's own pipeline.

`cce-admin-ui`'s `VITE_*` values are baked in at build time ([developer-setup.md §3](developer-setup.md#3-frontend--cce-admin-ui)),
so each environment needs its own UI build, not one shared image with config injected at runtime.

## Network

Outside local development, both consoles reach `cce-admin-service` only through `gateway-service`. The service is not
internet-facing: do not expose port `8085` outside the network the gateway sits on.

Open without a token: `GET /admin/v1/health` and the actuator endpoints `/actuator/health` (with `/liveness` and `/readiness`), `/actuator/info`, `/actuator/prometheus`, `/actuator/metrics`, the same set as the other CCE services, for Kubernetes probes and Prometheus ([Health checks & monitoring](#health-checks--monitoring)).
Route only `/admin/v1/**` through the gateway or an ingress; keep `/actuator/**` inside the cluster. The service serves no
Swagger or OpenAPI pages.

## Protocol management

The console's Protocols page calls `cce-protocol-service` through the gateway, with the user's own token. A deployment needs:

1. **A gateway route** for `/v1/protocol/**` to the protocol service, with the JWT filter. `scripts/run-gateway-local.sh` adds it
   locally; check the real environment has it.
2. **`SUPER_ADMIN`'s protocol rows** in `api_permissions`. Flyway V2 inserts them; the gateway picks them up at its next reload
   (see [Gateway reload](#gateway-reload)).
3. **The admin UI's origin in the gateway's `ALLOWED_ORIGINS`** (CORS). This is required, also behind a same-origin proxy such as
   the Vite dev server. A browser sends an `Origin` header on every `POST`, and the gateway refuses an unlisted origin with an
   empty `403` before any permission check. `GET`s keep working (browsers omit `Origin` on same-origin `GET`s), so the list and
   detail pages open while upload and retire fail. Check with:

   ```bash
   curl -i -X POST -H "Origin: <the UI's origin>" -H "Authorization: Bearer <token>" <gateway>/v1/protocol/protocol-definitions
   ```

   An empty `403` means the origin is missing.

`cce-protocol-service` does not check tokens itself, so keep it reachable only through the gateway.

## Configuration

Every setting is an environment variable read by `src/main/resources/application.yml`. The defaults are for local
development only. `SERVER_PORT` sets the port (default `8085`).

### Database connection

| Variable | Default | Notes |
|---|---|---|
| `DATABASE_URL` | `jdbc:postgresql://localhost:5432/ccedb` | The shared `ccedb` database (see [Database](#database)) |
| `DATABASE_USERNAME` / `DATABASE_PASSWORD` | `cce_user` / `cce_pass` | Local defaults; always set real values in a shared environment |
| `CCE_FLYWAY_BASELINE_VERSION` | `0` | Leave at `0`. Flyway baselines below V1, so V1 and V2 both run on a schema that already holds other services' tables |

### Tokens (must match gateway-service)

| Variable | Default | Notes |
|---|---|---|
| `JWT_ISSUER` | `http://localhost:8081/realms/cce` | Issuer of the tokens; the JWKS URL is `<JWT_ISSUER>/protocol/openid-connect/certs` |
| `JWT_ROLES_CLAIM_PATH` | `realm_access.roles` | Where roles are in the token, and where this service reads and writes roles in Keycloak |
| `JWT_AUDIENCE` | `account` | Present in `application.yml`, but the service code does not read it: the audience is not checked |

`JWT_ROLES_CLAIM_PATH` must have the same value here and on gateway-service:

- `realm_access.roles` → roles are realm roles.
- `resource_access.<client>.roles` → roles are client roles on that client (for example `resource_access.cce-gateway.roles`,
  the default of gateway-service `release-2.1.0`).
- Any other value stops the service at startup.

If the two services disagree, a role assigned in the console is not the role the gateway checks, and users are refused at the
gateway. Confirm `JWT_ISSUER` and `JWT_ROLES_CLAIM_PATH` against the gateway's configuration first when setting up a new
environment. Background: [architecture-overview.md §10.4](architecture-overview.md#104-role-claim-path) (role claim path).

### Keycloak Admin API and invitation email

| Variable | Default | Notes |
|---|---|---|
| `KEYCLOAK_SERVER_URL` | `http://localhost:8081` | |
| `KEYCLOAK_TARGET_REALM` | `cce` | Realm where users and roles are managed |
| `KEYCLOAK_ADMIN_CLIENT_ID` | `admin-cli` | Set to `cce-admin-service` in a real environment |
| `KEYCLOAK_ADMIN_CLIENT_SECRET` | *(empty)* | **Set it in every real environment.** When set, the service signs in as the client's service account (`client_credentials`) in `KEYCLOAK_TARGET_REALM` |
| `KEYCLOAK_ADMIN_REALM` / `KEYCLOAK_ADMIN_USERNAME` / `KEYCLOAK_ADMIN_PASSWORD` | `master` / `admin` / `admin` | Used only when no secret is set: password login as the Keycloak admin. Local development only |
| `KEYCLOAK_INVITE_LIFESPAN_SECONDS` | `259200` (72 h) | How long the invitation link is valid |
| `KEYCLOAK_INVITE_CLIENT_ID` / `KEYCLOAK_INVITE_REDIRECT_URI` | `cce-admin-ui` / `http://localhost:3002/` | Where the user lands after finishing the email link. The URI must be a valid redirect URI of that client |
| `MENU_SYNC_INTERVAL` | `5m` | How often every user's menu copy is re-synced with their roles' menus, besides once at startup ([architecture-overview.md §3.3](architecture-overview.md#33-menus)). Every replica runs it; it writes only copies that differ |
| `SPRING_PROFILES_ACTIVE` | *(unset)* | Set to `prod` in real environments: the service then refuses to start without `KEYCLOAK_ADMIN_CLIENT_SECRET`, so it can never fall back to `admin`/`admin` |

Never write the secret into a file in the repository; supply it from the environment's secret store.

### Keycloak realm setup (once per environment)

1. **Realm attributes and scope.** Run `python3 -I scripts/setup-realm-attributes.py` before starting the service. It needs a
   Keycloak admin login (env `KC`, `REALM`, `KC_ADMIN`, `KC_ADMIN_PASSWORD`) and is safe to re-run. It:
   - declares the admin-only user attributes `facility_scope`, `cce_system` (values `true`/`false` only), `cce_invite_sent_at`
     and `cce_reset_sent_at`, and the multi-valued `cce_insights_menus` and `cce_admin_menus`;
   - creates the client scope `cce-profile` with the User Attribute mapper `facility_scope` (into the access-token claim of
     the same name) and adds it as a default scope of `cce-insights-ui` and `cce-admin-ui`;
   - adds each console's menus mapper to that console's client only, in its dedicated scope: `cce_insights_menus` on
     `cce-insights-ui` and `cce_admin_menus` on `cce-admin-ui`. Each console's token then carries only its own menus.
     To also give other clients a console's menus, for example test copies of the consoles, re-run it with
     `INSIGHTS_MENU_CLIENT` and `ADMIN_MENU_CLIENT` set to them, after a run with the defaults.

   In a realm set up by an earlier version, where `cce-profile` also carried the two menus mappers, re-running it moves
   them: it adds the client mappers first, then removes the two from `cce-profile`. No deploy is needed, and users keep
   their menus; each console's token drops the other console's menus at the next sign-in or token refresh.

   This is required. Keycloak refuses undeclared attributes, so without it creating a user with a facility scope fails
   (`502`; the half-created account is removed), and no user's menus can be written, so the consoles show "No access".
2. **Service-account client `cce-admin-service`** (confidential, service accounts on) with these `realm-management` roles:
   `view-users`, `manage-users`, `view-realm`, `manage-clients`, plus `manage-realm` when roles are realm roles
   (`JWT_ROLES_CLAIM_PATH=realm_access.roles`). `manage-users` also covers writing each user's menu copy. After changing these
   roles, restart the service: it keeps its access token until it expires.
3. **Access token lifespan** (Realm settings → Tokens, `accessTokenLifespan`). A role's menus are in the login token, so a change
   reaches a user when their token is renewed, and a token already issued stays valid at the gateway until it expires. The demo
   realm uses 12 hours. A few minutes (for example `300`) makes changes and deactivation apply sooner, at the cost of more
   refresh traffic. Check the console clients keep *Full scope allowed* (the default), so the token carries the user's roles.
4. **SMTP** (Realm settings → Email). Keycloak sends the invitation and password-reset emails itself. Without SMTP every
   invitation fails with a warning; this service cannot configure it for you.

## Gateway reload

As built in gateway-service `release-2.1.0` (`DatabasePermissionLoaderService`):

- Each gateway replica keeps the `api_permissions` rules in memory. It loads them at startup, then again every
  `PERMISSIONS_REFRESH_INTERVAL` (default `5m`), counted from the end of the previous read.
- So a changed rule applies on every replica within one interval, with no restart. Replicas reload on their own, so for up
  to one interval some replicas can still use the old rules.
- A failed or empty read keeps the rules already loaded. The gateway has no endpoint to start a reload.
- This service never calls gateway-service. Saving a role's permissions writes only the `api_permissions` rows; Keycloak is
  not changed.

### The gateway's Keycloak role sync

`release-2.1.0` also keeps Keycloak roles in step with `api_permissions`. The sync is on by default
(`KEYCLOAK_ROLE_SYNC_ENABLED=true`) and works once `KEYCLOAK_ROLE_SYNC_CLIENT_SECRET` is set. After each reload it makes the
client roles of `KEYCLOAK_ROLES_CLIENT_ID` (default `cce-gateway`) match the permission names:

- it creates a role for each permission name that has none;
- it rewrites a role's description to the list of its rules;
- it deletes every client role on that client that has no rows, and Keycloak takes that role away from every user.

This clashes with the admin module when console roles are client roles on the same client
(`JWT_ROLES_CLAIM_PATH=resource_access.cce-gateway.roles`). A role created in the console has no rules yet, so the gateway
deletes it at its next reload, and a description edited in the console is overwritten. Set `KEYCLOAK_ROLE_SYNC_ENABLED=false`
on the gateway wherever the admin module manages roles, until this is agreed with the gateway team
([architecture-overview.md §12](architecture-overview.md#12-open-items)). The dev environment runs `release-2.1.0` with the
sync on.

## Health checks & monitoring

| Endpoint | Use |
|---|---|
| `/actuator/health/readiness` | Route traffic |
| `/actuator/health/liveness` | Restart decisions |
| `/actuator/prometheus` | Scrape target |

Readiness and liveness report the application's own state only (the Spring Boot default). The database check is in
`/actuator/health`, which answers `503` while the database is unreachable. Which metrics to watch and when to alert:
[Architecture §11](architecture-overview.md#11-observability).

**Prometheus.** Add a job to `k8s/base/monitoring/prometheus.yaml` in deploy-scripts, next to the other services. The
global 15 s interval is fine: a scrape reads counters already in memory and runs no query.

```yaml
- job_name: "cce-admin-service"
  metrics_path: /actuator/prometheus
  static_configs:
    - targets: ["cce-admin-service:8085"]
```

**Grafana.** The dashboard is [`monitoring/grafana/cce-admin-service.json`](../monitoring/grafana/cce-admin-service.json)
(uid `cce-admin-service`, data source variable `DS_PROMETHEUS`, like the other dashboards). Copy it into deploy-scripts
`grafana/dashboards/`. It shows service status, request rate, error rate and latency per endpoint, 4xx/5xx by endpoint,
the database connection pool, heap, CPU and threads. It reads the Prometheus job name `cce-admin-service`.

**Port.** The default port `8085` is also `cce-intelligence-service`'s default. In Kubernetes each service has its own
name, so this does not matter; on a single host, set `SERVER_PORT` on one of them.

## CI

Jenkins CI. Required before merge, not only before deploy:

- `./gradlew build` (service: tests, plus the JaCoCo report at `build/reports/jacoco/test/`) and `npm run build` / `npm run lint` (UI) pass.
- No secrets, `.env` files or Keycloak exports committed.
- Tests cover the happy path and at least one error code per endpoint or screen touched.

## Database

Database `ccedb`, schema `public`: the same database and schema every other CCE service uses, not a separate one. Point
`DATABASE_URL` at it; there is no new database to provision.

Flyway runs at startup and keeps its own history in `flyway_schema_history_admin`. This service uses only two tables:

- `api_permissions`: owned by gateway-service (this service never creates or alters it); this service writes its rows.
- `admin_audit_log`: owned by this service.

Users, roles and which menus a role sees all live in Keycloak. Details and the list of migrations:
[data-dictionary.md](data-dictionary.md#6-how-the-tables-are-created). V1 runs `CREATE EXTENSION IF NOT EXISTS pgcrypto`, so unless the
extension already exists the database user needs the right to create it.

## First deploy to a new environment

There is no UI path to create the first admin, so the order matters:

1. **Prepare the realm**: [Keycloak realm setup](#keycloak-realm-setup-once-per-environment) above, and `JWT_ROLES_CLAIM_PATH`
   set the same here and on gateway-service.
2. **Start the service.** Flyway runs V1 and V2. They create `admin_audit_log` and seed the `api_permissions` rows `SUPER_ADMIN`
   needs (`/admin/v1/**` and the protocol calls). At startup the service also
   makes sure `SUPER_ADMIN` exists in Keycloak as a system console role with every menu, and re-syncs every user's menu copy.
   Both steps are best effort: a failure is logged; the role is retried at the next start and the copies at the next
   re-sync.
3. **Create the first `SUPER_ADMIN` user.** Create the user in Keycloak, then run `scripts/bootstrap-admin.sh <email>` with
   `KC_URL`, `KC_REALM`, `KC_ADMIN`, `KC_ADMIN_PASSWORD` and `JWT_ROLES_CLAIM_PATH` set for the target environment. It creates the
   `SUPER_ADMIN` role in the right place if missing, assigns it, enables the account, writes its menu copy (every menu) and sets
   `cce_system=true`, which makes it a read-only **system account**. It talks only to Keycloak and is safe to re-run, so it is also the recovery tool for a disabled
   first admin.
4. **Check `GET /admin/v1/health`** answers without a token (`{"status":"UP"}`, or `DEGRADED` when the database is unreachable)
   before wiring monitoring to it.
5. **Smoke test**: sign in to `cce-admin-ui` as that admin and check the sidebar loads. This exercises Keycloak → gateway →
   admin service → database.

## Upgrading a database that ran an older version

Only needed for a database where an earlier release of this service already ran. A new environment can skip it.

Earlier releases shipped eleven migrations (`V1` to `V11`). They were replaced by the two current files, which create the same
end state. Flyway refuses to start the service on a database whose history still lists the old eleven (their checksums no longer
match), so nothing changes by accident. To move such a database over:

1. **Check it reached the old `V11`.**
   `select max(version::int) from flyway_schema_history_admin where version <> '0'` must return `11`. If it returns less, deploy the
   last release with the old migrations first and follow its deployment guide: those releases also moved users, roles and menus
   from tables into Keycloak, and skipping them loses that data.
2. **Back up the database.**
3. **Drop the history table:** `DROP TABLE flyway_schema_history_admin;`. No other table is touched.
4. **Start the current version.** Flyway baselines at `0` and runs `V1` and `V2`. Both find everything in place and change nothing.

5. **Remove the rules for endpoints that no longer exist.** Older releases seeded `SUPER_ADMIN` rules for
   `GET /admin/v1/me` and `GET /admin/v1/me/menus`, and an admin may have added `GET /admin/v1/me` to other roles:
   `DELETE FROM api_permissions WHERE http_method = 'GET' AND uri_pattern IN ('/admin/v1/me', '/admin/v1/me/menus');`

## Moving menus from client roles to attributes

Only needed for an environment where an earlier release kept menus as client roles `menu-<key>` on `cce-insights-ui` and
`cce-admin-ui`, with console roles containing them. A new environment can skip it. Background:
[architecture-overview.md §10.8](architecture-overview.md#108-menus-are-role-attributes-copied-onto-users).

Do the steps in this order, so users keep their menus throughout. Between steps 2 and 4 nobody should change a role's menus:
the old service would write them to the old place, which is no longer read.

1. **Realm.** Re-run `python3 -I scripts/setup-realm-attributes.py`. It adds the two menu attributes and their mappers; the old
   menu roles stay, so the running consoles are not affected.
2. **Copy each role's menus into its attribute.** Run `python3 -I scripts/migrate-menus-to-attributes.py` (same environment
   variables as the realm script, plus `INSIGHTS_MENU_CLIENT` and `ADMIN_MENU_CLIENT`, default `cce-insights-ui` and
   `cce-admin-ui`). For every console role that has no `cce_menus` yet, it writes the keys of the menu roles the role contains.
   It removes nothing, prints each role and its keys, and is safe to re-run.
3. **Deploy this service.** At startup it re-syncs every user's menu copy, so new tokens carry `cce_insights_menus` and
   `cce_admin_menus`. Check one user's attributes in Keycloak before going on.
4. **Deploy both consoles.** They read the new claims. Loading the new version renews the token, so users see their menus at
   once.
5. **Remove the old menu roles.** Run `python3 -I scripts/migrate-menus-to-attributes.py --cleanup`. It deletes the
   `menu-<key>` client roles from both console clients, which also removes them from every console role.
