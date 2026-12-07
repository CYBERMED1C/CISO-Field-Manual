# Assess Supplier Security Before Purchase or Access

- **Owner** · Third-Party Risk Lead
- **Published** · 2026-12-06
- **Last updated** · 2026-12-06

## Why it matters

Checking the intended service and its security evidence before approval reduces the chance that a supplier gains access or becomes essential before the business understands the risk.

## Action checklist

- [ ] **Make review an intake step.** Require the requesting service owner to document the product, intended data classes and flows, integrations, vendor access, critical dependencies, and planned use. Begin review before a purchase commitment, production connection, or real data transfer, including free trials and new uses of existing providers. Assign a tier from the approved inventory and route regulated or otherwise sensitive uses to the responsible Privacy or Legal role. [Inventory and Tier Cybersecurity Suppliers](supplier-inventory-and-tiering.md)
- [ ] **Request evidence in proportion to the risk.** For standard uses, confirm scope, access limits, and exit options with the owner. For elevated or critical services, request evidence for the specific concerns, such as an independent assurance report, a reviewed test summary, or a live demonstration using synthetic data. Verify the service and environments covered, period, exclusions, relevant findings, customer responsibilities, and remediation status. Keep restricted evidence with the review record.
- [ ] **Validate control claims that affect approval.** Agree on a test and a pass condition for each material claim, using a supplier-approved demonstration or an authorized isolated test environment. Give priority to access boundaries, data handling, and recovery assumptions. Where a result depends on customer configuration, identify the internal team responsible and verify that configuration before going live.
- [ ] **Gate purchase and access on a written decision.** Use approve, limited approval, or hold. Record the approved product and use, residual risks, required contract terms, conditions, decision authority, and a deadline for each open action. For limited approval, enforce the scope with access restrictions and an expiry date. Have Procurement and the access or deployment owner verify the decision at their respective release points. [Risk Owners and Decision Rights](../01-governance-risk/risk-owners-and-decision-rights.md)
- [ ] **Check the decision can be enforced and revisited.** Walk one approved request through purchase and access and confirm a held request cannot proceed through either route. Keep the evidence scope, review date, decision, exceptions, owners, and next reassessment date. Trigger reassessment when a renewal, incident, integration, subcontractor, or data-scope change could affect the decision. [CIS Controls v8.1, Safeguard 15.5](https://www.cisecurity.org/controls/CIS-controls-navigator)

| Review concern | Evidence and acceptance check |
| --- | --- |
| Supplier administrator access | Review role and sign-in evidence. Demonstrate that a sponsored, individually assigned test identity can perform only its approved task, uses MFA, and loses access at removal or expiry. |
| Data handling | Match the supplier's processing description to the intended deployment. Confirm the allowed data classes, retention, and material subcontractors. Use a demonstration with synthetic data to check export or deletion behavior where relevant. |
| Business continuity | Compare a recovery exercise record or observed test with the critical service's outage and data-loss targets. Confirm who owns any workaround and which steps the customer must perform. |

If an assurance report names a different product or excludes the feature you plan to use, ask for evidence specific to that feature and record the coverage gap in the decision.

## Real-world precedent

- **Target, 2013.** State investigators found that credentials stolen from a third-party vendor were used to gain access during the breach. The multistate settlement in 2017 was $18.5 million. At intake, ask the service owner to demonstrate the supplier account's access boundary, MFA, and revocation before enabling production access. [Tennessee Attorney General announcement, May 24, 2017](https://www.tn.gov/attorneygeneral/news/2017/5/24/pr17-07.html)
- **Guidehouse and Nan McKay, 2021.** Both companies acknowledged that they missed required pre-production cybersecurity testing for New York's rental assistance application. The state shut down the site twelve hours after launch after determining that applicant information had been compromised. The companies paid a combined $11.3 million in 2024 to resolve False Claims Act allegations. Require specific test results and a release owner to verify them when a control is a condition of going live. [U.S. Department of Justice settlement announcement, June 17, 2024](https://www.justice.gov/archives/opa/pr/consulting-companies-pay-113m-failing-comply-cybersecurity-requirements-federally-funded)

## Exceptions and compensating controls

When independent evidence is unavailable, the accountable risk owner can approve a time-limited pilot after Security reviews alternative evidence and documents the gap. Use synthetic data, isolated accounts, and controls that block production integration. Set an expiry date and the evidence required for expansion. Close the pilot or obtain a new approved decision at expiry.

## References and framework mapping

- [NIST SP 1305 on cybersecurity supply chain risk management](https://csrc.nist.gov/pubs/sp/1305/final)
- [NIST SP 800-161 Rev. 1 Update 1 on cybersecurity supply chain risk management practices](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final)
- [UK NCSC supply chain security guidance](https://www.ncsc.gov.uk/collection/supply-chain-security)
- [Set Recovery Time and Recovery Point Objectives](../05-incident-response-recovery/recovery-time-and-recovery-point-objectives.md)

| Framework and exact ID | Outcome this guide supports |
| --- | --- |
| [NIST CSF 2.0](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258) `GV.SC-06`, `GV.SC-07`, `ID.RA-10` | Complete due diligence before formal relationships, document residual risk and when it will be reviewed, and assess critical suppliers before acquisition. |
| [CIS Controls v8.1](https://www.cisecurity.org/controls/CIS-controls-navigator) `15.5` | Assess providers using evidence proportionate to their classification and reevaluate them on schedule and at contract changes. |
