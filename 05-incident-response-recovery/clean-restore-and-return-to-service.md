# Test a Clean Restore and Authorize Return to Service

- **Owner** · Recovery Lead
- **Published** · 2026-12-03
- **Last updated** · 2026-12-03

## Why it matters

A tested restore and a written return-to-service decision help teams resume critical work without reintroducing compromised data or missing dependencies.

## Action checklist

- [ ] **Define the test and required evidence.** Use the approved [recovery objectives](recovery-time-and-recovery-point-objectives.md) to name the service, recovery scope, representative workflows, service-level checks, and rollback authority. Schedule an isolated exercise with approved test data. Agree with the incident commander and service owner on recovery priorities, cutover criteria, and who signs each decision.
- [ ] **Select and verify the recovery point.** Work from the [protected backup inventory](protect-and-isolate-backup-copies.md). Record the candidate copy's date and provenance. Confirm its integrity using trusted backup validation or an approved manifest and check the suspected compromise window with incident responders. Verify the recovery environment and restore inputs are trustworthy before use. [NIST SP 1800-11 data integrity recovery guidance](https://csrc.nist.gov/pubs/sp/1800/11/final)
- [ ] **Restore in an isolated environment.** Use approved clean configuration and credentials. Bring up supporting identity, data, and application services in the agreed order. Reconcile data consistency and run a representative business transaction from start to finish. Confirm logs and security monitoring work and record the actual restore time and recovered data point.
- [ ] **Make a go or hold decision before reconnecting.** Have security confirm containment for the recovery scope and have the service owner sign off on service validation. Require trustworthy restored assets, working controls, and a plan to reconcile missing data or queued work. Approve in phases if appropriate. Name the authorized role that can hold or roll back a change and the conditions that trigger it.
- [ ] **Observe the service and close recovery explicitly.** During the agreed observation period, monitor service health, transaction errors, and anomalous activity. Record who checked the criteria for normal operations, who authorized closure, and any follow-up actions. Keep backup selection and integrity evidence, test results, timing, the go or hold record, rollback results if applicable, and corrective actions.

| Decision check | Examples of evidence needed |
| --- | --- |
| Trust the recovery source | Verified backup or image provenance and integrity checks, with documented security review of the candidate recovery point. |
| Trust the restored service | Data reconciliation, successful business transactions, and proof that logs and protective controls are active. |
| Reconnect or continue holding | Named approvers, results against recovery targets, unresolved risks, rollback criteria, and the next review time. |

## Real-world precedent

- **British Library, 2023.** The Library reported that secure copies of its digital collections survived. A lack of usable restore infrastructure slowed recovery, and many aging applications presented restoration problems. Add a test that rebuilds the required environment and runs a representative workflow from the restored data. [British Library Cyber Incident Review, page 8](https://www.bl.uk/files/v5dwkion/production/99206a2d1e9f07b35712b78f7d75fbb09560c08d.pdf/british-library-cyber-incident-review-8-march-2024.pdf#page=8)
- **Cloudflare control plane outage, November 2023.** Cloudflare reported failing over much of its control plane while some newer products whose disaster recovery plans had not been fully implemented and tested took longer to restore. Test dependencies and individual product workflows before treating a shared recovery platform as sufficient. [Cloudflare outage postmortem](https://blog.cloudflare.com/post-mortem-on-cloudflare-control-plane-and-analytics-outage/)

## Exceptions and compensating controls

- **Every recent backup overlaps the suspected compromise window.** Have the incident commander and security lead select a safer point or an approved clean build while continuing the business fallback. Record the potential data gap, validation plan, and who approves release. Set a checkpoint for reassessing the evidence.
- **One critical dependency passes only a reduced service test.** The service owner and designated risk approver can authorize an explicitly limited service scope when its security criteria pass. Keep the remaining routes isolated, define rollback criteria and monitoring, and set a review or expiry for the limited approval.

## References and framework mapping

- [NIST SP 1800-11 on recovering integrity after destructive events](https://csrc.nist.gov/pubs/sp/1800/11/final)
- [NIST SP 800-34 Rev. 1 on validation and contingency exercises](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final)
- [NIST CSF 2.0 Core](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258)
- [CIS Controls v8.1 Navigator, Control 11](https://www.cisecurity.org/controls/cis-controls-navigator)

| Framework | ID | How this guide supports the outcome |
| --- | --- | --- |
| NIST CSF 2.0 | RC.RP-03 | Verify the integrity of the recovery point and restore inputs before use. |
| NIST CSF 2.0 | RC.RP-05 | Verify integrity and operational readiness before reconnecting or confirming normal service. |
| NIST CSF 2.0 | RC.RP-06 | Document the outcome, follow-up tasks, and approval to close recovery. |
| CIS Controls v8.1 | 11.5 | Test the recovery process using an approved, representative restore and retain the results. |
