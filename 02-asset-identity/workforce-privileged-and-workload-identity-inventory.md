# Workforce, Privileged, and Workload Identity Inventory

- **Owner** · Identity and Access Management Lead
- **Published** · 2026-12-02
- **Last updated** · 2026-12-02

## Why it matters

Knowing which identities can reach critical services and who owns them helps teams remove stale access and revoke compromised credentials without disrupting essential work.

## Action checklist

- [ ] **Name the sources to reconcile.** Start with the central directory, privileged access system, cloud identity stores, key business applications, and records for employees and contractors. Add local administrators, vendor support access, automation identities, and test environments with production access. Assign an owner to each source and record the time and scope of its export.
- [ ] **Keep a record for each identity.** Use a stable internal identifier and record its status, owning role, purpose, systems reached, and last review date. Include active assignments, nested group membership, and roles an identity is entitled to activate. Record credential metadata such as type and expiration date where available. Keep exports in access-controlled evidence storage and exclude credential material.

| Identity category | Minimum questions to answer |
| --- | --- |
| Workforce and suppliers | Who sponsors the account, which services does it need, and which event or date triggers removal? |
| Privileged and emergency | Which administrative rights are active or eligible, where do those rights come from, and which role approves them? |
| Workloads and services | Which jobs or applications use the identity, what resources does it reach, and who can replace or revoke its credentials without breaking the service? |

- [ ] **Compare the records with live assignments.** Match authoritative records using the stable identifier and ask source owners to resolve mismatches. Use recent activity as evidence to investigate dormant accounts. Ask the owner and check dependencies before retiring an account with an infrequent or emergency purpose.
- [ ] **Resolve the highest-impact gaps first.** Send unowned administrators, expired supplier access, and nonproduction identities with production privileges to the responsible service owners. Record the exposure, interim safeguard, and deadline. Use the [risk ownership guide](../01-governance-risk/risk-owners-and-decision-rights.md) if ownership or authority is disputed.
- [ ] **Set a recurring check and test the evidence.** Reconcile after material changes and on an agreed schedule. Sample a recent leaver, a role change, a local administrator, and a service credential used by a critical job. Pass when source owners can trace each sample to an authorized owner, assignment, and removal or rotation path. Retain dated source coverage, review decisions, and unresolved items. Use the latest verified snapshot to plan privileged MFA and emergency access.

## Real-world precedent

- **Microsoft, disclosed January 2024.** Microsoft reported that a compromised legacy test-tenant account was involved in unauthorized access to a small share of its corporate email accounts. Search the inventory for older or test identities with production entitlements and have an owning role confirm the legitimate purpose. [Microsoft incident disclosure](https://www.microsoft.com/en-us/msrc/blog/2024/01/microsoft-actions-following-attack-by-nation-state-actor-midnight-blizzard/)
- **Cloudflare, November 2023.** Cloudflare identified an access token and credentials for three service accounts that had been missed during earlier rotation and were involved in a later intrusion. Reconcile completed rotations against the full non-human identity list and verify any account marked unused. [Cloudflare incident disclosure](https://blog.cloudflare.com/thanksgiving-2023-security-incident/)

## Exceptions and compensating controls

- **A legacy system lacks a reliable account export.** The service owner can approve a time-limited manual reconciliation. Use two-person review against the system's administrative view, document the systems covered, and set a review date for a better source.
- **A service identity has no confirmed owner.** Assign the service owner temporary accountability and verify its dependencies with operations. Have the authorized risk approver set a short review period and approve access restrictions if the identity's purpose or entitlement remains unresolved.

## References and framework mapping

- [NIST CSF 2.0 Core](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258)
- [CIS Controls v8.1 Navigator, Controls 5 and 6](https://www.cisecurity.org/controls/cis-controls-navigator)
- [Google Cloud guidance for securely managing service accounts](https://docs.cloud.google.com/iam/docs/best-practices-service-accounts)

| Framework | ID | How this guide supports the outcome |
| --- | --- | --- |
| NIST CSF 2.0 | PR.AA-01 | Reconcile workforce, privileged, and service identity records and track credential ownership. |
| NIST CSF 2.0 | PR.AA-05 | Record current entitlements and verify that assignments remain authorized. |
| CIS Controls v8.1 | 5.1 | Establish a recurring review of authorized enterprise accounts. |
| CIS Controls v8.1 | 5.5 | Record the owner, purpose, and review date for service identities. |
