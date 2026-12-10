# Reduce Internet-Facing Exposure and Segment Networks

- **Owner** · Network Security Lead
- **Published** · 2026-12-09
- **Last updated** · 2026-12-09

## Why it matters

Removing unnecessary public access and limiting traffic between environments reduces the chance that an exposed service can become a foothold into critical operations.

## Action checklist

- [ ] **Reconcile the public boundary.** Ask service and platform owners to confirm public-facing services, cloud ingress, vendor remote access, and externally reachable administrative interfaces against approved inventories and configuration sources. Record the business purpose, owner, access path, service criticality, and last verified date. Review acquired and non-production environments too. [Inventory Devices, Workloads, Cloud Accounts, and SaaS](../02-asset-identity/inventory-devices-workloads-cloud-accounts-and-saas.md)
- [ ] **Remove or restrict excess exposure.** Have owners confirm which services need public access. Retire unused routes and place necessary administration behind an approved restricted access path with strong authentication, limited scope, and access logging. For approved public applications, keep back-end services reachable only from the authorized application path. Document exceptions before exempting a public route. [Phishing-Resistant MFA for Privileged Access](../02-asset-identity/phishing-resistant-mfa-for-privileged-access.md)
- [ ] **Segment by approved flows.** Use the service and data maps to define boundaries between public workloads, production applications, sensitive data stores, and management systems. Deny traffic between these boundaries by default and allow the flows that have an explicit business purpose and owner. Record the direction, service, enforcement point, and review date. Include vendor access and non-production traffic in the review. [Map Sensitive Data Stores and Flows](../02-asset-identity/map-sensitive-data-stores-and-flows.md)
- [ ] **Stage safe changes.** Ask service owners to confirm dependencies, maintenance constraints, and recovery paths. Use approved logs or policy observations to check needed workflows before enforcement. Roll out in limited steps with availability checks and an approved rollback. Coordinate changes around safety-critical or industrial equipment with Operations and its vendor. [NIST SP 800-82 Rev. 3 on operational technology security](https://csrc.nist.gov/pubs/sp/800/82/r3/final)
- [ ] **Demonstrate the boundary and keep it current.** In an authorized test, confirm one approved service path works and a disallowed path is blocked. Verify the enforcement evidence and log visibility, and document the test scope, results, and unresolved gaps. Compare effective rules with approved flows during change review and after cloud, vendor, or network changes. Send material exposed findings back for risk-based remediation. [Prioritize Vulnerabilities by Exposure and Business Impact](prioritize-vulnerabilities-by-exposure-and-business-impact.md)

| Boundary | What to verify |
| --- | --- |
| Public application | An approved request reaches the service through the intended ingress. Management and data interfaces accept traffic only from the intended internal paths. |
| Administrative access | The approved managed access path reaches its assigned destination with evidence of authentication. Public ingress rules enforce the restriction. |
| Shared or industrial service | The service owner can name the permitted remote dependencies and verify that a restricted access trial preserves safe operations and the agreed fallback. |

Give every temporary rule an expiry and an owner who can remove it. Compare active exceptions with effective traffic policies and confirm expired access has been removed.

## Real-world precedent

- **Change Healthcare, 2024.** UnitedHealth Group testified that an externally reachable remote-access portal lacked MFA and that it disconnected affected systems during the response. The disruption interrupted services used by healthcare providers. Test that inherited and vendor access paths meet the organization's controls and rehearse how the service can operate when remote access is isolated. [UnitedHealth Group written testimony to the U.S. Senate Finance Committee, May 1, 2024](https://www.finance.senate.gov/wp-content/uploads/media/doc/0501_witty_testimony.pdf#page=3)
- **U.S. water-sector incidents, 2023.** The U.S. Cyber Threat Intelligence Integration Center reported that a few water-sector victims briefly shut down affected systems and switched to manual operations after control devices were compromised. Review which operational systems have public or vendor access and exercise a safe local fallback with operators before a boundary change. [CTIIC assessment, June 2024](https://archive.dni.gov/files/CTIIC/documents/products/Recent_Cyber_Attacks_on_US_Infrastructure_Underscore_Vulnerability_of_Critical_US_Systems-June2024.pdf#page=1)

## Exceptions and compensating controls

If legacy or vendor requirements temporarily prevent the intended boundary, have the business risk owner approve a defined access window after Security and Operations review it. Limit access to the authorized destination and role, add monitoring where feasible, and verify a local recovery path. Set an expiry to remove, redesign, or reapprove the exception and check the access was withdrawn when it expires.

## References and framework mapping

- [NIST SP 800-215 on securing enterprise networks](https://csrc.nist.gov/pubs/sp/800/215/final)
- [NIST SP 800-41 Rev. 1 on firewalls and firewall policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final)

| Framework and exact ID | Outcome this guide supports |
| --- | --- |
| [NIST CSF 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) `ID.AM-03`, `PR.IR-01` | Maintain representations of authorized paths and protect network environments from unauthorized access. |
| [CIS Controls v8.1](https://www.cisecurity.org/controls/cis-controls-navigator) `12.2`, `13.4` | Maintain a secure network architecture and enforce traffic filtering between segments. |
