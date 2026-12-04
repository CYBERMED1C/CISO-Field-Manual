# CISO Field Manual

A checklist for building a cybersecurity program from scratch.

> [!IMPORTANT]
> **TLP:CLEAR**
>
> All included data was obtained from publicly available sources.

## Added today

### 2026-12-03 · Incident Response and Recovery

- [Recovery time and recovery point objectives](05-incident-response-recovery/recovery-time-and-recovery-point-objectives.md) · Set time and data-loss targets and measure them in a recovery exercise.
- [Protect and isolate backup copies](05-incident-response-recovery/protect-and-isolate-backup-copies.md) · Maintain an independent backup and verify its protection, freshness, and readability.
- [Clean restore and return to service](05-incident-response-recovery/clean-restore-and-return-to-service.md) · Test a trusted restore and require evidence before bringing the service back.

### 2026-12-02 · Asset and Identity Management

- [Workforce, privileged, and workload identity inventory](02-asset-identity/workforce-privileged-and-workload-identity-inventory.md) · Reconcile account owners, entitlements, and credential dependencies.
- [Account recovery and emergency administrative access](02-asset-identity/account-recovery-and-emergency-access.md) · Verify factor recovery, test emergency sign-in, and monitor usage.
- [Phishing-resistant MFA for privileged access](02-asset-identity/phishing-resistant-mfa-for-privileged-access.md) · Enforce approved methods and test every administrative sign-in path.

### 2026-12-01 · Governance and Risk

- [Security charter and executive sponsorship](01-governance-risk/security-charter-and-executive-sponsorship.md) · Give leadership a clear mandate, funding route, and review cadence.
- [Business impact analysis for critical services](01-governance-risk/business-impact-analysis-for-critical-services.md) · Map downtime impacts, dependencies, and recovery targets.
- [Risk owners and decision rights](01-governance-risk/risk-owners-and-decision-rights.md) · Assign risk accountability, approval limits, and review deadlines.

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
