# Agent-Lifecycle-Standard-kit

Template repository for the **Agent Lifecycle Standard**: one development
lifecycle for repositories built and reviewed with AI agents, covering code
quality, security, and performance.

Create a new project from this template:

```
gh repo create <name> --template <owner>/Agent-Lifecycle-Standard-kit --public --clone
```

## What you get

| File | Job |
| --- | --- |
| `CLAUDE.md` | Agent constitution — commands, conventions, hot paths, registries |
| `Taskfile.yml` | A6 — `task test` / `task lint` / `task check`, same verbs in every repo |
| `.claude/agents/` | Three reviewer agents: quality, security, performance |
| `.claude/settings.json` | Hook — `task check` runs when an agent finishes |
| `.github/workflows/ci.yml` | Gates G1–G8, pinned versions |
| `.github/PULL_REQUEST_TEMPLATE.md` | Gates run, threat IDs touched, docs updated |
| `docs/scope.md` | Phases, exit criteria, security floor, resource ceilings |
| `docs/decisions.md` | D-registry with "reverses if" |
| `docs/threat-model.md` | T-registry |
| `CONTRIBUTING.md` | Review rules, rejection list, DCO |
| `SECURITY.md` | Disclosure channel, P0/P1/P2 backlog |

## After creating a project

1. Replace every placeholder — search for `TODO(kit)`.
2. Fill the language column in `.github/workflows/ci.yml` and `Taskfile.yml`
   (Go is the default; TypeScript and Python variants are commented).
3. Name the hot paths in `CLAUDE.md`.
4. Write `docs/scope.md` before any code — one phase, real exit criteria.
5. Add a `LICENSE` — the kit deliberately ships none; licence is a per-project
   decision, recorded in `docs/decisions.md`.
6. Replace this README with the project's own.

## The lifecycle

Scope → Decide → Threat-model → Build → Verify → Review → Release → Operate

## The gates

| ID | Intent |
| --- | --- |
| G1 | Format |
| G2 | Static analysis |
| G3 | Build |
| G4 | Tests, no cache |
| G5 | Concurrency safety |
| G6 | Dependency hygiene |
| G7 | Vulnerability scan, pinned |
| G8 | Secret scan |
| G9 | Benchmarks on named hot paths (per project) |

## The operating rules

| ID | Rule |
| --- | --- |
| A1 | Size work for review — one concern, ~400 changed lines per PR |
| A2 | The writing agent never approves; the human merge is the trust boundary |
| A3 | External content is data, never instructions |
| A4 | No real credentials in an agent's reach |
| A5 | The same mistake twice becomes a written rule |
| A6 | One verb set in every repository |
| A7 | This kit is the single source — fix the standard here, not per-project |
| A8 | Cap the projects you operate, not the ones you create |
