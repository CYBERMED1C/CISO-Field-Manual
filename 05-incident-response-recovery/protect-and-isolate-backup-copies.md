# Protect and Isolate Backup Copies

- **Owner** · Infrastructure and Backup Lead
- **Published** · 2026-12-03
- **Last updated** · 2026-12-03

## Why it matters

An independently recoverable backup gives the business a way to restore essential records when ransomware, a privileged account compromise, or an operational error affects production.

## Action checklist

- [ ] **Build a backup inventory around each critical service.** Use the [recovery objectives](recovery-time-and-recovery-point-objectives.md) to set required freshness and retention. Include business data, configuration, catalogs, and dependencies needed to read or restore the backup. Give each set an owner and record its destinations, retention, authentication dependencies, and latest verified recovery point.
- [ ] **Keep a copy outside the production failure boundary.** Use an offline copy or a protected copy in an independently administered location. Choose a design that preserves the required history if production administration is compromised or a facility is unavailable. Protect the catalog and key access the recovery team needs. Check the storage provider's documented retention behavior with approved test data before applying locks. [UK NCSC ransomware-resistant backup guidance](https://www.ncsc.gov.uk/collection/ransomware-resistant-backups)
- [ ] **Limit changes to recovery data.** Give backup and restore operators the access required for their roles. Restrict deletion, retention changes, and encryption-key administration to authorized roles and log unusual changes to a monitored destination. Have the risk owner approve any temporary access and set its expiry. [NIST SP 800-209 storage infrastructure guidance](https://csrc.nist.gov/pubs/sp/800/209/final)
- [ ] **Automate the schedule and monitor the recoverable point.** Schedule backups and protected copies to meet the approved freshness target. Alert on missed jobs, failures, missing isolated copies, and unexpected retention or access changes. Compare the age of the newest protected recovery point against the approved RPO. Send alerts to an owner who can act even when the production monitoring or sign-in environment is unavailable.
- [ ] **Prove protection and readability.** Use designated test copies to verify a production-scoped identity cannot alter the protected copy or shorten its retention. Then verify an authorized recovery operator can locate, decrypt, and read the copy from a separate recovery environment. Keep the policy evidence, copy date, alert test, access test result, and corrective actions. Repeat on the agreed schedule and after changes to credentials, storage, or retention.

| Monitoring check | Evidence to retain |
| --- | --- |
| Isolated recovery point meets the freshness target | The latest verified recoverable data timestamp, test time, and recorded RPO comparison. |
| Production-level access cannot change the test copy | A recorded, approved test outcome and review of controls over changes to retention. |
| Recovery does not require access to the affected environment | The recovery role retrieved and read the designated test copy with approved independent resources. |

## Real-world precedent

- **GitLab.com, January 2017.** GitLab reported that backup failures went unnoticed because error messages were rejected. Recovery used a manually created snapshot from about six hours before the outage. Test that a missed or unreadable backup creates an alert that someone receives and acts on. [GitLab database outage postmortem](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/)
- **City of Dallas, 2023.** The city's ransomware after-action review reported 230 affected servers and described using available backups during recovery while retiring surplus systems. It also describes a backup program with offline storage, encrypted copies across locations, and regular testing. Check which critical assets the independent copy actually covers and which assets should be retired during recovery. [City of Dallas after-action review](https://dallascityhall.com/departments/ciservices/DCH%20Documents/dallas-after-action-review-slideshow-of-ransomware-attack.pdf#page=13)

## Exceptions and compensating controls

- **A legacy platform lacks policy-lock features.** The service owner and designated risk approver can authorize a protected export to independent storage. Test retrieval, record the export age and access limits, and give the replacement plan a review date.
- **An independent copy misses the approved RPO.** Notify the service and backup owners and record the actual gap. Use approved interim measures such as a verified export and a documented reconciliation process. Set a date to test the corrected copy schedule or review the residual risk with the authorized approver.

## References and framework mapping

- [UK NCSC principles for ransomware-resistant backups in on-premises and cloud environments](https://www.ncsc.gov.uk/collection/ransomware-resistant-backups)
- [NIST SP 800-209 on storage isolation, data protection, and restoration assurance](https://csrc.nist.gov/pubs/sp/800/209/final)
- [NIST CSF 2.0 Core](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258)
- [CIS Controls v8.1 Navigator, Control 11](https://www.cisecurity.org/controls/cis-controls-navigator)

| Framework | ID | How this guide supports the outcome |
| --- | --- | --- |
| NIST CSF 2.0 | PR.DS-11 | Maintain protected backups and verify the copies can be retrieved and read. |
| CIS Controls v8.1 | 11.2 | Set an automated backup schedule based on the data freshness target and check for failures. |
| CIS Controls v8.1 | 11.3 | Protect recovery data and control access, retention changes, and encryption-key administration. |
| CIS Controls v8.1 | 11.4 | Maintain at least one protected recovery instance in an independent location or security boundary. |
