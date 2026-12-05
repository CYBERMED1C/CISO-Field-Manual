# Require Device Management and Disk Encryption

- **Owner** · Endpoint Engineering Lead
- **Published** · 2026-12-04
- **Last updated** · 2026-12-04

## Why it matters

Managed endpoints and verified storage encryption reduce the risk of exposing business data when a device leaves organizational custody.

## Action checklist

- [ ] **Define which devices and access paths are in scope.** Include assigned computers, shared workstations, loaners, and contractor-managed devices that can store or administer business data. Map each class to the services it can reach, an owning role, and the approved device-management or controlled-access path. Keep inventory and management records in restricted storage.
- [ ] **Make enrollment a condition of access.** Enroll supported devices before issuing sensitive access. Assign the intended policy by ownership and platform, then verify recent check-in, compliance reporting, and the way exceptions are routed. For personally owned devices, agree on the approved management scope and business data controls with privacy and the service owner. [NIST SP 800-124 Rev. 2](https://csrc.nist.gov/pubs/sp/800/124/r2/final)
- [ ] **Require platform-supported encryption and secure recovery.** Protect system and approved local data volumes that can hold sensitive information. Use the organization's approved key escrow and limit recovery access to authorized support roles. Record recovery availability and access events while keeping the key itself in escrow. Verify the platform settings through its documentation. [Microsoft BitLocker guidance](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/), [Apple FileVault device-management guidance](https://support.apple.com/guide/deployment/manage-filevault-with-device-management-dep0a2cb7686/web)
- [ ] **Check the result before granting access.** Compare the management record with the device's reported encryption state. Require a current check-in and evidence that the relevant volumes are protected and recoverable. Route unknown or stale states to the device owner and limit access through the approved remediation path until verified.
- [ ] **Test and retain evidence.** Sample a new device, a returned loaner, and another device class that can access sensitive services. Test an authorized recovery on an approved test device. Confirm that the support role can complete recovery and that the event is logged. Retain the policy and scope, encryption-status report, sample evidence, and exception owners and dates.

| Example device state | Decision |
| --- | --- |
| Enrolled, current, protected volumes verified, and recovery evidence available | Grant the access the device and its assigned role are approved to use. |
| Encrypted status reported, with recovery availability still unknown | Keep the device in remediation until the approved recovery control is verified. |
| Personal or supplier device outside normal enrollment | Use the approved controlled workspace and enforce the restrictions on storing business data locally. |

## Real-world precedent

- **Concentra Health Services, 2011 theft and 2014 settlement.** HHS investigated after an unencrypted laptop was stolen. The resolution agreement documented incomplete laptop encryption, and Concentra agreed to pay $1,725,220 to settle potential violations. Measure protection on the device itself and follow up when a rollout dashboard shows gaps. [HHS resolution agreement](https://www.hhs.gov/sites/default/files/ocr/privacy/hipaa/enforcement/examples/concentra_agreement.pdf#page=1)
- **University of Massachusetts Amherst, 2016 settlement.** HHS reported that a workstation infection at a campus speech and hearing center exposed health information involving more than 1,600 people. Its investigation found that the university had omitted some health care components from its designated scope. Reconcile device-management scope against the services and data each device can access. [HHS Office for Civil Rights briefing](https://ncvhs.hhs.gov/transcripts-minutes/transcript-of-the-november-30-2016-ncvhs-full-committee-meeting/)

## Exceptions and compensating controls

- **A business-critical device cannot use the approved encryption profile.** The service owner and designated risk approver can authorize time-limited access through a controlled environment that restricts local sensitive data, with physical custody and monitoring where applicable. Record the owner, retest date, and replacement plan.
- **The expected recovery service is unavailable.** Use the authorized alternate recovery procedure and record the approval. Keep unverified devices in the restricted access path until recovery availability is checked. Set a review date for the service dependency.

## References and framework mapping

- [NIST SP 800-124 Rev. 2 on enterprise device lifecycle and management](https://csrc.nist.gov/pubs/sp/800/124/r2/final)
- [NIST CSF 2.0 Core](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258)
- [CIS Controls v8.1 Navigator](https://www.cisecurity.org/controls/cis-controls-navigator)

| Framework | ID | How this guide supports the outcome |
| --- | --- | --- |
| NIST CSF 2.0 | ID.AM-01 | Reconcile devices that can access business services with management records. |
| NIST CSF 2.0 | PR.DS-01 | Protect sensitive data at rest and verify that keys can be recovered under authorized controls. |
| NIST CSF 2.0 | PR.PS-01 | Assign and verify managed device policies by platform and ownership. |
| CIS Controls v8.1 | 3.6 | Require and verify encryption of data on end-user devices. |
