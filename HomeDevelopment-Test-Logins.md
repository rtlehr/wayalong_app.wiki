> **Development/test accounts only.** This file documents fictional accounts created by the WayAlong development seeders. Do **not** add real user passwords, production credentials, `.env` secrets, or private reset/invitation links to Git.
>
> **Current architecture:** One central WayAlong identity and password per person, with independent organization memberships. Organization-specific login URLs select the organization; access is governed by that organization's active status and the user's membership.

## Local application

Base URL: `http://127.0.0.1:8000`

**Default password for newly seeded development accounts:**

```text
WayAlong-Local-Only-2026!
```

The default can be overridden using `WAYALONG_SEED_PASSWORD` in the local `.env`. Existing accounts may retain a previously set password when seeders are re-run. **The default password is not guaranteed to work for every existing account.**

## WayAlong platform administration

Login: http://127.0.0.1:8000/login

| Role | Email | Password |
| --- | --- | --- |
| Platform Administrator | `dev.platform.admin@wayalong.test` | Development default (above), unless changed |

Platform administrators manage organizations across WayAlong. They do not need membership in a customer organization. Organization Management: http://127.0.0.1:8000/platform/organizations

## Valley Youth Services

Login: http://127.0.0.1:8000/login/valley-youth-services

| Role / test scenario | Email | Password |
| --- | --- | --- |
| Organization Owner | `dev.valley.owner@wayalong.test` | Development default (above), unless changed |
| Organization Administrator | `dev.valley.admin@wayalong.test` | Development default (above), unless changed |
| Clinician | `dev.valley.clinician@wayalong.test` | Development default (above), unless changed |
| Staff | `dev.valley.staff@wayalong.test` | Development default (above), unless changed |
| Inactive user | `dev.valley.inactive@wayalong.test` | Development default (above), unless changed; access is intentionally restricted |

## Blue Ridge Behavioral Health

Login: http://127.0.0.1:8000/login/blue-ridge-behavioral-health

| Role | Email | Password |
| --- | --- | --- |
| Organization Owner | `dev.ridge.owner@wayalong.test` | Development default (above), unless changed |
| Clinician | `dev.ridge.clinician@wayalong.test` | Development default (above), unless changed |

## Community Recovery Network

Login: http://127.0.0.1:8000/login/community-recovery-network

| Role | Email | Password |
| --- | --- | --- |
| Organization Owner | `dev.community.owner@wayalong.test` | Development default (above), unless changed |

**Scenario note:** Community Recovery Network was seeded as **inactive** to test organization access restrictions. A platform administrator may activate it in Organization Management for testing and deactivate it afterward. Its current status depends on changes made in the development database.

## Legacy account (if present)

| Description | Email | Password |
| --- | --- | --- |
| Older development owner | `dev.owner@wayalong.test` | Existing password unknown; older seeding may have preserved it |

This older account may remain from earlier versions of the development data. Prefer the organization-specific accounts listed above when testing the current architecture.

## Quick test sequence

1. Sign in as the **Platform Administrator** and review Organization Management.
2. Sign out and sign in as the **Valley Owner**; check Valley-only user, facility, and staff records.
3. Sign out and sign in as the **Valley Clinician**; check restricted administration access.
4. Sign out and sign in as the **Blue Ridge Owner**; confirm Valley's records are not visible.
5. Test an **inactive user** or **inactive organization**; access should be denied without revealing confidential records.
6. Test an invitation to a second organization using the **same central identity**; membership, not a duplicate login account, should be added.

## Repository safety

- This file is intended for a **private development repository** and contains only known, fictional local test credentials.
- Never reuse the seed password in staging or production.
- Consider keeping the committed version **without even the example password** if the repository is public; store local credentials in a password manager or untracked local note instead.
- If seeded passwords change, update the documentation or remove stale values. Do not commit actual administrator-generated passwords.
