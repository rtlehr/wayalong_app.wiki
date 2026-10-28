> **Development/test accounts only.** This file documents fictional accounts created by the WayAlong development seeders. Do **not** add real user passwords, production credentials, `.env` secrets, or private reset/invitation links to Git.
>
> **Current architecture:** One central WayAlong identity and password per person, with independent organization memberships. Organization-specific login URLs select the organization; access is governed by that organization's active status and the user's membership. Facility assignments and roles determine the facilities each user can access. **Facility-specific demo accounts are central identities, not separate facility login systems.**
>
> **Development display-name convention:** Seeded accounts use a business/facility identifier as the first-name portion and the primary test role as the last-name portion—for example, `BlueRidgeTreatment Owner`. These names are for **test account identification only**; effective authorization always comes from the current organization membership, facility assignments, roles, and applicable permissions, **not** from the displayed name. Changing a display name does not change a user's role.

## Local application

Base URL: `http://127.0.0.1:8000`

**Default password for newly seeded development accounts:**

```text
WayAlong-Local-Only-2026!
```

The default can be overridden using `WAYALONG_SEED_PASSWORD` in the local `.env`. Existing accounts may retain a previously set password when seeders are re-run. **The default password is not guaranteed to work for every existing account.**

## WayAlong platform administration

Login: http://127.0.0.1:8000/login

| Role | Display name | Email | Password |
| --- | --- | --- | --- |
| Platform Administrator | WayAlong PlatformAdmin | `dev.platform.admin@wayalong.test` | Development default (above), unless changed |

Platform administrators manage organizations across WayAlong. They do not need membership in a customer organization. Organization Management: http://127.0.0.1:8000/platform/organizations

## Valley Youth Services

Login: http://127.0.0.1:8000/login/valley-youth-services

| Role / test scenario | Display name | Email | Password |
| --- | --- | --- | --- |
| Organization Owner | ValleyYouthServices Owner | `dev.valley.owner@wayalong.test` | Development default (above), unless changed |
| Organization Administrator | ValleyYouthServices Admin | `dev.valley.admin@wayalong.test` | Development default (above), unless changed |
| Clinician | ValleyYouthServices Clinician | `dev.valley.clinician@wayalong.test` | Development default (above), unless changed |
| Staff | ValleyYouthServices Staff | `dev.valley.staff@wayalong.test` | Development default (above), unless changed |
| Inactive user | ValleyYouthServices InactiveStaff | `dev.valley.inactive@wayalong.test` | Development default (above), unless changed; access is intentionally restricted |

## Blue Ridge Behavioral Health

**All Blue Ridge accounts use the same organization login:** http://127.0.0.1:8000/login/blue-ridge-behavioral-health

### Organization-level and existing clinical accounts

| Role | Display name | Email | Password |
| --- | --- | --- | --- |
| Organization Owner | BlueRidge Owner | `dev.ridge.owner@wayalong.test` | Development default (above), unless changed |
| Clinician — Blue Ridge Treatment Center | BlueRidgeTreatment Clinician | `dev.ridge.clinician@wayalong.test` | Development default (above), unless changed |

The Organization Owner can manage both Blue Ridge facilities and access ordinary treatment records within the organization, subject to special record-level restrictions. The existing clinician demo account is used for assigned-client clinical workflow tests.

### Blue Ridge Treatment Center — facility demo accounts

| Facility role | Display name | Email | Password |
| --- | --- | --- | --- |
| Facility Owner | BlueRidgeTreatment Owner | `dev.ridge.treatment.owner@wayalong.test` | Development default (above), unless changed |
| Facility Administrator | BlueRidgeTreatment Admin | `dev.ridge.treatment.admin@wayalong.test` | Development default (above), unless changed |

### Northern Virginia Counseling Center — facility demo accounts

| Facility role | Display name | Email | Password |
| --- | --- | --- | --- |
| Facility Owner | NorthernVirginiaCounseling Owner | `dev.ridge.nova.owner@wayalong.test` | Development default (above), unless changed |
| Facility Administrator | NorthernVirginiaCounseling Admin | `dev.ridge.nova.admin@wayalong.test` | Development default (above), unless changed |

**Facility role behavior:** Facility Owners can administer their own facility and access ordinary treatment information within that facility, subject to applicable confidentiality restrictions. Facility Administrators can manage facility logistics but do **not** receive treatment access solely through the Admin role. These facility-scoped accounts should not automatically access the other Blue Ridge facility. Facility Admins cannot appoint Facility Owners; appropriately authorized Owners can do so within their scope. Ordinary Staff cannot manage staff roles or permissions.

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

## Additional permanent demo staff (Priority 3)

These six fictional staff identities are defined in `app/Support/AdditionalDemoStaffFixtures.php` and created by `AdditionalDemoStaffSeeder`. They are intended for repeatable staff-lifecycle, role, and facility-assignment testing. All have **active organization memberships**. Their real access is determined by memberships, assignments, and effective permissions—not their display names.

| Organization | Display name | Email | Organization role | Initial facility assignment | Facility role |
| --- | --- | --- | --- | --- | --- |
| Blue Ridge Behavioral Health | Casey Morgan (Demo Clinician) | `dev.ridge.demo.casey@wayalong.test` | Clinician | Blue Ridge Treatment Center (`BR-TREAT`) | Clinician |
| Blue Ridge Behavioral Health | Jamie Carter (Demo Staff) | `dev.ridge.demo.jamie@wayalong.test` | Staff | Northern Virginia Counseling Center (`NOVA`) | Staff |
| Valley Youth Services | Taylor Reed (Demo Clinician) | `dev.valley.demo.taylor@wayalong.test` | Clinician | Winchester Residential (`WIN-RES`) | Clinician |
| Valley Youth Services | Alex Parker (Demo Staff) | `dev.valley.demo.alex@wayalong.test` | Staff | Shenandoah Outpatient (`SHEN-OUT`) | Staff |
| Blue Ridge Behavioral Health | Jordan Ellis (Demo Unassigned) | `dev.ridge.demo.jordan@wayalong.test` | Staff | **None** | — |
| Valley Youth Services | Riley Brooks (Demo Unassigned) | `dev.valley.demo.riley@wayalong.test` | Staff | **None** | — |

**Logins:** Blue Ridge users: http://127.0.0.1:8000/login/blue-ridge-behavioral-health ; Valley Youth users: http://127.0.0.1:8000/login/valley-youth-services . Newly created identities use the development default password described above unless `WAYALONG_SEED_PASSWORD` is configured. Existing identities keep their passwords.

**Install/create the fixture accounts (local/testing only):**

```powershell
php artisan db:seed --class=AdditionalDemoStaffSeeder
```

This seeder creates missing demo identities and adds their configured organization memberships and facility assignments. It does not overwrite existing identity passwords. Re-running it is intended to avoid duplicate accounts. It requires the target organizations and facilities to exist.

**Restore the six staff members to their intended test assignments:**

```powershell
php artisan wayalong:dev-reset-staff
php artisan wayalong:dev-reset-staff --apply
```

The first command previews the reset; `--apply` performs it. The development reset command includes these six permanent fixtures along with the original demo accounts. For these six accounts, it restores the configured organization role and exact intended facility assignments; temporary facility assignments on **Jordan** or **Riley** are removed, leaving them unassigned. It does not delete identities or reset passwords, and preserves unrelated organization memberships. Individual permission Allow/Deny overrides are **not** reset.

**Automated tests:**

```powershell
php artisan test tests/Feature/Authorization/AdditionalDemoStaffSeederTest.php
php artisan test tests/Feature/Authorization/DevelopmentStaffResetCommandTest.php
```

**Useful manual scenarios:** Move Jordan or Riley temporarily into a facility, modify a fixture staff role, deactivate/reactivate a membership, and verify permitted/denied management actions. Use the reset command afterward to return the six fixture accounts to their intended baseline. Session revocation and lifecycle behavior should be verified independently.

**Note:** These are configured fixture definitions, not confirmation that they currently exist in the local database. Run the seeder and inspect the roster to verify.

## Apply development display-name updates

After installing the development display-name seeder, use this command to update the **names of existing demo accounts** without intentionally changing their emails, passwords, organization memberships, facility assignments, or permissions:

```powershell
php artisan db:seed --class=DevelopmentAccountNamesSeeder
```

This is a display-name update, **not** a role reassignment. It is intended for local/test data, not real user accounts. The original development seeders were also updated to use these display names for future seeded accounts.

**Display-name seeder test:**

```powershell
php artisan test tests/Feature/Seeders/DevelopmentAccountNamesSeederTest.php
```

If you change a demo account's role during manual testing, the display name may no longer describe its actual permissions. Check the account's organization membership and facility roles for authoritative access information. Re-run the naming seeder only when you want to restore these predefined development labels.

## Community Recovery Network

Login: http://127.0.0.1:8000/login/community-recovery-network

| Role | Display name | Email | Password |
| --- | --- | --- | --- |
| Organization Owner | CommunityRecoveryNetwork Owner | `dev.community.owner@wayalong.test` | Development default (above), unless changed |

**Scenario note:** Community Recovery Network was seeded as **inactive** to test organization access restrictions. A platform administrator may activate it in Organization Management for testing and deactivate it afterward. Its current status depends on changes made in the development database.

## Legacy account (if present)

| Description | Display name | Email | Password |
| --- | --- | --- | --- |
| Older development owner | Not standardized by the display-name update | `dev.owner@wayalong.test` | Existing password unknown; older seeding may have preserved it |

This older account may remain from earlier versions of the development data. Prefer the organization-specific accounts listed above when testing the current architecture.

## Quick test sequence

1. Sign in as **WayAlong PlatformAdmin** and review Organization Management.
2. Sign out and sign in as **ValleyYouthServices Owner**; check Valley-only user, facility, and staff records.
3. Sign out and sign in as **ValleyYouthServices Clinician**; check restricted administration access.
4. Sign in as **BlueRidge Owner**; confirm both Blue Ridge facilities appear, switching between them works, and Valley records are not visible.
5. Sign in as **BlueRidgeTreatment Owner**; verify administration and ordinary treatment access to that facility, but not Northern Virginia Counseling Center.
6. Sign in as **BlueRidgeTreatment Admin**; verify facility administrative access, but no treatment access without a separate clinical role; confirm assigning Facility Owner status is blocked.
7. Repeat the facility Owner/Admin checks using **NorthernVirginiaCounseling Owner** and **NorthernVirginiaCounseling Admin**; confirm the reverse cross-facility restriction.
8. Sign in as **BlueRidgeTreatment Clinician**; confirm assigned client access and restricted client-administration privileges.
9. Sign in as **ValleyYouthServices Staff** and verify ordinary Staff cannot add/remove staff or modify roles and permissions.
10. Test an **inactive user** or **inactive organization**; access should be denied without revealing confidential records.
11. Test an invitation to a second organization using the **same central identity**; membership, not a duplicate login account, should be added.

## Repository safety

- This file is intended for a **private development repository** and contains only known, fictional local test credentials.
- Never reuse the seed password in staging or production.
- Consider keeping the committed version **without even the example password** if the repository is public; store local credentials in a password manager or untracked local note instead.
- If seeded passwords change, update the documentation or remove stale values. Do not commit actual administrator-generated passwords.