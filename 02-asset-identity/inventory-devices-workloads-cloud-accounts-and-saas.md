# Inventory Devices, Workloads, Cloud Accounts, and SaaS

- **Owner** · IT Asset Management Lead
- **Published** · 2026-12-07
- **Last updated** · 2026-12-07

## Why it matters

A current asset inventory tells teams what they must patch, monitor, recover, and include when assessing the impact of an incident.

## Action checklist

- [ ] **Define what the inventory covers.** Start with the assets supporting critical business services. Include endpoints, servers, network and connected devices, cloud accounts and subscriptions, workloads, and SaaS tenants. Cover production, non-production, and acquired environments. Name the team that can confirm each source's scope and record known exclusions as coverage gaps. [Business Impact Analysis for Critical Services](../01-governance-risk/business-impact-analysis-for-critical-services.md)
- [ ] **Use independent sources to establish coverage.** Collect authoritative exports from device management, cloud organization and resource inventories, workload orchestration, and approved SaaS administration. Compare them with purchase records, the supplier register, identity integrations, and approved network observations where safe. For cloud sources, record which accounts, regions, and resource types actually report. [Inventory and Tier Cybersecurity Suppliers](../06-culture-vendors/supplier-inventory-and-tiering.md)
- [ ] **Normalize records and keep their history.** Store the source and stable identifier, asset class, environment, accountable role or assignment queue, business service, authorization status, last seen time, and last verified date. Use the device or provider identifier within its source and tenant. Keep a link to the deployment for short-lived instances so repeated replacement preserves ownership and coverage history. Keep sensitive identifiers and underlying evidence in the restricted inventory.
- [ ] **Investigate gaps and lifecycle changes.** Flag unmatched active assets, expected accounts that stopped reporting, duplicates, and records approaching their freshness limit. Confirm the identity and use with the responsible team and open a dated action for assets that are unknown or unauthorized. Confirm retirement with the owner and source evidence before closing the asset record. Use purchase, provisioning, tenant creation, and retirement events to keep the inventory current between reconciliations.
- [ ] **Verify the baseline and schedule reconciliation.** Trace one critical service from its inventory record to its device or workload, cloud account, and SaaS dependencies where applicable. Reconcile the expected account and tenant list against reporting sources. Add and retire an approved test asset to verify both transitions. Retain the dated source coverage, unresolved discrepancies with owners and due dates, and the reconciliation results. [NIST SP 1800-5, IT Asset Management](https://csrc.nist.gov/pubs/sp/1800/5/final)

| Asset scope | A comparison that catches gaps |
| --- | --- |
| Devices and local servers | Match management or virtualization records to purchase records and approved discovery observations. Flag recently seen assets with no confirmed status. |
| Cloud accounts and workloads | Compare the account or subscription register with collecting accounts and regions. Link runtime resources to the deployment record and check the resource types covered by the export. |
| SaaS services | Compare procurement and supplier records with tenant administration and identity integrations. Ask service owners about direct purchases and SaaS with local sign-in. |

Report freshness by source. A current device export can coexist with a stale cloud feed. Show the latest successful collection and the expected coverage for each source so the team can find the blind spot quickly.

## Real-world precedent

- **Equifax, 2017.** A U.S. House staff report found that Equifax lacked a comprehensive, current asset and software inventory at the time of the breach, which the report said affected about 148 million consumers. Ask the patch owner to trace a representative known software component back to every in-scope deployment that depends on it. [House Oversight staff report, asset inventory findings](https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf#page=70)
- **Microsoft, 2024 disclosure.** Microsoft reported that compromise of an account in a legacy test tenant led to access to a small portion of its corporate email accounts and theft of some emails and attachments. Reconcile old test tenants and flag any trust or integration linking them to production or corporate services. [Microsoft Security Response Center disclosure, January 19, 2024](https://www.microsoft.com/en-us/msrc/blog/2024/01/microsoft-actions-following-attack-by-nation-state-actor-midnight-blizzard)

## Exceptions and compensating controls

If a managed service or sensitive environment restricts automated collection, have the service risk owner approve a time-limited alternate source, such as a dated provider export or a documented manual inventory. Record unsupported asset classes, restrict changes to approved paths, and compare a sample with available independent evidence. Set a review date for restoring collection or confirming the alternate method still provides sufficient coverage.

## References and framework mapping

- [NIST NCCoE IT Asset Management implementation guide](https://www.nccoe.nist.gov/publication/1800-5/)
- [AWS Config multi-account and multi-Region aggregation](https://docs.aws.amazon.com/config/latest/developerguide/aggregate-data.html)
- [Microsoft Azure Resource Graph overview](https://learn.microsoft.com/en-us/azure/governance/resource-graph/overview)

| Framework and exact ID | Outcome this guide supports |
| --- | --- |
| [NIST CSF 2.0](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258) `ID.AM-01`, `ID.AM-02`, `ID.AM-08` | Maintain hardware, software, system, and service inventories and keep their records current through lifecycle changes. |
| [CIS Controls v8.1](https://www.cisecurity.org/controls/cis-controls-navigator) `1.1`, `2.1` | Maintain detailed enterprise device and installed software inventories with current identification and use information. |
