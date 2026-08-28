# ROADMAP — ROAD-<NN>: <Scope title>

> **Status:** DRAFT · **Roadmap ID:** ROAD-<NN> · **Last updated:** <YYYY-MM-DD> · **Project lead:** <name>
>
> **Role:** the **technical delivery view** — context, PR plan, verification strategy, tracker,
> operational rollout, risks. Facts → [`reference.md`](reference.md); reasoning →
> [`adr.md`](adr.md); history → [`decision-log.md`](decision-log.md); requirements →
> [`spec.md`](spec.md). Index: [`README.md`](README.md).

---

## 1. Context

<!-- Why this scope exists: the friction or need today, in a paragraph or two. Link reference.md for
     scope, environment and conventions instead of restating them. Sub-sections used by prior
     roadmaps: Project context / Dependencies & existing components (table: Dependency | Type |
     Notes) / Related roadmaps (table: Roadmap | Relationship). -->

## 2. Executive summary

<!-- What will exist after delivery that does not exist today, for a non-technical stakeholder.
     1-2 paragraphs. Link reference.md for the numbers. -->

## 3. Feature description

<!-- Table of features F1..Fn ↔ US-n ↔ SPEC ids. One row per feature; the master matrix stays in
     reference.md §12. -->

| Feature | Summary | US | SPEC |
|---|---|---|---|
| **F1 — <name>** | <one line> | [US-1](user-stories.md#us-1) | [SPEC-FR-<DOMAIN>1..n](spec.md#3-functional-requirements-normative) |

## 4. PR plan & execution

<!-- One sub-section per PR. Keep each PR ≤ ~1000 changed lines and one coherent capability. Order
     the commits so the verification artifact for the risky change lands in the SAME PR as the change
     — plus any generated snapshot / golden / mapping update it requires, since those break silently
     rather than loudly. Commit convention and message language: reference.md §8.

     Every PR keeps all four bold fields, one per line, and the `**Sourcing:**` line carries the
     verdict letter plus a link to reference.md §4 bis — the verdict and its evidence live there,
     not here. A delivery workflow halts if the sourcing verdict is missing. -->

### PR-01 — <short title>
**Goal:** <one sentence>
**Branch:** `feat/ROAD-<NN>-PR-01-<slug>`
**Depends on:** Nothing
**Sourcing:** S<1/2/3> — [reference.md §4 bis](reference.md#4-bis-sourcing)

| # | Commit | Type | Est. | Description |
|---|---|---|---|---|
| 1 | `test: <description>` | test | ~<lines> | <the failing check that pins the change> |
| 2 | `feat: <description>` | feat | ~<lines> | <minimal implementation> |
| 3 | `refactor: <description>` | refactor | ~<lines> | <clean-up, still green> |
| 4 | `docs: <description>` | docs | ~<lines> | <docs / tracker> |

**PR-01 total:** ~<lines>

---

<!-- Duplicate the block above for PR-02, PR-03, … with `**Depends on:** PR-01 merged`. -->

## 5. Verification strategy

<!-- Layered, and it must describe THIS repo truthfully. Say plainly which layer is the PRIMARY gate:
     an automated suite that CI enforces, or — when there is none — the manual recette. Never claim a
     gate the repo does not have.

     - **Mechanical gate (required):** the check that always runs — syntax/compile/type check,
       formatter, or manifest validation. Give the exact command.
     - **Automated suite:** the runner command, the coverage threshold if one is enforced and what
       enforces it, where CI runs it, and the new/updated test files per PR. If there is no suite,
       say so and say what stands in for it.
     - **Contract check:** for every changed item in reference.md §6, confirm the named consumer
       still parses/accepts it — these break silently, not with a stack trace.
     - **Manual recette:** the relevant R-tests from user-tests.md, and the environment they run
       against.
     - **Regression watch:** the adjacent paths that share code with this change and must be
       re-verified.
     - **Optional targeted probe:** a throwaway command that gives quick confidence — a complement to
       the gate, never a substitute. -->

## 6. Delivery tracker

<!-- Status is the source of truth for the delivery workflow's PR selection. The three status tokens
     are FIXED and never translated: `TODO` (not started) → `En revue` (PR open, under review) →
     `DONE` (merged). Keep `Branch` and `Merged` as distinct columns: branch name in one, PR number
     in the other. One row per PR, all starting at TODO. -->

| PR | Status | Branch | Merged | Notes |
|---|---|---|---|---|
| PR-01 | TODO | `feat/ROAD-<NN>-PR-01-<slug>` | — | — |

**Completion:** 0 / <N> PRs merged

## 7. Operational rollout & enablement (non-code)

<!-- The change-management actions delivery alone does not cover: configuration created on the target
     environment, secret provisioning or rotation, data migration or purge, third-party setup,
     runbook or documentation update, training and comms. Drop the section only if there is
     genuinely nothing. -->

| Action | Owner | Due | Status |
|---|---|---|---|
| <action> | <name> | <PR-NN / date> | TODO |

## 8. Risks

<!-- Resolved decisions belong in adr.md; open questions belong in reference.md §11. This table is
     for what could still go wrong during delivery. -->

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| <risk> | Low/Med/High | Low/Med/High | <mitigation, linking the SPEC or ADR that pins it> |

## 9. User recette

See [`user-tests.md`](user-tests.md) — <state whether it is the primary functional gate or a
complement to the automated suite, consistently with §5>.
