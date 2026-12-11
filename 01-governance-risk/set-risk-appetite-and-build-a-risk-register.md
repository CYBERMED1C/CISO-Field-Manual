# Set Risk Appetite and Build a Risk Register

- **Owner** · Enterprise Risk Lead
- **Published** · 2026-12-10
- **Last updated** · 2026-12-10

## Why it matters

Agreed risk limits and a current register give leaders a way to spot unacceptable exposure and fund the work that keeps critical services operating.

## Action checklist

- [ ] **Start with business objectives and impact limits.** Use the security charter and business impact analysis to identify where security risk could interrupt essential services, harm customers, expose sensitive data, or affect safety. Have leadership agree how much risk it is willing to take while pursuing each objective. Confirm regulatory and contractual boundaries with the accountable Legal or Compliance role. [Business Impact Analysis for Critical Services](business-impact-analysis-for-critical-services.md)
- [ ] **Translate appetite into decision thresholds.** For each priority objective, specify an observable indicator, the tolerated range, the evidence source, and what happens when the threshold is crossed. Give an approver authority to change the threshold and tell owners when to escalate. Test the proposed limits against a plausible incident and one normal operating period before adopting them. [Risk Owners and Decision Rights](risk-owners-and-decision-rights.md)
- [ ] **Create one register for material cybersecurity scenarios.** Record the affected objective and service, what could happen, why it is plausible, and the likely business consequence. Include the accountable owner, controls and their verification status, impact and likelihood, relevant threshold, current decision, next action, due date, and evidence location. Group shared dependencies so leaders can see risks that could affect several services at once. [NIST IR 8286 Rev. 1 and its risk register resources](https://csrc.nist.gov/pubs/ir/8286/r1/final)
- [ ] **Make the register part of decisions.** Add risks from incidents, assessments, changed services, and supplier reviews. Ask owners to update entries when evidence, exposure, or business impact changes. Use the existing enterprise risk process to escalate above-tolerance items and ask for a decision, deadline, and accountable role. Retain the previous decision when an entry is reassessed.
- [ ] **Verify the register leads to action.** Sample a risk within tolerance, a risk above it, and a risk supported by incomplete evidence. Check that each has an owner, threshold, next decision, and review date. Reconcile the most material risks with the executive review and check that an approved action appears in the team's work queue. Keep the approved appetite statements, the dated decision record, and evidence that the appropriate owners received it.

| Example objective | Illustrative tolerance and response |
| --- | --- |
| Keep a critical service recoverable | A recovery exercise that exceeds the approved service outage limit triggers a funded remediation decision and a retest date. |
| Keep sensitive data within approved uses | Evidence of an unapproved destination triggers review by the data owner and Privacy, with a decision on whether to restrict the transfer. |
| Keep access decisions attributable | A critical privileged-access path with an unresolved verification gap triggers review by the access owner and escalation within the agreed window. |

Run a short review using actual decisions from one business service. If owners cannot tell which side of a threshold an entry falls on, specify the evidence or refine the threshold before rolling it out broadly.

## Real-world precedent

- **Knight Capital, 2012.** The SEC found that the firm's automated trading controls could not enforce preset capital thresholds across the firm, and the incident led to a loss of more than $460 million. For a business limit that depends on several systems, show how the aggregate is measured and verify that a breach triggers the promised response. [SEC enforcement announcement, October 2013](https://www.sec.gov/newsroom/press-releases/2013-222)
- **Drizly, 2020.** The FTC alleged that the company experienced a related security incident in 2018 before a 2020 breach exposed information about roughly 2.5 million consumers. The FTC finalized an order in 2023. Check that a repeat warning or prior incident reopens the risk entry and assigns a decision to the relevant leader. [FTC complaint, paragraphs 18 and 24](https://www.ftc.gov/system/files/ftc_gov/pdf/2023185-drizly-combined-consent.pdf#page=4) · [FTC case record and final order](https://www.ftc.gov/legal-library/browse/cases-proceedings/2023185-drizly-llc-matter)

## Exceptions and compensating controls

When an indicator lacks reliable data, have the authorized risk approver agree to a temporary conservative threshold and a manual evidence check. Record the evidence gap, accountable owner, review deadline, and who can approve changes in the interim. Escalate potentially above-tolerance cases while the measure is being validated.

## References and framework mapping

- [NIST SP 1303 on integrating the Cybersecurity Framework with enterprise risk management](https://csrc.nist.gov/pubs/sp/1303/final)
- [NIST IR 8286C Rev. 1 on staging cybersecurity risks for governance oversight](https://csrc.nist.gov/pubs/ir/8286/c/r1/final)
- [HM Treasury Orange Book on risk management principles and concepts](https://www.gov.uk/government/publications/orange-book/the-orange-book-management-of-risk-principles-and-concepts)

| Framework and exact ID | Outcome this guide supports |
| --- | --- |
| [NIST CSF 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) `GV.RM-02` | Establish, communicate, and maintain risk appetite and tolerance statements. |
| [NIST CSF 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) `GV.RM-03`, `GV.RM-06` | Feed cybersecurity decisions into enterprise risk management and use a consistent method to document and prioritize risks. |
