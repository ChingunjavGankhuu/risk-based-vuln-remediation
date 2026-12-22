# Risk-Based Vulnerability Remediation & Ownership

A practitioner approach for turning a stream of security findings into timely, accountable remediation — by connecting each vulnerability to the affected application, its operational importance, its true exposure and risk, and the team accountable for fixing it.

This is an adaptable approach, not a product or a tool. Every organization runs different technologies, scanners, ticketing systems, and risk tolerances, so nothing here prescribes a specific platform. What it offers is a repeatable decision structure that a security or development team can pick up and adapt to its own environment.

## The problem this addresses

Organizations rarely struggle to find vulnerabilities — scanners produce more findings than any team can act on at once. The harder, more persistent problem is deciding **which findings actually matter**, getting each one to **the team responsible for fixing it**, and **tracking it to completion**. When that connective work is missing, findings pile up unassigned, get routed to the wrong team, or are prioritized purely by a severity score that doesn't reflect real risk.

This approach is a practical way to close that gap in day-to-day work.

## Core Principles

**Risk is likelihood and impact**. A CVSS score is an input, not a verdict. Likelihood asks whether the weakness can actually be exploited in your environment: is it reachable from the internet or the internal network, is there a public exploit, and is the vulnerable component genuinely in use? Impact asks what's at stake: how important the system is and whether it holds sensitive data. An easily exploited but low-impact finding can rank below a harder-to-reach one that exposes sensitive data, and internal exposure still counts, so effort goes where the real risk is.

**Every finding has an owner for the fix**. Remediation stalls when no one knows who's responsible. Each finding is connected to the team best placed to fix it, with a defined path when ownership is unclear. Ownership means responsibility for the fix, not blame for the flaw: findings get fixed faster where teams can raise problems without fear (see [blameless postmortem culture](https://sre.google/sre-book/postmortem-culture/)).

**Context decides, automation carries**. The value is in the decision structure and risk judgement staying with people; the tools are interchangeable. Automation handles the repetitive parts: matching findings to owners, routing, and tracking.

In practice, that means answering five questions for every significant finding:

1. **What is it, is it real?** — understand and validate the finding; rule out false positives if possible.
2. **What does it affect?** — connect the finding to the specific application, service, or component.
3. **How much does that matter?** — weigh the affected asset's operational importance, its exposure, evidence of active exploitation, and data sensitivity.
4. **Who owns the fix?** — identify the accountable team or individual, with a defined path when ownership is unclear.
5. **Did it actually get fixed?** — assign, track, and confirm remediation or formal risk acceptance.

The approach can be applied at two points in the software lifecycle: before release, reviewing software for security weaknesses (see [04](04-pre-deployment-review-checklist.md)), and in operation, finding and remediating vulnerabilities in running systems (see [01](01-prioritization-rubric.md) and [02](02-ownership-mapping.md)).

## Repository contents

| File | What it is |
|------|------------|
| [`01-prioritization-rubric.md`](01-prioritization-rubric.md) | Risk-based prioritization decision guide (adapt to your own risk factors and thresholds) |
| [`02-ownership-mapping.md`](02-ownership-mapping.md) | Process for connecting vulnerabilities to accountable owners (adapt to your org structure) |
| [`03-remediation-workflow.md`](03-remediation-workflow.md) | Assigning, tracking, and closing findings (wire to your existing tools) |
| [`04-pre-deployment-review-checklist.md`](04-pre-deployment-review-checklist.md) | A pre-release application-security review checklist (fold into your pre-release review) |
| [`05-agentic-reference-design.md`](05-agentic-reference-design.md) | How an AI agent can carry out this approach safely, with people keeping the risk decisions) |
| [`ownership-automation.svg`](ownership-automation.svg) | Architecture diagram reference |
| [`application-inventory-template.md`](application-inventory-template.md) | Minimal application-to-owner inventory |
| [`vulnerability-triage-record-template.md`](vulnerability-triage-record-template.md) | A record for a single triaged finding |

### Useful references

If you want to go deeper on the ideas behind risk-based prioritization, these public resources are worth knowing:

- **CISA BOD 26-04: Prioritizing Security Updates Based on Risk (Implementation Guidance)** — CISA's directive and guidance for prioritizing remediation by risk rather than severity alone. It is binding only on federal civilian agencies, but its approach is useful for any organization. (https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk)
- **CISA Known Exploited Vulnerabilities (KEV) Catalog** — a running list of vulnerabilities known to be exploited in the wild; a strong signal for prioritization. (https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- **NIST Cybersecurity Framework 2.0** — asset inventory (ID.AM), risk assessment (ID.RA), and roles/accountability (GV.RR). (https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf)
- **FIRST Exploit Prediction Scoring System (EPSS)** — an estimate of how likely a vulnerability is to be exploited in the near term; an input to weigh alongside exposure and impact. (https://www.first.org/epss/)

(These are background references — the approach can work with standards and tools your organization already follows.)

## Contributing

Issues and pull requests are welcome. If you adapt this approach in your organization and learn something worth sharing, contributions that improve this general approach are appreciated.

## License

Released under the MIT License — see [`LICENSE`](LICENSE). Use, adapt, and redistribute freely.

## Author

Chingunjav (CJ) Gankhuu — Information Security Engineer working in application security and vulnerability management. This guidance is shared as an individual professional contribution to the field — not associated with or endorsed by any employer.

If you find this project helpful, please consider giving it a ⭐ and share it with others!
