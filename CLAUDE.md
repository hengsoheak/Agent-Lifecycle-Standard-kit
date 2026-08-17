# <project-name>

TODO(kit): one line — what this project is and who runs it.

This repository follows the Agent Lifecycle Standard. The rules here bind
every agent session; cite IDs (T…, D…, G…, A…) instead of re-arguing them.

## Commands (A6)

| Verb | Does |
| --- | --- |
| `task test` | Full test suite, no cache (G4) |
| `task lint` | Format check + static analysis (G1, G2) |
| `task check` | Everything CI runs — run before every PR |

Never invent other entry points. If a new verb is needed, add it to
`Taskfile.yml` so every future session gets it.

## Conventions

| Rule | Detail |
| --- | --- |
| Config, never constants | Nothing hardcoded to one deployment |
| Fail closed | Unsafe combinations are refused, not warned about |
| Standard crypto only | Never homemade signing, hashing, or randomness |
| No secrets anywhere | Not in code, tests, fixtures, logs, or PR text (A4) |
| Docs move with behaviour | A behaviour change updates the doc in the same PR |
| One concern per PR | Roughly 400 changed lines; split anything larger (A1) |

## Hot paths (performance pillar)

TODO(kit): name them. A change to a hot path requires a benchmark in the same
PR (G9). The performance reviewer refuses hot-path changes without one.

| Path | Why it is hot |
| --- | --- |
| `<package/function>` | `<reason>` |

## Registries

| Registry | Where | When to consult |
| --- | --- | --- |
| Decisions D… | `docs/decisions.md` | Before proposing architecture changes |
| Threats T… | `docs/threat-model.md` | When touching exposed surface |
| Backlog P0/P1/P2 | `SECURITY.md` | When prioritising security work |
| Rejection list | `CONTRIBUTING.md` | Patterns refused on sight |

## Recurring agent mistakes (A5)

When an agent makes the same mistake twice, it becomes a rule here with an ID.

| ID | Rule |
| --- | --- |
| M1 | TODO(kit): the first repeated mistake earns this slot |
