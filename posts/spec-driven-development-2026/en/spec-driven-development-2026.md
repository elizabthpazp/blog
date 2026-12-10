---
title: "Artificial Intelligence"
subtitle: "Spec-Driven Development: ship with AI using executable specs"
description: "Spec-Driven Development in 2026: the spec as a versioned contract between humans and agents. Kiro, GitHub Spec Kit, BMAD and OpenSpec with a real workflow."
date: "09 December 2026"
image: "./spec-driven-development-2026.svg"
icon: "./spec-icon.svg"
language: "js"
---

![Spec-Driven Development with AI in 2026](./spec-driven-development-2026.svg)

# Spec-Driven Development:
## ship with AI using executable specs

09 December 2026

#### Spec-Driven Development in 2026: the spec as a versioned contract between humans and agents. Kiro, GitHub Spec Kit, BMAD and OpenSpec with a real workflow.

### What Spec-Driven Development is and is not

#### **Spec-driven development** inverts the classic workflow: the specification is the source of truth and the code becomes a secondary artifact, generated or verified. It is the same mental leap as going from a `.c` file to a binary. Instead of coding first and documenting later, you write a clear specification of the intended behaviour, derive an implementation plan from it, break it into atomic tasks, and only then generate the code.

#### The loop has four phases with a human gate between each one: **specify**, **plan**, **break into tasks** and **implement**. A 2026 paper on arXiv (2602.00180) puts it this way: *"Spec-driven development (SDD) inverts the traditional workflow by treating specifications as the source of truth and code as a generated or verified secondary artifact."*

- **Specify**: the agent drafts the spec in EARS notation; you correct the intent, not the syntax.
- **Plan**: the agent derives modules, data model and risks from the already approved spec.
- **Break down**: the spec is split into atomic tasks, each with a verifiable acceptance criterion.
- **Implement and verify**: the agent generates the code and checks it against the acceptance criteria.

#### It is not TDD under another name: the difference is **the direction of the arrow**. In TDD the test is the first artifact and the code grows out of it; in SDD the spec is the first artifact and both the code and the tests are derived from it. Against vibe coding the difference is contractual: there the prompt is ephemeral; here the spec lives in the repository, is versioned and reviewed like the rest of the code. The four practices differ along these lines:

| Approach | Primary artifact | Who writes it | When verification happens | Main failure mode |
| --- | --- | --- | --- | --- |
| **Spec-Driven Development** | A versioned `spec.md` | The agent drafts it, the person defines the intent | Against the acceptance criteria, before the merge | The spec decays and the code drifts without anyone noticing |
| **TDD** | The test | The person, with IDE support | On every red/green cycle, before the implementation | Tests that verify the implementation instead of the behaviour |
| **Vibe coding** | The prompt | The person, iterating in the chat | In manual testing, if there is any | Plausible code nobody has read or can maintain |
| **Classic waterfall** | The requirements document | Analysts and product owners | In the testing phase, at the end of the project | The software arrives late and the real environment has already changed |

### Why it works with AI agents

#### A well written spec works as a **super-prompt**: it splits a large problem into modular components that fit the agent's context window and that the model can verify one at a time. That is the mechanism by which an agent stops wandering and starts producing something repeatable.

#### The numbers are modest and worth reading without spin. Controlled studies cited in arXiv:2602.00180 report **error reductions of up to 50%** in LLM-generated code when specs are refined by humans. That is not a guarantee: it is a signal that the bottleneck was in defining the work, not in generating it.

#### The framing that best explains the phenomenon is **Agent = Model + Harness** (Böckeler and Fowler, 2026, cited in arXiv:2609.00252). The model is the same variable for everyone; what separates an agent that ships maintainable code from one that does not is the *harness*: repository conventions, verification commands, templates and the review contract. SDD is, in practice, a **methodological harness** around the agent: it defines which artifact wins, who writes it and how it is checked.

#### The same paper separates two harnesses: the **technical** one, around the agent (tools, permissions, test commands), and the **methodological** one, around the team (roles, reviews, ownership of the spec). It also sets the rule that separates SDD from the fashions: when the specification and the artifact disagree, **the specification is the source of truth**, and the disagreement is resolved by re-deriving the artifact or amending the spec, **never by silent edits**. Every artifact carries explicit provenance back to the spec that produced it, and a team operates under SDD when every non-trivial planned change starts from a written, version-controlled spec.

### Running several agents in parallel with git worktree

#### Parallelism is where SDD separates from personal use. arXiv:2609.00252 identifies the **git worktree** as the cornerstone for parallel agentic work: each agent gets its own linked working directory, private index and branch, while everyone shares a single object store. No repository copies, no index conflicts.

```bash
# One agent, one worktree, one branch, one shared object store
git worktree add ../wt-agent-a -b agent/a-password-reset main
git worktree add ../wt-agent-b -b agent/b-rate-limiter   main

# Each agent works in its own directory with a private index
cd ../wt-agent-a && npm test && git add -A && git commit -m "feat: issue single-use reset tokens"
cd ../wt-agent-b && npm test && git add -A && git commit -m "feat: sliding window rate limiter"

# Back in the main worktree, one branch is integrated at a time
cd - && git merge --no-ff agent/a-password-reset
git worktree list && git worktree remove ../wt-agent-b && git worktree prune
```

#### Two practical rules. Each worktree runs on its own branch and you **never** bulk merge several agents at once. And integration happens in the main worktree, where a person reads the diff against the spec before merging: the worktree turns the merge into the real control point.

### The anatomy of a spec: EARS notation

#### A spec an agent can actually comply with has a fixed shape. The usual layout is one directory per feature, versioned in the same repository as the code, with an index of specs in the README:

```bash
specs/
  001-password-reset/
    spec.md      # what: EARS requirements and acceptance criteria
    plan.md      # how: modules, data, risks, out of scope
    tasks.md     # what next: atomic tasks with a verifiable criterion
```

#### The body of `spec.md` uses **EARS notation** (Easy Approach to Requirements Syntax), the notation that cuts ambiguity down to the point where an agent can check it:

- **Event-driven**: `When <trigger>, the system shall <response>`.
- **Unwanted behaviour**: `If <condition>, then the system shall <response>`.
- **State-driven**: `While <state>, the system shall <response>`.
- **Optional feature**: `Where <feature is included>, the system shall <response>`.
- **Ubiquitous**: `The system shall <response>`.

```markdown
---
id: 001-password-reset
status: draft
owner: auth-platform
---

# Password reset

Users lose account access when they forget the password. The flow is spread across a server action, a mail template and a token table, and three bugs shipped in 2025 because the intended behaviour only lived in a PR body.

**REQ-1 Request the reset link**
Acceptance criteria:
1. WHEN a registered email is submitted, THEN the system SHALL respond 202.
2. IF the email is not registered, THEN the system SHALL respond 202 with an identical body and SHALL NOT reveal account existence.
3. IF the source IP made more than 5 requests in 10 minutes, THEN the system SHALL respond 429 and SHALL NOT send any email.

**REQ-2 Consume the token**
Acceptance criteria:
1. WHEN a valid token is submitted, THEN the system SHALL rotate the session and invalidate every other session of that user.
2. WHEN a token is consumed, THEN the system SHALL reject any second use.
3. WHEN a token is older than 30 minutes, THEN the system SHALL reject it.
```

```markdown
# Plan: password reset

**Approach.** Server action plus a token table: tokens stored hashed, 30 minute expiry, single use, and session rotation on success.

**Affected modules**
- `src/app/(auth)/forgot-password/page.tsx` - new request form
- `src/server/auth/reset-password.ts` - issue and consume tokens
- `src/server/mail/templates/reset-password.tsx` - email template

**Risks**
- Account enumeration through timing: same code path, constant time compare.
- Token reuse: consume and rotate inside a single transaction.
- Out of scope: MFA enrollment, SSO recovery and SMS fallback.
```

```markdown
# Tasks: password reset
- [ ] T1 Link every acceptance criterion id to its future test
- [ ] T2 Implement `createResetToken` with hashed storage and 30 minute expiry
- [ ] T3 Implement the `requestPasswordReset` action with the rate limit
- [ ] T4 Implement `confirmPasswordReset` that consumes the token and rotates
- [ ] T5 Render the reset email template with the single use link
- [ ] T6 Write property based tests for the expiry and single use invariants
- [ ] T7 Wire the verification gate: every criterion maps to a passing test
```

#### The split is deliberate. `spec.md` says **what** and is the only normative artifact; `plan.md` says **how** and can change without breaking the contract; `tasks.md` is the work board. When a spec gets polluted with implementation decisions, the plan has been mixed into the spec. Every criterion carries an identifier (`REQ-1.2`) so it can later be mapped to tests and commits.

### The tooling landscape in 2026

#### **AWS Kiro** started the movement in **July 2025**, with a phased workflow (`requirements.md`, `design.md`, `tasks.md`) executed by an agent; **GitHub Spec Kit** was announced in the same month. By 2026 every major tool ships its own flavour: Kiro, Spec Kit, Claude Code, Cursor, OpenSpec, **BMAD** (Breakthrough Method for Agile AI-Driven Development) and Tessl.

| Tool | What it scaffolds | Where the specs live | How it verifies | Best for |
| --- | --- | --- | --- | --- |
| **GitHub Spec Kit** | A `spec → plan → tasks` structure from the CLI | `.specify/` and `specs/NNN-name/` | A task checklist linked to the acceptance criteria | Repos with pull requests and people reviewing |
| **AWS Kiro** | `requirements.md`, `design.md`, `tasks.md` per phase | `specs/` inside the repository | EARS requirements and tasks verified phase by phase | Teams that want the workflow guided step by step |
| **BMAD** | Specification and planning artifacts with role based agents | An agent folder per agent type | QA agents that derive the tests from the criteria | Large teams with several roles and processes |
| **OpenSpec** | Proposed changes with their own specification | `openspec/changes/{id}/` | Review of the change before it reaches the code | Repos with many incremental changes |
| **Tessl** | Code **and** tests generated from the spec (spec-as-source) | Specs in the repository, next to the code | Tests are generated with the code, not after it | Teams that want the spec to be executable |
| **Claude Code / Cursor** | Slash commands that fill in templates | A `specs/` folder you create yourself | Up to you: the agent runs the tests you ask for | Manual control, no platform dependency |

#### **BMAD** deserves a detail: it treats specification and planning as first-class artifacts and defines agents with distinct functions (Analyst, Product Manager, Architect, Developer, Scrum Master). It is not one giant prompt, it is a division of roles, and that division is what lets the work be shared between people. Kiro, for its part, uses a `specs/` directory in the repository; Spec Kit is CLI driven and scaffolds `spec → plan → tasks`; Tessl uses the spec-as-source model, where the spec is the source that generates code and tests.

### A full loop, from spec to test

#### This is the real cycle, with Spec Kit as the example. The exact syntax changes across versions and tools; the flow does not.

```bash
npm install -g @github/spec-kit
specify init --here --ai claude
# Specify: the agent drafts, you correct the intent
/specify "Password reset with single use tokens, 30 minute expiry, no enumeration"
# Review the spec as if it were a pull request
$EDITOR specs/001-password-reset/spec.md
# Plan: the plan is derived from the already approved spec
/plan specs/001-password-reset/spec.md
# Break down: atomic and verifiable tasks
/tasks specs/001-password-reset/plan.md
# Implement one task in its own worktree
git worktree add ../wt-001-t3 -b feature/001-password-reset-t3
/implement specs/001-password-reset/tasks.md --task T3
# Verify: the agent maps every criterion to its test
/verify specs/001-password-reset/spec.md
```

#### The step that matters most is the last one. The agent is not done when the code compiles: it has to return a map between every acceptance criterion in the spec and the test that covers it.

```json
{
  "spec": "specs/001-password-reset/spec.md",
  "criteria": [
    { "id": "REQ-1.2", "given": "an unregistered email", "when": "a reset is requested",
      "then": "the body matches the registered branch", "test": "tests/auth/reset.property.test.ts#no-enumeration" },
    { "id": "REQ-2.3", "given": "a token older than 30 minutes", "when": "it is consumed",
      "then": "the request is rejected", "test": "tests/auth/reset.property.test.ts#expiry" }
  ],
  "gate": "npm test && every criterion maps to a passing test"
}
```

#### If a criterion has no test assigned, the task is not finished. That is the gap between "the agent said it works" and "there is versioned evidence that it works". And because the model is non-deterministic, the evidence is reinforced with **property-based testing** (PBT): instead of checking concrete cases, you check the spec's invariants over thousands of generated inputs, so the test does not depend on the implementation the agent happened to write today.

```typescript
import { expect, it } from "vitest";
import fc from "fast-check";
import { createResetToken, consumeResetToken } from "@/server/auth/reset-password";

// REQ-2.2 a token can be consumed at most once, whatever the implementation is.
it("consumes a token exactly once", async () => {
  await fc.assert(fc.asyncProperty(fc.uuid(), async (id) => {
    const token = await createResetToken(id);
    expect(await consumeResetToken(token)).toBe(true);
    expect(await consumeResetToken(token)).toBe(false);
  }), { numRuns: 100 });
});
// REQ-2.3 a token older than 30 minutes is always rejected
it("rejects tokens older than 30 minutes", async () => {
  await fc.assert(fc.asyncProperty(fc.date({ max: new Date("2026-01-01") }), async (issuedAt) => {
    expect(await consumeResetToken(await createResetToken("user-1", { issuedAt }))).toBe(false);
  }), { numRuns: 100 });
});
```

### The honest failure modes of Spec-Driven Development

#### A study of SDD as practised, not as prescribed (arXiv:2608.25202), found uncomfortable things worth keeping in mind before you install the process in your team. Agents drafted the specs while participants supplied the intent and reviewed them; the specs were refined iteratively; the code was verified mainly through tests the agents wrote themselves.

| Failure | What actually happens | Mitigation |
| --- | --- | --- |
| **Spec decay** | The spec is written once and never updated; the code and the document drift apart silently | Archive specs, detect code changes with no linked spec, and draft the update from tickets and diffs for a person to confirm |
| **The "how" leaks into the spec** | Most people put implementation decisions inside the spec; it helps the agent but makes the spec fragile | Keep `spec.md` on the "what" and `plan.md` on the "how", and review the spec diff in the pull request |
| **The cost moves, it does not disappear** | SDD moves effort from coding to planning; total time does not clearly drop | Measure the real cost per feature (spec, plan, tasks, review) and compare it with the coding time it replaces |
| **Agents drift from the spec** | They implement something close but not exact, and the test lets it pass | Demand the criterion to test map and treat the drift as a bug, not an improvement |
| **Token cost** | Writing, refining and verifying burn far more context than asking for a snippet | Split the spec into atomic tasks: the context is paid once per task |
| **Ceremony for trivial changes** | A one line fix goes through the same process as a data migration | Set a threshold below which the change ships as a normal pull request |
| **Vendor evidence is not neutral evidence** | The error reduction metrics are published by whoever sells the harness, with no external control | Cross-check with external studies and with your own metrics before reorganising the team |

#### Against the non-determinism of the model the answer is not to wish: it is **property-based testing**, which verifies the spec's invariants whatever implementation comes out of the model. And against spec drift the mitigations are operational: archive the specs, detect code changes with no linked spec, and draft the spec update from tickets and diffs, with human confirmation. A methodological caveat comes with it: **evidence from tool vendors is not neutral evidence**. The error reductions that come out of a product blog have no external control group. They are a signal, not an argument to reorganise a whole team.

### Adopting SDD without dying by ceremony

#### The fastest way to ruin SDD is to apply it to everything. Start with one kind of feature and let the evidence decide whether you keep going.

- **Start with one kind of feature**: for example new endpoints or API contract changes, where the behaviour can be enumerated without ambiguity.
- **Keep specs short**: one to three pages. If you go past that, you are probably documenting the design in the wrong place.
- **Review the spec like a pull request**: it enters the repository with the same review, audit and rollback discipline as the code.
- **One commit, one origin**: every commit that implements a task references the spec identifier, so you can walk from the code back to the spec.
- **The spec outlives the code**: it is a durable document; it keeps the why behind a decision even after the code changes.
- **Set the ceremony threshold**: if the change fits in a small pull request and there is no requirement ambiguity, there is no spec.

- [ ] There is a `specs/NNN-name/` per feature, versioned in the same repository.
- [ ] `spec.md` uses EARS and every acceptance criterion has an identifier.
- [ ] `plan.md` and `tasks.md` are separate, and `tasks.md` maps every task to a criterion.
- [ ] The agent returns the criterion to test map before calling the task done.
- [ ] There is at least one property based test for the critical invariants.
- [ ] There is a process to update the spec when the code changes: ticket, diff, spec.

### Conclusions

#### **Spec-Driven Development is real engineering**, but it is not the answer to everything. What it contributes is not a new coding technique: it is a precedence rule between artifacts (the spec wins) and a methodological harness around the agent. That survives a change of tool; this month's vendor does not.

#### The data is real but modest: error reductions of up to 50% in LLM-generated code when a person refines the spec, and an academic literature that already separates prescribed SDD from practised SDD. What is not real is the promise that the total cost drops: the studies show the cost moves from coding to planning, and that the team has to learn to write specs, which is a new skill.

#### Tomorrow, in your team: one feature, one two-page spec in EARS, reviewed like a pull request, with tasks that map to acceptance criteria and a property based test for the critical invariant. Nothing more. If in two months that feature comes out better, faster and with fewer surprises than before, you keep going. If not, you already have the data to change strategy. And one rule that is not negotiable: when the spec and the code disagree there are no silent edits. Either you re-derive the artifact, or you amend the spec and explain why. Without that rule, spec-driven development degenerates into decorative documentation.
