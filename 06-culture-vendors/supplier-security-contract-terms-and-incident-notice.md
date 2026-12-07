# Set Supplier Security Terms and Incident Notice

- **Owner** · Procurement Lead
- **Published** · 2026-12-06
- **Last updated** · 2026-12-06

## Why it matters

Clear supplier terms give the business time to act on incidents and a way to verify data protection, recovery, and exit commitments before operations depend on them.

## Action checklist

- [ ] **Translate the assessment into obligations.** Have Procurement, Security, and Legal confirm the exact service and use covered by the agreement, review applicable obligations with Privacy when relevant, and assign which party owns each control. Use the supplier assessment to identify which terms must be met before purchase or activation. Put commitments for material subcontractors in scope and confirm how changes to them are reported and reviewed. [Assess Supplier Security Before Purchase or Access](prepurchase-supplier-security-assessment.md)
- [ ] **Define when notice starts and what it contains.** Agree on a clear trigger for suspected or confirmed incidents that could materially affect the contracted service or data, when the clock starts, a maximum time to first notice, and an update cadence. Choose a deadline that leaves room for your organization to investigate and meet applicable obligations. Designate primary and backup incident channels. Require the initial notice to identify the affected service, known impact, open questions, protective steps, and the owner and time for the next update.
- [ ] **Write terms that each side can verify.** Assign the supplier and customer responsibilities in the agreement or a signed schedule. Record required evidence and how material deficiencies are escalated. Give the response team a way to request lawful evidence preservation and coordinated updates. Use business recovery targets to set service restoration and data-loss expectations, then state what the supplier must provide at exit. [Set Recovery Time and Recovery Point Objectives](../05-incident-response-recovery/recovery-time-and-recovery-point-objectives.md)
- [ ] **Check the signed agreement before activation.** Compare each applicable requirement with the signed version, including incorporated terms, order of precedence, and the service covered. Have Legal or Privacy resolve applicable mandatory terms and Procurement record signed evidence or a permitted, time-limited exception. Link the agreed obligations, supplier tier, owners, and renewal date in the restricted supplier record.
- [ ] **Test how the terms work.** Use an agreed simulated event with a material supplier. Verify the first notice can reach the response function through both designated channels, the notice clock and update owner are clear, and the team can coordinate a request for evidence. Retain the timed exercise record, gaps, owners, and closure dates. Review terms at renewal and after material changes. [Incident Command and Escalation](../05-incident-response-recovery/incident-command-and-escalation.md)

| Requirement | Acceptance evidence |
| --- | --- |
| Access, data scope, and assurance | The agreement specifies access limits, approved handling and retention, who supplies assurance evidence, and how the owner verifies it. |
| Incident notification and cooperation | A simulation shows that an early notice with known facts and uncertainties reaches the right role during an outage and that both parties agree on the next update and evidence request process. |
| Continuity and exit | A recovery record or test shows the stated service objectives can be met. A handover test shows how the customer exports data and how both parties verify access revocation and return or deletion, with any lawful retention limits recorded. |

Practice with an initial notice that has an uncertain scope. Have the supplier and incident commander agree on what they know, which decisions can proceed, and when the next update is due.

## Real-world precedent

- **Blackbaud, 2020.** The FTC alleged that Blackbaud first notified customers two months after detecting its breach and gave an inaccurate picture of the impact in its initial notice. The FTC finalized its order in 2024. Test whether your supplier can send an early, scoped notice and correct it as evidence changes. [FTC complaint, paragraphs 12–15](https://www.ftc.gov/system/files/ftc_gov/pdf/2023181_blackbaud_final_consent_package.pdf#page=3) · [FTC case record and final order](https://www.ftc.gov/legal-library/browse/cases-proceedings/2023181-blackbaud-inc)
- **North Memorial Health Care, 2016.** HHS reported a $1.55 million settlement over potential HIPAA violations, including failure to implement a business associate agreement with a major contractor and to perform an organization-wide risk analysis. Check that the signed agreement covers the party and service with the actual access before enabling it. [HHS Office for Civil Rights settlement summary](https://www.hhs.gov/hipaa/for-professionals/compliance-enforcement/agreements/north-memorial-health-care/index.html)

## Exceptions and compensating controls

If a supplier's standard terms leave a negotiable requirement open, have the accountable risk owner approve a limited use case after Procurement, Security, and Legal review the gap. Minimize data or access, use a tested alternative for time-sensitive work, and set an expiry before reliance expands. At expiry, obtain the required term or decide how to reduce or end the dependency. Route legally required terms through Legal or Privacy before activation.

## References and framework mapping

- [NIST SP 1305 on cybersecurity supply chain risk management](https://csrc.nist.gov/pubs/sp/1305/final)
- [NIST SP 800-161 Rev. 1 Update 1 on cybersecurity supply chain risk management practices](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final)
- [UK NCSC supply chain security guidance](https://www.ncsc.gov.uk/collection/supply-chain-security)

| Framework and exact ID | Outcome this guide supports |
| --- | --- |
| [NIST CSF 2.0](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258) `GV.SC-05`, `GV.SC-08`, `GV.SC-10` | Integrate supply chain security requirements into agreements, include suppliers in incident readiness and response, and plan for activities after the agreement ends. |
| [CIS Controls v8.1](https://www.cisecurity.org/controls/CIS-controls-navigator) `15.4` | Specify and review supplier security requirements, including notification and data disposal commitments, in enforceable agreements. |
