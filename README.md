# CISO Field Manual

A checklist for building a cybersecurity program from scratch.

> [!IMPORTANT]
> **TLP:CLEAR**
>
> All included data was obtained from publicly available sources.

## Added today

### 2026-12-07 · Asset and Identity Management

- [Inventory devices, workloads, cloud accounts, and SaaS](02-asset-identity/inventory-devices-workloads-cloud-accounts-and-saas.md) · Reconcile asset sources and verify collection and lifecycle coverage.
- [Assign asset owners and criticality](02-asset-identity/assign-asset-owners-and-criticality.md) · Set accountable roles and use business impact to prioritize shared dependencies.
- [Map sensitive data stores and flows](02-asset-identity/map-sensitive-data-stores-and-flows.md) · Trace sensitive records, copies, and transfers and verify the approved destinations.

### 2026-12-06 · Culture and Vendors

- [Inventory and tier cybersecurity suppliers](06-culture-vendors/supplier-inventory-and-tiering.md) · Map service dependencies, assign owners, and prioritize supplier reviews.
- [Assess supplier security before purchase or access](06-culture-vendors/prepurchase-supplier-security-assessment.md) · Check in-scope evidence and verify approval before access or activation.
- [Set supplier security terms and incident notice](06-culture-vendors/supplier-security-contract-terms-and-incident-notice.md) · Agree on notice triggers, recovery expectations, and evidence at exit.

### 2026-12-05 · Monitoring and Detection

- [Priority log sources and collection coverage](04-monitoring-detection/priority-log-sources-and-collection-coverage.md) · Assign log owners and verify the events critical services need.
- [Centralize identity, endpoint, cloud, and network logs](04-monitoring-detection/centralize-identity-endpoint-cloud-and-network-logs.md) · Test event delivery, correlation, and recovery for missing feeds.
- [Log retention, access, and integrity rules](04-monitoring-detection/log-retention-access-and-integrity.md) · Set retention windows, restrict access, and verify evidence retrieval.

## First 90 days

| Target | Milestone |
| --- | --- |
| Day 30 | Approve the security charter, assess the impact of downtime for critical services, require phishing-resistant MFA for privileged access, and verify one critical restore. |
| Day 60 | Roll out endpoint and patch baselines, collect priority logs, and assign owners to high-risk suppliers. |
| Day 90 | Exercise incident response and recovery, review control coverage, and agree on the next quarter's risk priorities. |

## Sections

1. [Governance and Risk](01-governance-risk/README.md)
2. [Asset and Identity Management](02-asset-identity/README.md)
3. [Technical Defenses](03-technical-defenses/README.md)
4. [Monitoring and Detection](04-monitoring-detection/README.md)
5. [Incident Response and Recovery](05-incident-response-recovery/README.md)
6. [Culture and Vendors](06-culture-vendors/README.md)

Each checked topic links to its published implementation guide. [Daily guide template](templates/daily-note.md)
