# Risk-Based Prioritization

Severity scores alone don't tell you how urgently your organization should act on a finding. A CVSS rating is an input, not a verdict. Real risk is **likelihood** (can this actually be exploited here?) and **impact** (how much harm if it is?). This reflects the decision logic I have developed through professional practice for translating findings into remediation priority: de-escalating findings that look alarming on paper but can't actually be exploited in your environment, and escalating modest-looking ones that expose something important.

## The factors I weigh

### Severity: where to start

Is the finding rated **High or Critical** (CVSS 7.0–10.0)? Severity sets the starting point, not the final priority.

### Likelihood: can it actually be exploited here?

- **Exposure:** is the affected application or service **internet-facing** or **internal-only**? Internal-only does not mean safe (see the High tier).
- **Exploitability in practice ("in use / reachable"):** this is the factor most teams skip, and it matters most. A finding can be exploitable when *either*:
  - the specific conditions for exploitation are met: the vulnerable function, class, or code path is actually present and reachable in a way that could be exploited; **or**
  - no special conditions are required: the mere presence of the vulnerable component is enough, for example an outdated or known-vulnerable version of a package or library that carries the risk simply by being in use.
- **Known exploitation:** is the vulnerability listed in CISA's [Known Exploited Vulnerabilities (KEV) catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), or does a public exploit or proof of concept exist? FIRST's EPSS score adds an estimate of how likely exploitation is in the near term. Treat EPSS like CVSS: an input, not a verdict. It estimates likelihood across the internet as a whole, not in your environment, so reachability, exposure, and impact can still raise or lower the real risk.

If neither exploitability condition is true (the vulnerable code isn't present or reachable, and the component isn't in a vulnerable state), likelihood is low and the finding **de-escalates**, even at High or Critical severity. A critical CVE that your environment cannot actually trigger is not an emergency.

### Impact modifiers: how much would it hurt?

- **Operational importance:** how critical the affected application or service is to operations, and how much harm would result if it were disrupted or compromised. A user-facing application many people depend on, or a core service other systems rely on, carries high operational importance.
- **Data sensitivity:** whether the affected application handles sensitive data, such as personally identifiable information (PII), financial, health, or confidential business data. Where your organization has a data classification standard, use it to define what counts as sensitive.

Exploitability sets the base priority; impact modifiers raise or lower it. Neither alone is enough. Being able to tell which usernames exist on a login page is easy to exploit almost anywhere, but low impact. An internal database of personal data that anyone on the network can open is harder to reach from outside, but far higher risk.

## Why the "reachable / in use" factor matters so much

A vulnerability can look severe because of its score, but if an attacker can't actually reach or use it in your systems, this approach treats it as lower priority, so effort goes to the findings that pose real risk. Most prioritization goes wrong by treating every High/Critical CVE as urgent, when some of them aren't exploitable in your environment: the vulnerable code path isn't reachable, or the affected feature isn't used. Conversely, don't let "it's just a dependency" fool you: an outdated, known-vulnerable library version can carry real risk by its mere presence, with no special condition required.

## Tiers

### Immediate
Fix now. A finding is **Immediate** when it is **High or Critical severity**, **exploitable** (reachable or vulnerable-version-present), and **internet-facing**. A public exploit is not required: an exposed, exploitable, high-severity issue is urgent whether or not someone has published a proof of concept.

### High
Needs quick attention. A finding is **High** when it is **High or Critical severity** and **exploitable**, but **not internet-facing**.

Internal-only does **not** mean safe. An insider, an attacker impersonating an employee, or a compromised workstation or account can reach and exploit an internal system.

### Medium
**Medium severity** findings are handled on a planned basis, unless an impact modifier or known exploitation moves them up.

### Low
Low severity findings, or higher-severity findings that aren't exploitable in your environment. Backlog or formally accept.

**Before de-escalating a High or Critical finding to Low,** record how you know it isn't exploitable (code search, runtime data, or configuration, not a guess) and set a re-review date. Re-check sooner if the code or dependency changes, or the vulnerability appears in CISA's KEV catalog.

### Applying the impact modifiers
- **Escalate one tier** when the affected system is operationally critical or handles sensitive data. A reachable High/Critical finding on an internal system holding PII becomes **Immediate**.
- **De-escalate one tier** when the system is peripheral and holds no sensitive data, unless the vulnerability is in CISA's KEV catalog.
- **Known exploitation sets a floor:** a reachable finding listed in CISA's KEV catalog is at least **High**.

For findings in your own code (SAST, DAST, or review findings with no CVE), confirm exploitability yourself, for example by reproducing the issue, and set severity by what an attacker could actually do. Then apply the same tiers.

## Quick reference

| Tier | Severity | Exploitable (reachable / vulnerable version) | Internet-facing | Known exploitation (KEV / PoC) |
|------|----------|----------------------------------------------|-----------------|--------------------------------|
| **Immediate** | High/Critical | Yes | Yes | Any |
| **High** | High/Critical | Yes | No | Any |
| **Medium** | Medium | Any | Any | Any |
| **Low** | Low, or any severity not exploitable | No (or any, if Low severity) | Any | Any |

"Any" means the condition doesn't decide the tier. A public exploit is not required for any tier, but known exploitation can still raise a finding: a reachable finding in CISA's KEV catalog is at least **High**. Then apply the impact modifiers. Attach your own remediation timelines to each tier, and apply them consistently.

Then apply the impact modifiers. Attach your own remediation timelines to each tier, and apply them consistently.

## Risk acceptance

Not everything must be fixed immediately. Lower-tier findings can be formally accepted with a documented rationale, any compensating controls, and a re-review date. You can record these by using the template [`vulnerability-triage-record-template.md`](vulnerability-triage-record-template.md).

## Adapting this

The tiers and factors reflect how I weigh risk; your environment may weigh them differently. Keep whatever rule you adopt written down and applied consistently, so prioritization is defensible and repeatable across reviewers.
