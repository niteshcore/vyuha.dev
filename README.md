# Vyuha

Vyuha is a self-hosted safety layer for AI coding agents such as Claude Code, Cursor and Codex. It sits between an agent and its tools, and is designed to:

- limit what the agent can do,
- run the agent's code in isolation,
- catch prompt injection hidden in tool output,
- check the agent's work independently before anyone trusts it.

The name comes from the chakravyuh, a battle formation that is easy to enter and very hard to leave. An agent can enter Vyuha's sandbox, but its data and actions cannot leave without passing policy.

## Status

**Phase 0, Foundations.** There is no code to run yet. The repo currently holds this overview, the contributing guide and the plan.

See [docs/plan.md](docs/plan.md) for the phases, tasks and owners.

## Why we are building it

- Developers use coding agents every day but do not fully trust the output.
- Agents can mistake untrusted text, such as an issue or a web page, for instructions. This is called prompt injection.
- Agents often check their own work, which is not independent verification.

Our research focuses on the second problem: detecting prompt injection in the output of tools connected through the Model Context Protocol (MCP), and measuring how well that works.

## Planned modules

None of these exist yet.

| Module | Location | Purpose |
|---|---|---|
| Policy engine | `vyuha/policy` | Decides what an agent may do, and logs every decision |
| Injection shield | `vyuha/shield` | Scans MCP tool output before it reaches the agent |
| Sandbox runner | `vyuha/sandbox` | Runs agent code in locked-down Docker containers |
| DRISHTI verifier | `vyuha/drishti` | Tests a change separately and gives it a Trust Score |
| Audit log | `vyuha/audit` | Keeps a record of agent actions that shows any tampering |
| Dashboard | `dashboard/` | Shows activity, blocked attacks and Trust Scores |

The planned stack is Python 3.12 with FastAPI and Docker for the core, and React with TypeScript for the dashboard.

## Setup, running and testing

Not available yet. Each section will be added in the same pull request as the code it describes.

## Contributing

1. Read [CONTRIBUTING.md](CONTRIBUTING.md) for the working and security rules.
2. Pick a task from the current phase in [docs/plan.md](docs/plan.md).
3. Create a branch, keep the change small, and open a pull request. Do not push to `main`.

Never commit secrets, and use only harmless payloads and fake data in attack tests.

## About

Final-year major project at K.R. Mangalam University (SOET), even semester 2026-27.
