# Risk Owners and Decision Rights

- **Owner** · Enterprise Risk Lead
- **Published** · 2026-12-01
- **Last updated** · 2026-12-01

## Why it matters

Named risk owners and clear approval limits keep unresolved risks from lingering until a control failure or customer disruption forces a decision.

## Action checklist

- [ ] **Assign an accountable owner to every material risk.** Use the [security charter](security-charter-and-executive-sponsorship.md) to identify the role responsible for the business outcome and with authority to drive a response. Record a control owner to implement and test the response. Ask each role to acknowledge ownership and record a fallback for cross-business risks.
- [ ] **Set decision limits against agreed tolerances.** Use the [business impact analysis](business-impact-analysis-for-critical-services.md) to judge the potential service impact. Record who approves each class of treatment or exception, who must be consulted, and the escalation deadline. Have legal or privacy assess applicable obligations before approving an exception that may affect them.

| Decision | Example authority |
| --- | --- |
| Fund or carry out routine treatment within existing limits | The service owner directs the work and the control owner provides evidence. |
| Accept residual risk within delegated tolerance | The designated approver records the reasons, safeguards, and expiry. |
| Address a risk above tolerance or across several business areas | The executive sponsor or designated risk committee decides or escalates to the governing body. |
| Act during an urgent incident | The incident commander applies the delegated limits in the [incident command plan](../05-incident-response-recovery/incident-command-and-escalation.md) and escalates material decisions. |

- [ ] **Make the decision record usable.** Capture the scenario, affected outcome, evidence, risk owner, control owner, options, decision and rationale, remaining risk, approver, actions, and review or expiry date. Record the chosen response and who verifies it in the risk register. For a supplier-dependent control, retain the supplier commitment and the evidence the internal owner will use to check performance.
- [ ] **Track the decision through its expiry.** Schedule review before any acceptance ends and reopen it when impact, scope, or evidence materially changes. If a vendor migration delays automated review of privileged-account changes, an interim decision could assign the control owner to check changes against approved tickets each business day. Have the service owner verify the review record weekly and take the decision back to the approver by day 30.
- [ ] **Test the route with a sample risk.** Ask a service owner to route an above-tolerance issue and record who acknowledged it, who could decide, and where supporting evidence resides. Check that the approval, interim safeguards, owner, and follow-up date are visible to the people who must act. Keep the test record and correct gaps in the next risk review.

## Real-world precedent

- **Morgan Stanley Smith Barney, 2022 SEC action.** The SEC found that the firm used a moving and storage company lacking data-destruction experience and failed to adequately monitor the work. The firm agreed to a $35 million penalty to settle the SEC charges. Give outsourced control work an internal owner and require evidence that the vendor delivered the intended outcome. [SEC enforcement announcement](https://www.sec.gov/newsroom/press-releases/2022-168)
- **First American Financial, 2019 vulnerability and 2021 SEC action.** The SEC found that executives responsible for public statements lacked information about an earlier identification of the vulnerability and its remediation status. First American agreed to a $487,616 penalty to settle the SEC action. Test that material risk information reaches the responsible executive and disclosure roles with confirmed receipt. [SEC enforcement announcement](https://www.sec.gov/newsroom/press-releases/2021-102)

## Exceptions and compensating controls

- **Several units share the risk.** The risk committee can appoint one coordination owner and record each unit's commitment and local approver. Set a deadline to resolve scope or funding disagreements and escalate at the next review if they remain open.
- **The permanent approver is unavailable.** Use the documented delegation with its time and decision limits. Record temporary safeguards and the basis for any decision. Have the delegated approver transfer the record and obtain review by the permanent authority at the agreed time.

## References and framework mapping

- [NIST IR 8286 Rev. 1 on enterprise risk integration and governance](https://csrc.nist.gov/pubs/ir/8286/r1/final)
- [NIST IR 8286B Update 1 on risk prioritization, response choices, and register entries](https://csrc.nist.gov/pubs/ir/8286/b/upd1/final)
- [NIST IR 8286C Rev. 1 on reporting and oversight of cybersecurity risk](https://csrc.nist.gov/pubs/ir/8286/c/r1/final)
- [NIST CSF 2.0 Core](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=957258)

| Framework | ID | How this guide supports the outcome |
| --- | --- | --- |
| NIST CSF 2.0 | GV.RR-02 | Assign risk, control, and approval responsibilities with documented limits. |
| NIST CSF 2.0 | GV.RM-04 | Use defined authority to choose and approve an appropriate risk response. |
| NIST CSF 2.0 | GV.RM-05 | Establish acknowledgment and escalation routes for material risks, including supplier risks. |
| NIST CSF 2.0 | ID.RA-06 | Document the response, its approver, assigned actions, and how progress is checked. |
| NIST CSF 2.0 | ID.RA-07 | Limit, track, and reassess approved exceptions and material changes. |
