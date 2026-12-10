# Flow Diagrams — Admin Service

These diagrams show what the service does, step by step, for its main requests. They are drawn from the code. For each
endpoint's fields, rules and error codes, see [api-reference.md](api-reference.md).

## Contents

- [Flow 1 — Authenticated request lifecycle](#flow-1--authenticated-request-lifecycle)
- [Flow 2 — User creation](#flow-2--user-creation)
- [Flow 3 — Role assignment diff](#flow-3--role-assignment-diff)
- [Flow 4 — Permission replacement](#flow-4--permission-replacement)
- [Flow 5 — Sidebar render](#flow-5--sidebar-render)
- [Flow 6 — Users list (a read)](#flow-6--users-list-a-read)
- [Flow 7 — Roles list (a read)](#flow-7--roles-list-a-read)

---

## Flow 1 — Authenticated request lifecycle

See [architecture-overview.md §4](architecture-overview.md#4-how-a-request-is-handled) for the
gateway → admin-service sequence diagram. Every flow below starts after these checks pass:

1. **Token.** Spring Security validates the JWT (signature, issuer, expiry). A missing, invalid or expired token is
   `401 UNAUTHENTICATED`.
2. **Caller.** `CurrentUserAuthenticationFilter` reads the caller from Keycloak by the token's `sub`, on every request, with no
   cache: the user, whether they are enabled, and their roles in the location `JWT_ROLES_CLAIM_PATH` names. Only roles flagged
   `cce_console_role` count; Keycloak's own roles (`default-roles-*`) and roles made by hand are ignored.
   - No such user, or a disabled one: `403 FORBIDDEN`.
   - Keycloak cannot be read: `502 KEYCLOAK_ERROR`.
3. **Role.** Every endpoint needs `SUPER_ADMIN` among those Keycloak roles
   (`SuperAdminAuthorizationManager`); otherwise `403 FORBIDDEN`.

The service keeps no copy of the user: the id is the Keycloak id, the audit row's actor snapshot comes from this lookup, and
the facility scope comes from the token's `facility_scope` claim. See [architecture-overview.md §3.1](architecture-overview.md#31-users).

---

## Flow 2 — User creation

`POST /admin/v1/users`. Only `username` and `email` are required; first and last name are optional. Everything that can be
refused is refused **before Keycloak is changed**. Then the account, its attribute and its roles are created, and removed
again if a step fails. The audit row and the invitation email come last. No database transaction wraps the Keycloak calls; the
audit row is the only database write. See [architecture-overview.md §3.1](architecture-overview.md#31-users).

```mermaid
flowchart TD
    A["POST /admin/v1/users"] --> B["validate body: username + email required, names optional;<br/>lower-case username + email — else 400 VALIDATION_ERROR"]
    B --> C{"every roleId a console role?<br/>(read from Keycloak)"}
    C -->|no| D["400 VALIDATION_ERROR — Keycloak not changed"]
    C -->|yes| F["create the Keycloak account"]
    F -->|Keycloak already has that username/email| G0["409 USERNAME_IN_USE / EMAIL_IN_USE<br/>(nothing created)"]
    F -->|fails| G["502 KEYCLOAK_ERROR — no audit row<br/>(after a timeout the account may exist anyway, see note)"]
    F -->|succeeds| H["set attribute facility_scope (only if given),<br/>then assign the roles"]
    H -->|fails| I["delete the account again (best effort),<br/>audit USER_PROVISIONING_FAILED in its own transaction,<br/>entity_id = Keycloak account id — 502 KEYCLOAK_ERROR"]
    H -->|succeeds| H2["write the menu copy cce_insights_menus / cce_admin_menus<br/>(a failure is only logged; the next re-sync writes it)"]
    H2 --> J["audit USER_CREATED (entity_id = Keycloak id)"]
    J --> K["send VERIFY_EMAIL + UPDATE_PASSWORD<br/>action email (72 h link)"]
    K -->|send fails| L["201 Created with a warning: invitation not sent<br/>audit row gets inviteEmailSent:false; attention = INVITE_EXPIRED"]
    K -->|succeeds| N["stamp attribute cce_invite_sent_at<br/>(a failure to stamp is only logged)"]
    N --> M["201 Created, attention = INVITE_PENDING"]
```

Duplicate usernames and emails are decided by **Keycloak** itself. Past the checks there are two failure shapes:

- **Creating the account fails.** A definite refusal leaves nothing behind. An **ambiguous** failure (a timeout, not a clear
  "no") may mean Keycloak created the account anyway. There is no audit row for it, but the account shows in the Users list,
  where an admin can use or remove it. This is an accepted risk; see
  [architecture-overview.md §6](architecture-overview.md#6-when-a-change-fails-half-way).
- **Setting the attribute or assigning the roles fails.** The account is known to exist, so this case is always traceable: the
  account is deleted again and a `USER_PROVISIONING_FAILED` row is committed in its own transaction (`entity_id` = the Keycloak
  account id). If the delete fails too, the stray account remains and that audit row is how it is found. A realm that never
  declared the `facility_scope` attribute (`scripts/setup-realm-attributes.py` not run) fails here whenever a facility scope
  is sent.

**Why the invitation email is the last step:** sent earlier, a later failure would leave a working "set your password" link to
an account that is then deleted. Once the account, attribute and roles are in place and `USER_CREATED` is audited, no user can
receive a link to an account that is not fully usable.

---

## Flow 3 — Role assignment diff

`PUT /admin/v1/users/:id/roles`. The request carries the **full desired set**. The service compares it with the console roles
Keycloak holds for the user and changes only the difference. Each Keycloak change is paired with its reversal
(`KeycloakChangeSet`); the audit row is written only after all changes succeed. No database row is read; the only database
write is the audit row.

```mermaid
flowchart TD
    A["PUT /users/:id/roles { roleIds: [...] }"] --> B["read the user from Keycloak (404 if none);<br/>system account? → 409 SYSTEM_USER_IMMUTABLE;<br/>unknown roleId → 400"]
    B --> C["current = console roles Keycloak holds for the user<br/>added = requested − current, removed = current − requested"]
    C --> D{"added or removed non-empty?"}
    D -->|no| E["200 — no Keycloak change, no audit row"]
    D -->|yes| F3{"removing SUPER_ADMIN from the<br/>last active holder? (asked of Keycloak)"}
    F3 -->|yes| F4["409 LAST_SUPER_ADMIN — nothing changed"]
    F3 -->|no| H["Keycloak: assign ONLY the added roles, then remove ONLY the removed roles"]
    H -->|a call fails| I["reverse the calls already applied (best effort) — 502 KEYCLOAK_ERROR, no audit row"]
    H -->|succeeds| J["audit USER_ROLES_UPDATED"]
    J --> J2["rewrite the user's menu copy (a failure is only logged;<br/>the next re-sync writes it) — 200"]
    I -->|a reversal failed too| M["USER_SYNC_FAILED audit row, own transaction"]
```

Only the changed roles are touched: a user with 5 roles who gains a 6th costs one Keycloak assign call, not six.

The same pattern (apply changes, each with its reversal, then audit) is used by:

- **profile edits:** profile, then the `facility_scope` attribute;
- **deactivate / reactivate:** enable or disable the account; deactivating also ends the user's Keycloak sessions.

Password reset is simpler: one call (the email), then the `cce_reset_sent_at` stamp (only logged if it fails), then the audit
row.

---

## Flow 4 — Permission replacement

`PUT /admin/v1/roles/:id/permissions`. The service never calls gateway-service; each gateway replica re-reads
`api_permissions` every `PERMISSIONS_REFRESH_INTERVAL` (5 minutes by default), so no restart is needed.

```mermaid
flowchart TD
    A["PUT /roles/:id/permissions { permissions: [...] }"] --> V{"body valid?"}
    V -->|no| V1["400 VALIDATION_ERROR"]
    V -->|yes| R{"role exists?"}
    R -->|no| R1["404 ROLE_NOT_FOUND"]
    R -->|yes| S{"system role?"}
    S -->|yes| S1["409 SYSTEM_ROLE_IMMUTABLE — nothing changed"]
    S -->|no| D{"same (httpMethod, uriPattern) twice?"}
    D -->|yes| D1["400 VALIDATION_ERROR — nothing changed"]
    D -->|no| A2{"empty set while users still hold the role?<br/>(asked of Keycloak)"}
    A2 -->|yes| A3["409 ROLE_IN_USE — nothing changed"]
    A2 -->|no| B["replace the role's api_permissions rows<br/>+ audit ROLE_PERMISSIONS_UPDATED (one DB transaction)"]
    B -->|DB write fails| C["500 INTERNAL_ERROR — rolled back"]
    B -->|commits| G["200 — the complete set as saved"]
```

Keycloak is read for the checks (the role, who holds it) but never changed: the rules live only in the table, joined to the
role by its name. A Keycloak failure during the checks is `502 KEYCLOAK_ERROR` and nothing is saved.

A role that users still hold must keep at least one rule, or they would lose all gateway access. A system role's rules
(`SUPER_ADMIN`'s `/admin/v1/**` rows) cannot be changed, so every admin keeps access.

Related role changes:

- **Creating** a role: Keycloak first, then the audit row. If the audit write fails, the Keycloak role is removed again.
- **Deleting** a role: refused while users hold it (`ROLE_IN_USE`). Otherwise, in one transaction: its `api_permissions` rows
  are deleted, the audit row is written, and that one Keycloak role is deleted **last**. A Keycloak failure rolls all of it
  back (`502`).

Creating and deleting roles needs the service account's `manage-realm` role (realm roles) or `manage-clients`
(client roles); see [deployment-guide.md](deployment-guide.md#keycloak-realm-setup-once-per-environment).

---

## Flow 5 — Sidebar render

Each console builds its sidebar from the login token. It does not ask this service.

```mermaid
sequenceDiagram
    participant User as Console user
    participant UI as cce-insights-ui / cce-admin-ui
    participant KC as Keycloak
    participant AS as cce-admin-service
    participant Admin as SUPER_ADMIN (cce-admin-ui)

    User->>UI: sign in (Keycloak, PKCE)
    UI->>KC: authorization code + PKCE
    KC->>KC: the login client's User Attribute mapper copies that console's menus<br/>(cce-insights-ui gets cce_insights_menus, cce-admin-ui gets cce_admin_menus)
    KC-->>UI: access token (that console's menus claim only)
    UI->>UI: menu keys from its own claim + fixed label/icon/order list in code
    UI->>UI: draw the sidebar. A menu without its key is not drawn, and its screen redirects
    Note over UI,AS: no call to the admin service for menus

    Admin->>AS: PUT /admin/v1/roles/:id/menus
    AS->>KC: write the role's cce_menus attribute (with the audit row, in one transaction)
    AS->>KC: list the role's holders
    loop each holder whose menus changed
        AS->>KC: write the user's cce_insights_menus / cce_admin_menus
    end
    AS-->>Admin: 200 { menuKeys }
    Note over UI,KC: users see the change at their next token renewal or sign-in
```

A menu change reaches users at their next token renewal or sign-in. How long a token lives is a realm setting; both consoles
renew the token when their browser tab regains focus, at most every 30 seconds.

The admin service takes part only in keeping the menus in Keycloak: the role's `cce_menus` attribute and each user's copy.
A copy write that fails is only logged. At startup and every `MENU_SYNC_INTERVAL` (5 minutes by default) the service re-syncs
every copy:

```mermaid
sequenceDiagram
    participant AS as cce-admin-service (UserMenuSync)
    participant KC as Keycloak

    AS->>KC: list roles, keep those flagged cce_console_role (with cce_menus)
    loop each console role (N)
        AS->>KC: members of the role (up to 1000)
    end
    AS->>KC: list users with their attributes (up to 1000)
    AS->>AS: each user's menus = every menu of every console role they hold, split by console
    loop each user whose copy differs (or who holds no console role but has a copy)
        AS->>KC: write cce_insights_menus / cce_admin_menus
    end
```

So a copy that missed an update, or a role or attribute changed by hand in Keycloak, is right again within that interval;
see [architecture-overview.md §3.3](architecture-overview.md#33-menus).

---

## Flow 6 — Users list (a read)

`GET /admin/v1/users`. Every list is read from Keycloak on the spot: nothing is cached and no database table is read. The
filters, the sort and the page are applied by this service, in memory, after Keycloak has returned the users.

```mermaid
sequenceDiagram
    participant UI as cce-admin-ui
    participant GW as gateway-service
    participant AS as cce-admin-service
    participant KC as Keycloak

    UI->>GW: GET /admin/v1/users?status&roleId&facilityScope&q&page&pageSize, Bearer JWT
    GW->>GW: JWT valid? does an api_permissions row of the caller's roles allow the call?
    GW->>AS: forward, Bearer kept
    AS->>AS: validate the JWT again (signature, issuer, expiry)
    AS->>KC: read the caller: user, enabled?, roles
    Note over AS: no such user or disabled: 403. Not SUPER_ADMIN: 403.
    AS->>AS: check query params (400 on a bad one)
    AS->>KC: list roles, keep those flagged cce_console_role
    loop each console role (N)
        AS->>KC: members of the role (up to 1000)
    end
    AS->>KC: list users (up to 1000)
    AS->>AS: filter (status, facility scope, role, text), sort newest first, take the page
    loop each user on the page who could need attention
        AS->>KC: read the user's credentials (when was a password set?)
    end
    AS-->>UI: 200 { data: users, pagination }
```

Keycloak is asked for at most 1000 users and 1000 members per role, one call each; a larger realm would show only the first
1000. The credentials are read only for users with an unverified email or an invitation or reset email still inside its
72-hour lifespan; they decide the "needs attention" state (`attention`, see
[api-reference.md](api-reference.md#attention)).

---

## Flow 7 — Roles list (a read)

The Roles screen makes 1 + N calls: `GET /admin/v1/roles` once, then `GET /admin/v1/roles/:id/menus` for each role, to show
that role's menus. No database is read: a role's gateway rules are fetched only by `GET /roles/:id/permissions`.

```mermaid
sequenceDiagram
    participant UI as cce-admin-ui
    participant GW as gateway-service
    participant AS as cce-admin-service
    participant KC as Keycloak

    UI->>GW: GET /admin/v1/roles, Bearer JWT
    GW->>AS: forward, after the same token and api_permissions check as Flow 6
    AS->>KC: read the caller (the identity check of Flow 6)
    AS->>KC: list roles
    AS->>AS: keep roles flagged cce_console_role, sort by name
    AS-->>UI: 200 { data: roles }
    loop each role (N)
        UI->>GW: GET /admin/v1/roles/:id/menus
        GW->>AS: forward
        AS->>KC: read the caller, list roles (find this one)
        AS->>AS: menu keys from the role's cce_menus attribute
        AS-->>UI: 200 { data: { menuKeys } }
    end
```

Each `GET /roles/:id/menus` reads only the caller and the role: the menus are an attribute of the role.
