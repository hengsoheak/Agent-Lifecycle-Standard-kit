# Contributing

Contributions are welcome, and review is strict: every pull request — human
or agent-authored — is treated as untrusted input (A2).

⚠️ Found a security flaw? **Do not open an issue.** See
[SECURITY.md](SECURITY.md) for the private channel.

---

## Licence and sign-off

| Item | Rule |
| --- | --- |
| Licence | TODO(kit): the project licence (record the choice in docs/decisions.md) |
| Sign-off | Every commit needs a DCO line — `git commit -s` adds it |
| Copyright | You keep yours; no assignment required |

---

## Before you open a pull request

| Check | Detail |
| --- | --- |
| `task check` passes | Gates G1–G8, full suite, not only touched files |
| No secrets | Not in code, tests, fixtures, or logs (A4) |
| Placeholders obviously fake | No working example keys, ever |
| Config, never constants | Nothing hardcoded to one deployment |
| Docs updated | Behaviour changes update the docs in the same PR |
| One concern per PR | Roughly 400 changed lines; split anything larger (A1) |

---

## Rejected on sight

| Pattern | Why |
| --- | --- |
| New dependency without a written reason | Supply-chain surface |
| Unsafe defaults with a warning log | Guardrails fail closed |
| Homemade crypto or signing | Use the standard, always |
| Logging personal data | Redaction is required |
| Parsing relaxed "for compatibility" | Strictness is deliberate — cite the T-ID before touching it |

If a rule blocks something you need, open a discussion — the rule may be
wrong, but it will not be bypassed quietly.

---

## Review expectations

| Reality | What it means |
| --- | --- |
| PRs are untrusted input | Review is adversarial by design (A2) |
| Reviewer agents run first | Quality, security, performance — then a human merges |
| Maintainers are few | Responses may be slow; support is best-effort |
