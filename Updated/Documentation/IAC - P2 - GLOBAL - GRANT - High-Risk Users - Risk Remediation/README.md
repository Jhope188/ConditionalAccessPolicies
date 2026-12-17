# IAC - P2 - GLOBAL - GRANT - High-Risk Users - Risk Remediation

**Live state:** Enabled  
**Repository snapshot state:** Report-only  
**Policy ID:** `544cd9ef-5e37-4568-9ad8-b8e151be1814`  
**Created:** 2026-08-17 · **Graph verified:** 2026-12-17  
**License Requirement:** Entra ID P2 (Identity Protection)

---

## Intent

Requires **risk remediation** and the `Modern MFA + TAP` authentication strength for high-risk users in the standard population. Risk remediation follows the user's registered authentication methods; it is not limited to password-based users. The policy also requires every-time re-authentication.

This is the **standard-population** policy. Users in the EAM (External Authentication Method) group are excluded here and handled by a companion policy (`IAC - P2 - GLOBAL - GRANT - EAM - High-Risk Users - Risk Remediation`) that uses built-in MFA instead of an auth strength object.

> 📖 [Require password change for high-risk users - Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-risk-based-user)  
> 📖 [Risk-based Conditional Access policies best practices](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies)

---

## Policy Screenshot

![IAC - P2 - GLOBAL - GRANT - High-Risk Users - Risk Remediation](IAC%20-%20P2%20-%20GLOBAL%20-%20GRANT%20-%20High-Risk%20Users%20-%20Risk%20Remediation.png)

---

## Policy Configuration

| Component | Value |
|-----------|-------|
| **Users** | All users |
| **Excluded Groups** | Break-glass (`5628ad67`), EAM group (`8d0564e5`) |
| **Cloud Apps** | All resources |
| **Conditions** | User risk: **High**, Client apps: all |
| **Grant Controls** | ✅ Auth strength: Modern MFA + TAP **AND** 🔑 Risk remediation |
| **Grant Operator** | AND |
| **Session Controls** | Sign-in frequency: **Every time** |

### Authentication Strength - Modern MFA + TAP

| Method | Notes |
|--------|-------|
| Windows Hello for Business | Phishing-resistant |
| FIDO2 security key | Phishing-resistant |
| Certificate-based (MFA) | Phishing-resistant |
| Temporary Access Pass (multi-use) | Allowed by the current authentication strength |

The current Graph authentication-strength configuration includes `temporaryAccessPassMultiUse`.

### Why AND + Every Time?

- **AND operator**: Both the authentication strength and risk remediation requirements must be satisfied
- **Every time SIF**: Prevents a compromised token from being replayed - the user must fully re-authenticate on every session until risk is dismissed
- **Risk remediation** (`riskRemediation`): The Graph API successor to `passwordChange`; it chooses the remediation flow based on registered authentication methods and is not limited to password-based users

---

## Companion Policy

| Policy | Purpose |
|--------|---------|
| [IAC - P2 - GLOBAL - GRANT - EAM - High-Risk Users - Risk Remediation](../IAC%20-%20P2%20-%20GLOBAL%20-%20GRANT%20-%20EAM%20-%20High-Risk%20Users%20-%20Risk%20Remediation/README.md) | Same intent, targets EAM group only - uses built-in MFA instead of auth strength |

---

## Deployment Notes

- Requires **Entra ID P2** and **Identity Protection** to be enabled
- Ensure password-based users can complete the SSPR flow; validate the remediation flow for each supported authentication method
- The EAM group (`8d0564e5`) **must** be excluded here and covered by the companion policy - auth strength objects cannot be satisfied by external authentication methods
- All guest and external user types are excluded here because Require risk remediation is unsupported for them; the high-risk guest block policy handles that population separately
- Enable in **report-only first** and review Identity Protection sign-in logs before enforcing
- Break-glass accounts must be excluded to prevent lockout during incidents

---

## References

- [Require password change for high-risk users](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-risk-based-user)
- [Risk-based CA policy best practices](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies)
- [Authentication strength overview](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strengths)
- [Self-service password reset](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sspr-howitworks)
