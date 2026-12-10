# Set Patch Deadlines and an Emergency Patch Process

- **Owner** · Patch Management Lead
- **Published** · 2026-12-09
- **Last updated** · 2026-12-09

## Why it matters

Clear patch deadlines and a rehearsed emergency change process reduce the interval of exposure while protecting critical services from avoidable disruption.

## Action checklist

- [ ] **Set deadlines and a clock.** Define patch scope for managed operating systems, applications, appliances, and workloads, including vendor-maintained components. Have leadership approve internal targets and when they start. For example, start at first credible notice that an affected asset is in scope and use calendar days for remediation. Capture earlier applicable deadlines from contracts or regulators in the work record. [Prioritize Vulnerabilities by Exposure and Business Impact](prioritize-vulnerabilities-by-exposure-and-business-impact.md)
- [ ] **Prepare the standard route.** Use vendor-supported updates and automate routine operating system and application deployment where supported. Assign a representative test group and a service owner. Record prerequisites, a health check, and the rollback or recovery criteria. Plan for offline devices and vendor-controlled systems. Use the critical service's recovery targets when validating a change plan. [Set Recovery Time and Recovery Point Objectives](../05-incident-response-recovery/recovery-time-and-recovery-point-objectives.md)
- [ ] **Open the emergency route when risk warrants it.** Name a change lead, approver, service owner, and escalation role. Confirm affected scope, dispatch the assignment, and document the trade-off between delay and downtime. Use a supported mitigation when the permanent update requires more time. If compromise is suspected, coordinate containment and evidence handling with incident command before changes that could affect the investigation. [Incident Command and Escalation](../05-incident-response-recovery/incident-command-and-escalation.md)
- [ ] **Stage and observe deployment.** Verify package provenance through the approved update source. Test a safe representative group, check agreed application and service metrics, and expand in waves after the change owner confirms the checks pass. Stop an unhealthy rollout, use the approved recovery path, and make a new decision about interim exposure and the next change window.
- [ ] **Close from verified outcomes.** Confirm the effective fixed state on each affected asset or from verified coverage evidence, including any required reboot or replacement. Confirm the service recovered and that inventory gaps, failed updates, and offline assets remain assigned. Retain the advisory, timestamps, change approval, before-and-after evidence, test results, and exceptions. Rehearse a time-sensitive update case with the escalation and service owners. [NIST SP 800-40 Rev. 4, enterprise patch management planning](https://csrc.nist.gov/pubs/sp/800/40/r4/final)

| Example internal target | How to operate it |
| --- | --- |
| Urgent | Page the responsible role immediately. Deploy a verified fix or effective mitigation within 24 hours where achievable and set a tracked deadline for permanent remediation. Route a missed target to the designated approver. |
| Accelerated | Target remediation within seven calendar days of the clock starting. Verify test, rollback, and deployment ownership at assignment. |
| Planned | Target remediation within 30 calendar days of the clock starting. Review outstanding deployments at each standard change window. |

Use the example targets to test staffing and change authority before adoption. Track assets with verified fixes, assets with temporary mitigations, and assets still awaiting action so the remaining risk is visible.

## Real-world precedent

- **WannaCry and the NHS, 2017.** The UK National Audit Office reported that NHS Digital issued critical patch alerts before the attack and that infected NHS organizations had unpatched or unsupported Windows systems. The report estimated more than 19,000 appointments may have been cancelled. Exercise how an urgent advisory reaches each service owner and how the team verifies coverage on older or vendor-managed systems. [National Audit Office investigation, summary](https://www.nao.org.uk/wp-content/uploads/2017/10/Investigation-WannaCry-cyber-attack-and-the-NHS.pdf#page=8)
- **Microsoft Exchange Server, 2021.** The U.S. Department of Justice reported that hundreds of web shells remained on U.S. servers at the end of March despite the release of patches and detection tools. When prior exposure could have led to compromise, have incident response record its assessment and any additional containment before declaring the risk closed. [DOJ announcement, April 13, 2021](https://www.justice.gov/archives/opa/pr/justice-department-announces-court-authorized-effort-disrupt-exploitation-microsoft-exchange)

## Exceptions and compensating controls

When patching would interrupt a sensitive system or lacks vendor approval, have the business risk owner approve a dated exception with Security and the service owner. Confirm an interim safeguard such as isolation, a vendor-supported mitigation, or reduced access. Record how it will be verified, who tracks the release or outage window, and when the service must be patched, replaced, or escalated for a new decision.

## References and framework mapping

- [NIST SP 1800-31, NCCoE enterprise patching practice guide](https://csrc.nist.gov/pubs/sp/1800/31/final)
- [Hardened Build Baselines and Configuration Drift](hardened-build-baselines-and-configuration-drift.md)

| Framework and exact ID | Outcome this guide supports |
| --- | --- |
| [NIST CSF 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) `PR.PS-02`, `ID.RA-07` | Maintain software in line with risk and assess, record, and track changes and exceptions. |
| [CIS Controls v8.1](https://www.cisecurity.org/controls/cis-controls-navigator) `7.3`, `7.4` | Automate timely deployment of operating system and application updates on covered assets. |
