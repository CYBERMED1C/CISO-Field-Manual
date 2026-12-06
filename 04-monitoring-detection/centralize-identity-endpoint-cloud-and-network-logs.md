# Centralize Identity, Endpoint, Cloud, and Network Logs

- **Owner** · Security Telemetry Lead
- **Published** · 2026-12-05
- **Last updated** · 2026-12-05

## Why it matters

A dependable collection pipeline lets responders connect activity across systems and recognize when evidence is late or missing.

## Action checklist

- [ ] **Pilot the collection paths.** Select one critical source of each type from the [priority log register](priority-log-sources-and-collection-coverage.md). Record the supported export, source scope, destination, transport authentication, approved access, and owners for each stage. Use a protected central logging service and send the security-relevant records to the approved analysis tools. [Joint event logging guidance, secure aggregation](https://www.cyber.gov.au/sites/default/files/2024-08/best-practices-for-event-logging-and-threat-detection.pdf#page=11)
- [ ] **Keep the source context through each stage.** Record occurrence time and receipt time, preserve the time zone or offset, and normalize time for searches. Include the issuing tenant or service, environment, event category, target reference, and outcome. Keep provenance for approved source records and use a documented schema for parsing. Route malformed or unfamiliar records to an owner for review.
- [ ] **Prove end-to-end delivery and correlation.** Generate approved low-impact test events and compare each source record with its central result. Ask a responder to correlate a test administrative sign-in and an approved cloud change. Confirm the correct account or tenant and environment using the common identifiers available. Record expected events, observed events, missing or duplicate results, delay, and field accuracy.
- [ ] **Set recovery behavior for interrupted collection.** Agree on buffering and retry limits, monitor source and collector health, and document what happens to excess or invalid records. Simulate an interrupted feed in an approved test scope and verify alert delivery, replay where supported, and identification of any unrecovered interval. Use a monitoring signal independent of the feed being checked.
- [ ] **Expand in controlled stages.** Obtain source-owner approval, record enrollment and configuration changes, and check newly added environments and event categories. Repeat end-to-end tests when connectors, schema, routing, or source capabilities change. Keep dated scope, sample receipts, failure-test evidence, and open coverage gaps.

| Collection stage | Example acceptance check |
| --- | --- |
| Export | A known administrative event is available in the source's supported export and tagged with its environment. |
| Transport and parsing | The event arrives within the approved delay and its time, actor reference, and outcome survive processing. |
| Analysis and recovery | A responder can query the expected event and receives an alert when the test feed stops or sends late data. |

## Real-world precedent

- **Okta support-system incident, 2023.** Okta reported that it discovered additional downloads during its investigation after delayed support-system logs became available. Test a late delivery and make investigators aware when a time window is still incomplete. [Okta root-cause and remediation report](https://sec.okta.com/articles/2023/11/unauthorized-access-oktas-support-case-management-system-root-cause/)
- **Equifax, 2017.** The U.S. Government Accountability Office reported that Equifax found suspicious activity after replacing an expired certificate that had impaired a network inspection device. Test upstream inspection or export health so that a running central destination does not mask a blind source. [GAO investigation, detection findings](https://www.gao.gov/assets/gao-18-559.pdf#page=18)

## Exceptions and compensating controls

- **A source cannot stream events reliably.** Have the source owner and designated risk approver authorize a scheduled protected export. Define the expected receipt time, a missed-transfer alert, and a review date. Test a delayed export and show which event window the fallback covers.
- **A service is sensitive to extra load.** Use an approved supported export or a limited pilot agreed with the service owner. Monitor the service and event coverage, document the gaps and interim response process, and set a deadline to validate expansion.

## References and framework mapping

- [Microsoft documentation on exporting Entra activity logs to Azure Monitor](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/howto-integrate-activity-logs-with-azure-monitor-logs)
- [AWS documentation on CloudTrail organization trails](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/creating-trail-organization.html)
- [NIST SP 800-92 on log management infrastructure and operations](https://csrc.nist.gov/pubs/sp/800/92/final)
- [NIST CSF 2.0 Core](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258)
- [CIS Controls v8.1 Navigator, Control 8](https://www.cisecurity.org/controls/CIS-controls-navigator)

| Framework | ID | How this guide supports the outcome |
| --- | --- | --- |
| NIST CSF 2.0 | PR.PS-04 | Deliver source records to the approved monitoring service and verify availability. |
| NIST CSF 2.0 | DE.AE-03 | Keep identifying fields and time information usable across sources and test correlation. |
| CIS Controls v8.1 | 8.9 | Centralize approved audit events and validate end-to-end delivery. |
