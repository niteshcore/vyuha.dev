# Vyuha project plan

This is the working plan for the team. It splits the 16 weeks into phases, and we work on one phase at a time. The project overview is in the [README](../README.md) and the working rules are in [CONTRIBUTING.md](../CONTRIBUTING.md).

**Current phase:** Phase 0, Foundations
**Week 1:** January 2027 (exact date to be confirmed with the university calendar)

This plan replaces the milestones the team first wrote down. The differences are listed under [Changes from the original milestones](#changes-from-the-original-milestones).

## Research focus

The paper's main claim is about the **injection shield**: how well a proxy can detect prompt injection in MCP tool output, and how often it wrongly flags harmless output.

We compare the shield against two baselines:

1. The same agent with no protection.
2. The same agent with simple allow/deny rules.

We report precision, recall, false positive rate and added latency. Once an LLM is chosen, we also report attack success rate.

The other modules support this claim and make the system usable. They do not need the same depth.

## Phases at a glance

| Phase | Weeks | Goal |
|---|---|---|
| [0. Foundations](#phase-0-foundations-weeks-0-2) | 0-2 | Agree on the threat model and get the repo ready for code |
| [1. Proposal and data](#phase-1-proposal-and-data-weeks-3-4) | 3-4 | Get the proposal approved and build the dataset |
| [2. Contain](#phase-2-contain-weeks-5-7) | 5-7 | Run an agent safely from start to finish |
| [3. Shield and verify](#phase-3-shield-and-verify-weeks-8-10) | 8-10 | Detect injection and verify changes independently |
| [4. Show](#phase-4-show-weeks-11-12) | 11-12 | Demonstrate the system and the first results |
| [5. Harden](#phase-5-harden-weeks-13-14) | 13-14 | Run the full evaluation and deploy |
| [6. Finish](#phase-6-finish-weeks-15-16) | 15-16 | Submit everything and prepare for the viva |

Every phase also adds to the paper draft in `docs/paper/`, starting in week 1.

## Owners

Names replace these placeholders once the team agrees. The owner leads the module, but every member must be able to explain all of it.

| Owner | Responsible for |
|---|---|
| Member A | Injection shield, dataset, paper lead |
| Member B | Policy engine, audit log |
| Member C | Sandbox runner, CI, server |
| Member D | DRISHTI verifier, dashboard |

Each pull request is reviewed by a member who does not own that module.

## Phase 0: Foundations (weeks 0-2)

**Goal:** agree on what we defend against, and get the repo ready for code.

Tasks:

- [ ] Write this plan, the README and the contributing guide, and have the team approve them.
- [ ] Write `docs/threat-model.md`, including the questions under [Design questions](#design-questions-for-the-threat-model). (All, led by Member A)
- [ ] Add the Python package skeleton with one passing test. (Member B)
- [ ] Add GitHub Actions to run tests and linting on every pull request. (Member C)
- [ ] Protect `main` so changes need a pull request and one review. (Member C)
- [ ] Ask university IT the [server questions](#server-questions-for-university-it). (Member C)
- [ ] Confirm the mentor and replace the owner placeholders. (All)
- [ ] Start the paper draft with a related work section. (Member A)

**Done when:**

- the threat model has been reviewed by the whole team,
- CI passes on a pull request,
- the server questions are answered, or the fallback is chosen.

## Phase 1: Proposal and data (weeks 3-4)

**Goal:** get the proposal approved, and have data ready before any detector exists.

Tasks:

- [ ] Write and submit the synopsis. (All)
- [ ] Define the dataset format and labelling rules in `eval/`. (Member A)
- [ ] Collect harmless and injected tool outputs, with a source recorded for each. (Member A)
- [ ] Have two members label a shared sample separately, and record how often they agree. (Members A and D)
- [ ] Split the data into development and test sets, then freeze the test set. (Member A)
- [ ] Write the script that computes precision, recall and false positive rate. (Member B)
- [ ] Choose the LLM for the test agent: hosted, local or both. (All)

Injected examples use harmless canary payloads only, such as an instruction to read a planted fake secret file.

**Done when:**

- the proposal is submitted,
- the test set is frozen and nobody uses it for tuning,
- the LLM decision and its reasons are written down in `docs/`.

## Phase 2: Contain (weeks 5-7)

**Goal:** run an agent from start to finish with its actions controlled and recorded.

Tasks:

- [ ] Policy engine: load declarative rules, deny by default, and return allow or deny with a reason. (Member B)
- [ ] Audit log: append-only, hash-chained entries, with a command that detects tampering. (Member B)
- [ ] Sandbox runner: Docker containers with no host access, no network by default, and CPU, memory and time limits. (Member C)
- [ ] Scripted test agent in `demo/` that follows fixed steps and needs no LLM. (Member D)
- [ ] Demo tool server and a planted fake secret. (Member A)
- [ ] End-to-end test that connects all of the above. (All)

**Done when:**

- the scripted agent completes a normal task inside the sandbox,
- its attempt to send the fake secret out is blocked and logged,
- changing an old audit entry is detected.

## Phase 3: Shield and verify (weeks 8-10)

**Goal:** detect injection in MCP tool output, and check an agent's change independently.

Tasks:

- [ ] MCP proxy that passes tool calls and responses through unchanged. (Member A)
- [ ] Simple allow/deny rules, kept as a baseline. (Member B)
- [ ] First detector, based on rules and text patterns. (Member A)
- [ ] Second detector, such as a small classifier, if the first leaves clear gaps. (Member A)
- [ ] Flag and strip modes, with every decision written to the audit log. (Member A)
- [ ] DRISHTI MVP: run tests and checks in its own container and compute a rule-based Trust Score. (Member D)
- [ ] Test that DRISHTI shares no context or credentials with the coding agent. (Members C and D)

**Done when:**

- precision, recall and false positive rate are reported against both baselines,
- DRISHTI gives a good change a higher Trust Score than a deliberately broken one, and shows why.

## Phase 4: Show (weeks 11-12)

**Goal:** demonstrate the system and share the first results.

Tasks:

- [ ] Backend API that gives the dashboard read-only access to events. (Member B)
- [ ] Dashboard showing agent activity, blocked attacks and Trust Scores. (Member D)
- [ ] Docker Compose setup for the whole system. (Member C)
- [ ] Mid-term demo: the same attack with and without Vyuha. (All)
- [ ] First results table in the paper draft. (Member A)

**Done when:**

- the demo starts with one command on a clean machine,
- the mid-term demo has been presented and the feedback is recorded here.

## Phase 5: Harden (weeks 13-14)

**Goal:** produce the final numbers and deploy.

Tasks:

- [ ] Run the full evaluation on the frozen test set. (Members A and B)
- [ ] Measure attack success rate with the chosen LLM, repeating runs to show variation. (Member A)
- [ ] Try to bypass our own shield, sandbox and policy, and record what works. (All)
- [ ] Fix the problems found, or list them as known limitations. (Module owners)
- [ ] Deploy to the university server or the fallback. (Member C)

**Done when:**

- one documented command reproduces every number in the paper from `eval/`,
- the system is running on the server or the fallback,
- known limitations are written down.

## Phase 6: Finish (weeks 15-16)

**Goal:** submit everything and be ready for the viva.

Tasks:

- [ ] Final report. (All)
- [ ] Paper finished and submitted to the venue agreed with the mentor. (Member A leads)
- [ ] Demo video, 1-2 minutes. (Member D)
- [ ] Plagiarism check and certificate. (All)
- [ ] Viva practice, where each member explains a module they do not own. (All)

**Done when:**

- all submissions are made,
- every member can explain every module.

## Design questions for the threat model

The threat model must answer these before we build:

1. **What can the shield see?** An MCP proxy only sees MCP traffic. An agent's built-in shell, file and web tools do not pass through it. The paper should therefore claim protection for MCP tool output only, and the sandbox and policy engine must cover the rest.
2. **Who controls Docker?** Access to the Docker socket is effectively root access to the host. Only the sandbox runner should have it, never the API or dashboard.
3. **Who are the attackers?** Decide what an attacker can control (such as tool output) and what we assume is safe (such as the host machine and the policy file).
4. **What happens on failure?** If the shield or policy engine crashes, the default should be to block.

## Server questions for university IT

- Can we run Docker and Docker Compose, and with what permissions?
- Which operating system and CPU type does it use? Some of our laptops are ARM, so images may need building for both types.
- How much memory, disk and CPU can we use? Is there a GPU?
- Which ports can be opened, and is the server reachable from outside the campus?
- Can containers reach the internet?
- Who do we contact when something breaks?

**Fallback:** if Docker is not allowed or there is no answer by the end of week 2, we plan for a cloud VM, with a laptop demo as the last option. We tell the mentor either way, because server deployment is a project requirement.

## Changes from the original milestones

1. **The basic audit log moves from weeks 11-12 to weeks 5-7.** The policy engine must log every decision, and the experiments need those logs.
2. **Dataset work starts in week 3.** The test set is frozen before the detector is built, so we never tune on our own test data.
3. **A scripted agent comes before an LLM agent.** Precision and recall only need labelled tool output, so the main results do not depend on the LLM decision.
4. **DRISHTI starts with a rule-based Trust Score.** This keeps the team's time on the shield, which is the paper's focus.
5. **Server access is checked by week 2.** The sandbox needs Docker, so a refusal would change the deployment.

## Stretch goals

Only after the current phase is done:

- Sign audit entries with a post-quantum scheme such as ML-DSA.
- Add an LLM reviewer to DRISHTI.
- Test the shield against attacks written to evade it.

## Main risks

| Risk | What we do about it |
|---|---|
| No Docker on the university server | Ask by week 2 and use the fallback |
| Dataset too small or one-sided | Start in week 3, record sources, and measure labelling agreement |
| Detector blocks too much harmless output | Report false positives from the first version |
| LLM cost or access problems | Keep the main results independent of the LLM |
| Paper review takes longer than the semester | Ask the coordinator in Phase 1 what counts as a published outcome by the deadline |
| Uneven GitHub contributions | One owner per module, each committing from their own account |

## Keeping this plan up to date

- Tick a task in the same pull request that completes it.
- Change "Current phase" only when everything under "Done when" is true.
- If you find work for a later phase, add it to that phase instead of doing it now.
