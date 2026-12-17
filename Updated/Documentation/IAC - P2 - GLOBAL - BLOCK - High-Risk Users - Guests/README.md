# IAC - P2 - GLOBAL - BLOCK - High-Risk Users - Guests

**Live state:** Enabled  
**Repository snapshot state:** Report-only  
**Policy ID:** `ec5b3e10-0e06-4bcc-89fa-f9102af68788`  
**Created:** 2026-12-17 · **Graph verified:** 2026-12-17  
**License requirement:** Entra ID P2 (Identity Protection)

---

## Intent

Blocks guest and external users when their user risk is high. Microsoft does not support Require risk remediation for guest and external users, so this policy provides a separate control for that population.

## Policy Screenshot

The screenshot reflects the live Conditional Access policy details on 2026-12-17. The local JSON snapshot is deliberately set to report-only for safe review.

![IAC - P2 - GLOBAL - BLOCK - High-Risk Users - Guests](IAC%20-%20P2%20-%20GLOBAL%20-%20BLOCK%20-%20High-Risk%20Users%20-%20Guests.png)

## Policy Configuration

| Component | Value |
|-----------|-------|
| **Users** | Guest and external user types |
| **Excluded Groups** | Break-glass (`5628ad67-f9d1-4495-abe3-99dc8f9074f1`) |
| **Cloud Apps** | All resources |
| **Conditions** | User risk: **High**, Client apps: all |
| **Grant Controls** | Block access |

## Coverage Note

This policy covers high-risk guests only. The medium-risk remediation policy excludes guests, so guests at medium user risk are not covered by these risk policies.

## References

- [Require risk remediation limitations - Microsoft Learn](https://learn.microsoft.com/en-us/entra/id-protection/concept-identity-protection-policies#require-risk-remediation-control)
- [Risk-based Conditional Access policies](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies)
