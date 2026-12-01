# Incident Command, Roles, and Escalation

- **Owner** · Incident Response Lead
- **Published** · 2026-11-30
- **Last updated** · 2026-11-30

## Why it matters

Named decision owners and a tested escalation path prevent missed handoffs from extending downtime or delaying urgent business decisions.

## Action checklist

- [ ] **Publish a one-page command roster.** Cover business hours and after-hours response. List the primary and backup for each role, the approved channel and its fallback, and the decisions each role can make. Record the roster in the response plan and keep a protected copy reachable if work email, chat, or sign-in is down.
- [ ] **Set authority before anyone is paged.** Agree on which reversible containment steps responders may take immediately within the plan, which actions require service-owner input, and who can authorize a major service interruption or accept an exception. Document the limits and notify the incident commander whenever delegated authority is used.

| Role | Decision or responsibility |
| --- | --- |
| Incident commander | Activates the response, sets immediate objectives and briefing cadence, assigns actions, and escalates decisions outside delegated authority. |
| Technical response lead | Validates scope, recommends or executes approved containment, and preserves relevant evidence. |
| Service owner and recovery lead | Explain customer and service dependencies, activate approved workarounds, and agree on the checks required before returning service. |
| Legal or privacy lead and communications lead | Assess reporting obligations and coordinate stakeholder updates through the authorized approval route. |
| Executive sponsor | Resolves resource conflicts and authorizes major service disruption or risk acceptance when required by policy. |
| Scribe | Tracks decisions, approvals, evidence references, and handoffs. |

- [ ] **Test the paging path end to end.** Send urgent triggers such as suspected ongoing privileged compromise or security-related critical-service disruption to the on-call responder. Define the acknowledgment limit and automatic fallback. For example, an exercise can give the primary 10 minutes to acknowledge, page the alternate at that point, and escalate to the duty manager at 15 minutes. Set real limits from your service needs and staffing. Give critical suppliers and managed responders a named internal liaison and a verified way to reach their incident team.
- [ ] **Open with a short briefing and a shared log.** Record the incident lead, current impact, observed facts, open questions, approved actions, and the next update time. Use timestamps with a time zone and point to evidence stored in an approved location. For a handoff, the incoming commander repeats the active priorities and explicitly accepts responsibility before the transfer goes in the log.
- [ ] **Prove the roster works when normal tools are unavailable.** Use the [ransomware tabletop](ransomware-tabletop-exercise.md). Simulate an unavailable primary and an outage of the normal collaboration service. Check that the alternate acknowledges within the agreed limit, the team opens the backup channel, and the commander obtains approval for a proposed high-impact action. Retain the paging timestamps, decision log, and corrective actions with owners and due dates.

## Real-world precedent

- **British Library, 2023.** The Library activated its crisis plan and convened separate committees to direct the strategic and operational response. The temporary command structure took precedence over routine management during the crisis. Exercise which decisions stay with the incident team and which go to executive leadership. [British Library Cyber Incident Review, section 3](https://www.bl.uk/files/v5dwkion/production/99206a2d1e9f07b35712b78f7d75fbb09560c08d.pdf/british-library-cyber-incident-review-8-march-2024.pdf#page=12)
- **Ireland's Health Service Executive, 2021.** The Conti ransomware incident disrupted healthcare services across Ireland. The HSE-commissioned review found gaps in written response planning and in rehearsing technical response and coordination at scale. Put a cross-department handoff and a backup approver into the exercise. [Independent post-incident review, finding FA1.KF13](https://about.hse.ie/api/v2/download-file/file_based_publications/conti_cyber_attack_on_the_hse_full_report.pdf/#page=54)

## Exceptions and compensating controls

- **A small team combines roles.** The executive sponsor can approve a combined roster. Assign a second role to review high-impact decisions and arrange external coverage for hours the team cannot staff. Record the approval and review it when staffing changes or at the next scheduled exercise.
- **The primary approver is unreachable.** Apply the documented emergency delegation for the specific action and time limit. Log the trigger, scope, rationale, and follow-up. Hand the decision back when the designated approver is available and review the delegation at the next incident briefing.

## References and framework mapping

- [NIST SP 800-61 Rev. 3 on incident response roles, preparation, and management](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [Australian Signals Directorate incident response planning guide and situation-report and incident-log templates](https://www.cyber.gov.au/publication/cyber-security-incident-response-planning-practitioner-guidance)
- [NIST CSF 2.0 Core](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258)
- [CIS Controls v8.1 Navigator](https://www.cisecurity.org/controls/cis-controls-navigator)

| Framework | ID | How this guide supports the outcome |
| --- | --- | --- |
| NIST CSF 2.0 | GV.RR-02 | Assign response roles, decision authority, and backups before an incident. |
| NIST CSF 2.0 | RS.MA-01 | Activate the response plan and name a liaison for coordination with relevant third parties. |
| NIST CSF 2.0 | RS.MA-04 | Define when urgent issues move to an alternate, duty manager, or executive sponsor. |
| NIST CSF 2.0 | RS.CO-02 | Route stakeholder notifications through identified decision and approval roles. |
| CIS Controls v8.1 | 17.1, 17.5, 17.6 | Designate incident handlers and key roles, then document and test primary and fallback communications. |
