# IAC - P2 - GLOBAL - GRANT - Medium-Risk Users - Risk Remediation

## Overview

| Field | Value |
|-------|-------|
| **Policy Name** | IAC - P2 - GLOBAL - GRANT - Medium-Risk Users - Risk Remediation |
| **Category** | P2 / Identity Protection |
| **License** | Entra ID P2 |
| **Control Type** | GRANT |
| **Priority** | Recommended |
| **Policy ID** | `7475b373-0544-4ee8-8827-cff35009136d` |
| **Live state** | Enabled |
| **Repository snapshot state** | Report-only |

## Intent

Requires authentication strength and risk remediation for users flagged as medium-risk by Entra Identity Protection. Medium user risk typically indicates credential exposure in data breaches or anomalous behaviour patterns. This policy replaces the legacy "Require password change" approach with risk remediation, which supports both password-based and passwordless (FIDO2, Windows Hello for Business) users. Requires Entra ID P2.

## Why Risk Remediation Instead of Password Change

The legacy `Require password change` grant control does not support passwordless users. Users enrolled in FIDO2, Windows Hello for Business, or External Authentication Methods (EAM) such as Duo cannot complete a password change flow and will be permanently blocked. `Require risk remediation` automatically routes users to the correct remediation path based on their registered authentication methods.

> **Note for EAM users (Duo, Okta, Ping):** This policy uses an authentication strength object. EAM providers are not supported in authentication strength objects. If your organisation uses an External Authentication Method, a companion policy scoped to the EAM group using the built-in `Require MFA` control (not an auth strength) is required - see `IAC - P2 - GLOBAL - GRANT - EAM - High-Risk Users - Risk Remediation`.

## Policy Screenshot

![IAC - P2 - GLOBAL - GRANT - Medium-Risk Users - Risk Remediation](IAC%20-%20P2%20-%20GLOBAL%20-%20GRANT%20-%20Medium-Risk%20Users%20-%20Risk%20Remediation.png)

## Policy Configuration

| Component | Value |
|-----------|-------|
| **Users** | All users |
| **Excluded Groups** | Break-glass group (`5628ad67-f9d1-4495-abe3-99dc8f9074f1`) |
| **Excluded identities** | All guest and external user types |
| **Cloud Apps** | All cloud apps |
| **Conditions** | User risk: medium, Client apps: all |
| **Grant Controls** | 🔐 Authentication strength (Modern MFA + TAP) AND 🔑 Require risk remediation |
| **Session Controls** | Sign-in frequency: every time |

The live policy uses `riskRemediation` (not `passwordChange`) and its `Modern MFA + TAP` strength allows `temporaryAccessPassMultiUse`. It excludes only the break-glass group and guest/external identities; the stale extra group exclusion has been removed from the repository snapshot.

> **Coverage gap:** the separate guest block policy covers high user risk only. This remediation policy excludes guests, so guests at medium user risk are not covered by these risk policies.

## MS Learn References

- [Identity Protection risk policies](https://learn.microsoft.com/en-us/entra/id-protection/concept-identity-protection-policies)
- [Require risk remediation (preview)](https://learn.microsoft.com/en-us/entra/id-protection/concept-identity-protection-policies#require-risk-remediation-with-microsoft-managed-remediation-preview)
- [Configure risk policies](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies)
- [Authentication strength combinations](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strengths)
