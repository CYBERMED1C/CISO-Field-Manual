# Incident Severity and Declaration Criteria

- **Owner** · Incident Response Lead
- **Published** · 2026-11-30
- **Last updated** · 2026-11-30

## Why it matters

Clear declaration and severity criteria get the right people involved while there is still time to limit operational, financial, or customer impact.

## Action checklist

- [ ] **Define what triggers a declaration.** Start with credible evidence of unauthorized activity, suspected exposure of protected information, or disruption linked to a possible cyber incident. Give the on-call lead authority to provisionally declare when credible evidence and potential impact justify starting the response. Write down who can declare, when to escalate, and where to record the decision.
- [ ] **Triage every report against the same inputs.** Record the detection time, observed facts, source, affected service and dependencies, sensitive data at risk, whether harm is ongoing, and what remains unknown. Use the [business impact analysis checklist](../01-governance-risk/README.md#mandate-and-accountability) to identify service criticality and the impact of downtime. Give each material unknown a verification owner and next checkpoint.
- [ ] **Set local triggers and tie them to action.** Adapt this example after reviewing service tolerances, data obligations, available responders, and partner dependencies. Apply the highest credible trigger and document why it applies.

| Sample priority | Trigger | First action |
| --- | --- | --- |
| SEV 1 · Critical | Ongoing destructive activity, critical-service disruption tied to a suspected cyber incident, or a credible threat to safety. | Activate incident command immediately. Page the technical and service leads and involve leadership, communications, and legal or privacy as appropriate. |
| SEV 2 · Major | Credible compromise with potential restricted-data impact, or a supplier cyber incident already causing material business delays within critical-service tolerances. | Page the response lead, identify business dependencies and immediate safeguards, and set a near-term reassessment. |
| SEV 3 · Limited | Confirmed issue contained to a noncritical asset, with evidence supporting limited scope and business impact. | Assign a responder, confirm containment and scope, and document the next review. |

- [ ] **Schedule a review as soon as you set priority.** Agree on who can raise or lower it and at what time the next check is due. Raise it promptly when new evidence meets a higher threshold. Lower it when the incident commander records the evidence for containment and reduced impact. Have legal or privacy track any notification assessment and deadline alongside the response.
- [ ] **Test classification and escalation together.** Write fictional reports of a spreading endpoint disruption, an affected supplier with uncertain local impact, and a confirmed contained event. Have two responders independently record the declaration decision, priority, supporting facts, and first call. Resolve discrepancies using the criteria, then confirm the [command and escalation path](incident-command-and-escalation.md) works. Retain the exercise record, thresholds, escalation evidence, and corrective actions. Recheck the criteria after major service changes and at the scheduled annual review.

## Real-world precedent

- **Change Healthcare, 2024.** UnitedHealth Group reported isolating affected systems after detecting the incident on February 21. DaVita separately reported an interruption to claims submissions through Change Healthcare and a significant cash-flow reduction during the affected period. Test which downstream delays and cash-flow effects cause a supplier incident to move up a tier. [UnitedHealth Group Form 8-K](https://www.sec.gov/Archives/edgar/data/731766/000073176624000045/unh-20240221.htm), [DaVita Form 10-Q](https://www.sec.gov/Archives/edgar/data/927066/000092706624000128/dva-20240630.htm)
- **SolarWinds supply-chain compromise, 2020.** The GAO documented that CISA directed federal civilian agencies to isolate or shut down equipment running affected versions. Set a threshold for escalating a verified supplier warning when the affected product is present and local impact still needs assessment. [U.S. GAO report on the federal response](https://www.gao.gov/assets/720/718495.pdf#page=28)

## Exceptions and compensating controls

- **Supplier scope cannot be confirmed quickly.** The incident commander can set a provisional priority using verified business symptoms and supplier notices. Assign a service owner to confirm dependencies, prepare the approved workaround, and review the priority at a stated time.
- **A high-impact decision falls outside delegated authority.** Use the backup approver in the escalation plan and record the referral time, temporary safeguards, and next review. The incident commander retains coordination until the authorized role records the decision.

## References and framework mapping

- [NIST SP 800-61 Rev. 3 on triage, prioritization, and declaration](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [Australian Signals Directorate practitioner guidance on incident classification and escalation](https://www.cyber.gov.au/publication/cyber-security-incident-response-planning-practitioner-guidance)
- [Ransomware tabletop exercise for testing an initial declaration](ransomware-tabletop-exercise.md)
- [NIST CSF 2.0 Core](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258)
- [CIS Controls v8.1 Navigator](https://www.cisecurity.org/controls/cis-controls-navigator)

| Framework | ID | How this guide supports the outcome |
| --- | --- | --- |
| NIST CSF 2.0 | DE.AE-08 | Define the evidence and authority needed to declare an incident. |
| NIST CSF 2.0 | RS.MA-02 | Validate reports using source, scope, impact, and the next evidence check. |
| NIST CSF 2.0 | RS.MA-03 | Prioritize declared incidents using observable triggers and service tolerances. |
| NIST CSF 2.0 | RS.MA-04 | Escalate response when a higher threshold or an authority limit is reached. |
| CIS Controls v8.1 | 17.9 | Establish and regularly review thresholds that distinguish an event from an incident. |
