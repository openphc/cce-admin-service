# API Reference — Admin Service

Base path: `/admin/v1`. Content type: `application/json` on request and response.

This document is the contract of the service: every endpoint, its fields, its rules and its error codes, with the reason
behind each rule. The service serves no Swagger UI or OpenAPI spec
([architecture-overview.md §10.6](architecture-overview.md#106-no-swagger)).

The service has 17 operations over 10 paths: 7 on users, 9 on roles, plus `GET /health`.

Keycloak is the only store of users, roles and menus. The service's database holds only the gateway rules
(`api_permissions`) and the audit log (`admin_audit_log`). See [data-dictionary.md](data-dictionary.md) for their columns, and
[Payload reference](#payload-reference-what-each-field-becomes-in-keycloak) for where each field ends up in Keycloak.

## Contents

- [Who can call what](#who-can-call-what)
- [Response envelope](#response-envelope)
- [Error codes](#error-codes)
- [Menus are in the login token](#menus-are-in-the-login-token)
- [Users](#users)
  - [`GET /admin/v1/users`](#get-adminv1users)
  - [`POST /admin/v1/users`](#post-adminv1users)
  - [How changes to an existing user are applied](#how-changes-to-an-existing-user-are-applied)
  - [`GET /admin/v1/users/:id`](#get-adminv1usersid)
  - [`PUT /admin/v1/users/:id`](#put-adminv1usersid)
  - [`PATCH /admin/v1/users/:id/status`](#patch-adminv1usersidstatus)
  - [`PUT /admin/v1/users/:id/roles`](#put-adminv1usersidroles)
  - [`POST /admin/v1/users/:id/reset-password`](#post-adminv1usersidreset-password)
  - [`attention`](#attention)
  - [Lockout guards](#lockout-guards)
- [Roles](#roles)
  - [`GET /admin/v1/roles` and `GET /admin/v1/roles/:id`](#get-adminv1roles-and-get-adminv1rolesid)
  - [`POST /admin/v1/roles`](#post-adminv1roles)
  - [`PUT /admin/v1/roles/:id`](#put-adminv1rolesid)
  - [`DELETE /admin/v1/roles/:id`](#delete-adminv1rolesid)
  - [`GET /admin/v1/roles/:id/menus`, `PUT /admin/v1/roles/:id/menus`](#get-adminv1rolesidmenus-put-adminv1rolesidmenus)
  - [`GET /admin/v1/roles/:id/permissions`, `PUT /admin/v1/roles/:id/permissions`](#get-adminv1rolesidpermissions-put-adminv1rolesidpermissions)
- [Menu keys](#menu-keys)
- [Payload reference: what each field becomes in Keycloak](#payload-reference-what-each-field-becomes-in-keycloak)
- [Health](#health)
  - [`GET /admin/v1/health`](#get-adminv1health)
- [Operational endpoints](#operational-endpoints)
- [Protocols](#protocols)

## Who can call what

[Back to contents](#contents)

In a deployed environment every request first passes `gateway-service`'s permission check. This service then validates the
JWT again on its own and applies its own role check, so it never relies on the gateway alone (see
[architecture-overview.md §4](architecture-overview.md#4-how-a-request-is-handled)).

| Endpoints | Required | Otherwise |
|---|---|---|
| `/admin/v1/health` | nothing | |
| `/actuator/health` (with `/liveness` and `/readiness`), `/actuator/info`, `/actuator/prometheus`, `/actuator/metrics` | nothing | |
| every other `/admin/v1/**` path (users, and roles with their menus and permissions) | a valid token whose user exists and is enabled in Keycloak, and the `SUPER_ADMIN` role | `401` / `403 FORBIDDEN` |

The role check uses the console roles **Keycloak holds for the caller**, read from Keycloak on every request by the token's
`sub`, not the role claim inside the token. So a deactivation or a role change applies to this service from the caller's next
request. A token whose subject is no Keycloak user, or whose user is disabled, gets `403` before any endpoint runs. If Keycloak
cannot be read, the answer is `502 KEYCLOAK_ERROR`.

The list of roles is read from Keycloak **once per request** and reused by the steps of that request (the caller check, the
role ids in a request body, the user's roles, the menu copy, the response). It is dropped when the request changes a role,
and nothing is kept between requests, so every new request reads Keycloak afresh.

`JWT_ROLES_CLAIM_PATH` (default `realm_access.roles`) says where the roles live in Keycloak: realm roles, or
`resource_access.<client>.roles` for the client roles of one client. Any other value stops the service at startup.

## Response envelope

[Back to contents](#contents)

Success:
```json
{ "data": { }, "pagination": { "page": 0, "pageSize": 20, "total": 0 } }
```
`pagination` appears only on `GET /users`, the one paginated endpoint (default page size 20, max 100).

A `warnings` array may come with a success response when the main operation succeeded but a side effect did not (for
example the invitation email of `POST /users`). It never changes the HTTP status.

Error:
```json
{ "error": { "code": "VALIDATION_ERROR", "message": "..." } }
```

`GET /health` is the exception: it answers a bare `{ "status": ... }`.

## Error codes

[Back to contents](#contents)

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Body, query or path failed validation: a field rule, malformed JSON, a non-UUID `:id`, an unknown `roleId`, or the same permission rule twice |
| 401 | `UNAUTHENTICATED` | Missing, invalid or expired token |
| 403 | `FORBIDDEN` | The caller is not `SUPER_ADMIN` (management endpoints), is disabled in Keycloak, or the token's subject is no Keycloak user |
| 404 | `USER_NOT_FOUND` / `ROLE_NOT_FOUND` / `MENU_NOT_FOUND` | Unknown user id, role id or menu key |
| 404 | `NOT_FOUND` | A path the service does not have, for example the removed `GET /me` and `GET /menus` |
| 405 | `METHOD_NOT_ALLOWED` | The path exists but not with that method (for example `DELETE /users/:id`) |
| 409 | `DUPLICATE_ROLE_NAME` | Keycloak already has a role of that name |
| 409 | `ROLE_NAME_RESERVED` | `api_permissions` already holds rows under that name |
| 409 | `EMAIL_IN_USE` / `USERNAME_IN_USE` | Another user already has that email or username (any letter case) |
| 409 | `ROLE_IN_USE` | Users still hold the role: on delete, or when its permission set would become empty |
| 409 | `SYSTEM_ROLE_IMMUTABLE` | Update, delete or permission change of a system role (`isSystem`, for example `SUPER_ADMIN`) |
| 409 | `SYSTEM_USER_IMMUTABLE` | Profile, status or role change of a system account (`isSystem`) |
| 409 | `CANNOT_DEACTIVATE_SELF` | The caller tries to deactivate their own account |
| 409 | `LAST_SUPER_ADMIN` | The change would leave no active `SUPER_ADMIN` |
| 409 | `USER_NOT_ACTIVE` | Password reset for a deactivated user |
| 409 | `ADMIN_MENU_REQUIRED` / `SUPER_ADMIN_MENU_REQUIRED` / `ADMIN_MENU_SUPER_ADMIN_ONLY` | A role's menu set breaks the menu rules; see [`PUT /roles/:id/menus`](#get-adminv1rolesidmenus-put-adminv1rolesidmenus) |
| 500 | `INTERNAL_ERROR` | Any other unexpected error |
| 502 | `KEYCLOAK_ERROR` | A Keycloak call failed, including reading the signed-in user. Changes already made in Keycloak are reversed where possible; see [architecture-overview.md §6](architecture-overview.md#6-when-a-change-fails-half-way) |

One exception handler (`GlobalExceptionHandler`) maps each domain exception to exactly one code above.

---

## Menus are in the login token

[Back to contents](#contents)

This service has no "me" endpoint. Each console reads what it needs about the signed-in user from the login token:

- the username from `preferred_username`, shown in the header;
- the user's Keycloak id from `sub` (the admin console compares it with a user's id to hide Deactivate on the user's own
  account);
- the menus: the claims `cce_insights_menus` (Insights menus) and `cce_admin_menus` (the admin console's tabs) hold the menu
  keys of all the user's console roles. They come from a copy this service keeps on each user
  ([architecture-overview.md §3.3](architecture-overview.md#33-menus)).

Each console keeps its own fixed list of label, icon, path and order per key, with the same keys as the service (see
[Menu keys](#menu-keys)). So a sidebar
and header still work when this service is down, and the sidebar never disagrees with what the gateway lets the user call. A
role needs no gateway rule of this service to open a console; it needs rules only for the calls behind its tabs.

A role or menu change reaches a user at their next token renewal or sign-in. How long a token lives is a realm setting; both
consoles renew the token when their browser tab regains focus, at most every 30 seconds. Which menus a role holds is set with
`PUT /roles/:id/menus`.

---

## Users

[Back to contents](#contents)

Users are read from and written to Keycloak only; the service keeps no copy of them.

- A user's `id` is their Keycloak user id. Every URL addresses a user by it (`:id`), never by email.
- `isSystem` is the Keycloak user attribute `cce_system` = `"true"`.
- `facilityScope` is the user attribute `facility_scope`.
- `attention` is `INVITE_PENDING`, `INVITE_EXPIRED`, `RESET_PENDING`, `EMAIL_UNVERIFIED` or `null`, worked out from Keycloak
  (see [`attention`](#attention) below).
- A user created directly in Keycloak appears in the list; there is no import step.

The realm must first be prepared with `scripts/setup-realm-attributes.py`. See
[deployment-guide.md](deployment-guide.md#keycloak-realm-setup-once-per-environment).

`/admin/v1/users`

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/` | List, filtered, paginated |
| `POST` | `/` | Create: the Keycloak account, its attribute, its roles and the invitation email, in one call |
| `GET` | `/:id` | Fetch |
| `PUT` | `/:id` | Update profile fields |
| `PATCH` | `/:id/status` | Activate / deactivate |
| `PUT` | `/:id/roles` | Replace the role assignment |
| `POST` | `/:id/reset-password` | Send the invitation / password-reset email again |

Every user response has this shape:

```json
{ "id": "...", "username": "mira.live", "email": "mira@example.org", "firstName": "Mira", "lastName": "Live",
  "status": "ACTIVE", "roles": ["FACILITY_ADMIN"], "facilityScope": "Kigali", "isSystem": false,
  "attention": "INVITE_PENDING", "createdAt": "..." }
```

`status` is `ACTIVE` or `INACTIVE` (Keycloak's `enabled` flag). `roles` holds only the console roles, by name, sorted; Keycloak's
own roles such as `default-roles-cce` are left out. A name or facility scope that is not set is `null`; the console then shows
the username in place of a name.

### `GET /admin/v1/users`

Query parameters, all optional and combined with AND:

| Parameter | Meaning |
|---|---|
| `status` | `ACTIVE` or `INACTIVE`, any letter case |
| `roleId` | Only users who hold this role. A role id that matches no console role gives an empty page |
| `facilityScope` | Exact match, ignoring letter case |
| `q` | Substring of username, email, first or last name, ignoring letter case. `%` and `_` are plain characters |
| `page` | 0-based, default 0 |
| `pageSize` | 1–100, default 20 |

An unknown `status`, a non-UUID `roleId`, a negative `page` or a `pageSize` outside 1–100 is `400 VALIDATION_ERROR`.

The result is sorted newest first (by Keycloak's creation time) and carries `pagination: { page, pageSize, total }`.

How it works: Keycloak cannot combine these filters in one search, so the service reads up to 1000 users in one call, and the
members of each console role (up to 1000 per role) in one call per role. It then filters, sorts and pages in memory. For each
user on the returned page who could need attention, it also reads that user's credentials (see [`attention`](#attention)).
The list therefore covers at most the first 1000 users of the realm.

### `POST /admin/v1/users`

```json
{ "username": "...", "email": "...", "firstName": "...", "lastName": "...",
  "facilityScope": "...", "roleIds": ["..."] }
```

| Field | Rule |
|---|---|
| `username` | Required. 3–100 characters: letters, digits and `. _ @ + -`. Lower-cased by the server |
| `email` | Required. A valid address, at most 255 characters. Lower-cased by the server |
| `firstName`, `lastName` | Optional, at most 100 characters each. Missing or blank means "not set" (`null`) |
| `facilityScope` | Optional free text, at most 255 characters. Missing or blank means not set |
| `roleIds` | Must be present; may be empty (a user with no roles is allowed). Duplicates are collapsed |

Only username and email are required. Keycloak itself needs only a username; the email is required because the invitation, and
every later password reset, is an email. The server lower-cases username and email because Keycloak does the same, so what the
console shows matches what Keycloak holds.

`201` with the created user (shape above).

**Steps, in order.**

1. **Checks; nothing is created yet.** Body validation, then every `roleId` must be a console role (`400 VALIDATION_ERROR`,
   `Unknown roleId`).
2. **Create the Keycloak account.** Keycloak decides duplicates: if it already has that username or email (any letter case),
   the answer is `409 USERNAME_IN_USE` / `EMAIL_IN_USE` and nothing was created.
3. **Set the `facility_scope` attribute** (only when one is given), **then assign the roles.**
4. **Write the user's menu copy** (`cce_insights_menus`, `cce_admin_menus`) from their roles' menus. A failure here is
   only logged; the next re-sync writes it.
5. **Write the audit row** `USER_CREATED`.
6. **Send the invitation email**, then stamp the user attribute `cce_invite_sent_at`.

There is no database transaction around the Keycloak calls; the audit row is the only database write. See
[flow-diagrams.md Flow 2](flow-diagrams.md#flow-2--user-creation).

**Invitation email.** One Keycloak action email covering `VERIFY_EMAIL` and then `UPDATE_PASSWORD`. The link is valid for
72 hours (`KEYCLOAK_INVITE_LIFESPAN_SECONDS`). After it, the user lands on `cce-admin-ui`
(`KEYCLOAK_INVITE_CLIENT_ID` / `KEYCLOAK_INVITE_REDIRECT_URI`).

The email is the last step on purpose: if it went out earlier, a later failure would leave a working "set your password" link
to an account that is then deleted.

If the send fails, the request still succeeds, because the account, attribute and roles are already complete. The answer is
`201` with a warning, and `attention` is `INVITE_EXPIRED` because no invitation is out:
```json
{ "data": { "...": "..." }, "warnings": ["Invitation email could not be sent — use Reset Password to resend"] }
```
The failure is also recorded on the `USER_CREATED` audit row (`"inviteEmailSent": false` in its `after` JSON), and the send time
is not stamped. There is no automatic retry; `POST /users/:id/reset-password` is the recovery path. A realm with no SMTP server
fails every send this way; locally, run `scripts/setup-local-mail.sh`.

After a successful send, a failure to stamp `cce_invite_sent_at` is only logged; the email did go out.

**Failure shapes.**

- **Keycloak refuses the account as a duplicate:** nothing was created; `409 USERNAME_IN_USE` / `EMAIL_IN_USE`.
- **Keycloak fails while creating the account:** `502 KEYCLOAK_ERROR`, no audit row. After an ambiguous failure such as a
  timeout, Keycloak may have created the account anyway. It then shows in the Users list, where an admin can use or remove
  it (see [architecture-overview.md §6](architecture-overview.md#6-when-a-change-fails-half-way)).
- **The account exists, but setting its attribute or assigning its roles fails:** the account is deleted again, a
  `USER_PROVISIONING_FAILED` audit row is written in its own transaction (`entity_type='USER'`,
  `entity_id=<Keycloak account id>`, `after={keycloakId, username, email, reason}`), and the answer is
  `502 KEYCLOAK_ERROR`. If the delete fails too, the stray account remains and the audit row is how an admin finds it.
  A realm that never declared the `facility_scope` attribute (`scripts/setup-realm-attributes.py` not run) fails here whenever
  a facility scope is sent. See [data-dictionary.md §5](data-dictionary.md#5-audit-actions).

No email is sent in either `502` case, so no user gets a link to an account that is not fully usable.

| Status | Cause |
|---|---|
| `400` | `VALIDATION_ERROR`: a missing or invalid field, malformed JSON, or an unknown `roleId` |
| `409` | `USERNAME_IN_USE` / `EMAIL_IN_USE`: Keycloak already has it (any letter case) |
| `502` | `KEYCLOAK_ERROR`: nothing left behind, except the `USER_PROVISIONING_FAILED` audit row when the account had been created |

### How changes to an existing user are applied

The endpoints below change Keycloak only, as an ordered list of steps (`KeycloakChangeSet`), each paired with its reversal. If
a step fails, the steps already applied are reversed (best effort) and the answer is `502 KEYCLOAK_ERROR`. The audit row
is written only after every step has succeeded, so a failed action leaves no audit row. If a reversal fails too, Keycloak may
differ from what was asked, so a `USER_SYNC_FAILED` row is written in its own transaction (see
[data-dictionary.md §5](data-dictionary.md#5-audit-actions)). There is no automatic repair. See
[flow-diagrams.md Flow 3](flow-diagrams.md#flow-3--role-assignment-diff).

### `GET /admin/v1/users/:id`

The user, in the shape above. `404 USER_NOT_FOUND` for an unknown id, `400 VALIDATION_ERROR` for a non-UUID id.

### `PUT /admin/v1/users/:id`

```json
{ "firstName": "...", "lastName": "...", "email": "...", "facilityScope": "..." }
```

Profile fields only. The username is permanent; status and roles have their own endpoints.

| Field | Rule |
|---|---|
| `email` | Required, a valid address, at most 255 characters. Lower-cased |
| `firstName`, `lastName` | Optional, at most 100 characters. Missing, `null` or blank **clears** the name |
| `facilityScope` | Optional, at most 255 characters. Missing, `null` or blank removes the attribute |

To clear a name the service sends Keycloak an empty string, because Keycloak keeps a name that is simply left out of an update.

- **Changing the email:** (a) if another user has it, the answer is `409 EMAIL_IN_USE` and nothing changes (the check reads
  up to 1000 users from Keycloak); (b) the new email is set and marked **unverified**; (c) after the update, a `VERIFY_EMAIL`
  email goes to the new address. If that send fails, the answer is still `200`, with a warning. Nothing breaks for the user
  meanwhile, because the console identifies users by Keycloak id, not email.
- **An unchanged email** leaves Keycloak's verified flag alone and sends nothing.
- The profile and the `facility_scope` attribute are two steps of one change list; if either fails, both are reversed.
- Audits `USER_UPDATED` with before/after of the four fields.

| Status | Cause |
|---|---|
| `400` | `VALIDATION_ERROR` |
| `404` | `USER_NOT_FOUND` |
| `409` | `SYSTEM_USER_IMMUTABLE`: the target is a system account |
| `409` | `EMAIL_IN_USE`: another user has the new email |
| `502` | `KEYCLOAK_ERROR`: any change already made was reversed |

### `PATCH /admin/v1/users/:id/status`

```json
{ "status": "INACTIVE" }
```

`status` is `ACTIVE` or `INACTIVE` (exact upper case; anything else is `400`).

- **Deactivating** disables the Keycloak account **and ends all its sessions**, so a refresh token already issued stops working
  at once. The user's role assignments are kept.
- **Reactivating** re-enables the account and restores access without re-selecting roles.
- Audits `USER_DEACTIVATED` / `USER_REACTIVATED`.
- Asking for the status the user already has changes nothing: `200`, no Keycloak change, no audit row.

**When it takes effect.** This service refuses a deactivated user from their very next request, because it reads Keycloak's
`enabled` flag on every call. An access token already issued stays valid for other services until it expires, because they only
validate the token; ending the sessions stops renewal, not an unexpired access token.

Checks run in this order: the system-account check (even when the status would not change), then the no-change shortcut, then,
when deactivating, the self check and the last-`SUPER_ADMIN` check.

| Status | Cause |
|---|---|
| `400` | `VALIDATION_ERROR`: invalid `status` |
| `404` | `USER_NOT_FOUND` |
| `409` | `SYSTEM_USER_IMMUTABLE`: the target is a system account |
| `409` | `CANNOT_DEACTIVATE_SELF`: the caller cannot deactivate their own account |
| `409` | `LAST_SUPER_ADMIN`: would leave no active `SUPER_ADMIN` |
| `502` | `KEYCLOAK_ERROR`: nothing changed (if ending the sessions fails, the disable is reversed) |

### `PUT /admin/v1/users/:id/roles`

```json
{ "roleIds": ["...", "..."] }
```

Full replacement: the payload is the complete desired set, not a change list. An empty list removes every console role;
`roleIds` itself must be present.

The service compares the set with the console roles Keycloak holds for the user (Keycloak's own roles such as
`default-roles-cce` are never touched) and assigns or removes **only the roles that changed**, in the configured role location
(`JWT_ROLES_CLAIM_PATH`). A user with 5 roles who gains a 6th costs one assign call and no removes. The same set again changes
nothing: `200`, no Keycloak change, no audit row. Audits `USER_ROLES_UPDATED` with the before/after role names. After the
roles are saved, the service rewrites the user's menu copy; a failure there is only logged, and the next re-sync writes it. See
[flow-diagrams.md Flow 3](flow-diagrams.md#flow-3--role-assignment-diff).

| Status | Cause |
|---|---|
| `400` | `VALIDATION_ERROR`: an unknown `roleId` |
| `404` | `USER_NOT_FOUND` |
| `409` | `SYSTEM_USER_IMMUTABLE`: the target is a system account |
| `409` | `LAST_SUPER_ADMIN`: removing `SUPER_ADMIN` from the only active holder |
| `502` | `KEYCLOAK_ERROR`: any change already made was reversed (if that fails, `USER_SYNC_FAILED` is audited) |

### `POST /admin/v1/users/:id/reset-password`

No body. Sends the same `VERIFY_EMAIL` + `UPDATE_PASSWORD` action email that `POST /users` sends (72-hour link). No password
ever passes through this service. Answers `200` with `{ "data": { "sent": true } }`.

After the send, the service stamps the user attribute `cce_reset_sent_at` (a failure to stamp is only logged) and audits
`USER_PASSWORD_RESET`. Both happen only when the email was sent.

One call serves two purposes: **resend** (the invitation expired, was lost or failed) and **reset** (a security concern for a
user who is already set up).

System accounts are allowed here: a reset changes nothing about the account, and it is the recovery path if the bootstrap admin
forgets their password.

| Status | Cause |
|---|---|
| `404` | `USER_NOT_FOUND` |
| `409` | `USER_NOT_ACTIVE`: a deactivated user cannot use the link; reactivate first |
| `502` | `KEYCLOAK_ERROR`: the email is the whole operation here, so a failed send fails the request (unlike creation, where it is a warning) |

`cce-admin-ui` shows a **Resend invite / reset / verification** button in the Users list for every user whose `attention` is
set; for other users it is on their detail page.

### `attention`

`attention` tells the console that a user may need a resend. It is `null` when nothing needs attention, and always `null` for a
disabled user. The service records no logins (Keycloak owns sign-ins), so there is no `lastLoginAt`; `attention` is what the
Users list shows instead. It is worked out from Keycloak:

| Value | Meaning |
|---|---|
| `INVITE_PENDING` | No password yet, and the last invitation/reset email is still inside its lifespan (72 h) |
| `INVITE_EXPIRED` | No password yet, and that email is older (or the invitation could not be sent) |
| `RESET_PENDING` | A reset email was sent within its lifespan and the password is older than that email |
| `EMAIL_UNVERIFIED` | Has a password but the email is still unverified |

The send times are the user attributes `cce_invite_sent_at` and `cce_reset_sent_at`, because Keycloak records nothing when it
sends these emails. Whether a user has a password, and when it was set, comes from that user's Keycloak credentials. The
credentials are read only for users who could need attention (an unverified email, or an invitation or reset email still inside
its lifespan), so a page of verified users costs no extra call. If the credentials read fails, the user is treated as having
no password yet.

### Lockout guards

The first admin is created by hand, so the service refuses actions that would leave no user able to administer the console:

- **System accounts are read-only.** A user with `isSystem = true` (the bootstrap admin) cannot have their profile, status or
  roles changed: `PUT /users/:id`, `PATCH /users/:id/status` (even to the current value) and `PUT /users/:id/roles`
  answer `409 SYSTEM_USER_IMMUTABLE` before any Keycloak change. Password reset is the one exception (see above). Users
  created through the console are never system accounts.
- **No user can deactivate their own account** (`409 CANNOT_DEACTIVATE_SELF`).
- **The last active `SUPER_ADMIN`** cannot be deactivated or lose the role (`409 LAST_SUPER_ADMIN`). The check asks Keycloak
  which users hold `SUPER_ADMIN` and counts those who are enabled.

A system account that was disabled outside the console is restored by re-running `scripts/bootstrap-admin.sh`.

---

## Roles

[Back to contents](#contents)

`/admin/v1/roles`

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/` | List |
| `POST` | `/` | Create |
| `GET` | `/:id` | Fetch |
| `PUT` | `/:id` | Update `displayName` / `description` (`name` is permanent) |
| `DELETE` | `/:id` | Delete, guarded |
| `GET` / `PUT` | `/:id/menus` | Read / replace the role's menu set |
| `GET` / `PUT` | `/:id/permissions` | Read / replace the role's gateway rules |

Roles live in Keycloak; there is no roles table (see [architecture-overview.md §3.2](architecture-overview.md#32-roles)).

- A **console role** is a Keycloak role, in the location `JWT_ROLES_CLAIM_PATH` names (realm roles, or the client roles of one
  client), that carries the attribute `cce_console_role=true`. Keycloak's own roles and roles made by hand have no such flag
  and are not listed, but their names still count as taken.
- The role's `id` is its Keycloak role id.
- `displayName`, `description`, `isSystem`, `createdAt` and `updatedAt` are attributes of the Keycloak role
  (`cce_display_name`, `cce_description`, `cce_system`, `cce_created_at`, `cce_updated_at`). Keycloak's own description field
  is set to the display name so the role reads well in Keycloak's admin console, but it is never read back.
- At every start the service makes sure `SUPER_ADMIN` exists in Keycloak as a console role and a system role.
- Every read asks Keycloak. A Keycloak failure on any role endpoint is `502 KEYCLOAK_ERROR`.
- A non-UUID `:id` on any role path is `400 VALIDATION_ERROR`; an unknown one is `404 ROLE_NOT_FOUND`.

Role response:

```json
{ "data": { "id": "...", "name": "FACILITY_ADMIN", "displayName": "Facility Administrator",
  "description": "...", "isSystem": false, "createdAt": "...", "updatedAt": "...",
  "menuKeys": ["dashboard", "facilities"] } }
```

`menuKeys` (the menus the role holds, in catalog order) is returned by `GET /roles` and `GET /roles/:id` only. The create and
update responses leave it out; read it from `GET /roles/:id` or `GET /roles/:id/menus`.

### `GET /admin/v1/roles` and `GET /admin/v1/roles/:id`

`GET /roles` returns every console role, in the shape above with `menuKeys`, sorted by `name`. It is not paginated: the set is
small. The menus come from the same Keycloak read as the roles, so a client needs no further call per role to show them.
`GET /roles/:id` returns one role, also with `menuKeys`.

### `POST /admin/v1/roles`

```json
{ "name": "FACILITY_ADMIN", "displayName": "Facility Administrator", "description": "..." }
```

| Field | Rule |
|---|---|
| `name` | Required, `UPPER_SNAKE_CASE`, at most 100 characters, **permanent** (there is no rename) |
| `displayName` | Required, at most 150 characters |
| `description` | Optional; blank is stored as `null` |

`UPPER_SNAKE_CASE` here means: upper-case letters and digits, words separated by a **single** underscore, starting with a
letter. `FACILITY_ADMIN` and `L2_SUPPORT` pass; `facility_admin`, `_ADMIN`, `ADMIN_`, `FAC__ADMIN` and `1ADMIN` do not. The name
is also the Keycloak role name and the `permission_name` of the role's gateway rules, which is why it is strict and permanent.

The service creates the role in Keycloak, then audits `ROLE_CREATED`. `201` with the created role. If the audit write fails
after Keycloak accepted the role, the Keycloak role is removed again.

| Status | Cause |
|---|---|
| `400` | `VALIDATION_ERROR`: a field rule failed |
| `409` | `DUPLICATE_ROLE_NAME`: Keycloak has a role of that name (console role or not) |
| `409` | `ROLE_NAME_RESERVED`: `api_permissions` already holds rows under that name. A new role would silently take over those rules, and deleting it would wipe them |
| `502` | `KEYCLOAK_ERROR`: Keycloak could not create the role; nothing was created or audited |

### `PUT /admin/v1/roles/:id`

```json
{ "displayName": "Facility Administrator", "description": "..." }
```

Changes `displayName` (required, at most 150 characters) and `description` (blank is stored as `null`). A `name` field in the
body is ignored, not rejected, so a client can send back the whole role. Audits `ROLE_UPDATED`. `200` with the updated role.
The admin console does not use this endpoint; it is there for API clients.

| Status | Cause |
|---|---|
| `400` | `VALIDATION_ERROR` |
| `404` | `ROLE_NOT_FOUND` |
| `409` | `SYSTEM_ROLE_IMMUTABLE`: a system role cannot be changed |
| `502` | `KEYCLOAK_ERROR`: Keycloak could not be updated; the role stays as it was |

### `DELETE /admin/v1/roles/:id`

`204` with no body. Checks run in order: system role, then in use. Then, in one database transaction: the role's
`api_permissions` rows are deleted, `ROLE_DELETED` is audited, and the Keycloak role is deleted **last**. Deleting the Keycloak
role also removes its menus and every assignment of it. If Keycloak fails, the transaction rolls back, so nothing is deleted.
Only that one Keycloak role is ever deleted.

| Status | Cause |
|---|---|
| `404` | `ROLE_NOT_FOUND` |
| `409` | `SYSTEM_ROLE_IMMUTABLE`: `isSystem` is true (for example `SUPER_ADMIN`) |
| `409` | `ROLE_IN_USE`: one or more users still hold the role (Keycloak is asked which users hold it) |
| `502` | `KEYCLOAK_ERROR`: Keycloak could not delete the role; nothing was deleted |

### `GET /admin/v1/roles/:id/menus`, `PUT /admin/v1/roles/:id/menus`

A role's menus are the attribute `cce_menus` on its Keycloak role, one value per menu key (see
[architecture-overview.md §3.3](architecture-overview.md#33-menus)). Every user who holds the role carries a copy, which goes
into their login token.

`GET` returns the role's menu keys in catalog order; a key that is not in the catalog is left out. It reads the role once.
The admin console shows the labels from its own copy of the list ([Menu keys](#menu-keys)).

```json
{ "data": { "menuKeys": ["dashboard", "facilities"] } }
```

`PUT` replaces the full set:

```json
{ "menuKeys": ["dashboard", "facilities"] }
```

- Full replacement: the payload is the complete desired set; an empty list clears the role's menus. `menuKeys` must be present.
- Duplicate keys are collapsed.
- If **any** key is not in the catalog, the whole request is `404 MENU_NOT_FOUND` and the current set is left untouched.
- Allowed on system roles too, within the rules below.
- Saving the same set again succeeds and still writes an audit row.
- `200` with the saved keys, in catalog order.

The admin console's own tabs are menus too, so three rules apply. All are `409` and are checked before anything is saved or
audited:

| Rule | Code |
|---|---|
| `SUPER_ADMIN` must keep all three admin tabs (Users, Roles, Protocols), so no admin is locked out of the console | `ADMIN_MENU_REQUIRED` |
| `SUPER_ADMIN` must also keep **every other menu**: it is the role that sees everything, and removing a menu would hide it from every `SUPER_ADMIN` | `SUPER_ADMIN_MENU_REQUIRED` |
| The **Users** and **Roles** tabs can be given only to `SUPER_ADMIN`, because every call behind them is `SUPER_ADMIN`-only | `ADMIN_MENU_SUPER_ADMIN_ONLY` |

So `SUPER_ADMIN`'s menu set is fixed to the whole catalog. A request missing an admin tab gets `ADMIN_MENU_REQUIRED` (checked
first); a request missing any other entry gets `SUPER_ADMIN_MENU_REQUIRED`. At every start the service gives `SUPER_ADMIN`
any catalog menu it lacks, so a menu added in a release reaches it automatically. The Protocols tab and the Insights menus can be given to any other role.

**On save** the service:

1. inside one database transaction, writes the `ROLE_MENUS_UPDATED` audit row (before/after menu keys), then the role's
   `cce_menus` attribute. If Keycloak fails, the audit row rolls back and the answer is `502 KEYCLOAK_ERROR`;
2. then lists the users who hold the role and rewrites the menu copy of each one whose menus changed. A failed copy write
   is logged as a warning and does not fail the request; the next re-sync (`MENU_SYNC_INTERVAL`, 5 minutes by default)
   writes it.

| Status | Cause |
|---|---|
| `400` | `VALIDATION_ERROR`: `menuKeys` missing |
| `404` | `ROLE_NOT_FOUND` / `MENU_NOT_FOUND` |
| `409` | `ADMIN_MENU_REQUIRED` / `SUPER_ADMIN_MENU_REQUIRED` / `ADMIN_MENU_SUPER_ADMIN_ONLY` |
| `502` | `KEYCLOAK_ERROR`: the role was not changed, nothing audited |

**When the change shows.** A console draws its menus from the login token, so users see the change at their next token
renewal or sign-in (see [Menus are in the login token](#menus-are-in-the-login-token)).

### `GET /admin/v1/roles/:id/permissions`, `PUT /admin/v1/roles/:id/permissions`

A role's permissions are its gateway rules: rows of `api_permissions` whose `permission_name` is the role name.
`GET` returns them sorted by pattern, then method:

```json
{ "data": { "permissions": [
  { "id": 43, "httpMethod": "GET", "uriPattern": "/v1/insights/compliance/**",
    "description": "Read compliance insights", "category": "COMPLIANCE" }
] } }
```

`PUT` replaces the **complete** set (the body is never a change list):

```json
{ "permissions": [
  { "httpMethod": "GET", "uriPattern": "/v1/insights/compliance/**", "description": "...", "category": "COMPLIANCE" }
] }
```

| Field | Rule |
|---|---|
| `httpMethod` | Required: `GET`, `POST`, `PUT`, `PATCH` or `DELETE` (upper case) |
| `uriPattern` | Required, starts with `/`, no spaces, at most 512 characters |
| `description` | Optional; blank is stored as `null` |
| `category` | Optional, at most 255 characters; blank is stored as `null` |

Checks run in this order, before anything is written: the role exists; it is not a system role; no `(httpMethod, uriPattern)`
pair appears twice; and the set is not empty while users still hold the role.

Then, in one database transaction, rows are compared on `(httpMethod, uriPattern)`. Kept rows keep their `id` and get the new
description and category; removed rows are deleted; new rows are inserted. `ROLE_PERMISSIONS_UPDATED` is audited. Keycloak is
only read, never changed: the rules live only in the table, and the role is joined to them by its name.

The service never calls gateway-service. Each gateway replica re-reads `api_permissions` every `PERMISSIONS_REFRESH_INTERVAL` (5 minutes by default), so a
changed rule reaches every replica within that interval, with no restart
([deployment-guide.md](deployment-guide.md#gateway-reload)).

`200` with `{ "data": { "permissions": [...] } }`, the complete set as saved. See
[flow-diagrams.md Flow 4](flow-diagrams.md#flow-4--permission-replacement).

| Status | Cause |
|---|---|
| `400` | `VALIDATION_ERROR`: a field rule failed, `permissions` missing, or the same `(httpMethod, uriPattern)` twice in one request |
| `404` | `ROLE_NOT_FOUND` |
| `409` | `SYSTEM_ROLE_IMMUTABLE`: a system role's rules cannot be changed (removing `SUPER_ADMIN`'s `/admin/v1/**` rules would lock every admin out) |
| `409` | `ROLE_IN_USE`: an **empty** set while users still hold the role (asked of Keycloak); they would lose all gateway access. An empty set is allowed once no user holds the role |
| `502` | `KEYCLOAK_ERROR`: Keycloak could not be read (the signed-in user, the role, or which users hold it); nothing was saved |

---

## Menu keys

[Back to contents](#contents)

There is no menus endpoint. The list of menus a role can be given is fixed in code, because each menu opens a screen that must
exist in a console's code: it changes with a release, not on a screen. The service keeps it in `MenuCatalog` to check
`PUT /roles/:id/menus` and to work out each user's menu copy. Each console keeps its own copy: the admin
console all 10 (for the tick boxes on a role's Menus tab and the chips on the Roles list), Insights its 7.

| Key | Console | Label | Path |
|---|---|---|---|
| `dashboard` | Insights | Dashboard | `/` |
| `facilities` | Insights | Facilities | `/facilities` |
| `compliance` | Insights | Compliance | `/compliance` |
| `deviations` | Insights | Deviations | `/deviations` |
| `patients` | Insights | Patients | `/compliance/patients` |
| `events` | Insights | Events | `/events` |
| `ingestion` | Insights | Ingestion | `/ingestion` |
| `admin-users` | Admin console | Users | `/users` |
| `admin-roles` | Admin console | Roles | `/roles` |
| `admin-protocols` | Admin console | Protocols | `/protocols` |

Any key not in this table is `404 MENU_NOT_FOUND` in `PUT /roles/:id/menus`. **Adding or renaming a menu** changes
`MenuCatalog` and each console's copy in the same release; a key missing from the admin console gets no tick box, and a key
missing from the service cannot be saved.

---

## Payload reference: what each field becomes in Keycloak

[Back to contents](#contents)

Every field this service accepts, in one place. Each field goes to its own endpoint (shown in the table); they are combined
here only to show the values.

```json
{
  "username": "mira.live",
  "email": "mira@example.org",
  "firstName": "Mira",
  "lastName": "Live",
  "facilityScope": "Kigali",
  "roleIds": ["5f0c2d1e-8a41-4a53-9b0e-1c7d3f2a6e90"],
  "status": "INACTIVE",

  "name": "FACILITY_ADMIN",
  "displayName": "Facility administrator",
  "description": "Manages one facility's staff and data.",
  "menuKeys": ["dashboard", "admin-protocols"],
  "permissions": [
    { "httpMethod": "GET", "uriPattern": "/v1/protocol/protocol-definitions", "description": "List protocols", "category": "Protocols" }
  ]
}
```

| Field | Allowed values | Sent to | Where it lives | What it means |
|---|---|---|---|---|
| `username` | Required. 3 to 100 characters: letters, digits and `. _ @ + -`. Example `mira.live` | `POST /users` | Keycloak user, field `username` | Sign-in name. Permanent. Lower-cased |
| `email` | Required. A valid address, at most 255 | `POST` / `PUT /users` | Keycloak user, field `email` | Where the invitation goes. A changed email is marked unverified and a verification mail is sent |
| `firstName`, `lastName` | Optional. Free text, at most 100. Blank or missing clears it | `POST` / `PUT /users` | Keycloak user, fields `firstName`, `lastName` | Display name |
| `facilityScope` | Optional. Free text, at most 255, for example `Kigali`. Blank removes it | `POST` / `PUT /users` | Keycloak user attribute `facility_scope` | Facility or area the user works in. Carried in the token as the claim `facility_scope`, a list of one value (`["Kigali"]`) |
| `roleIds` | Required. A list of Keycloak role ids of existing console roles. `[]` means no roles | `POST /users`, `PUT /users/:id/roles` | The user's Keycloak role mappings (realm roles by default; see `JWT_ROLES_CLAIM_PATH`) | The console roles the user holds. Only the difference is applied |
| `status` | `ACTIVE` or `INACTIVE` (exact upper case) | `PATCH /users/:id/status` | Keycloak user, field `enabled` | `ACTIVE` is `enabled: true`. `INACTIVE` is `enabled: false` and ends the user's sessions |
| `name` | Required. `UPPER_SNAKE_CASE`, starting with a letter, at most 100. Examples `FACILITY_ADMIN`, `PROTOCOL_VIEWER` | `POST /roles` | Keycloak role, field `name` | The role's identity. Permanent. Also the `permission_name` of its gateway rules |
| `displayName` | Required. Free text, at most 150 | `POST` / `PUT /roles` | Keycloak role attribute `cce_display_name` (also copied to the role's `description`) | What the consoles show |
| `description` | Optional. Free text | `POST` / `PUT /roles` | Keycloak role attribute `cce_description` | Longer text for the role |
| `menuKeys` | Any of the 10 keys in [Menu keys](#menu-keys): `dashboard`, `facilities`, `compliance`, `deviations`, `patients`, `events`, `ingestion` (Insights), `admin-users`, `admin-roles`, `admin-protocols` (admin console). `[]` clears them | `PUT /roles/:id/menus` | Keycloak role attribute `cce_menus`, copied onto each holder as `cce_insights_menus` / `cce_admin_menus` | The menus users with this role see. They reach the token in the claims `cce_insights_menus` and `cce_admin_menus` |
| `permissions[]` | A list of rules, `[]` for none. See the four fields below | `PUT /roles/:id/permissions` | **Database**, table `api_permissions`, not Keycloak | The API calls this role may make |
| `permissions[].httpMethod` | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` | same | `http_method` | The method the rule allows |
| `permissions[].uriPattern` | Required. Starts with `/`, no spaces, at most 512. `*` matches one path segment, `**` matches several. Example `/v1/protocol/protocol-definitions/*` | same | `uri_pattern` | The path the rule allows |
| `permissions[].description` | Optional. Free text | same | `description` | Note for admins |
| `permissions[].category` | Optional. Free text, at most 255, for example `Protocols` | same | `resource_category` | The group shown in the Permissions tab |

Set by the service, not sent by the caller:

| Where | Attribute | Meaning |
|---|---|---|
| Keycloak role | `cce_console_role` = `"true"` | Marks a role the console manages. Roles without it are not listed |
| Keycloak role | `cce_system` = `"true"` / `"false"` | A system role cannot be changed or deleted |
| Keycloak role | `cce_created_at`, `cce_updated_at` (a timestamp, for example `2026-12-04T09:00:00+00:00`) | When the role was made and last edited |
| Keycloak user | `cce_system` = `"true"` | A system account is read-only in the console |
| Keycloak user | `cce_invite_sent_at`, `cce_reset_sent_at` (a timestamp, for example `2026-12-04T09:30:00Z`) | When the last invitation or reset email went out. Keycloak does not record it, and the Users list uses it for [`attention`](#attention) |
| Keycloak role | `cce_menus` (one value per menu key) | The role's menus, set by `PUT /roles/:id/menus` |
| Keycloak user | `cce_insights_menus`, `cce_admin_menus` (one value per menu key) | The copy of the user's menus that goes into the token. Written only by this service |

**What the UI receives.** After sign-in, a user whose role `FACILITY_ADMIN` holds the menus `dashboard`, `facilities` and
`admin-protocols` gets these tokens. Only the relevant claims are shown, with roles in the default location
`realm_access.roles`. Each console's token carries only its own menus claim.

The Insights UI's token (client `cce-insights-ui`):

```json
{
  "sub": "0b7e1c9a-3d52-4f6e-8a14-2c9d5e7f1b30",
  "preferred_username": "mira.live",
  "facility_scope": ["Kigali"],
  "realm_access": { "roles": ["FACILITY_ADMIN"] },
  "cce_insights_menus": ["dashboard", "facilities"]
}
```

The admin console's token (client `cce-admin-ui`):

```json
{
  "sub": "0b7e1c9a-3d52-4f6e-8a14-2c9d5e7f1b30",
  "preferred_username": "mira.live",
  "facility_scope": ["Kigali"],
  "realm_access": { "roles": ["FACILITY_ADMIN"] },
  "cce_admin_menus": ["admin-protocols"]
}
```

| Claim | Used by | Meaning |
|---|---|---|
| `cce_insights_menus` | Insights UI (only in its token) | Its sidebar. Each value is a menu key, which the UI looks up in its own list of label, icon and path. Keycloak does not keep the order of the values; the UI orders them by its own list |
| `cce_admin_menus` | Admin console (only in its token) | Its tabs, the same way |
| `realm_access.roles` | Gateway | The roles it matches against `api_permissions` |
| `facility_scope` | Services | The user's `facility_scope` attribute, as a list (the realm's mapper is multi-valued) |

Where each claim comes from: `cce_insights_menus` is a mapper on the `cce-insights-ui` client and `cce_admin_menus` a mapper
on the `cce-admin-ui` client (each in that client's dedicated scope), so a console's token never carries the other
console's menus. `facility_scope` comes from the shared `cce-profile` scope, which both clients have. In the Insights UI, a
token with no `cce_insights_menus` value shows a "no access" screen.

---

## Health

[Back to contents](#contents)

### `GET /admin/v1/health`

No token needed.

```json
{ "status": "UP" }
```

Always `200`. The body is `UP` when a database connection is valid within 2 seconds, otherwise `DEGRADED`. A database outage
never makes `/health` itself fail, so a load balancer can still read it. It does not check Keycloak.

---

## Operational endpoints

[Back to contents](#contents)

Outside the base path and open without a token, like the other CCE services.

| Path | Purpose |
|---|---|
| `/actuator/health` | Overall health, including the database (`503` while it is unreachable) |
| `/actuator/health/liveness`, `/actuator/health/readiness` | Liveness and readiness probes |
| `/actuator/info` | Build info |
| `/actuator/metrics` | Micrometer metrics |
| `/actuator/prometheus` | Prometheus scrape |

Health detail is shown only when authorized. Unlike [`GET /admin/v1/health`](#get-adminv1health), which always answers
`200`, `/actuator/health` fails when the database does. Metrics are in
[Architecture §11](architecture-overview.md#11-observability).

---

## Protocols

[Back to contents](#contents)

**This service has no protocol endpoints.** `cce-admin-ui`'s Protocols tab calls `cce-protocol-service`'s own API **through the
gateway**, with the user's token:

| Method | Path (through the gateway) | Used for |
|---|---|---|
| `GET` | `/v1/protocol/protocol-definitions` | List, paged (`page`, `size`, `sort`) |
| `GET` | `/v1/protocol/protocol-definitions/{id}` | One definition |
| `POST` | `/v1/protocol/protocol-definitions` | Upload; body `{ "planDefinitionJson": "<the resource as a string>" }` |
| `POST` | `/v1/protocol/protocol-definitions/{id}/retire` | Retire |

Not offered: delete, rebuild-index, action definitions. Full request and response details are in
[cce-protocol-service's API reference](../../cce-protocol-service/docs/api-reference.md).

A role can use them only if it has the **Protocols** menu **and** gateway rules allowing the calls. `SUPER_ADMIN` gets the menu
at startup and the rules from the seed migration V2 (`GET` and `POST /v1/protocol/protocol-definitions/**`). For any other
role, a `SUPER_ADMIN` gives it the Protocols menu and adds two rules on the role's Permissions tab:
`GET` and `POST /v1/protocol/protocol-definitions/**`. See
[architecture-overview.md §7](architecture-overview.md#7-protocol-management) and
[deployment-guide.md](deployment-guide.md#protocol-management).

**What comes back** (the UI decides by HTTP status first):

| Call | Success | Failure |
|---|---|---|
| list | `200`, a Spring `Page`: `content[]`, `totalElements`, `totalPages`, `number`, `size`, `first`, `last` | — |
| detail | `200`, `{ id, url, version, canonical, status, loadedAt, definition }` (`status` `ACTIVE` / `RETIRED`) | `404` unknown id |
| upload | `201`, the new definition (`ACTIVE`) | `400` the same `(url, version)` exists, message `Protocol definition already exists for url=…, version=…` (**400, not 409**); `400` blank body; `422` not FHIR JSON or failed protocol validation |
| retire | `200`, the definition now `RETIRED` | `409` already retired; `404` unknown id |

Errors from the protocol service look like `{ status, error, message, timestamp }`. Some answers come from the **gateway**
instead, with a different body:

- **`403`** `{ error, message: "Access denied: Insufficient permissions", status }` when the role has no matching rule.
- An **empty `403`** when the browser's `Origin` is not in the gateway's `ALLOWED_ORIGINS` (refused by CORS before any
  permission check; see [deployment-guide.md](deployment-guide.md#protocol-management)).
- A **`5xx`** when the protocol service is down.

So the UI treats any `5xx` or network failure as "protocol service unavailable".

Retiring sets the status to `RETIRED` **and deletes the protocol's trigger-index entries**, so it stops matching new events;
existing enrollments are untouched. A retired protocol stays retired.

The protocol service does not record who uploaded or retired a protocol.
