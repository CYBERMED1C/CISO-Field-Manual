# Phishing-Resistant MFA for Privileged Access

- **Owner** · Identity and Access Management Lead
- **Published** · 2026-12-02
- **Last updated** · 2026-12-02

## Why it matters

Enforcing phishing-resistant MFA on administrator sign-ins reduces the chance that a stolen password or tricked approval leads to control of critical systems.

## Action checklist

- [ ] **Identify every interactive administrative path.** Start with the [identity inventory](workforce-privileged-and-workload-identity-inventory.md). Include cloud and identity administration, privileged access tooling, direct local sign-in, third-party operators, and emergency identities. List which policy governs each path. Give non-interactive service identities their own authentication and credential controls and record their scope separately.
- [ ] **Approve a method profile and enforce it.** Use a supported FIDO2/WebAuthn security key or passkey profile with user verification, or an approved smart-card or certificate-based MFA deployment that provides phishing resistance. Confirm that the provider enforces the method, including for elevated access. Document where policy requires hardware-bound credentials and enroll compliant methods for those roles. [NIST SP 800-63B-4, section 3.2.5](https://pages.nist.gov/800-63-4/sp800-63b/authenticators/)
- [ ] **Pilot before widening the rule.** Start with an approved administrative cohort and have each participant demonstrate successful sign-in. Test the [recovery and emergency access procedures](account-recovery-and-emergency-access.md) before wider enforcement. Check that the next rollout group has a supported device and a verified way to recover access. Assign a go/no-go owner and record the results.
- [ ] **Verify enforcement using approved test accounts.** Run the tests on every in-scope entry path. Confirm logs show the method and the enforced policy result. Review alternate paths such as independently administered applications and local accounts. [Microsoft Entra example of a phishing-resistant method policy](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strengths)

| Test | Expected result |
| --- | --- |
| Supported authenticator with required user verification | Sign-in succeeds and the event records the approved method and policy. |
| Password with a push approval or manually entered code as the only second factor | Administrative sign-in is denied under the phishing-resistant policy. |
| Direct or alternate entry to the same management surface | The approved method is enforced or the direct route is closed. |
| Loss of the only available primary factor | The approved recovery exercise succeeds with verification, an alert, and a decision record. |

- [ ] **Show coverage continually.** Report the number of verified administrative paths out of the total in the inventory, including exceptions and their expiry dates. Retain the method profile, scope, test results, and approval to expand enforcement. Retest when the identity provider, application, privileged role, or fallback changes.

## Real-world precedent

- **Cloudflare, July 2022.** Cloudflare reported that some employees entered credentials during a phishing campaign and that required hardware security keys prevented the attackers from signing in. Test that the approved authenticator is required across management paths even when a password is valid. [Cloudflare incident disclosure](https://blog.cloudflare.com/2022-07-sms-phishing-attacks/)
- **Uber, September 2022.** Uber reported that a contractor accepted a two-factor approval, followed by an unauthorized sign-in and access to internal tools. Test that ordinary push approval cannot satisfy the policy on any privileged sign-in path. [Uber incident update](https://www.uber.com/us/en/newsroom/security-update/)

## Exceptions and compensating controls

- **A legacy console cannot enforce an approved method directly.** Have the service owner and risk approver authorize a time-limited managed access path that enforces phishing-resistant MFA. Limit administrative access to that path, verify direct routes are closed, and set a date for remediation or retirement.
- **An administrator needs a different authenticator.** Arrange a compatible approved method with the identity team and verify it before making changes to normal access. Use the approved emergency process for time-critical work and give any interim assignment an owner, monitoring, and an expiry date.

## References and framework mapping

- [NIST SP 800-63B-4 authenticator requirements and phishing resistance](https://pages.nist.gov/800-63-4/sp800-63b/authenticators/)
- [FIDO Alliance guidance on choosing enterprise authenticators for high assurance](https://fidoalliance.org/white-paper-high-assurance-enterprise-fido-authentication/)
- [NIST CSF 2.0 Core](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258)
- [CIS Controls v8.1 Navigator](https://www.cisecurity.org/controls/cis-controls-navigator)

| Framework | ID | How this guide supports the outcome |
| --- | --- | --- |
| NIST CSF 2.0 | PR.AA-03 | Enforce and verify approved authentication for interactive administrative access. |
| NIST CSF 2.0 | PR.AA-05 | Verify that the privileged access policy applies to the intended entitlements and access paths. |
| NIST SP 800-63B-4 | 3.2.5 | Select cryptographic methods that provide phishing resistance and reject weaker fallback methods in the implementation test. |
| CIS Controls v8.1 | 6.5 | Require and verify MFA across administrative access paths. |
