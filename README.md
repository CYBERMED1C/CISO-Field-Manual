# CISO Field Manual

A checklist for building a cybersecurity program from scratch.

> [!IMPORTANT]
> **TLP:CLEAR**
>
> All included data was obtained from publicly available sources.

## Added today

### 2026-12-05 · Monitoring and Detection

- [Priority log sources and collection coverage](04-monitoring-detection/priority-log-sources-and-collection-coverage.md) · Assign log owners and verify the events critical services need.
- [Centralize identity, endpoint, cloud, and network logs](04-monitoring-detection/centralize-identity-endpoint-cloud-and-network-logs.md) · Test event delivery, correlation, and recovery for missing feeds.
- [Log retention, access, and integrity rules](04-monitoring-detection/log-retention-access-and-integrity.md) · Set retention windows, restrict access, and verify evidence retrieval.

### 2026-12-04 · Technical Defenses

- [Device management and disk encryption](03-technical-defenses/device-management-and-disk-encryption.md) · Verify enrollment, storage protection, and recovery before granting sensitive access.
- [Hardened build baselines and configuration drift](03-technical-defenses/hardened-build-baselines-and-configuration-drift.md) · Version secure settings, stage changes, and test drift detection.
- [Endpoint protection and coverage](03-technical-defenses/endpoint-protection-and-coverage.md) · Measure effective coverage and verify that alerts reach responders.

### 2026-12-03 · Incident Response and Recovery

- [Recovery time and recovery point objectives](05-incident-response-recovery/recovery-time-and-recovery-point-objectives.md) · Set time and data-loss targets and measure them in a recovery exercise.
- [Protect and isolate backup copies](05-incident-response-recovery/protect-and-isolate-backup-copies.md) · Maintain an independent backup and verify its protection, freshness, and readability.
- [Clean restore and return to service](05-incident-response-recovery/clean-restore-and-return-to-service.md) · Test a trusted restore and require evidence before bringing the service back.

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
