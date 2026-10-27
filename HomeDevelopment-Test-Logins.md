> **Development/test accounts only.** This file documents fictional accounts created by the WayAlong development seeders. Do **not** add real user passwords, production credentials, `.env` secrets, or private reset/invitation links to Git.
>
> **Current architecture:** One central WayAlong identity and password per person, with independent organization memberships. Organization-specific login URLs select the organization; access is governed by that organization's active status and the user's membership. Facility assignments and roles determine the facilities each user can access. **Facility-specific demo accounts are central identities, not separate facility login systems.**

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

**All Blue Ridge accounts use the same organization login:** http://127.0.0.1:8000/login/blue-ridge-behavioral-health

### Organization-level and existing clinical accounts

| Role | Email | Password |
| --- | --- | --- |
| Organization Owner | `dev.ridge.owner@wayalong.test` | Development default (above), unless changed |
| Clinician — Blue Ridge Treatment Center | `dev.ridge.clinician@wayalong.test` | Development default (above), unless changed |

The Organization Owner can manage both Blue Ridge facilities and access ordinary treatment records within the organization, subject to special record-level restrictions. The existing clinician demo account is used for assigned-client clinical workflow tests.

### Blue Ridge Treatment Center — facility demo accounts

| Facility role | Email | Password |
| --- | --- | --- |
| Facility Owner | `dev.ridge.treatment.owner@wayalong.test` | Development default (above), unless changed |
| Facility Administrator | `dev.ridge.treatment.admin@wayalong.test` | Development default (above), unless changed |

### Northern Virginia Counseling Center — facility demo accounts

| Facility role | Email | Password |
| --- | --- | --- |
| Facility Owner | `dev.ridge.nova.owner@wayalong.test` | Development default (above), unless changed |
| Facility Administrator | `dev.ridge.nova.admin@wayalong.test` | Development default (above), unless changed |

**Facility role behavior:** Facility Owners can administer their own facility and access ordinary treatment information within that facility, subject to applicable confidentiality restrictions. Facility Administrators can manage facility logistics but do **not** receive treatment access solely through the Admin role. These facility-scoped accounts should not automatically access the other Blue Ridge facility.

**Seeder:** `BlueRidgeFacilityAccountsSeeder` creates or verifies these four facility-specific development identities and assignments. Run it in a local/testing environment after installing its seeder package:

```powershell
php artisan db:seed --class=BlueRidgeFacilityAccountsSeeder
```

The seeder is intended to be safe to rerun without duplicating accounts. Existing matching accounts may retain their current passwords, and the seeder does not overwrite conflicting existing user assignments.

**Seeder tests:**

```powershell
php artisan test tests/Feature/Seeders/BlueRidgeFacilityAccountsSeederTest.php
```

**Note:** This document records what the development seeders are configured to create. It cannot confirm whether the accounts currently exist in your local database until you run the seeder or inspect your local records.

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
4. Sign in as the **Blue Ridge Organization Owner**; confirm both Blue Ridge facilities appear, switching between them works, and Valley records are not visible.
5. Sign in as the **Blue Ridge Treatment Center Facility Owner**; verify administration and ordinary treatment access to that facility, but not Northern Virginia Counseling Center.
6. Sign in as the **Blue Ridge Treatment Center Facility Admin**; verify facility administrative access, but no treatment access without a separate clinical role.
7. Repeat the facility Owner/Admin checks using the **Northern Virginia Counseling Center** accounts; confirm the reverse cross-facility restriction.
8. Sign in as the **Blue Ridge Clinician**; confirm assigned client access and restricted client-administration privileges.
9. Test an **inactive user** or **inactive organization**; access should be denied without revealing confidential records.
10. Test an invitation to a second organization using the **same central identity**; membership, not a duplicate login account, should be added.

## Repository safety

- This file is intended for a **private development repository** and contains only known, fictional local test credentials.
- Never reuse the seed password in staging or production.
- Consider keeping the committed version **without even the example password** if the repository is public; store local credentials in a password manager or untracked local note instead.
- If seeded passwords change, update the documentation or remove stale values. Do not commit actual administrator-generated passwords.
