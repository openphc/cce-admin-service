# CCE Admin Service: Data Dictionary

This document describes the data the admin service keeps in its database and as Keycloak attributes, and how that data is
used. Read it from top to
bottom: first what is stored where, then how a change flows through the tables, then each table in detail.

## Contents

- [1. What is stored where](#1-what-is-stored-where)
- [2. How the tables are used](#2-how-the-tables-are-used)
- [3. `api_permissions`: gateway rules](#3-api_permissions-gateway-rules)
- [4. `admin_audit_log`: who changed what](#4-admin_audit_log-who-changed-what)
- [5. Audit actions](#5-audit-actions)
- [6. How the tables are created](#6-how-the-tables-are-created)
- [7. Keycloak attributes](#7-keycloak-attributes)

---

## 1. What is stored where

| Data | Stored in | Owner |
|---|---|---|
| Users, roles, and the menus each role can see | Keycloak (realm `cce`), not in tables; the console's extra data is in [Keycloak attributes](#7-keycloak-attributes) | Keycloak; see [architecture-overview.md §3](architecture-overview.md#3-where-the-data-lives) |
| Which API calls each role may make | Table [`api_permissions`](#3-api_permissions-gateway-rules) | `gateway-service`, which creates the table. This service reads and writes its rows |
| Who changed what, and when | Table [`admin_audit_log`](#4-admin_audit_log-who-changed-what) | This service, which creates the table and appends one row per change |

Both tables are in database `ccedb`, schema `public`, shared with the other CCE services. Nothing else is stored in the
database.

---

## 2. How the tables are used

```mermaid
flowchart LR
    UI["Admin console"] -->|"every call, with the user's token"| GW["gateway-service"]
    GW -->|"allowed calls only"| AS["cce-admin-service"]
    AS -->|"users, roles, menus"| KC["Keycloak"]
    AS -->|"a role's rules"| P[("api_permissions")]
    AS -->|"one row per change"| L[("admin_audit_log")]
    P -.->|"reloaded on a timer"| GW
```

1. **Every call is checked by the gateway.** It reads the caller's roles from the login token and allows the call only if
   `api_permissions` has a rule for one of those roles, that HTTP method and that path.
2. **An admin changes a user, a role or a role's menus.** The service makes the change in Keycloak and writes one row to
   `admin_audit_log`.
3. **An admin changes a role's rules** (the Permissions tab). The service replaces that role's rows in `api_permissions` and
   writes one audit row, in one transaction. Keycloak is not changed.
4. **The gateway reloads `api_permissions` on its timer.** The new rules apply on every gateway replica, with no restart.

The tables have no foreign keys, to each other or to anything else. They point at Keycloak by value:

| Column | Points at | How it stays true |
|---|---|---|
| `api_permissions.permission_name` | A Keycloak role, by its name. Role names never change | Deleting a role deletes its rows in the same transaction |
| `admin_audit_log.actor_id` | The Keycloak user who made the change | Written when the change happens. The username is copied into the row too, so history stays readable after a rename or removal |
| `admin_audit_log.entity_id` | The Keycloak user or role that was changed | Same. No foreign key, so history outlives the user or role |

---

## 3. `api_permissions`: gateway rules

Each row is one rule: a role may call one HTTP method on one URL pattern. This is the hard control on access: the gateway keeps
the rules in memory, reloads them every `PERMISSIONS_REFRESH_INTERVAL` (5 minutes by default), and refuses any call no rule allows.

**This table belongs to the gateway.** Its migration creates it. This service only reads and writes rows, so never add or rename
columns here without checking the gateway first.

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `BIGSERIAL` | No | sequence | Primary key. A number, not a UUID, to match the gateway |
| `permission_name` | `VARCHAR(255)` | No | | Name of the role the rule belongs to, for example `PROTOCOL_MANAGER` |
| `http_method` | `VARCHAR(10)` | No | | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| `uri_pattern` | `VARCHAR(512)` | No | | Ant-style path pattern. This service requires it to start with `/` and to contain no spaces |
| `description` | `TEXT` | Yes | | Free text |
| `resource_category` | `VARCHAR(255)` | Yes | | Group name shown as "category" in the Permissions tab |
| `created_at` | `TIMESTAMP` | No | `now()` | Set when the row is inserted |
| `updated_at` | `TIMESTAMP` | No | `now()` | Set when the row is changed |

**Keys and indexes.** The gateway's migration defines a unique key on `(permission_name, http_method, uri_pattern)` and indexes on
`permission_name` and `resource_category`. This service also refuses a duplicate rule itself (`400`).

**How this service writes it** (`PUT /roles/:id/permissions`):
- It replaces the role's whole rule set as a difference: unchanged rules keep their row, removed rules are deleted, new rules are inserted.
- The rows and the audit row are written in one transaction. Keycloak is not changed.
- A role that users still hold cannot be saved with no rules. A system role's rules cannot be changed.
- The service never calls the gateway.

---

## 4. `admin_audit_log`: who changed what

Every change made through this service writes exactly one row. The table is append-only: there is no update, no delete and no
`updated_at` column.

| Column | Type | Null | Default | Description |
|---|---|---|---|---|
| `id` | `UUID` | No | `gen_random_uuid()` | Primary key |
| `actor_id` | `UUID` | No | | Keycloak id of the caller (the token's `sub`) |
| `actor_username` | `VARCHAR(100)` | Yes | | The caller's username at that moment, so the row stays readable after the user is renamed or removed |
| `action` | `VARCHAR(50)` | No | | What happened, see [section 5](#5-audit-actions) |
| `entity_type` | `VARCHAR(50)` | No | | `USER` or `ROLE` |
| `entity_id` | `VARCHAR(255)` | No | | Keycloak id of the user or role that was changed |
| `before` | `JSONB` | Yes | | State before the change. `null` for a create |
| `after` | `JSONB` | Yes | | State after the change |
| `ip_address` | `VARCHAR(45)` | Yes | | Caller's IP address (wide enough for IPv6) |
| `created_at` | `TIMESTAMPTZ` | No | `now()` | When the row was written |

**Indexes**

| Index | Columns | Use |
|---|---|---|
| primary key | `id` | |
| `idx_admin_audit_log_entity` | `(entity_type, entity_id)` | What happened to this user or role |
| `idx_admin_audit_log_actor` | `actor_id` | What this administrator did |
| `idx_admin_audit_log_created` | `created_at` | Time-range queries |

The log is read with SQL. The console has no screen for it.

**Rows that flag a problem.** Two actions mean "look at this user in Keycloak":
- `USER_PROVISIONING_FAILED`: Keycloak created the account but a later step failed. The service deleted the account again and wrote
  this row in its own transaction. `entity_id` is the id of the deleted account.
- `USER_SYNC_FAILED`: a Keycloak change had to be reversed and the reversal also failed, so Keycloak may differ from what was asked.

---

## 5. Audit actions

These are the values of `admin_audit_log.action`. All are written only after the change succeeded, except the two failure rows above.

| Action | Written by | Notes |
|---|---|---|
| `USER_CREATED` | `POST /users` | `after` holds the id, username, email, roles and facility scope. It adds `"inviteEmailSent": false` if the invitation could not be sent |
| `USER_PROVISIONING_FAILED` | `POST /users` | See section 4 |
| `USER_UPDATED` | `PUT /users/:id` | |
| `USER_DEACTIVATED` | `PATCH /users/:id/status` to `INACTIVE` | |
| `USER_REACTIVATED` | `PATCH /users/:id/status` to `ACTIVE` | |
| `USER_ROLES_UPDATED` | `PUT /users/:id/roles` | `before` and `after` hold the role names |
| `USER_PASSWORD_RESET` | `POST /users/:id/reset-password` | `after` holds the email. Written only when the email was sent |
| `USER_SYNC_FAILED` | `PUT /users/:id`, `PATCH /users/:id/status`, `PUT /users/:id/roles` | See section 4 |
| `ROLE_CREATED` | `POST /roles` | |
| `ROLE_UPDATED` | `PUT /roles/:id` | |
| `ROLE_DELETED` | `DELETE /roles/:id` | |
| `ROLE_MENUS_UPDATED` | `PUT /roles/:id/menus` | `before` and `after` are `{ menuKeys }` |
| `ROLE_PERMISSIONS_UPDATED` | `PUT /roles/:id/permissions` | |

---

## 6. How the tables are created

Flyway applies the files in `src/main/resources/db/migration` at startup and records them in the table
`flyway_schema_history_admin`. A new database runs all of them and ends with exactly the tables in this document.

| Migration | What it does |
|---|---|
| `V1__create_admin_audit_log.sql` | Creates `admin_audit_log` and its three indexes |
| `V2__seed_super_admin_permissions.sql` | Adds the `api_permissions` rows `SUPER_ADMIN` needs (below) |

The rows `V2` adds, all with `permission_name` `SUPER_ADMIN`:

| `http_method` | `uri_pattern` | `resource_category` |
|---|---|---|
| `GET`, `POST`, `PUT`, `PATCH`, `DELETE` | `/admin/v1/**` | `Admin` |
| `GET`, `POST` | `/v1/protocol/protocol-definitions/**` | `Protocol` |

Both files only add what is missing (`IF NOT EXISTS`, `WHERE NOT EXISTS`), so running them on a database that already has the
table and rows changes nothing.

**A database that ran the earlier migrations.** Earlier releases had eleven files (`V1` to `V11`) that reached the same end state.
Flyway will not start the service on such a database, because its history no longer matches the files. To move it over, once it
has reached the old `V11`: back up the database, run `DROP TABLE flyway_schema_history_admin;`, and start the service. Flyway then
records `V1` and `V2`, which find everything in place. The [deployment guide](deployment-guide.md#upgrading-a-database-that-ran-an-older-version)
covers a database that has not reached the old `V11`.

**Setup.** The schema `public` already holds other services' tables, so the service runs Flyway with `baseline-on-migrate: true` and
`baseline-version` `0` (override with `CCE_FLYWAY_BASELINE_VERSION`). `pgcrypto` must be enabled if no other service has done so.

---

## 7. Keycloak attributes

Users and roles live in Keycloak, not in tables. The extra data the console needs about them is kept as Keycloak
attributes, listed here. Every value is a string. When an attribute is missing, the service uses the default in the table.

### 7.1 On users

All six are declared in the realm's user profile by `scripts/setup-realm-attributes.py`, admin-only (a user can neither see
nor change them in their Keycloak account), and single-valued except the two menu copies. Keycloak refuses an attribute that is not declared, so the
script must run once per environment ([deployment-guide.md](deployment-guide.md#keycloak-realm-setup-once-per-environment)).

| Attribute | Set by | Values | When missing | Used for |
|---|---|---|---|---|
| `facility_scope` | The console: create user, edit profile | Free text, up to 255 characters. An empty value removes the attribute | No facility scope (`null` in the API) | Shown and edited on the user's profile, and matched by the Users list's Facility filter (the whole value, ignoring case). The realm's `cce-profile` scope also puts it in both consoles' access tokens as the claim `facility_scope`. Nothing enforces it yet ([architecture-overview.md §12](architecture-overview.md#12-open-items)) |
| `cce_system` | `scripts/bootstrap-admin.sh`, on the user it is run for (the first `SUPER_ADMIN`) | `true` or `false` (the user profile allows no other value) | `false` | A system account (`isSystem` in the API): the console refuses to change its profile, status or roles (`409 SYSTEM_USER_IMMUTABLE`), so no admin can lock it out. A password reset is still allowed |
| `cce_invite_sent_at` | The service, when the invitation email is sent at user creation | An ISO-8601 UTC time, e.g. `2026-12-09T05:12:30.123Z` | The account's creation time is used | Working out `attention`: `INVITE_PENDING` while the link is inside its lifespan (`KEYCLOAK_INVITE_LIFESPAN_SECONDS`, 72 h), `INVITE_EXPIRED` after it ([api-reference.md](api-reference.md#attention)) |
| `cce_reset_sent_at` | The service, when a password-reset email is sent | An ISO-8601 UTC time | No reset sent | `RESET_PENDING` while the reset link is inside its lifespan and the password is older than the email |
| `cce_insights_menus` | Only the service: when a role's menus are saved, a user is created or a user's roles change, and at every re-sync (`MENU_SYNC_INTERVAL`); `scripts/bootstrap-admin.sh` for the first `SUPER_ADMIN` | Multi-valued: the Insights menu keys (`dashboard`, `facilities`, …) of every console role the user holds, in catalog order | No Insights menus | Put in the Insights UI's access token, and only there, as the claim `cce_insights_menus` by a mapper on the `cce-insights-ui` client (its dedicated scope); the Insights sidebar is drawn from it. A copy: never edit it by hand, the next re-sync overwrites it ([architecture-overview.md §3.3](architecture-overview.md#33-menus)) |
| `cce_admin_menus` | As `cce_insights_menus` | Multi-valued: the admin console's menu keys (`admin-users`, `admin-roles`, `admin-protocols`) | No admin tabs | The claim `cce_admin_menus`, only in the admin console's token (a mapper on the `cce-admin-ui` client); the admin console's tabs |

Keycloak records nothing when it sends these emails, which is why the service stamps the two times itself.

### 7.2 On roles

A role is a console role only when it has `cce_console_role=true`. Role attributes need no declaration in Keycloak.

| Attribute | Set by | Values | When missing | Used for |
|---|---|---|---|---|
| `cce_console_role` | The console when it creates a role; the service at startup for `SUPER_ADMIN` | `true` | Not a console role | Only console roles are listed, assigned and managed. Keycloak's own roles (`default-roles-cce`, `offline_access`) and roles made by hand are left alone, but their names count as taken |
| `cce_system` | The service at startup, for `SUPER_ADMIN` (`true`); the console for every role it creates (`false`) | `true` or `false` | `false` | A system role cannot be edited, deleted or have its rules changed (`409 SYSTEM_ROLE_IMMUTABLE`) |
| `cce_display_name` | The console: create and edit role | Required, up to 150 characters | Keycloak's own role description, then the role name | The name shown in the console. The role name itself is permanent |
| `cce_menus` | The console: `PUT /roles/:id/menus`; the service at startup gives `SUPER_ADMIN` every menu | Multi-valued: menu keys from the catalog ([api-reference.md](api-reference.md#menu-keys)). A key not in the catalog is ignored | No menus | The role's menus. The service copies them onto every holder as `cce_insights_menus` / `cce_admin_menus` |
| `cce_description` | The console: create and edit role | Optional free text | No description | The description shown in the console. It is kept apart from Keycloak's own description field, because other tools (such as the gateway's role sync) write their own text there |
| `cce_created_at` | The console when it creates the role; the service at startup for `SUPER_ADMIN` | An ISO-8601 time with offset, e.g. `2026-12-09T10:43:00.123+05:30` | `1970-01-01T00:00:00Z` | `createdAt` in the API |
| `cce_updated_at` | Set with `cce_created_at`, then on every edit | As above | `1970-01-01T00:00:00Z` | `updatedAt` in the API |

At startup the service only fills in `SUPER_ADMIN`'s missing attributes, and adds any catalog menu missing from its
`cce_menus`; it never overwrites any other value that is already set.
