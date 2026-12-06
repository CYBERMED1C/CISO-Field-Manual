# Set Log Retention, Access, and Integrity Rules

- **Owner** · Security Log Platform Owner
- **Published** · 2026-12-05
- **Last updated** · 2026-12-05

## Why it matters

Protected logs preserve the evidence responders need for an investigation while controlling how long sensitive operational data stays available.

## Action checklist

- [ ] **Approve a retention schedule by log class.** Start with the [central logging scope](centralize-identity-endpoint-cloud-and-network-logs.md) and the investigative questions it serves. Record the source class, business and investigative purpose, searchable window, total retention, retrieval target, disposal method, and accountable role. Have legal and privacy verify the applicable obligations and limits. If using CIS v8.1 Safeguard 8.10 as a baseline, check its minimum of 90 days for audit logs across enterprise assets. [CIS Controls v8.1 Navigator](https://www.cisecurity.org/controls/CIS-controls-navigator)
- [ ] **Minimize sensitive data at collection.** Use approved fields and check debug logging, request metadata, and integration failures for secrets or unnecessary personal data. Test with synthetic values and inspect what reaches forwarding, indexing, and archival storage. Restrict any separately authorized original evidence and record its purpose and access.
- [ ] **Restrict and log access.** Separate roles that send events, query them, and manage retention or deletion. Give investigators approved scope and duration. Audit queries and exports where supported, along with changes to access, retention, and logging configuration. Review the access list and test how a role loses access when authorization ends.
- [ ] **Protect the retained evidence.** Encrypt approved storage and use a separately administered archive or protected write-once policy where appropriate. Keep provenance and verify provider signatures, integrity records, or approved manifests where available. Test protection and validation on designated samples. [AWS example of signed CloudTrail log-file integrity evidence](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html)
- [ ] **Exercise retrieval, holds, and expiry.** Have an authorized responder retrieve a representative event near the oldest required date within the approved time. Check that an unauthorized role is denied, the evidence validates, and an approved hold prevents disposal of the scoped record. Test ordinary expiry on separate approved data. Retain the policy, verification results, approvers, retrieval time, and remediation owners.

| Example policy field | Illustrative entry |
| --- | --- |
| Production administrative audit events | Searchable for 30 days and retained for 180 days in total. |
| Archive retrieval | Authorized access within four business hours, with an approved evidence destination and access record. |
| Hold and release | The designated authority records scope, approval, review date, and release before normal disposal resumes. |

## Real-world precedent

- **SolarWinds federal response, reviewed in 2022.** GAO reported that differences in how much log data agencies kept and how long they kept it limited evidence collection. Officials cited particular difficulty when activity predated detection by months. Verify an investigation can retrieve evidence from the adopted lookback window. [GAO report on the federal response, PDF page 39](https://www.gao.gov/assets/720/718495.pdf#page=39)
- **Meta Platforms Ireland, 2019 incidents and 2024 decision.** Ireland's Data Protection Commission examined two instances of plaintext password logging. Test that authentication secrets are absent from both searchable indexes and their archives. [Data Protection Commission decision summary](https://www.dataprotection.ie/sites/default/files/uploads/2024-12/Meta-Decision-Summary-IN-19-4-1-EN.pdf#page=1)

## Exceptions and compensating controls

- **A legal or incident hold changes normal expiry.** Have the designated authority approve the records in scope and their protected location. Limit access, document retrieval and transfer history, and assign a review date and release authority.
- **A provider cannot keep logs for the full internal window.** Have the service owner and designated risk approver authorize and test a protected export before source expiry. Monitor for missed transfers and set a review date for the remaining storage or access risks.

## References and framework mapping

- [NIST SP 800-53 Rev. 5, audit information protection and retention controls](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf)
- [Joint guidance on secure storage and event log integrity](https://www.cyber.gov.au/sites/default/files/2024-08/best-practices-for-event-logging-and-threat-detection.pdf#page=11)
- [NIST CSF 2.0 Core](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258)
- [CIS Controls v8.1 Navigator, Control 8](https://www.cisecurity.org/controls/CIS-controls-navigator)

| Framework | ID | How this guide supports the outcome |
| --- | --- | --- |
| NIST CSF 2.0 | PR.DS-01 | Protect log records at rest while keeping authorized retrieval available. |
| NIST SP 800-53 Rev. 5 | AU-9 | Restrict modification, access, and deletion, and verify integrity and access controls. |
| NIST SP 800-53 Rev. 5 | AU-11 | Set an approved retention period and demonstrate retrieval of aged records. |
| CIS Controls v8.1 | 8.10 | Retain audit records for the documented window and verify that the required data is present. |
