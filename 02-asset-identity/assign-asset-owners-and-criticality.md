# Assign Asset Owners and Criticality

- **Owner** · IT Asset Management Lead
- **Published** · 2026-12-07
- **Last updated** · 2026-12-07

## Why it matters

An accountable owner and a defensible criticality tier help teams focus remediation and recovery on the systems whose failure would cause the most business harm.

## Action checklist

- [ ] **Start with business services and their dependencies.** Use the business impact analysis and asset inventory to trace each critical service to its underlying assets, shared platforms, and external services. Record the impact of losing availability, altering important records, or exposing sensitive data. Gather the tolerable disruption and approved workaround from the service owner. [Business Impact Analysis for Critical Services](../01-governance-risk/business-impact-analysis-for-critical-services.md) · [Inventory Devices, Workloads, Cloud Accounts, and SaaS](inventory-devices-workloads-cloud-accounts-and-saas.md)
- [ ] **Assign one accountable role for each asset or supported asset group.** Record the accountable owner, the team that operates the asset, and the escalation role. The owner confirms intended use, maintenance and lifecycle decisions, and coordination with dependent services. Owners of shared assets review priority and change windows with the services they support. Record who can accept residual risk using the organization's decision rights. [Risk Owners and Decision Rights](../01-governance-risk/risk-owners-and-decision-rights.md)
- [ ] **Set criticality from impact.** Have the asset owner and service owner agree on the tier and the scenario that drives it. Consider safety, confidentiality, integrity, availability, financial impact, and applicable obligations. Use the highest material impact across dependent services, taking into account tested workarounds and time limits. Record the service dependency, rationale, and review date.
- [ ] **Apply the tier to an operational decision.** Use the assigned tier when prioritizing maintenance, monitoring gaps, and restore order. Record supporting dependencies that must come up first and assign the decision to an accountable role. Revisit ownership and criticality before major migrations and after material changes in scope, availability needs, or data handled. [Set Recovery Time and Recovery Point Objectives](../05-incident-response-recovery/recovery-time-and-recovery-point-objectives.md)
- [ ] **Verify that owners can act.** Pick a critical service and a shared asset. Ask both owners to explain how disruption would affect the service and demonstrate where a remediation, change, or restore decision gets routed. Verify each critical dependency has an accepting owner or an escalated gap. Retain the owner acceptance, tier rationale, dependency trace, and dated gaps in the restricted inventory.

| Starter tier | Example decision |
| --- | --- |
| Critical | A shared identity service is essential to time-sensitive operations and its recovery must precede dependent services. Treat it as critical and verify the restore order with both owner teams. |
| Elevated | An internal workflow can operate temporarily through a tested work queue with known capacity. Record how long the workaround works and who starts it. |
| Standard | A replaceable low-sensitivity tool can be interrupted within accepted limits. Maintain its owner and basic recovery path and revisit the tier if its use expands. |

Ask the owners of shared platforms what would happen if several teams needed the fallback at once. Record the first constraint, such as support capacity or a dependency needed to activate it.

## Real-world precedent

- **TSB, 2018.** The UK Financial Conduct Authority and Prudential Regulation Authority described widespread disruption after TSB's IT migration and fined the bank a combined £48.65 million in 2022 for operational risk management and governance failures. Before a critical migration, confirm who owns each affected service, who can halt rollout, and how the team will judge a rollback against service impact. [FCA enforcement announcement, December 20, 2022](https://www.fca.org.uk/news/press-releases/tsb-fined-48m-operational-resilience-failings)
- **Synnovis, 2024.** The UK National Cyber Security Centre reported that a ransomware attack on the pathology supplier delayed outpatient appointments and elective procedures. Trace essential workflows through shared dependencies and have their owners test whether the fallback can handle demand within tolerable time limits. [NCSC Annual Review 2024, Chapter 1](https://www.ncsc.gov.uk/collection/ncsc-annual-review-2024/chapter-01)

## Exceptions and compensating controls

If an acquired or shared asset has disputed ownership, have the business risk owner assign an interim accountable role and approve a conservative tier. Preserve existing controls, restrict discretionary changes, and confirm recovery and escalation coverage. Set a deadline for the responsible leadership role to settle ownership and have the new owner confirm or revise the tier.

## References and framework mapping

- [NIST IR 8286D Update 1 on risk prioritization using business impact analysis](https://csrc.nist.gov/pubs/ir/8286/d/upd1/final)
- [NIST SP 1800-5 on IT asset management](https://csrc.nist.gov/pubs/sp/1800/5/final)
- [Inventory and Tier Cybersecurity Suppliers](../06-culture-vendors/supplier-inventory-and-tiering.md)

| Framework and exact ID | Outcome this guide supports |
| --- | --- |
| [NIST CSF 2.0](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258) `ID.AM-05`, `GV.RR-02` | Prioritize assets by organizational impact and criticality, and establish and communicate accountable roles and decision authority. |
| [CIS Controls v8.1](https://www.cisecurity.org/controls/cis-controls-navigator) `1.1` | Keep the enterprise asset owner and department associated with the asset inventory record. |
