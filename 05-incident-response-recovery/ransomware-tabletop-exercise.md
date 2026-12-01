# Ransomware Tabletop Exercise

- **Owner** · Incident Response Lead
- **Published** · 2026-11-30
- **Last updated** · 2026-11-30

## Why it matters

Rehearsing who can contain an incident, speak to customers, and approve recovery limits downtime and helps prevent an unsafe return to service under pressure.

## Action checklist

- [ ] **Book 60 minutes and choose one critical service.** Use an order, scheduling, or payment service and identify the people, systems, and suppliers it depends on. Invite incident response, IT and recovery, the service owner, legal or privacy, communications, and the executive who can accept business risk. Assign a facilitator to reveal prompts and a scribe to capture decisions.
- [ ] **Set the exercise rules.** Bring the response plan, business impact analysis, backup inventory, and recovery objectives. Work through decisions verbally and on paper with fictional data. Label exercise messages **EXERCISE ONLY**. Keep a copy of the exercise notes and role contacts available outside the service being simulated.
- [ ] **Agree on the recovery targets.** Use the service's documented objectives. For this scenario, the sample recovery time objective (RTO) is eight hours and the recovery point objective (RPO) is four hours. RTO is the target time to restore service. RPO is the acceptable amount of data loss measured in time.
- [ ] **Run the prompts in order.** Reveal one row at a time. For each decision, log the time, action, accountable role, approving role, evidence, and next checkpoint. Ask the team to show the relevant plan or describe where to find it.

| Elapsed time | What the facilitator reveals | What the team decides |
| --- | --- | --- |
| 0–10 min | A critical service stops processing requests. Several endpoints show unexpected file changes. The normal chat platform is unreliable. | Who leads, what severity is declared, which facts need confirmation, and which alternate channel the team will use. |
| 10–22 min | Similar activity appears on a system that supports the service. Broad isolation would also stop an unaffected customer workflow. | What to isolate, who can authorize it, which evidence to preserve as part of containment, and how the business will handle urgent work during the outage. |
| 22–34 min | An extortion message claims data was stolen. A customer asks whether its data was affected. | What is verified, who assesses notification obligations, who approves a holding update, and when the team will issue the next update. |
| 34–50 min | The newest backup has unverified integrity. The newest verified, isolated copy is 18 hours old, beyond the exercise's four-hour RPO. Recovery also depends on an identity service in the affected environment. | What evidence is needed to use a backup, how to provide a clean recovery environment and trusted access, who can accept a recovery target miss, and what must pass before reconnecting the service. |
| 50–60 min | The team can resume some workflows while others remain offline. | Who signs off on phased reopening, how to reconcile transactions recorded during downtime, and which gaps get corrected and retested. |

- [ ] **Practice one holding update.** Try “The order service is unavailable. We’re investigating and will share another update at 3 p.m.” Have legal and communications identify the approving role, audience, and next checkpoint.
- [ ] **Ask for proof before reopening.** Have the recovery lead specify how to verify the backup, restore it in a clean environment, validate trusted access, and run an end-to-end business transaction. Have the service owner say what would trigger a rollback. If the team assumes the newest backup is usable, ask which integrity evidence it would accept and who can provide it.
- [ ] **Score the decisions.** Mark a check complete when the team records an owner and a decision with its rationale.
  - [ ] Incident lead, severity, and alternate communications channel.
  - [ ] Isolation scope, approving role, evidence to preserve, and business fallback.
  - [ ] Verified facts, notification owner, and next communications checkpoint.
  - [ ] Backup choice, recovery target decision, and criteria for return to service.
- [ ] **Close the loop.** Keep the exercise decision log, scorecard, and short after-action summary. Give each gap one accountable role, a due date, and a way to verify the fix. Review progress within 30 days and rerun any missed containment or recovery decision after the fix.

## Real-world precedent

- **MGM Resorts International, 2023.** MGM reported that it shut down systems after detecting a cyber incident, disrupting operations at some properties. Its October filing estimated the incident would reduce third-quarter Adjusted Property EBITDAR by about $100 million across its Las Vegas Strip and regional operations. Ask what customer service continues during isolation and who can authorize the interruption. [MGM Form 8-K](https://www.sec.gov/Archives/edgar/data/789570/000119312523251667/d461062d8k.htm)
- **Ireland's Health Service Executive, 2021.** The Conti incident prompted an organization-wide IT shutdown and severely disrupted healthcare services. The independent review describes teams re-entering clinical information from paper after systems returned. Ask how the exercise team will record urgent work offline and reconcile it safely. [HSE-commissioned post-incident review](https://about.hse.ie/publications/conti-cyber-attack-on-the-hse-independent-post-incident-review/)
- **British Library, 2023.** The Library had secure copies of its digital collections. Recovery was delayed by the need to rebuild infrastructure, and a number of legacy applications were difficult to restore. Ask which identity, application, and infrastructure dependencies have to be rebuilt before a backup can bring the service back. [British Library Cyber Incident Review, pp. 2 and 8](https://www.bl.uk/files/v5dwkion/production/99206a2d1e9f07b35712b78f7d75fbb09560c08d.pdf/british-library-cyber-incident-review-8-march-2024.pdf)

## Exceptions and compensating controls

- **A required role is unavailable.** The Incident Response Lead can approve a role delegate with documented decision limits. Route simulated high-impact decisions to the executive sponsor for review and replay the affected decision with the missing role within 30 days.
- **A critical supplier cannot participate.** The service owner can approve a stand-in using exercise assumptions. Log each unverified supplier dependency, confirm the actual escalation path and recovery responsibilities with the supplier, and set a 30-day review date.

## References and framework mapping

- [NIST SP 800-84 on designing and evaluating exercises](https://csrc.nist.gov/pubs/sp/800/84/final)
- [NIST SP 800-61 Rev. 3 on incident response](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [NIST SP 800-34 Rev. 1 on contingency and recovery planning](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final)
- [CISA Tabletop Exercise Packages via HHS ASPR TRACIE](https://asprtracie.hhs.gov/technical-resources/resource/11044/cisa-tabletop-exercises-packages-cteps)
- [UK National Cyber Security Centre Exercise in a Box](https://www.ncsc.gov.uk/section/exercise-in-a-box/overview)
- [NIST Cybersecurity Framework 2.0 Core](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258)
- [CIS Controls v8.1 Navigator](https://www.cisecurity.org/controls/cis-controls-navigator)

| Framework | ID | Outcome practiced |
| --- | --- | --- |
| NIST CSF 2.0 | ID.IM-02 | Record exercise findings as owned corrective actions with deadlines and checks. |
| NIST CSF 2.0 | RS.MI-01 | Decide which systems to isolate and who can authorize containment. |
| NIST CSF 2.0 | RS.CO-02 | Rehearse stakeholder notification decisions, approvals, and communication channels. |
| NIST CSF 2.0 | RC.RP-03 | Decide what evidence is required to verify a backup before using it. |
| NIST CSF 2.0 | RC.RP-05 | Define the integrity and business checks required before confirming normal operations. |
| CIS Controls v8.1 | 17.7 | Exercise incident decisions, communications, and response workflows with the accountable roles. |
