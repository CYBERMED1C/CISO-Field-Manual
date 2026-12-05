# Deploy Endpoint Protection and Verify Coverage

- **Owner** · Endpoint Security Lead
- **Published** · 2026-12-04
- **Last updated** · 2026-12-04

## Why it matters

Working endpoint protection gives responders a chance to contain malicious activity before it becomes a service outage or spreads across the fleet.

## Action checklist

- [ ] **Define the devices that should be protected.** Reconcile the [managed-device inventory](device-management-and-disk-encryption.md) with supported workstations, servers, and relevant cloud workloads. Include ephemeral hosts where applicable. Agree with service owners on the deployment method and requirements for devices that stay offline or cannot run the standard tool.
- [ ] **Deploy and validate in stages.** Specify the approved endpoint protection, expected policy mode, update health, and telemetry settings in the [build baseline](hardened-build-baselines-and-configuration-drift.md). Test a representative group for performance and business impact. Assign release owners and set criteria for a rollout pause, vendor escalation, and recovery. Include agents and protection updates in the review.
- [ ] **Calculate coverage from reconciled inventory.** Count devices that meet every approved health condition and divide by all eligible in-scope devices. Use a documented check-in window by device class. Keep missing, stale, unhealthy, and exception-covered devices visible with assigned owners. For example, 97 healthy devices out of 100 eligible devices means three gaps to follow up. [Microsoft Defender for Endpoint device-health reporting](https://learn.microsoft.com/en-us/defender-endpoint/device-health-reports)
- [ ] **Test the complete response path.** Use the vendor's documented benign test or an approved test event on a test endpoint. Verify that the expected control acts, the event reaches the monitoring queue, and an authorized responder receives and closes the test. Check that a stale reporting state creates an actionable gap and that responders can follow the [incident escalation route](../05-incident-response-recovery/incident-command-and-escalation.md).
- [ ] **Review coverage and retain proof.** Reconcile regularly and after a new device class, major agent release, or critical infrastructure change. Retain dated coverage and policy results, tests of alert delivery and acknowledgment, exception approvals and expiries, and follow-up tickets. Have service owners review unresolved gaps.

| Coverage condition | Evidence |
| --- | --- |
| Deployed and reporting | The device appears in both authoritative records and meets its approved reporting window. |
| Protecting as intended | The effective policy, protection mode, and update state match the approved version. |
| Actionable telemetry | The approved test event reaches the responsible queue and has a recorded acknowledgment. |

## Real-world precedent

- **Ireland's Health Service Executive, 2021.** The commissioned review of the Conti incident found that antivirus was absent from parts of the endpoint estate and documented limited capability to monitor available alerts. Verify that an uncovered device is assigned for remediation and a test alert reaches its responder. [HSE-commissioned incident review, findings FA1.KF10 and FA1.KF11](https://about.hse.ie/api/v2/download-file/file_based_publications/conti_cyber_attack_on_the_hse_full_report.pdf/#page=53)
- **CrowdStrike, July 2024.** CrowdStrike reported that a Windows sensor content update caused affected systems to crash. Establish an update health check and a recovery path for a vendor-wide failure. Use staged deployment where supported and exercise how responders recognize a widespread outage. [CrowdStrike root-cause analysis](https://www.crowdstrike.com/en-us/blog/channel-file-291-rca-available/)

## Exceptions and compensating controls

- **The standard agent cannot run on a critical workload.** The service owner and designated risk approver can approve an interim scope with safeguards such as restricted access, host or network telemetry, and named response coverage. Record the gap, test the safeguards, and set a review date for supported protection.
- **A protection change causes a business failure.** Use the approved rollback and incident process. Keep containment and monitoring active through an approved alternative, record the exposure period, and obtain authorization before resuming deployment.

## References and framework mapping

- [NIST SP 800-83 Rev. 1 on malware prevention and incident handling](https://www.nist.gov/publications/guide-malware-incident-prevention-and-handling-desktops-and-laptops)
- [Microsoft Defender for Endpoint device-health metrics and reporting](https://learn.microsoft.com/en-us/defender-endpoint/device-health-reports)
- [NIST CSF 2.0 Core](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258)
- [CIS Controls v8.1 Navigator, Control 10](https://www.cisecurity.org/controls/cis-controls-navigator)

| Framework | ID | How this guide supports the outcome |
| --- | --- | --- |
| NIST CSF 2.0 | DE.CM-09 | Monitor endpoints and verify that endpoint telemetry is present and current. |
| NIST CSF 2.0 | DE.AE-06 | Verify that security event information reaches authorized responders and systems. |
| CIS Controls v8.1 | 10.1 | Deploy endpoint anti-malware protection and verify the expected health and protection state. |
| CIS Controls v8.1 | 10.6 | Use centralized policy and reporting to verify deployment and follow up on gaps. |
