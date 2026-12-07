# Inventory and Tier Cybersecurity Suppliers

- **Owner** · Third-Party Risk Lead
- **Published** · 2026-12-06
- **Last updated** · 2026-12-06

## Why it matters

A service-level supplier inventory helps leadership prioritize reviews and backup plans for dependencies that could interrupt critical operations or expose sensitive data.

## Action checklist

- [ ] **Start with critical business services.** Ask the service owners to trace who hosts, supports, connects to, and receives data from each service. Include cloud and SaaS providers, installed software vendors, managed services, contractors, free tools, and known subcontractors that are material to security or continuity. Use the business impact analysis to work backward from the maximum tolerable disruption. [Business Impact Analysis for Critical Services](../01-governance-risk/business-impact-analysis-for-critical-services.md)
- [ ] **Reconcile independent records.** Compare the procurement and contract list with application, identity, and cloud inventories. Ask service owners about directly purchased tools, file exchanges, and suppliers that use a shared platform. Create a record for each distinct service and link related records to the same supplier. Send unmatched records to the responsible business function for confirmation and track each gap to closure.
- [ ] **Record the details used for decisions.** Capture service purpose and status, accountable internal role, dependent business services, data classes and access scope, known material subcontractors or shared platforms, the available fallback, and the next review and renewal dates. Link the contract and technical evidence from the restricted inventory. Keep the summary at the level needed to find the right owner and assess impact.
- [ ] **Tier the approved or proposed use.** Have the owner and Third-Party Risk Lead apply the highest matching tier below and record what drove the decision. Ask whether a single supplier or underlying platform could interrupt several important services at once. The tier sets review depth, approval, and oversight expectations. It should reflect business impact and access even for a free tool or a small contract.
- [ ] **Prove the inventory works.** Pick at least one critical workflow and trace its dependencies back to supplier records, decision owners, recovery assumptions, and next review dates. Sample a contractor and a SaaS integration to see whether identity and procurement records agree. Retain the dated reconciliation summary, tier decisions, and a gap list with owners and due dates. Refresh the inventory at least annually and reassess affected records when access, data use, ownership, underlying platforms, or service scope changes. [CIS Controls v8.1, Safeguards 15.1 and 15.3](https://www.cisecurity.org/controls/CIS-controls-navigator)

| Starter tier | Apply when | Example |
| --- | --- | --- |
| Critical | Loss exceeds a critical service's tolerable disruption before a tested workaround is available, or the supplier handles highly sensitive data or holds broad privileged access. | A managed identity provider supports several essential workflows. |
| Elevated | The service has scoped access or processes confidential business data, or an outage causes material disruption with an available workaround. | A support platform handles internal case records and has a tested export. |
| Standard | The approved use is limited to public or low-sensitivity information, has minimal connectivity, and has an available substitute. | A replaceable tool generates diagrams from public inputs. |

For the first review, group critical records by their underlying identity, hosting, or delivery platform. If two fallback options depend on the same platform, ask the service owner to test an independent path.

## Real-world precedent

- **Maximus, 2023.** The company reported suspected unauthorized access to files containing personal information in MOVEit, a tool it used to share data, including with government customers. Its July filing gave a preliminary estimate of about $15 million for investigation and remediation. During reconciliation, ask each critical service owner to identify file-transfer tools and the data that actually passes through them. [Maximus Form 8-K, July 26, 2023](https://www.sec.gov/Archives/edgar/data/1032220/000103222023000061/mms-20230726.htm)
- **Fastly, 2021.** Fastly reported that a global outage caused errors across 85% of its network and that 95% was operating normally within 49 minutes. Verify that critical services can meet their outage tolerance when they share a delivery provider and that their fallback has independent dependencies. [Fastly outage report, June 8, 2021](https://www.fastly.com/blog/summary-of-june-8-outage)

## Exceptions and compensating controls

If a material dependency is still unconfirmed, have the business risk owner approve a temporary tier, assign a provisional owner, and set an expiry date. Use the more protective tier while evidence is pending, limit new access or data sharing, and validate a fallback for an essential service. At expiry, confirm the record or escalate the outstanding risk for a new decision.

## References and framework mapping

- [NIST SP 1305 on cybersecurity supply chain risk management](https://csrc.nist.gov/pubs/sp/1305/final)
- [NIST SP 800-161 Rev. 1 Update 1 on cybersecurity supply chain risk management practices](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final)
- [UK NCSC supply chain security guidance](https://www.ncsc.gov.uk/collection/supply-chain-security)

| Framework and exact ID | Outcome this guide supports |
| --- | --- |
| [NIST CSF 2.0](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258) `GV.SC-04`, `ID.AM-04` | Identify suppliers and rank them by criticality. Maintain a current inventory of the services suppliers provide. |
| [CIS Controls v8.1](https://www.cisecurity.org/controls/CIS-controls-navigator) `15.1`, `15.3` | Maintain an inventory with a responsible internal contact for each provider and classify providers using consistent criteria. |
