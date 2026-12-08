# Map Sensitive Data Stores and Flows

- **Owner** · Data Governance Lead
- **Published** · 2026-12-07
- **Last updated** · 2026-12-07

## Why it matters

Knowing where sensitive data is stored, copied, and sent helps teams limit unnecessary disclosure, identify affected services during incidents, and verify that handling matches approved uses.

## Action checklist

- [ ] **Pick a workflow and define its boundary.** Start with a critical service that handles sensitive data and identify its business and data owners. Trace the workflow from collection through processing, sharing, storage, and disposal. Use asset and supplier inventories to include legacy systems, SaaS platforms, and managed services. Expand coverage by workflow so each map has an accountable owner. [Inventory Devices, Workloads, Cloud Accounts, and SaaS](inventory-devices-workloads-cloud-accounts-and-saas.md) · [Inventory and Tier Cybersecurity Suppliers](../06-culture-vendors/supplier-inventory-and-tiering.md)
- [ ] **Inventory the stores and copies.** Record the system or logical store, data category, business purpose, accountable role, zone or region when material, and where approved handling and retention are defined. Include archives, backups, analytics stores, logs, exports, and non-production copies where they hold sensitive data. Use metadata and category labels to describe the records and keep the mapping in an access-controlled location.
- [ ] **Describe each material flow.** Record its source and destination, direction, data categories, purpose, responsible role, transfer or processing method at an appropriate level, and whether it crosses a service or supplier boundary. Mark each flow's approval state and when it was last observed. Ask Privacy or Legal to confirm applicable obligations for external or cross-border processing.
- [ ] **Check the map against approved evidence.** Compare it with integration settings, service descriptions, data catalog entries, and approved evidence of destinations. Trace a synthetic record through an authorized test and confirm which system receives the expected data categories. Verify that outbound transfers match the documented destination and purpose. Route unexpected copies or destinations to the owner and Security or Privacy for review.
- [ ] **Sign off and revisit on change.** Ask the data owner and service owner to confirm the map and record the date, evidence, and unresolved transfers with owners and due dates. Add a comparison of approved and proposed flows to release or supplier reviews when a new integration, export, analytics service, or data use changes the boundary. Review the map at least annually and after significant changes. [CIS Controls v8.1, Safeguards 3.2 and 3.8](https://www.cisecurity.org/controls/cis-controls-navigator)

| Often missed | What to verify |
| --- | --- |
| Analytics and embedded integrations | Review which fields reach each external destination and when the integration runs. Use an approved synthetic event to confirm whether restricted categories appear. |
| Support and batch exports | Confirm who can export sensitive data, the approved recipient or destination, and how temporary copies are handled. |
| Backups and non-production copies | Confirm who owns each copy, the approved purpose, when it is removed or replaced, and what verification is available. |

Walk the workflow with someone from Support or Operations. Ask where information goes when normal processing fails. Add any material manual handoffs or temporary copies to the map and check that the approved purpose still applies.

## Real-world precedent

- **GoodRx, 2023.** The FTC alleged that GoodRx disclosed consumers' health information to third-party advertising platforms without authorization. A federal consent order required a $1.5 million civil penalty and imposed restrictions on disclosure. Verify what data actually reaches analytics and advertising destinations as part of release approval. [FTC complaint announcement](https://www.ftc.gov/news-events/news/press-releases/2023/02/ftc-enforcement-action-bar-goodrx-sharing-consumers-sensitive-health-info-advertising) · [U.S. Department of Justice announcement of the entered order](https://www.justice.gov/archives/opa/pr/digital-healthcare-platform-ordered-pay-civil-penalties-and-take-corrective-action)
- **Marriott, 2018 discovery.** The UK ICO reported a compromise of Starwood systems that began before Marriott acquired Starwood in 2016 and was discovered in September 2018. The ICO imposed an £18.4 million penalty in 2020. When acquiring or retiring a system, verify where sensitive data remains, who can reach it, and how long the legacy environment stays in use. [ICO penalty notice, October 30, 2020](https://ico.org.uk/media2/migrated/2618524/marriott-international-inc-mpn-20201030.pdf#page=2)

## Exceptions and compensating controls

If a supplier or legacy system cannot yet provide enough evidence to verify a flow, have the data risk owner approve a bounded use after Security and Privacy review the gap. Limit the data categories and approved destinations, pause expanded uses, and set an expiry with a named follow-up role and required evidence. At expiry confirm the flow or escalate to restrict or stop it.

## References and framework mapping

- [UK ICO data mapping and recording guidance](https://ico.org.uk/for-organisations/advice-and-services/audits/data-protection-audit-framework/toolkits/records-management/data-mapping-and-recording/)
- [Assess Supplier Security Before Purchase or Access](../06-culture-vendors/prepurchase-supplier-security-assessment.md)

| Framework and exact ID | Outcome this guide supports |
| --- | --- |
| [NIST CSF 2.0](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258) `ID.AM-03`, `ID.AM-07` | Maintain representations of authorized internal and external data flows and an inventory of designated data and metadata. |
| [NIST Privacy Framework 1.0](https://www.nist.gov/system/files/documents/2020/01/16/NIST%20Privacy%20Framework_V1.0.pdf) `ID.IM-P8` | Map data actions and categories across participating systems, owners, and third parties. |
| [CIS Controls v8.1](https://www.cisecurity.org/controls/cis-controls-navigator) `3.2`, `3.8` | Maintain a sensitive data inventory and document flows that include service providers. |
