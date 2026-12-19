# Vyuha

Vyuha is a self-hosted trust and containment layer for AI coding agents (Claude Code, Cursor, Codex and similar). It sits between an agent and its tools, runs agent code in isolation, blocks prompt injection arriving through MCP tool output, and independently verifies the agent's work before it is trusted.

Name idea: the chakravyuh is easy to enter and impossible to leave. An agent may enter Vyuha's sandbox, but its data and actions cannot leave without passing policy.

This is a final-year major project at K.R. Mangalam University (SOET), even semester 2026-27, Category A (Research-Oriented), with deployment on a university server. Team of 4. Progress is tracked on Projexa and judged partly from GitHub activity.

## The problem (why this exists)

- Developers use coding agents daily but do not fully trust the output. Review and verification have become the bottleneck.
- Prompt injection through MCP tool output is an unsolved problem. Agents read untrusted data (issues, tickets, web pages) as if it were instructions.
- Agents often verify their own work, which is not independent verification.

## Modules

1. **Policy engine** (`vyuha/policy`): declarative rules for what an agent may do (files, network, commands, tools). Enforces them and logs every decision.
2. **Injection shield** (`vyuha/shield`): an MCP proxy that scans tool responses before they reach the agent and flags or strips instruction-like content. Needs measured precision and recall, not just "it works".
3. **Sandbox runner** (`vyuha/sandbox`): runs agent-produced code in Docker containers with no host access, limited network, and resource limits.
4. **DRISHTI verifier** (`vyuha/drishti`): a separate agent that runs tests and checks in its own container and produces a Trust Score for a change. It must never share context or credentials with the coding agent it is checking.
5. **Audit log** (`vyuha/audit`): append-only, hash-chained log of agent actions. Optional stretch: sign entries with a post-quantum signature scheme (e.g. ML-DSA) so the research angle is real.
6. **Dashboard** (`dashboard/`): live web UI showing agent activity, blocked attacks and Trust Scores. This is the demo centrepiece.

## Tech stack

- Core: Python 3.12, FastAPI, Docker SDK for Python, official MCP Python SDK.
- Dashboard: React + Vite + TypeScript.
- Infra: Docker Compose, GitHub Actions for CI/CD, deployed on the university server.
- Tests: pytest for core, Vitest for dashboard.

(If the team changes the stack, update this section first.)

## Repository layout

```
vyuha/            Python package (policy, shield, sandbox, drishti, audit)
dashboard/        React dashboard
demo/             Attack demo scenarios and the benign test agent
eval/             Datasets, scripts and results for the research paper
docs/             Architecture, threat model, paper drafts
.github/          CI workflows
docker-compose.yml
```

## Commands

Fill these in as soon as the modules exist, and keep them accurate.

- Install: `TODO`
- Run backend: `TODO`
- Run dashboard: `TODO`
- Run tests: `TODO`
- Lint/format: `TODO`

## Working rules

- Write small, focused commits with clear messages. One feature or fix per commit.
- Work on a branch per feature and open a pull request. No direct pushes to `main`.
- Every module needs tests. A change without tests is not done.
- Never commit secrets, API keys, `.env` files or credentials. Use `.env.example` with placeholders.
- Each team member must commit their own work under their own GitHub account. Mentors check individual contributions.
- Do not copy code or text from other projects, papers or AI output without understanding it and citing it. The university plagiarism limit is 15 percent and there is a mandatory plagiarism certificate.
- Do not reuse code from previous student projects.

## Security and safety rules for this repo

- Vyuha is a defensive project. Attack demos must use harmless, clearly labelled canary payloads (for example, a payload that only tries to read a planted fake secret file).
- Do not write real malware, working exploits against third-party products, or anything that targets real systems or people. All attack tests run only against our own sandbox and our own test servers.
- Test agents run with fake credentials and fake data only.
- Never weaken a sandbox or policy default just to make a demo pass. If a demo needs a looser rule, make it explicit in the scenario config.

## Research requirements

The project must end with a published outcome (Scopus-indexed paper, a patent, or equivalent as approved by the coordinator). Keep this in mind in every design decision:

- Write down the threat model in `docs/threat-model.md` first.
- Every claim needs a measurement. Record experiments in `eval/` so they can be rerun.
- Compare against a baseline: the same agent with no protection, and with simple allow/deny rules.
- Report false positives as well as detection rate.
- Keep a running paper draft in `docs/paper/` from week 1. Do not leave writing to the end.

## Milestones (16-week plan, to be adjusted with the mentor)

- Weeks 0-2: team, mentor, problem statement, threat model, repo and CI setup.
- Weeks 3-4: synopsis and proposal approval.
- Weeks 5-7: sandbox runner + policy engine MVP, first end-to-end agent run.
- Weeks 8-10: injection shield (MCP proxy) and DRISHTI verifier.
- Weeks 11-12: mid-term demo, audit log, dashboard, first evaluation numbers.
- Weeks 13-14: testing, hardening, full evaluation, deployment on the university server.
- Weeks 15-16: final report, 1-2 minute demo video, plagiarism certificate, viva.

## How Claude Code should work here

- Read this file and the relevant `docs/` page before changing anything.
- Ask before making large design changes or adding new dependencies.
- Prefer simple, readable code the team can explain in a viva. Every team member must understand what is committed.
- Explain what you changed and how to test it. Run the tests before saying something is done.
- When unsure about scope, favour the MVP that works end to end over adding features.
