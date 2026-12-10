# Architecture — Admin Service

`cce-admin-service` is the backend of the CCE admin console. Administrators use it to decide who can sign in, which
menus each user sees, and which API calls each role may make. This document describes the service as it runs today.
Read it from top to bottom: what the service does, how it fits with the other services, where its data lives, how a
request is handled, and then the details.

System-wide context (why the services are split, how they coordinate) is in the **cce-common-util** repository's
[Architecture Overview](../../cce-common-util/docs/architecture-overview.md).

**At a glance:** Spring Boot 4.2.0 (Jackson 3), Java 21, built with Gradle, port 8085, base path `/admin/v1`, 17 operations over 10 paths (users 7,
roles 9, and `/health`).

Related: [api-reference.md](api-reference.md) (every endpoint), [data-dictionary.md](data-dictionary.md) (the two
database tables), [flow-diagrams.md](flow-diagrams.md) (step-by-step flows), [deployment-guide.md](deployment-guide.md).

## Contents

- [1. What this service does](#1-what-this-service-does)
- [2. How it fits with the other services](#2-how-it-fits-with-the-other-services)
- [3. Where the data lives](#3-where-the-data-lives)
- [4. How a request is handled](#4-how-a-request-is-handled)
- [5. Calls to Keycloak](#5-calls-to-keycloak)
- [6. When a change fails half-way](#6-when-a-change-fails-half-way)
- [7. Protocol management](#7-protocol-management)
- [8. Setting up an environment](#8-setting-up-an-environment)
- [9. Code layout and tests](#9-code-layout-and-tests)
- [10. Design decisions](#10-design-decisions)
- [11. Observability](#11-observability)
- [12. Open items](#12-open-items)

---

## 1. What this service does

It manages five things for the CCE consoles (`cce-admin-ui` and `cce-insights-ui`):

| What | Meaning | Kept in |
|---|---|---|
| **Users** | Anyone who can sign in to a CCE console | Keycloak only ([§3.1](#31-users)) |
| **Roles** | Named bundles of access, for example `FACILITY_ADMIN` or `SUPER_ADMIN` | Keycloak ([§3.2](#32-roles)) |
| **Menus** | Which screens of each console a role sees | Keycloak, carried in the login token ([§3.3](#33-menus)) |
| **API permissions** | Which `(HTTP method, URL pattern)` calls a role may make; `gateway-service` enforces them | Table `api_permissions` ([§3.4](#34-api-permissions)) |
| **Protocol management access** | Who may use the Protocols tab. The protocols themselves belong to `cce-protocol-service` | A menu plus `api_permissions` rows ([§7](#7-protocol-management)) |

Every change is recorded in the table `admin_audit_log` ([§3.5](#35-audit-log)). Only `SUPER_ADMIN` can use the
management endpoints.

---

## 2. How it fits with the other services

```mermaid
flowchart LR
    subgraph Browser
        AUI["cce-admin-ui<br/>React app :3002"]
        IUI["cce-insights-ui<br/>React app :3001"]
    end
    KC["Keycloak, realm cce<br/>users, roles, menus, tokens"]
    GW["gateway-service<br/>checks the token and api_permissions"]
    AS["cce-admin-service<br/>Spring Boot :8085"]
    PS["cce-protocol-service<br/>:8091, protocol definitions"]
    IS["cce-insights-service<br/>(context: access set in the admin console)"]
    PG[("PostgreSQL ccedb<br/>admin_audit_log, api_permissions")]

    AUI -- "1. sign in" --> KC
    AUI -- "2. calls with the token" --> GW
    IUI -- "sign in (menus are in the token)" --> KC
    IUI -. "data calls with the token" .-> GW
    GW -- "3. /admin/v1/**" --> AS
    GW -- "3. /v1/protocol/** (Protocols tab)" --> PS
    GW -. "/v1/insights/**" .-> IS
    AS -- "Keycloak Admin API:<br/>users, roles, menus, emails" --> KC
    AS -- "writes" --> PG
    GW -. "reads api_permissions<br/>at startup and on a timer" .-> PG
```

1. A user signs in to a console through Keycloak and gets a login token. The token carries their roles and their
   menus.
2. The console calls the API through `gateway-service`. The gateway checks the token and allows the call only if
   `api_permissions` has a rule for one of the user's roles, that method and that path.
3. Calls to `/admin/v1/**` reach this service. It checks the token again, reads the caller from Keycloak, and then
   reads or changes Keycloak and writes the audit row. The admin console's Protocols tab calls
   `/v1/protocol/**`, which the gateway routes to `cce-protocol-service`, not to this service ([§7](#7-protocol-management)).
   The dashed part is context only: neither the admin console nor this service calls `cce-insights-service`, but the
   admin console decides who gets into Insights, through the Insights menus and the gateway rules for
   `/v1/insights/**`.

This service never calls `gateway-service`. Every gateway replica loads `api_permissions` at startup and again
every `PERMISSIONS_REFRESH_INTERVAL` (5 minutes by default in gateway-service `release-2.1.0`), and keeps the rules it
has if a read fails. So a rule change reaches every replica within that interval, with no gateway restart
([deployment-guide.md](deployment-guide.md#gateway-reload)). Neither console talks to the
database or to Keycloak's Admin API directly.

---

## 3. Where the data lives

Users, roles and menus are in Keycloak. The database holds only the gateway's rules and the audit log. Nothing is
copied between the two. Inside Keycloak, each user carries a copy of their roles' menus, which this service keeps in
step ([§3.3](#33-menus)).

### 3.1 Users

Keycloak holds each user's account, enabled flag and role assignments, plus a few admin-only attributes:
`facility_scope` (also put on the login token), `cce_system` (a read-only system account), `cce_invite_sent_at` and
`cce_reset_sent_at`, and the menu copies `cce_insights_menus` and `cce_admin_menus` ([§3.3](#33-menus)). Each one's values
and default: [data-dictionary.md §7.1](data-dictionary.md#71-on-users). A user's
id in the API is their Keycloak id. Every check reads Keycloak directly on each request, so a change applies on the next
click.

### 3.2 Roles

A console role is a Keycloak role with the attribute `cce_console_role=true`. Its id is the Keycloak role id. Its
display name, description, system flag, menus and times are attributes (`cce_display_name`, `cce_description`,
`cce_system`, `cce_menus`, `cce_created_at`, `cce_updated_at`; see [data-dictionary.md §7.2](data-dictionary.md#72-on-roles)). Keycloak's own roles and roles made by hand have no such flag and are not listed,
but their names count as taken.

- **Realm roles or client roles.** `JWT_ROLES_CLAIM_PATH` decides where roles live: `realm_access.roles` means realm
  roles (the local default), `resource_access.<client>.roles` means the client roles of that client. The same value
  must be set on `gateway-service` ([§10.4](#104-role-claim-path)).
- **The name is permanent.** It is also the Keycloak role name and `api_permissions.permission_name`
  ([§10.2](#102-the-role-name-is-permanent)).
- **System roles.** A role with `cce_system=true` (`SUPER_ADMIN`) cannot be edited or deleted through this service
  (`409 SYSTEM_ROLE_IMMUTABLE`). This is a console rule; a Keycloak admin could still change the attribute by hand.
- `RoleDirectory` is the only code that reads and writes roles. There is no cache: every read asks Keycloak.

### 3.3 Menus

The list of menus is fixed in code (`MenuCatalog`: 10 menus, 7 for Insights and 3 admin tabs, each with key, label,
path, icon and order). No endpoint serves it: each console keeps its own copy, the admin console all 10 (for a role's Menus
tab) and Insights its 7. Adding or renaming a menu changes `MenuCatalog` and the console copies in the same release
([api-reference.md](api-reference.md#menu-keys)).

- **A role's menus are a role attribute.** `cce_menus` on the console role holds its menu keys, for example
  `dashboard`, `events`, `admin-protocols`. This is the original; admins change it on the role's Menus tab.
- **Each user carries a copy.** This service works out a user's menus (every menu of every console role they hold) and
  writes them onto the user, split by console: `cce_insights_menus` and `cce_admin_menus`. Only this service writes
  them.
- **Why the copy.** Keycloak has no standard mapper that puts a role's attributes into the token, but its standard
  *User Attribute* mapper puts a user's attributes there. One such mapper on each console's client turns its copy into a
  token claim: `cce_insights_menus` on `cce-insights-ui` and `cce_admin_menus` on `cce-admin-ui`, each in that client's
  dedicated scope. So each console's token carries only its own menus
  ([§10.8](#108-menus-are-role-attributes-copied-onto-users)).
- **When the copy is rewritten.**
  - Saving a role's menus rewrites the copy of every user holding that role.
  - Creating a user, or changing a user's roles, rewrites that user's copy.
  - A full re-sync runs at startup and every `MENU_SYNC_INTERVAL` (5 minutes by default). It rewrites any copy that
    differs and removes the copy from users who hold no console role. So a copy that missed an update (a failed write,
    or a role or attribute changed by hand in Keycloak) is right again within that interval.
  - Only copies that differ are written.
- **The consoles draw their sidebar from the token.** They call no service for menus, so the sidebar works even when
  this service is down. A screen the user has no menu for redirects to their first allowed one; with no menus at all
  the console shows "No access".
- **When a change shows.** The consoles renew the token when their browser tab regains focus (at most every 30 s), at
  sign-in and at expiry, so a menu change shows at the next of these.
- `PUT /roles/:id/menus` sets a role's menus; `GET /roles/:id/menus` reads them. At startup `RoleBootstrap` gives
  `SUPER_ADMIN` every menu.
- **Edit menus only in the console.** A change made in Keycloak's own screens to `cce_menus` shows after the next re-sync;
  a change to a user's copy is overwritten by it.

Menus are the *soft* control: they decide what a console shows. The API permissions below are the *hard* control
([§10.1](#101-menus-and-permissions-are-set-separately)).

### 3.4 API permissions

The table `api_permissions` belongs to `gateway-service`, which creates it and enforces it. This service only reads and
writes its rows: one row per rule, "this role may call this method on this URL pattern". A role's rules are saved
together in one database transaction with their audit row; Keycloak is not changed. Columns and keys:
[data-dictionary.md](data-dictionary.md).

### 3.5 Audit log

The table `admin_audit_log` belongs to this service. Every change writes exactly one row: who did it (Keycloak id and
username at that moment), what changed (before and after), when, and from which IP address. The log is read with SQL;
the console has no screen for it. Columns and actions: [data-dictionary.md](data-dictionary.md).

---

## 4. How a request is handled

```mermaid
sequenceDiagram
    participant C as Console
    participant GW as gateway-service
    participant AS as cce-admin-service
    participant KC as Keycloak
    participant DB as PostgreSQL

    C->>GW: call with Bearer token, /admin/v1/...
    GW->>GW: token valid? a rule in api_permissions allows this role, method and path?
    alt not allowed
        GW-->>C: 401 or 403
    else allowed
        GW->>AS: forward, token included
        AS->>AS: check the token again (signature, issuer, expiry)
        AS->>KC: read the caller: exists, enabled, which console roles
        alt Keycloak unreachable
            AS-->>C: 502 KEYCLOAK_ERROR
        else unknown or disabled user, or not SUPER_ADMIN
            AS-->>C: 403 FORBIDDEN
        else
            AS->>KC: read or change users, roles, menus
            AS->>DB: write api_permissions rows and the audit row
            AS-->>C: response
        end
    end
```

**Who may call what** in this service:

| Endpoints | Required |
|---|---|
| `/admin/v1/health`, `/actuator/health`, `/actuator/info`, `/actuator/prometheus`, `/actuator/metrics` | nothing |
| everything else under `/admin/v1/**` | a signed-in user who exists and is enabled in Keycloak, with `SUPER_ADMIN` |

The service checks the token and the caller's roles itself, even though the gateway already did:

- A caller who reaches the service without passing the gateway (a misconfiguration, direct network access) is still
  refused.
- It decides on the roles Keycloak holds for the caller **now**, read on every request, not on the roles written in the
  token. A deactivation or role change applies here on the very next call.
- Locally, the admin console's dev server sends `/admin/v1` calls straight to this service, without the gateway; the
  service's own check still refuses a user without `SUPER_ADMIN`.

The gateway checks tokens on its own and accepts a token until it expires (12 h in the realm today), even after the
user is deactivated or loses a role ([§12](#12-open-items)).

---

## 5. Calls to Keycloak

The service calls Keycloak's Admin API with its own service account, never with the caller's token.

| What | Keycloak calls | Used by |
|---|---|---|
| Who is calling | read the user by the token's `sub` (enabled?) and their role mappings | every signed-in request |
| List users | list users (up to 1000), list the members of each console role (up to 1000 each), read credentials only for listed users who could need attention | `GET /users` |
| Read one user | read the user and their role mappings | `GET /users/:id` |
| Create a user | create the account, set `facility_scope` if given, assign roles, write the user's menu copy; then send the invitation email (72 h link) and stamp `cce_invite_sent_at` | `POST /users` |
| Edit a user | check the new email is unused, update names, email and `facility_scope`; a changed email must be verified again | `PUT /users/:id` |
| Activate or deactivate | enable or disable the account; deactivating also ends the user's sessions | `PATCH /users/:id/status` |
| Change a user's roles | add and remove only the roles that changed, then rewrite the user's menu copy | `PUT /users/:id/roles` |
| Reset a password | send the reset email and stamp `cce_reset_sent_at` | `POST /users/:id/reset-password` |
| Read roles | list roles (up to 1000) and keep the console roles, read one role, ask who holds a role | `GET /roles`, and the checks before delete and before removing the last `SUPER_ADMIN` |
| Create, edit, delete a role | write the role and its `cce_*` attributes; delete only that one role | `POST`, `PUT`, `DELETE /roles` |
| Set a role's menus | read or write the role's `cce_menus` attribute; on a save, list who holds the role and rewrite their menu copies | `GET`, `PUT /roles/:id/menus` |
| Re-sync menu copies | list the console roles, their members (up to 1000 each) and the users (up to 1000), then write each copy that differs | `UserMenuSync`, at startup and every `MENU_SYNC_INTERVAL` |
| At startup | make sure `SUPER_ADMIN` exists as a system role with every menu in `cce_menus` | `RoleBootstrap` |

**How the service signs in to Keycloak.** In every real environment it uses a service-account client
(`KEYCLOAK_ADMIN_CLIENT_ID` and `KEYCLOAK_ADMIN_CLIENT_SECRET`) in the `cce` realm, with only the `realm-management`
roles it needs: `view-users`, `manage-users`, `view-realm` and `manage-clients`, plus `manage-realm` when roles are
realm roles. Without a secret it falls back to Keycloak's `admin` user, which is for local development only; in the
`prod` profile the service refuses to start without the secret. Setup steps:
[deployment-guide.md](deployment-guide.md#keycloak-realm-setup-once-per-environment).

**Timeouts.** Every call has a 5 s connect and 20 s read timeout. A failed or timed-out call answers
`502 KEYCLOAK_ERROR`, so a slow Keycloak never leaves a request hanging.

**Client library.** The service uses `keycloak-admin-client-jackson3`, the Jackson 3 build of Keycloak's admin
client, as gateway-service does. Because the service builds its own RESTEasy client (for the timeouts above), it registers
the library's `JacksonProvider3` on it; without it every Keycloak call fails to read the JSON reply.

**Emails** (invitation, password reset, email verification) are sent by Keycloak, so the realm needs working SMTP.
UAT and production have it. Locally, `scripts/setup-local-mail.sh` points the realm at Mailpit
(`http://localhost:8025`).

---

## 6. When a change fails half-way

Some changes take several Keycloak calls. If one fails, the service undoes what it already did, answers `502`, and
writes no success audit row. It does not retry by itself. Step-by-step diagrams: [flow-diagrams.md](flow-diagrams.md).

| Change | What happens on a failure |
|---|---|
| **Create a user** | The account is created first, then its `facility_scope` and roles. If either fails, the account is deleted again and a `USER_PROVISIONING_FAILED` audit row is written. A failed invitation email is only a warning: the user is created. If the account-creation call itself times out, Keycloak may have created it anyway; it then shows in the Users list, where an admin can keep or remove it |
| **Edit a user, change status or roles** | Each Keycloak change is paired with the call that undoes it. A failing step reverses the earlier ones. The audit row is written only after every step succeeded. If an undo also fails, a `USER_SYNC_FAILED` audit row marks the user for a check in Keycloak |
| **Save a role's permissions** | One database transaction writes the rules and the audit row. Keycloak is only read, so there is no second step to fail |
| **Save a role's menus** | The audit row is written first inside a transaction, then the role's `cce_menus` attribute. If that write fails, the audit row rolls back and the answer is `502`. The holders' copies are written after that; see the next row |
| **Write a user's menu copy** | The copy is derived, so a failed write never undoes the change that caused it (a role's menus saved, a user created, a user's roles changed). The failure is logged as a warning, the answer is still a success, and the next re-sync writes the copy |
| **Create, edit, delete a role** | Keycloak is the first or last step. Create: Keycloak, then the audit row (the role is removed again if that write fails). Delete: the role's `api_permissions` rows and the audit row, then the Keycloak role last, in one transaction, so a Keycloak failure rolls everything back |

Why this matters: CCE is a compliance platform, so "who gave this user access, and when" must be answerable from the
audit log even when a Keycloak call fails partway through.

---

## 7. Protocol management

Loading or retiring a protocol definition changes clinical matching, so only chosen users may do it, and a
`SUPER_ADMIN` decides who.

- **This service does not handle protocols.** The admin console calls `cce-protocol-service`
  (`/v1/protocol/protocol-definitions`) through the gateway, with the user's own token. The gateway route and its
  permission rules are the only gate.
- **What a user can do:** list, view, upload and retire protocol definitions.
- **`SUPER_ADMIN`** gets the Protocols tab and the protocol rules from the migrations and from startup.
- **Any other role** can be made a protocol manager by a `SUPER_ADMIN`:
  1. Create the role.
  2. On its **Menus** tab, tick **Protocols**.
  3. On its **Permissions** tab, add `GET` and `POST /v1/protocol/protocol-definitions/**` (retire is a `POST`).
  4. Give the role to users.

A role with the tab but without the rules sees the tab and gets "your role isn't allowed"; a role with the rules but
without the tab is allowed but never sees the screen. The two are set separately on purpose
([§10.1](#101-menus-and-permissions-are-set-separately)).

**Menu rules** enforced by `PUT /roles/:id/menus`:

- `SUPER_ADMIN` must keep all three admin tabs (`409 ADMIN_MENU_REQUIRED`) and every other menu
  (`409 SUPER_ADMIN_MENU_REQUIRED`), so no one can lock every admin out.
- The **Users** and **Roles** tabs belong only to `SUPER_ADMIN` (`409 ADMIN_MENU_SUPER_ADMIN_ONLY`), because every call
  behind them needs `SUPER_ADMIN`. A protocol manager never sees them.
- The **Protocols** tab and the Insights menus can go to any role.

```mermaid
sequenceDiagram
    participant U as Admin console
    participant G as gateway-service
    participant P as cce-protocol-service
    U->>G: POST /v1/protocol/protocol-definitions + token
    G->>G: token valid? a rule allows POST here for this role?
    G->>P: forward
    alt valid and new
        P-->>U: 201, stored
    else rejected (not a PlanDefinition, already loaded)
        P-->>U: 400 or 422 with the reason, shown on the form
    else protocol service down
        G-->>U: 5xx, shown as "unavailable, nothing was uploaded"
    end
```

Locally, `cce-protocol-service` runs on port 8091, and `scripts/run-gateway-local.sh` routes `/v1/protocol/**` to it.

---

## 8. Setting up an environment

**The first `SUPER_ADMIN`.** It cannot be created through the console it unlocks, so it is set up in three parts:

1. The migration `V2__seed_super_admin_permissions.sql` adds `SUPER_ADMIN`'s gateway rules: every
   method on `/admin/v1/**`, and `GET`/`POST /v1/protocol/protocol-definitions/**`.
2. At startup, `RoleBootstrap` makes sure the `SUPER_ADMIN` role exists in Keycloak as a system role with every menu.
3. Once per environment, `scripts/bootstrap-admin.sh <email>` gives the role to an existing Keycloak user, enables the
   account, marks it a system account (so no other admin can lock it out) and writes its menu copy (every menu). It talks only to Keycloak, is safe to
   re-run, and is also the recovery tool. No named admin is ever put in a migration.

Any other role opens the admin console with no gateway rule of its own: the sidebar and header come from the login token.
It needs rules only for the calls behind its tabs ([§7](#7-protocol-management)).

**Database.** The service uses database `ccedb`, schema `public`, shared with the other CCE services
([§10.3](#103-one-shared-database)). Flyway creates `admin_audit_log` and adds `SUPER_ADMIN`'s rules at startup.

**Network.** Only the gateway should be reachable from outside the cluster. This service checks tokens itself, but
`cce-protocol-service` does not ([§12](#12-open-items)).

Step-by-step setup: [deployment-guide.md](deployment-guide.md).

---

## 9. Code layout and tests

```
controller/   HTTP only: request and response shapes, status codes
service/      business rules and transactions
repository/   database access (api_permissions, admin_audit_log)
entity/       the two tables, plus Role (a plain class: roles live in Keycloak)
security/     token checks and reading the caller from Keycloak
client/       every call to Keycloak
audit/        the only code that writes admin_audit_log
config/       Spring configuration
```

- Every Keycloak call goes through `client/` (`KeycloakGateway`, `IdentityDirectory`), so tests can replace Keycloak.
- Only `audit/` writes audit rows, so checking that every change is audited means reviewing one place.

**Tests.** Integration tests run against a real PostgreSQL database with Keycloak replaced by an in-memory fake
(`FakeRealm`, `FakeKeycloak`, `FakeIdentityDirectory`) in which users, roles and attributes really change, every call
is recorded, and any call can be made to fail. No test needs a running Keycloak. Point `DATABASE_URL` at a database of
their own, because Flyway migrates whatever database the tests use ([developer-setup.md](developer-setup.md)).

---

## 10. Design decisions

### 10.1 Menus and permissions are set separately

A role's menus and its permissions are never derived from each other.

- **Menus** are a soft control: they decide what a console shows. A mistake shows a link whose calls still fail.
- **Permissions** are a hard control: they decide what the gateway lets through. A mistake blocks a user's work or
  opens an API no admin meant to open.

Deriving one from the other ("the Compliance menu implies the Compliance APIs") would make a display mistake and a
security mistake the same edit. Both are set on the same Role detail screen (Menus tab, Permissions tab) so neither is
forgotten, but saving one never writes the other.

### 10.2 The role name is permanent

A role's name is used unchanged in three places: in the console, as the Keycloak role name, and as
`api_permissions.permission_name`. So:

- The name cannot be changed after creation; renaming would orphan the role's permission rows.
- A new role is refused if its name is already a Keycloak role (`DUPLICATE_ROLE_NAME`) or already has
  `api_permissions` rows (`ROLE_NAME_RESERVED`), so it can never take over rules it did not create.
- The create form warns before saving, because the only fix for a wrong name is to delete the role and start over.

### 10.3 One shared database

`admin_audit_log` and `api_permissions` live in `ccedb`, schema `public`, next to every other CCE service's tables,
each service with its own Flyway history table (here `flyway_schema_history_admin`). The deployment files set
`POSTGRES_DB=ccedb` for every service. `api_permissions.id` stays a number (`BIGSERIAL`) to match the gateway, which
owns the table; any change to its columns must be agreed with the gateway's owners.

### 10.4 Role claim path

`JWT_ROLES_CLAIM_PATH` is set to the same value here and on `gateway-service`, so a role assigned in the console is the
role the gateway checks. The local default is `realm_access.roles` (realm roles). The CCE Rwanda production handover
documents `resource_access.gateway-service.roles` (client roles on `gateway-service`). gateway-service
`release-2.1.0` defaults to `resource_access.cce-gateway.roles`, and the dev environment uses that. Any other form
stops the service at startup.

### 10.5 Keycloak is the only store of users and roles

- Keycloak alone holds users and their role assignments. There is no second copy in a table, because a second copy
  drifts. The one copy the service keeps, each user's menus inside Keycloak, exists only to reach the token
  ([§10.8](#108-menus-are-role-attributes-copied-onto-users)).
- This service writes role definitions, as realm or client roles depending on `JWT_ROLES_CLAIM_PATH`.
- The gateway's Keycloak role sync must be off where this module runs. gateway-service `release-2.1.0` turns it on by
  default, and it deletes every client role that has no `api_permissions` rows, including a role just made in the
  console ([deployment-guide.md](deployment-guide.md#the-gateways-keycloak-role-sync)).

Reason: the CCE Rwanda UAT and production deployment uses client roles on `gateway-service` with the sync switched off.
What this keeps: one identifier across systems, access managed from the console, the same configuration on both
services, a least-privilege service account, and every change audited.

### 10.6 No Swagger

The service serves no Swagger UI or OpenAPI spec. [api-reference.md](api-reference.md) is the contract.

Reason: no other CCE service (gateway, protocol, matcher, collector, insights) serves one, a generated spec with no
annotations adds little to the API reference, and it would be one more set of paths open without a token.

### 10.7 No profile or menus endpoint

There is no `GET /me`, `GET /me/menus` or `GET /menus`. Each console reads the signed-in user (`preferred_username`,
`sub`) and their menus from the login token, and keeps the list of menus in its own code ([§3.3](#33-menus)). The
consoles make fewer calls, and their sidebar and header work when this service is down.

### 10.8 Menus are role attributes, copied onto users

A role's menus are the attribute `cce_menus` on the role, and each user carries a copy that goes into the token
([§3.3](#33-menus)). Earlier, each menu was a client role `menu-<key>` on its console's client, and a console role
contained the menu roles of its menus (a composite role).

- **What this gives:** no `menu-*` client roles on `cce-insights-ui` and `cce-admin-ui`, and no associated roles on
  console roles. In Keycloak's screens a role's menus, and a user's, read as a short list of keys.
- **What it costs:** a copy that can be out of date. Saving a role's menus writes every holder's copy, and a failed write
  or a change made by hand in Keycloak leaves a copy wrong until the next re-sync (`MENU_SYNC_INTERVAL`, 5 minutes by
  default). Users only see a menu change at their next token anyway.
- **Why not without a copy:** Keycloak's standard mappers cannot put a role's attributes into the token, and a custom
  mapper would be code to build and deploy inside Keycloak on every environment.
- **Rules that keep the copy right:** only this service writes it; every change that affects it rewrites it; the
  periodic re-sync repairs anything missed. Menus are edited only in the console.
- **Each claim only on its console's client.** The two menus mappers sit in each client's dedicated scope, not in the
  shared `cce-profile` scope, so the Insights token does not carry the admin menus or the other way round. Another client
  that should draw a console's menus (for example a test copy of a console) needs the same mapper; the realm script adds
  it when that client is named ([deployment-guide.md](deployment-guide.md#keycloak-realm-setup-once-per-environment)).

---

## 11. Observability

Spring Boot Actuator with the Prometheus registry, set up like the other CCE services. Every metric carries the tag
`application="cce-admin-service"`. This service registers no metrics of its own: what it does is answer console calls,
and the standard request, connection-pool and JVM metrics already describe that. Names below are as Prometheus shows them.

| Metric | Type | Meaning |
|---|---|---|
| `http_server_requests_seconds` | timer (`_count`, `_sum`, `_max`) | Every request, tagged `method`, `uri` (the route, for example `/admin/v1/roles/{id}`), `status` and `outcome`. Filter on `uri=~"/admin/v1/.*"` to leave out Prometheus's own scrapes |
| `http_server_requests_seconds_count{status="502"}` | counter | Requests that failed because a Keycloak call failed (`KEYCLOAK_ERROR`), including reading the caller on every request |
| `hikaricp_connections_active`, `_idle`, `_pending`, `_max` | gauge | The database connection pool |
| `jvm_memory_used_bytes`, `jvm_memory_max_bytes` | gauge | Heap and non-heap memory |
| `process_cpu_usage`, `jvm_threads_live_threads` | gauge | CPU and threads |

What to alert on:

- **502 responses above zero.** Every request reads the caller from Keycloak, so a Keycloak outage or a revoked service
  account shows here first, and the console stops working.
- **5xx share above 1 % over 5 minutes.** Anything else failing.
- **`hikaricp_connections_pending` above zero for several minutes.** The pool is exhausted; requests are waiting for the
  database.
- **`up{job="cce-admin-service"}` at 0.** Prometheus cannot reach the service.

Health indicators in `/actuator/health`: `db` (PostgreSQL), `diskSpace` and `ping`, all Spring Boot's own. Keycloak has
no health indicator; its failures show as 502 responses above.

## 12. Open items

Everything above describes what is built. These are the questions still to be decided or checked, in one place:

| # | Item | Why it matters |
|---|---|---|
| 1 | **Token lifespan.** The realm's access token lives 12 h | The gateway trusts a token until it expires, so a removed role or a deactivated user keeps gateway access for up to 12 h. A shorter lifespan (for example 300 s) closes this; the consoles already renew silently. UAT's value is not known |
| 2 | **Token audience in this service.** `jwt.audience` is configured but not checked; the signature, issuer and expiry are | The gateway checks the audience. Adding the check here is a small change |
| 3 | **Production role setup.** Production reads roles from `resource_access.gateway-service.roles` | Check on UAT that console roles are client roles on `gateway-service` there, and that the `cce-profile` scope with the two menu mappers is on both console clients |
| 4 | **Existing direct roles.** Users today may hold single-purpose roles such as `INSIGHTS_READ`, granted directly in Keycloak | Decide whether console roles replace them or sit beside them, before go-live, so no one silently loses access |
| 5 | **Protocol audit** | Uploads and retires are recorded only in the protocol service's log. Decide where the audit belongs |
| 6 | **Token check in `cce-protocol-service`**, or a network policy so only the gateway can call it | Today any pod in the namespace can call it directly |
| 7 | **Kubernetes route and monitoring for this service** | The deployment files have no admin-service route, ingress, Prometheus scrape job or Grafana dashboard yet; the job and the dashboard file are ready ([deployment-guide.md, Health checks & monitoring](deployment-guide.md#health-checks--monitoring)) |
| 8 | **Gateway role sync.** gateway-service `release-2.1.0`, which runs on dev, keeps the `cce-gateway` client roles the same as `api_permissions`: it deletes roles without rules and rewrites role descriptions | Agree with the gateway team to switch it off where the admin module runs, or to have the console save a role's rules before the gateway's next reload ([deployment-guide.md](deployment-guide.md#the-gateways-keycloak-role-sync)) |
| 9 | **Can a retired protocol be restored?** The protocol API has no such call | Confirm with the protocol service team |
| 10 | **Not built in this release:** an audit log screen, a read-only auditor role, and enforcement of `facility_scope` (stored and shown only) | Planned for a later release |
