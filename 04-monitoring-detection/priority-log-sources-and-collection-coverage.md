# Define Priority Log Sources, Owners, and Collection Coverage

- **Owner** · Security Operations Lead
- **Published** · 2026-12-05
- **Last updated** · 2026-12-05

## Why it matters

A verified list of priority logs gives responders a reliable way to answer who changed a critical service, what happened, and who can act on it.

## Action checklist

- [ ] **Start with the business decisions the logs need to support.** Use the [business impact analysis](../01-governance-risk/business-impact-analysis-for-critical-services.md) to choose critical services and the [incident declaration guide](../05-incident-response-recovery/incident-severity-and-declaration.md) to identify evidence needed for triage. Record questions such as who granted privileged access or which approval changed a service configuration.
- [ ] **Build a source register.** For each source, record the service, environments and accounts in scope, event categories, owning role, monitoring owner, intended destination, and verification schedule. Ask the service owner to confirm current feature and licensing coverage. Document which events and environments can be collected, along with known gaps. [Joint event logging guidance led by ASD's Australian Cyber Security Centre](https://www.cyber.gov.au/sites/default/files/2024-08/best-practices-for-event-logging-and-threat-detection.pdf#page=4)
- [ ] **Choose a baseline of useful fields.** Keep the event time and time zone, source, event type, actor or service reference, target reference, and outcome where the source supports them. Have privacy and source owners identify fields that need redaction before collection. Use authorized test events and restricted storage for evidence.

| Source | First questions and collection proof |
| --- | --- |
| Identity provider | Can the responder find a test sign-in and a routine privilege change with the expected identity and result? |
| Endpoint protection | Can the responder link an approved test alert to the correct enrolled device and its current review queue? |
| Cloud and SaaS administration | Does a benign configuration change appear in each critical account or tenant, with the correct scope? |
| Network and remote access | Can the responder find an approved test connection or policy change with the expected device, time, and result? |

- [ ] **Measure coverage against the agreed scope.** Count required source-and-event combinations that were verified in the target environment. Divide by all required combinations in the register. For example, if 18 of 20 combinations pass, assign the two gaps and keep them visible in the total. Record the sample event, expected arrival time, observed result, reviewer, and next check.
- [ ] **Assign an actual review path.** Give each priority source a responsible queue and a review or alert routine. Run a test to confirm the responsible role receives it and can refer an issue for escalation. Retain the dated register, receipts, scope gaps, and remediation owners. Recheck coverage after changes to providers, licensing, service criticality, or ownership.

## Real-world precedent

- **Microsoft Exchange Online intrusion, 2023.** The Cyber Safety Review Board reported that the U.S. State Department first identified the intrusion through mailbox audit logs for which a premium feature was then required. Verify that the event a detection depends on is available under the organization's current service plan. [Cyber Safety Review Board incident review, PDF page 8](https://www.cisa.gov/sites/default/files/2025-03/CSRBReviewOfTheSummer2023MEOIntrusion508.pdf#page=8)
- **Lafourche Medical Group, 2021 incident and 2023 settlement.** HHS documented an email phishing incident and a lack of established procedures to regularly review information-system activity. Assign an accountable reviewer and verify that the review happens for priority sources. [HHS resolution agreement and corrective action plan](https://www.hhs.gov/hipaa/for-professionals/compliance-enforcement/agreements/lafourche-medical-group/index.html)

## Exceptions and compensating controls

- **A provider cannot supply a required event.** Have the service owner and designated risk approver approve a temporary evidence source, such as a relevant administrative record or reviewed change ticket. Test what the substitute can establish and set a date to obtain full coverage or reconsider the control.
- **An event contains fields that the collection platform should not receive.** Have the data owner and privacy role approve a minimized export and validate that it still supports the intended triage decision. Restrict any authorized original evidence and review the exception when the schema changes.

## References and framework mapping

- [NIST SP 800-92 on enterprise log management](https://csrc.nist.gov/pubs/sp/800/92/final)
- [Joint guidance on selecting and collecting useful event logs](https://www.cyber.gov.au/sites/default/files/2024-08/best-practices-for-event-logging-and-threat-detection.pdf#page=7)
- [NIST CSF 2.0 Core](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258)
- [CIS Controls v8.1 Navigator, Control 8](https://www.cisecurity.org/controls/CIS-controls-navigator)

| Framework | ID | How this guide supports the outcome |
| --- | --- | --- |
| NIST CSF 2.0 | PR.PS-04 | Identify required event records and verify they are available to monitoring. |
| NIST CSF 2.0 | DE.CM-03 | Identify activity records needed to monitor sign-ins and changes to privileges. |
| CIS Controls v8.1 | 8.1 | Establish collection scope, accountable roles, and a review process. |
| CIS Controls v8.1 | 8.2 | Verify collection of the defined audit events for critical services. |
