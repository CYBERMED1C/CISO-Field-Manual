# CISO Field Manual

A checklist for building a cybersecurity program from scratch.

> [!IMPORTANT]
> **TLP:CLEAR**
>
> All included data was obtained from publicly available sources.

## Added today

### 2026-12-11 · Monitoring and Detection

- [Develop alerts for credential abuse and privileged changes](04-monitoring-detection/alerts-for-credential-abuse-and-privileged-changes.md) · Link identity and service audit events to an actionable alert.
- [Map priority detections to MITRE ATT&CK](04-monitoring-detection/map-priority-detections-to-mitre-attack.md) · Ground each technique entry in a deployed rule and verified events.
- [Test and tune alerts using representative events](04-monitoring-detection/test-and-tune-alerts-using-representative-events.md) · Verify alert delivery, acknowledgment, and coverage when data is incomplete.

### 2026-12-10 · Governance and Risk

- [Set risk appetite and build a risk register](01-governance-risk/set-risk-appetite-and-build-a-risk-register.md) · Translate business limits into thresholds and register decisions.
- [Rank threat scenarios and approve risk treatment](01-governance-risk/rank-threat-scenarios-and-approve-risk-treatment.md) · Prioritize likely business harm and verify that approved responses become work.
- [Define risk acceptance and exception reviews](01-governance-risk/risk-acceptance-and-exception-reviews.md) · Verify temporary safeguards, renewals, and closure evidence.

### 2026-12-09 · Technical Defenses

- [Prioritize vulnerabilities by exposure and business impact](03-technical-defenses/prioritize-vulnerabilities-by-exposure-and-business-impact.md) · Use confirmed applicability, exposure, and service impact to route remediation.
- [Patch deadlines and emergency change](03-technical-defenses/patch-deadlines-and-emergency-patch-process.md) · Set remediation clocks, stage updates, and verify which assets are fixed.
- [Reduce internet-facing exposure and segment networks](03-technical-defenses/reduce-internet-facing-exposure-and-segment-networks.md) · Remove unnecessary ingress and test traffic boundaries for critical services.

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
