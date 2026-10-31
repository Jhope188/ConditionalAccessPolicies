# IAC - INTUNE - GRANT - MAM - Protection

**State:** Enabled  
**Policy ID:** `a380813c-e529-4ff2-abe6-ad39871347ab`

## Intent

Requires an Intune App Protection Policy (MAM) on mobile and desktop client apps for Android and iOS, across all resources. Ensures corporate data accessed through mobile apps is wrapped in managed, compliant app containers (encryption, PIN, cut/copy/paste restrictions, selective wipe) even on devices that aren't enrolled in MDM.

Excludes WindowsDefenderATP (mobile app check-in/telemetry shouldn't be gated behind an app protection policy) and the Microsoft Authenticator Credential Registration resource — the current, Microsoft-recommended exclusion that prevents an authentication-strength loop when a user is mid-registration of a new passkey in Authenticator (see [IAC - GLOBAL - GRANT - MFA-Passkeys - ADM-Users](../../readme.md#iac---global---grant---mfa-passkeys---adm-users) for the companion CA-policy-side exclusion).

> 📖 [Require approved client app or app protection policy](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-all-users-device-compliance)
> 📖 [Require apps to be managed with Intune App Protection Policy](https://learn.microsoft.com/en-us/entra/identity/conditional-access/app-protection-based-conditional-access)

## Policy Configuration

| Component | Value |
|-----------|-------|
| **Users** | All users (3 exclusions) |
| **Excluded Groups** | Break-glass group, 2 additional exclusion groups (`50cee835-4c94-4494-909c-ae2986a6b4ce`, `64ec2804-55bb-4a3d-9f5d-b1d2da0537b4`) |
| **Cloud Apps** | All resources — exclude: WindowsDefenderATP (`fc780465-2017-40d4-a0c5-307022471b92`), Microsoft Authenticator Credential Registration (`6aa00308-ea33-4caa-90d6-ae905d8cb51b`) |
| **Conditions** | Client apps: Mobile apps and desktop clients, Platforms: Android, iOS |
| **Grant Controls** | 📱 Require app protection policy (compliantApplication) |
| **Session Controls** | — |

## Audit Findings

- ID: a380813c-e529-4ff2-abe6-ad39871347ab
- [INFO]  Policy is enabled (not report-only) — live in production
- [INFO]  Break-glass group excluded ✓
- [INFO]  Excludes Microsoft Authenticator Credential Registration — current Microsoft-recommended workaround for the passkey-registration authentication-strength loop. Does **not** also exclude the legacy 'Azure Credential Configuration Endpoint Service' (`ea890292-c8c8-4433-b5ea-b09d0668e1a6`); since this policy is newly created, that's expected — the legacy exclusion only matters for policies that were already using it.
- [MEDIUM]  Excluded groups do not include the tenant's two standard global-exclusion groups used by nearly every other policy (`b63c3682-06c6-45f0-9692-ee76b604b4f9`, `62d67e66-2bc9-43cd-b00c-6326dae53d18`) — confirm this scoping is intentional for MAM
- [HIGH]  Scoped to "All resources" for all users on Android/iOS with no compliant-device or location condition narrowing the blast radius — if App Protection Policies aren't yet assigned to every targeted user/app combination, this can block mobile access broadly. Highest-impact policy in the current set given full "All resources" + enabled state.

![IAC - INTUNE - GRANT - MAM - Protection](IAC%20-%20INTUNE%20-%20GRANT%20-%20MAM%20-%20Protection.png)

> **TODO:** Add a screenshot of this policy (`IAC - INTUNE - GRANT - MAM - Protection.png`) to this folder — every other documented policy has one and this one is currently missing.
