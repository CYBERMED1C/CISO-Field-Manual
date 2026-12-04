# Recovery Time and Recovery Point Objectives

- **Owner** · Business Continuity Lead
- **Published** · 2026-12-03
- **Last updated** · 2026-12-03

## Why it matters

Agreed recovery targets tell teams how soon essential work must resume and how much data loss the business can tolerate.

## Action checklist

- [ ] **Start with a critical service and a disruption scenario.** Use the [business impact analysis](../01-governance-risk/business-impact-analysis-for-critical-services.md) to identify the service owner, affected workflows, peak periods, and upstream dependencies. Ask the owner to confirm the latest acceptable time for recovering the business process and describe when a manual fallback loses capacity or creates a backlog.
- [ ] **Approve a time target and a data target.** Set a recovery time objective (RTO) for restoring the required system or service capabilities. Set a recovery point objective (RPO) for the point before the disruption to which data must be recoverable. Budget time for security checks, service validation, and any remaining backlog before the business reaches its maximum tolerable downtime. Review the definitions and worked examples in section 3.2 of the contingency planning guide. [NIST SP 800-34 Rev. 1](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-34r1.pdf#page=31)
- [ ] **Write down what starts and stops each measurement.** Use a defined disruption time as the start for measuring service recovery. Stop when the agreed business functions pass their checks at the required capacity. Compare the disruption time with the latest verified recoverable business record to measure the data-loss window. For suspected corruption, record the trusted recovery point and the uncertainty about when corruption began.
- [ ] **Check whether the dependencies can meet the targets.** Assign a time budget and accountable role for each dependency in the restore sequence. Include identity, suppliers, protected recovery copies, and validation. Compare the required upstream capacity and data freshness with the latest test evidence. Ask the service owner to open a treatment decision for any gap and record the approved interim fallback.
- [ ] **Exercise the targets and keep the result.** Use a documented scenario and run through restoration and handoff. Record timestamps, the recovered point, failed checks, backlog capacity, decisions, and remediation owners. Have the service owner and Recovery Lead approve the measured outcome. Recheck targets after a dependency change, a missed exercise, or a real disruption.

| Illustrative measure | Target and observed outcome |
| --- | --- |
| Business tolerance | The process can accept eight hours of disruption. The team also confirms a way to complete queued orders within that window. |
| RTO | Target is four hours. The disruption starts at 09:00 and the required business checks pass at 12:15, giving a measured recovery time of three hours and 15 minutes. |
| RPO | Target is one hour. The latest verified recoverable transaction is at 08:35, giving a 25-minute gap against the 09:00 disruption. |

## Real-world precedent

- **Clorox, 2023.** The company reported using manual ordering and processing after it took affected systems offline. Order processing slowed and product availability problems increased. When using a manual workaround, measure what staff can actually process and decide who owns reconciliation. [Clorox September 2023 Form 8-K](https://www.sec.gov/Archives/edgar/data/21076/000120677423001133/clx4242401-8k.htm)
- **AutoNation, 2024.** Following the CDK service outage, AutoNation reported restoring core management-system access as of June 29, with certain ancillary systems and integrations restored by the end of July. Name the capabilities that count toward each recovery stage and track the remaining dependencies. [AutoNation 2024 Form 10-K](https://www.sec.gov/Archives/edgar/data/350698/000035069825000029/an-20241231.htm)

## Exceptions and compensating controls

- **A supplier cannot demonstrate a required target.** Have the service owner document the gap, test an independent fallback where feasible, and route the residual risk to the designated approver. Set a date to obtain evidence or review alternative arrangements.
- **The latest trusted recovery point exceeds the RPO.** The incident commander and service owner can seek an authorized decision about restoring older records and reconciling the missing interval. Record the affected workflow, expected data gap, verification plan, and the next review time.

## References and framework mapping

- [NIST SP 800-34 Rev. 1 on recovery objectives and contingency planning](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final)
- [NIST IR 8286D Update 1 on business impact analysis and risk prioritization](https://csrc.nist.gov/pubs/ir/8286/d/upd1/final)
- [NIST CSF 2.0 Core](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258)
- [CIS Controls v8.1 Navigator](https://www.cisecurity.org/controls/cis-controls-navigator)

| Framework | ID | How this guide supports the outcome |
| --- | --- | --- |
| NIST CSF 2.0 | RC.RP-02 | Scope and prioritize the steps needed to meet the approved service targets. |
| NIST CSF 2.0 | RC.RP-04 | Apply the critical mission, capacity, and data-loss criteria to recovery decisions. |
| CIS Controls v8.1 | 11.1 | Define recovery priorities, scope, owners, and objectives in the recovery process. |
