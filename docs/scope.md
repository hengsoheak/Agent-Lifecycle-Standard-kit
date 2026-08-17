# <project-name> — scope

TODO(kit): what the current phase ships, in two sentences. Write this file
before any code — lifecycle stage 1.

| Item | Value |
| --- | --- |
| Phase | 1 |
| Users | `<who>` |
| Scale target | `<number that means something>` |

---

## In scope

| Area | Feature |
| --- | --- |
| `<area>` | `<feature>` |

## Out of scope

⚠️ Out of scope means the feature is absent, not that its risk is solved.

| Deferred | Returns when |
| --- | --- |
| `<feature>` | `<the concrete trigger>` |

---

## Security floor — no release before these

Every P0 from [SECURITY.md](../SECURITY.md) that applies to this phase.

| Control | Threat | State |
| --- | --- | --- |
| `<control>` | T`<n>` | ⬜ |

## Exit criteria for this phase

| Criterion | Measured by |
| --- | --- |
| `<criterion>` | `<evidence, not opinion>` |

## Resource ceilings

Caps are configuration, not folklore. The performance reviewer checks changes
against this table.

| Ceiling | Value | Where configured |
| --- | --- | --- |
| `<request size / timeout / queue depth>` | `<value>` | `<config key>` |
