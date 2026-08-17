# <project-name> — security policy

## Reporting a vulnerability

⚠️ **Never report a security flaw in a public issue or pull request.**

| Step | Detail |
| --- | --- |
| Channel | GitHub → Security tab → Report a vulnerability |
| Include | Version, configuration, reproduction steps |
| Acknowledgement | Within `<n>` working days |
| Disclosure | Coordinated; we agree a date with you |
| Credit | Offered by default, declined on request |

Safe harbour: we will not pursue researchers who act in good faith, stay
within their own deployment, avoid privacy violations and service disruption,
and give us reasonable time to fix the issue before disclosing.

### Out of scope

| Not a vulnerability | Reason |
| --- | --- |
| Missing hardening in a self-hosted deploy | Configure it |
| Reports from automated scanners only | Reproduce it first |
| Unfixed OS package CVEs in base images | Report upstream |

---

## Hardening backlog

Researched `<date>`. Re-audit when this date is more than six months old —
lifecycle stage 8. Each item is a feature to build, not advice.

Priority: **P0** before first release · **P1** before external users ·
**P2** roadmap.

| P | Feature | Threat | Detail |
| --- | --- | --- | --- |
| P0 | `<control>` | T`<n>` | `<detail>` |
