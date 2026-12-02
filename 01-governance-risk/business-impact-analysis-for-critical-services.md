# Business Impact Analysis for Critical Services

- **Owner** · Business Continuity Lead
- **Published** · 2026-12-01
- **Last updated** · 2026-12-01

## Why it matters

A business impact analysis shows which services need to be protected or restored first and which delays would cause unacceptable harm.

## Action checklist

- [ ] **Start with a service people depend on.** Use the outcomes from the [security charter](security-charter-and-executive-sponsorship.md). Ask the service owner what the service delivers and who depends on it. Bring in operations, finance, technology, continuity, and any supplier liaison who can validate the impacts or recovery assumptions.
- [ ] **Measure disruption over time.** Use service-relevant checkpoints such as two hours, one business day, and three business days. Estimate customer, safety, operational, and financial consequences. Record the volumes, deadlines, past disruptions, or owner estimates behind the assessment. Identify uncertainty and ask legal or privacy to confirm any relevant obligations.
- [ ] **Record the dependencies and fallback capacity.** Include identity, data, applications, people, facilities, and suppliers. For shared services, identify which recoveries depend on them. Test how long a workaround can run, how much work it handles, and how staff will reconcile the backlog.
- [ ] **Set downtime and data tolerances with the owner.** Record the maximum tolerable downtime for the business process. Set a recovery time objective that leaves room for verification and any necessary catch-up work within the business tolerance. Set a recovery point objective that tells recovery teams how far back the recovered data can be. Mark objectives as pending validation until a test shows they can be met. These terms are defined in the NIST contingency planning guide. [NIST SP 800-34 Rev. 1, section 3.2](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-34r1.pdf#page=31)

| Example service | Impact and tolerance | Recovery priorities and test |
| --- | --- | --- |
| Order dispatch | After eight hours the service starts missing same-day carrier commitments. The owner targets a four-hour restore and can tolerate up to one hour of missing order data. | Restore sign-in and order data before dispatch. Reconcile orders held offline and complete a test dispatch within the remaining window. |

- [ ] **Get approval and hand the results to recovery teams.** Keep a dated service record with its owner, impact timeline, dependencies, restore order, assumptions, recovery objectives, and open gaps. Ask the service and recovery owners to walk through a simulated outage and explain what comes back first and when to switch to a fallback. Log any target the team cannot demonstrate as a risk with a named owner and due date. Update the analysis after material service changes and compare its assumptions with exercises or real outages.

## Real-world precedent

- **WannaCry and the NHS, 2017.** The UK's National Audit Office reported that NHS England identified 6,912 cancelled appointments and estimated that the total exceeded 19,000. Measure what a disruption stops the organization from delivering and include delayed work that must be recovered. [National Audit Office investigation](https://www.nao.org.uk/reports/investigation-wannacry-cyber-attack-and-the-nhs/)
- **Delta Air Lines, 2024.** Delta reported about 7,000 flight cancellations over five days after the CrowdStrike outage and estimated a direct revenue impact of about $380 million. Ask which shared suppliers and internal services could interrupt several workflows at once, and how long their fallbacks can handle demand. [Delta September 2024 Form 10-Q](https://www.sec.gov/Archives/edgar/data/27904/000002790424000012/dal-20240930.htm)

## Exceptions and compensating controls

- **Impact data is incomplete.** The service owner can approve a provisional range and a conservative recovery priority. Name the role that will verify the figures, log assumptions, and set a review date. Exercise the highest credible impact while gathering evidence.
- **A supplier recovery target is unavailable.** Record a dependency gap with the supplier liaison as owner. Have the business owner approve a fallback for the interim period and set a date to test it and review supplier evidence.

## References and framework mapping

- [NIST IR 8286D Update 1 on using BIA to prioritize and respond to risk](https://csrc.nist.gov/pubs/ir/8286/d/upd1/final)
- [NIST SP 800-34 Rev. 1 contingency planning guidance and sample BIA materials](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final)
- [NIST CSF 2.0 Core](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258)
- [Ransomware tabletop exercise for testing recovery assumptions](../05-incident-response-recovery/ransomware-tabletop-exercise.md)

| Framework | ID | How this guide supports the outcome |
| --- | --- | --- |
| NIST CSF 2.0 | GV.OC-04 | Identify critical services and what their customers or other external stakeholders depend on. |
| NIST CSF 2.0 | GV.OC-05 | Document upstream dependencies and give the results to recovery teams. |
| NIST CSF 2.0 | ID.AM-05 | Rank enabling assets by service criticality and the impact of their loss. |
| NIST CSF 2.0 | RC.RP-04 | Carry critical functions and service tolerances into decisions about phased recovery. |
