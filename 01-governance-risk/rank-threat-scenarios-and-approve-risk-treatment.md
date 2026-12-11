# Rank Threat Scenarios and Approve Risk Treatment

- **Owner** · Cybersecurity Risk Lead
- **Published** · 2026-12-10
- **Last updated** · 2026-12-10

## Why it matters

Ranking business-relevant threat scenarios gives leaders a way to fund the treatments that reduce the most serious risk and verify the expected improvement.

## Action checklist

- [ ] **Write scenarios the business can assess.** Start with critical services and their assets, data, and suppliers. Describe an event, the conditions that make it possible, and the expected business consequence over a stated time horizon. Include disruption, unauthorized disclosure, and harmful changes to data or processes. Record the observations that support the scenario and make assumptions visible. [Business Impact Analysis for Critical Services](business-impact-analysis-for-critical-services.md)
- [ ] **Rate impact and likelihood consistently.** Use the same approved scales and time horizon for comparable scenarios. Check the effect on delivery, financial loss, customer harm, and safety against the relevant tolerance. Use evidence such as past incidents, external advisories, access reviews, and tested safeguards. Record how current controls change the estimate and identify weak evidence or uncertainty. [NIST IR 8286A Rev. 1 on identifying and estimating cybersecurity risk](https://csrc.nist.gov/pubs/ir/8286/a/r1/final)
- [ ] **Rank by likely harm and the decision needed.** Escalate scenarios above tolerance even if the likelihood estimate is uncertain. Review shared dependencies and group related scenarios where a single treatment can reduce several risks. When rankings are close, compare the time to harm, confidence in the evidence, and effort needed to change the outcome. [Set Risk Appetite and Build a Risk Register](set-risk-appetite-and-build-a-risk-register.md)
- [ ] **Compare treatments and obtain approval.** Document viable choices, such as changing the activity, implementing safeguards, sharing a defined part of the financial risk, or formally accepting the residual risk. For each serious option, state the expected reduction, cost, owner, timing, and remaining exposure. Record the approver's decision and how the business will verify the reduction. [NIST IR 8286B Update 1 on risk prioritization and response](https://csrc.nist.gov/pubs/ir/8286/b/upd1/final)
- [ ] **Verify the decision became work.** Pick the highest-ranked scenario and trace the approval to a funded or assigned action with a due date and acceptance evidence. Confirm a control owner can run the proposed check and the risk owner will reassess remaining exposure after the work. Keep the dated scenario rating, options, decision, work record, and verification result.

| Scenario | A treatment and its acceptance evidence |
| --- | --- |
| A shared identity service is unavailable during a peak business window. | Prioritize a continuity path and test how long two dependent teams can operate at the same time. Record which work stays available and which requires recovery. |
| A user with approved access takes sensitive records outside their business scope. | Review role boundaries and high-volume data access. Use a synthetic workflow to verify that the revised access rules and approved alert route work. |
| A critical supplier loses access to the service environment. | Assign an owner to test the workaround and compare measured recovery with the accepted outage limit. Keep the result and any supplier commitments needing follow-up. |

Ask the owner to describe the test that would change the ranking. A useful treatment decision states what evidence would justify lowering or raising the risk on the next review.

## Real-world precedent

- **Desjardins, 2019.** Canada's privacy regulator reported that the breach affected close to 9.7 million people. Desjardins concluded that an employee had taken information over at least 26 months. Include misuse of ordinary authorized access in scenario reviews and ask how long abnormal data access could continue before the owner would investigate. [Office of the Privacy Commissioner of Canada, PIPEDA Findings 2020-005](https://www.priv.gc.ca/en/opc-actions-and-decisions/investigations/investigations-into-businesses/2020/pipeda-2020-005/)
- **Colonial Pipeline, 2021.** Colonial told Congress it suspended operations across its 5,500-mile pipeline network while containing a ransomware incident. Consider how loss of supporting IT or a precautionary shutdown can interrupt physical service delivery, and test the approved operating fallback. [U.S. House hearing record, June 9, 2021](https://www.govinfo.gov/content/pkg/CHRG-117hhrg45085/html/CHRG-117hhrg45085.htm)

## Exceptions and compensating controls

If the organization has weak evidence for a high-impact scenario, have the designated risk approver approve a provisional rating and a time-limited action plan. Put an interim safeguard or readiness check in place while the owner gathers evidence, and set a date to revisit the priority and funding. Escalate sooner if new evidence changes the exposure.

## References and framework mapping

- [NIST IR 8286D Update 1 on using business impact analysis for risk decisions](https://csrc.nist.gov/pubs/ir/8286/d/upd1/final)
- [Risk Owners and Decision Rights](risk-owners-and-decision-rights.md)
- [Prioritize Vulnerabilities by Exposure and Business Impact](../03-technical-defenses/prioritize-vulnerabilities-by-exposure-and-business-impact.md)

| Framework and exact ID | Outcome this guide supports |
| --- | --- |
| [NIST CSF 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) `ID.RA-05`, `ID.RA-06` | Assess likelihood and impact and choose, track, and communicate the prioritized response. |
| [NIST CSF 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) `GV.RM-04` | Compare treatment options and select a response that fits the organization's risk strategy. |
