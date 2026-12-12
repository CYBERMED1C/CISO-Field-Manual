# Map Priority Detections to MITRE ATT&CK

- **Owner** · Detection Engineering Lead
- **Published** · 2026-12-11
- **Last updated** · 2026-12-11

## Why it matters

An evidence-backed ATT&CK map shows which behaviors analysts can spot in critical services and which gaps deserve the next investment.

## Action checklist

- [ ] **Choose a small set of relevant behaviors.** Use the risk register and service context to select behaviors with material consequences. Begin with cloud account misuse and unauthorized cloud role grants for identity monitoring. Write what an analyst should be able to observe for each behavior and which environment is in scope. [Develop Alerts for Credential Abuse and Privileged Changes](alerts-for-credential-abuse-and-privileged-changes.md)
- [ ] **Record the versioned technique and detection strategy.** Use the most specific applicable Enterprise ATT&CK technique or sub-technique. Record the catalog version, technique ID and name, and any detection strategy or analytic that informs the local implementation. Read the associated platform and event guidance against the organization's environment. [MITRE ATT&CK version history](https://attack.mitre.org/resources/versions/)
- [ ] **Tie the mapping to observable evidence.** Record the deployed rule, owner, required log source and event categories, roles or tenant types covered, and the data that must survive normalization. Track any missing event class, delayed feed, or excluded scope. Identify where provider, identity, or workload audit records are needed to evaluate the behavior. [Priority Log Sources and Collection Coverage](priority-log-sources-and-collection-coverage.md)
- [ ] **Verify the scope with approved representative events.** Validate a sample event through collection, processing, and alert delivery. Record the expected and observed results and the date of the test. Use an evidence status such as verified for the stated scope, partial, or gap. Give each uncovered critical scope an owner, interim plan, and review date.
- [ ] **Maintain the map when rules or dependencies change.** Recheck entries when a log source, analytic, version, provider feature, or risk priority shifts. Keep prior evidence with the rule version for comparison. At the next coverage review, ask an analyst to trace a technique entry to the actual rule and test result and identify its known limits. [MITRE ATT&CK data and tools](https://attack.mitre.org/resources/attack-data-and-tools/)

| ATT&CK Enterprise v20.1 example | Evidence to attach |
| --- | --- |
| `T1078.004` Cloud Accounts | Record which human and workload sign-in sources the rule can observe, what context it joins, and the test that produced a useful alert. |
| `T1098.003` Additional Cloud Roles | Record which administrative role-change events are observed across the applicable cloud scope and whether the detector identifies the actor, target, and assigned role. |

Review the map by critical service or identity path. That view lets leaders identify a business dependency with missing evidence and agree which data source or rule to improve first.

## Real-world precedent

- **Okta support system, 2023.** Okta reported unauthorized access to files associated with 134 customers. The investigation initially missed suspicious activity because different ways of accessing the files produced different audit event types. Verify that the mapped behavior's material variants generate the evidence the live rule expects. [Okta incident root cause and remediation](https://sec.okta.com/articles/2023/11/unauthorized-access-oktas-support-case-management-system-root-cause/)
- **Cloudflare log delivery, 2024.** Cloudflare reported that about 55% of the logs it normally sends customers were lost during an incident lasting roughly three and a half hours. Record upstream feed health as a dependency of the mapped rule and flag periods when coverage cannot be substantiated. [Cloudflare November 14 log loss postmortem](https://blog.cloudflare.com/cloudflare-incident-on-november-14-2024-resulting-in-lost-logs/)

## Exceptions and compensating controls

If a key source cannot be collected or verified, have the relevant service risk owner approve the coverage gap and an expiry for its review. Record an interim safeguard such as a provider review or restricted administrative path and assign an owner to verify it. Update the coverage entry after the source is restored and the rule is retested.

## References and framework mapping

- [MITRE ATT&CK detection strategies](https://attack.mitre.org/detectionstrategies/)
- [MITRE ATT&CK Cloud Accounts detection strategy, DET0546](https://attack.mitre.org/detectionstrategies/DET0546/)
- [MITRE ATT&CK Additional Cloud Roles detection strategy, DET0277](https://attack.mitre.org/detectionstrategies/DET0277/)

| Framework and exact ID | Outcome this guide supports |
| --- | --- |
| MITRE ATT&CK Enterprise v20.1 `T1078.004` | Scope and verify monitoring of suspicious authenticated use of cloud accounts. [Cloud Accounts](https://attack.mitre.org/techniques/T1078/004/) |
| MITRE ATT&CK Enterprise v20.1 `T1098.003` | Scope and verify monitoring for unexpected assignment of additional cloud roles. [Additional Cloud Roles](https://attack.mitre.org/techniques/T1098/003/) |
| [NIST CSF 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) `DE.AE-02`, `DE.AE-07` | Use behavior and threat context to understand potentially adverse events and improve analysis. |
