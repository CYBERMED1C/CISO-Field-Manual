# Account Recovery and Emergency Administrative Access

- **Owner** · Identity and Access Management Lead
- **Published** · 2026-12-02
- **Last updated** · 2026-12-02

## Why it matters

A verified recovery process and a tested emergency path protect critical access when an administrator loses a factor or the usual sign-in service becomes unavailable.

## Action checklist

- [ ] **Define two response paths.** Use the [identity inventory](workforce-privileged-and-workload-identity-inventory.md) to identify administrators and critical management services. Write one procedure for securely restoring an individual's access and another for regaining administrative control during an outage or lockout. Name the approving roles and escalation channel in the [incident command plan](../05-incident-response-recovery/incident-command-and-escalation.md).
- [ ] **Protect factor recovery.** Verify the requester through an established proofing route matched to the role's assurance requirements. Route administrator requests to an authorized approver independent of the requester and record approval before issuing a replacement authenticator. Notify the account holder through a previously established channel and route suspicious requests to incident response. Review affected sessions and revoke lost or suspected compromised authenticators under the approved procedure. [NIST SP 800-63B-4 authenticator event management](https://pages.nist.gov/800-63-4/sp800-63b/events/)
- [ ] **Build and protect emergency administration.** Use dedicated emergency identities where the platform supports them. Verify what happens when normal federation, devices, credential storage, or paging are unavailable. Protect the emergency path with a phishing-resistant method and make the authenticators available to authorized backup custodians through an independent route. Restrict use to approved incidents and drills, then record who can activate it, the intended actions, and the review time. Follow the platform's emergency account guidance for its supported design. [Microsoft Entra emergency access guidance](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)

| Exercise | Record a pass when |
| --- | --- |
| An administrator loses every registered factor | The requester is verified, an independent role authorizes the replacement, the account holder is notified, and the old factors are handled under the recovery procedure. |
| The external federation used for ordinary sign-in is unavailable | An authorized emergency operator can reach the required administration surface through the approved independent path, with a sign-in alert delivered to the response team. |
| The platform's administration service is unavailable | The service owner activates the documented continuity plan and uses the approved supplier support route to check restoration options. |

- [ ] **Review every activation.** Capture the approval, start and end times, administrative actions, and relevant platform logs. Send emergency sign-in and credential-change alerts to a monitored channel available during the expected outage. Close the session and review whether affected credentials need replacement after use.
- [ ] **Test and retain evidence.** Run the exercises against approved accounts and record which independent controls worked. Start with a quarterly drill and repeat after changes to federation, devices, custodians, or sign-in policies. Retain the authorization record, sanitized test results, alert receipt, and corrective actions. Confirm the supplier escalation route is reachable even when the standard console is down.

## Real-world precedent

- **Okta customer incidents, 2023.** Okta reported attempts to obtain MFA resets for highly privileged accounts by impersonating users to service desks. Its advisory describes compromised administrator accounts being used to change access. Test that an urgent incoming request triggers verification and independent approval. [Okta Security advisory](https://sec.okta.com/articles/2023/08/cross-tenant-impersonation-prevention-and-detection/)
- **Google authentication outage, December 2020.** Google reported that credential issuance and account lookups failed for about 47 minutes, affecting authenticated access across Google Cloud and Workspace. Exercise the failure of the usual sign-in path and plan how to operate during a provider-wide outage. [Google Cloud incident report](https://status.cloud.google.com/incident/zall/20013)

## Exceptions and compensating controls

- **The usual confirmation channel is unavailable.** Escalate to the duty approver and use a separately established proofing route. Record the authorization and open a review when normal channels return. Route unresolved identity evidence to incident response for a decision.
- **A platform has limited emergency access features.** The service owner and designated risk approver can approve a scoped interim plan. Document the independent controls the platform supports, verify a supplier escalation path and business fallback, and set a date to test the gap and review its treatment.

## References and framework mapping

- [NIST SP 800-63B-4, sections 4.2 and 4.6 on account recovery and notifications](https://pages.nist.gov/800-63-4/sp800-63b/events/)
- [Microsoft Entra guidance for managing and testing emergency administrative access](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)
- [NIST CSF 2.0 Core](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258)
- [CIS Controls v8.1 Navigator](https://www.cisecurity.org/controls/cis-controls-navigator)

| Framework | ID | How this guide supports the outcome |
| --- | --- | --- |
| NIST CSF 2.0 | PR.AA-02 | Verify an administrator's identity before binding a replacement authenticator. |
| NIST CSF 2.0 | PR.AA-03 | Maintain approved strong authentication during recovery and emergency use. |
| NIST CSF 2.0 | DE.CM-03 | Monitor emergency sign-ins and review associated account activity. |
| CIS Controls v8.1 | 6.5 | Include emergency administrative identities in the MFA plan and test their controls. |
