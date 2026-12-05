# Define Hardened Build Baselines and Monitor Configuration Drift

- **Owner** · Platform Engineering Lead
- **Published** · 2026-12-04
- **Last updated** · 2026-12-04

## Why it matters

A versioned build baseline and regular drift checks make security settings repeatable and help teams catch changes before they expose data or interrupt service.

## Action checklist

- [ ] **Choose a baseline for each supported build.** Identify platform, supported versions, device function, and accountable owner. Use vendor guidance or an applicable CIS Benchmark and record the edition and profile. Include the [device management and encryption requirements](device-management-and-disk-encryption.md) for endpoint builds. [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [ ] **Define expected settings and how to test them.** Record the rule, expected value or state, how it is applied, how to observe the effective state, and which group it covers. Use versioned policy or provisioning files with an approval record. Keep approved deviations tied to a specific baseline version, systems in scope, and an expiry.
- [ ] **Build one pilot before wider rollout.** Apply the new baseline to a representative device or workload. Test required logins, business capabilities, telemetry, restart behavior, and restoration to the last approved configuration. Record rollout and rollback owners and the failure criteria that pause expansion. Promote in stages using observed health and control results.
- [ ] **Compare effective configuration with the approved version.** Use the management system or a verified read-only check after provisioning, after changes, and on an agreed schedule. Alert when a high-priority setting differs, a device stops reporting, or a new device lacks a baseline. Confirm whether each finding is an approved change, an active exception, or unexpected drift, then assign an owner and deadline. [NIST SP 800-128 configuration management guidance](https://csrc.nist.gov/pubs/sp/800/128/upd1/final)
- [ ] **Test drift handling and retain evidence.** In an approved test environment, vary one controlled setting and confirm the comparison flags it, a ticket reaches its owner, and an approved correction restores the expected state. Keep the version, comparison results, approved exceptions, and pilot and rollback evidence.

| Example control | Acceptance check |
| --- | --- |
| Local administrative access | Effective membership matches the approved role assignments for the build. |
| Security logging | A benign test event reaches the approved destination and identifies the applicable source and policy version. |
| Access boundary after a configuration change | An authorized check from outside the service boundary confirms that only the intended content or functions are reachable. |

## Real-world precedent

- **Twitch, October 2021.** Twitch attributed unauthorized access to an error during a server configuration change and said it fixed the issue. Add a post-change check that confirms the expected external visibility and access boundaries. [Twitch incident update](https://blog.twitch.tv/en/2021/10/15/updates-on-the-twitch-security-incident/)
- **Cloudflare, July 2019.** Cloudflare reported roughly 30 minutes of errors after a misconfigured web application firewall rule was deployed, with service returning after rollback. Pilot security configuration changes and define observable failure conditions that stop deployment. [Cloudflare outage report](https://blog.cloudflare.com/cloudflare-outage/)

## Exceptions and compensating controls

- **A required setting disrupts a supported workload.** The service owner and designated risk approver can approve a narrowly scoped deviation with an interim safeguard such as restricted access or additional monitoring. Document the failed test, owner, expiry, and retest plan.
- **Emergency work requires a change before the usual review.** Use the authorized emergency change path. Record scope, approval, and rollback criteria and compare the resulting state against the baseline. Review the change at the next agreed checkpoint and either incorporate it or restore the approved settings.

## References and framework mapping

- [NIST SP 800-128 on baselines, controlled changes, and monitoring](https://csrc.nist.gov/pubs/sp/800/128/upd1/final)
- [CIS Benchmarks by technology and product version](https://www.cisecurity.org/cis-benchmarks)
- [NIST CSF 2.0 Core](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258)
- [CIS Controls v8.1 Navigator](https://www.cisecurity.org/controls/cis-controls-navigator)

| Framework | ID | How this guide supports the outcome |
| --- | --- | --- |
| NIST CSF 2.0 | PR.PS-01 | Document, approve, apply, and review a configuration baseline. |
| NIST CSF 2.0 | DE.CM-09 | Monitor effective configurations for unexpected changes that can indicate an adverse event. |
| CIS Controls v8.1 | 4.1 | Establish a secure configuration process with controlled deviations and recurring verification. |
