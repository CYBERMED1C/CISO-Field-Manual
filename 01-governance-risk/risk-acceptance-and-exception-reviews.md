# Define Risk Acceptance and Exception Reviews

- **Owner** · Cybersecurity Governance Lead
- **Published** · 2026-12-10
- **Last updated** · 2026-12-10

## Why it matters

Time-limited risk acceptance keeps known exposure visible, gives temporary safeguards an owner, and makes leadership decide again when the conditions change.

## Action checklist

- [ ] **Require a decision record before granting an exception.** Identify the missed requirement, the exact approved scope, the business need, other routes considered, and the consequences of granting or denying it. Link the related risk entry and show the residual risk against tolerance. Have the accountable Legal, Privacy, or Compliance role confirm when applicable obligations constrain the decision. [Set Risk Appetite and Build a Risk Register](set-risk-appetite-and-build-a-risk-register.md)
- [ ] **Specify and verify a compensating control.** Record the safeguard's owner, what it will limit, how to verify it works, and who checks it during the exception. Use current evidence for critical scope. Agree in advance which change or monitoring failure triggers immediate review. [Rank Threat Scenarios and Approve Risk Treatment](rank-threat-scenarios-and-approve-risk-treatment.md)
- [ ] **Route the decision to the authorized approver.** Have Security document the remaining risk and route the request by the decision limits. Record the approver, rationale, scope, start and expiry dates, required safeguards, evidence due before renewal, and the fallback at expiry. Escalate above-tolerance decisions and document the approved action while a decision is pending. [Risk Owners and Decision Rights](risk-owners-and-decision-rights.md)
- [ ] **Review before expiry and on material change.** Set a reminder early enough to verify controls and carry out the fallback. Review on a change in business use, exposure, or safeguard effectiveness. Renew only with a current assessment and a new authorized decision. If a request expires, follow the agreed fallback, such as restoring the standard control or restricting use, with the service owner.
- [ ] **Verify closure and review overdue cases.** Sample an active, a soon-to-expire, and a closed exception. Confirm the approvals and compensating controls have current evidence. For a closed item, check that the standard was restored, the risk was withdrawn from scope, or the treatment has verified results. Retain the decisions, safeguard checks, escalation record, closure evidence, and any updates to the risk register.

| Review trigger | Decision and evidence to retain |
| --- | --- |
| Safeguard stops working or scope expands | Notify the approval authority promptly, reassess the changed exposure, and execute the agreed interim restriction. Record the trigger and new decision. |
| Expiry approaches | Compare current evidence and scope with the original terms. Capture the approved renewal and next deadline or confirm the planned fallback and its owner. |
| Permanent treatment is ready | Confirm the standard control works, remove temporary access or other allowances, and close the exception with verification evidence. |

Count exceptions by age and upcoming expiry, then review repeated renewals for the same requirement. Ask whether funding, ownership, or replacement could remove the reason for the recurring request.

## Real-world precedent

- **U.S. Office of Personnel Management, 2014 audit.** The Inspector General reported that 11 major systems were operating without a valid authorization and described this as a material weakness. Test whether an expired approval produces an operating decision and assigned follow-up for every affected service. [Inspector General testimony in the U.S. House hearing record](https://www.govinfo.gov/content/pkg/CHRG-114hhrg99659/html/CHRG-114hhrg99659.htm)
- **Capital One, 2020 enforcement.** The U.S. Office of the Comptroller of the Currency assessed an $80 million penalty, citing weaknesses in risk assessment before a substantial cloud migration and delays addressing those weaknesses. For a temporary approval during a migration, require current evidence before expanding scope and assign a deadline to close the underlying deficiency. [OCC enforcement announcement, August 6, 2020](https://www.occ.gov/news-issuances/news-releases/2020/nr-occ-2020-101.html)

## Exceptions and compensating controls

If an emergency leaves insufficient time for normal review, use the formally delegated authority within its documented scope and time limit. Limit the affected service use, apply the safest feasible interim restriction, and send the decision and evidence to the permanent approver before the temporary approval expires. Record who will carry out the safe fallback if follow-up approval is unavailable.

## References and framework mapping

- [NIST IR 8286B Update 1 on prioritization and risk response](https://csrc.nist.gov/pubs/ir/8286/b/upd1/final)
- [NIST IR 8286C Rev. 1 on governance oversight](https://csrc.nist.gov/pubs/ir/8286/c/r1/final)

| Framework and exact ID | Outcome this guide supports |
| --- | --- |
| [NIST CSF 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) `ID.RA-07`, `GV.OV-03` | Assess, record, and track exceptions and use review results to improve risk management. |
| [NIST SP 800-37 Rev. 2](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-37r2.pdf) `R-4`, `M-6` | Apply authorization decision and ongoing review practices when evaluating continuing residual risk. |
