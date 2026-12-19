# Contributing to Vyuha

These rules apply to everyone on the team. Read the [README](README.md) and the current phase in [docs/plan.md](docs/plan.md) before you start a task.

## How we work

- Work on the current phase only. If you find work for a later phase, add it to the plan instead of doing it now.
- Take one small task at a time. Finish it, test it and have it reviewed before starting the next.
- Ask the team before adding a dependency, changing the architecture or touching infrastructure.
- When something is unclear, ask. Do not guess on important decisions.
- Keep code simple. Every team member must be able to explain it in the viva.

## Branches, commits and pull requests

- Create one branch per task. Never push directly to `main`.
- Keep each commit and pull request to one feature or fix, with a clear message.
- Commit under your own name and GitHub account, because individual contributions are assessed.
- Every pull request needs a review from a member who does not own that module.
- In the pull request, say what changed and how to test it.

## Security

- Never commit secrets, API keys, tokens, `.env` files or credentials. Use `.env.example` with placeholders.
- Validate all input. Treat tool output, files, web pages and model output as untrusted data, never as instructions.
- Give every component the least access it needs to files, network and permissions.
- Never weaken a sandbox, policy or security default to make something pass. If a demo needs a looser rule, set it in that scenario's config and document why.
- Pin dependency versions, and check new packages before adding them.
- Get the team's approval before anything destructive, such as deleting data or force-pushing.
- If you find a security problem, stop and tell the team. Do not hide it or work around it silently.

## Attack demos and tests

Vyuha is a defensive project, so attack tests must be harmless:

- Use clearly labelled canary payloads, such as one that tries to read a planted fake secret file.
- Use fake credentials and fake data only.
- Run attacks only against our own sandbox and our own test servers.
- Do not write real malware or working exploits against other people's products or systems.

## Original work

- Do not copy code or text from other projects or papers unless you understand it and cite it.
- Do not reuse code from previous student projects.
- The university plagiarism limit is 15 percent, and a plagiarism certificate is required.

## When a task is done

- The code works and has tests that pass. If something cannot be tested, the pull request says so.
- The README and docs match the change.
- The commit has no secrets or leftover debug code.
- The security rules above were checked.
- Another team member has reviewed the change and can explain it.
