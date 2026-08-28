# ROAD-<NN> — Canonical reference (single source of truth)

> **Status:** DRAFT · **Roadmap ID:** ROAD-<NN> · **Last updated:** <YYYY-MM-DD>
>
> **Role:** hold the facts shared by the whole document set **exactly once**. **No value, contract,
> or rule on this page is copied** elsewhere: the other files link to it by anchor
> (e.g. `reference.md#3-parameters`).
>
> Companions: [`README.md`](README.md) · [`adr.md`](adr.md) · [`decision-log.md`](decision-log.md) ·
> [`roadmap.md`](roadmap.md) · [`spec.md`](spec.md) · [`user-stories.md`](user-stories.md) ·
> [`user-tests.md`](user-tests.md).

<!-- Adapt/remove sections to fit the scope. The order below is a proven default. Rename §4 and §5 to
     name this scope's actual subject. -->

## 1. Sources

<!-- Where the facts on this page come from: repo docs read, upstream/vendor documentation, the
     project's CLAUDE.md or contributing guide, prior roadmaps, tickets/issues/PRs, live-system
     audits, stakeholder conversations. Cite paths and URLs so a reader can re-verify. -->

## 2. Glossary

<!-- Normative terms and definitions, as a table. Include every domain word used in spec.md and
     user-stories.md that a newcomer could misread. -->

| Term | Definition |
|---|---|
| <term> | <definition> |

## 3. Parameters

<!-- Canonical table of values this scope depends on: limits, timeouts, retries, TTLs, thresholds,
     feature toggles, sizes, counts. Name the AUTHORITY for each (env var, config file, DB row,
     constant) and reference the name rather than copying the value — unless the value itself is the
     decision. Anything the other files need to cite lives here. -->

| Parameter | Value / authority | Notes |
|---|---|---|
| <name> | <where it is defined> | <constraint> |

## 4. <Key business rules>

<!-- The reference logic of this scope: eligibility, precedence, identity/dedup keys, ownership,
     rounding, error policy — whatever "the rules" are here. Rename this heading to the actual
     subject. -->

<a id="4-bis-sourcing"></a>
## 4 bis. Sourcing (standard → existing component → new development)

<!-- REQUIRED. One row per feature. The verdict and its evidence live ONLY here; roadmap.md §4 links
     to this section. Never record S3 without the S1/S2 search traces that justify it. -->

| Step | Question | Outcome if yes |
|---|---|---|
| **S1 — Standard capability** | Is this already covered by the platform/framework/product we run — an existing feature, or mere configuration? | Configuration — no code |
| **S2 — Existing component** | Otherwise, does an existing library / package / module / plugin cover it, adaptable at **low cost**? Criteria: compatible license, a release for our version, functional gap ≤ ~20%, maintenance and test quality, cost of owning the dependency | Component adopted as-is, or extended rather than reimplemented |
| **S3 — New development** | Only if S1 and S2 fail | **New-development decision**, recorded with the S1/S2 findings as justification |

| Feature | Verdict | Evidence (what was searched, what was found, why rejected) |
|---|---|---|
| F1 — <name> | S<1/2/3> | <candidates evaluated + reason> |

## 5. <Core behavior / flow>

<!-- The functional heart: how a request/event/record flows through the system for this scope, entry
     point → … → outcome, naming the real components. Which parameter from §3 drives each step. -->

## 6. Data & interface contracts

<!-- The canonical contracts this scope touches — the ones that break SILENTLY, not with a stack
     trace. Cover whichever apply:
     - Persistent schema: table/collection/field | type | meaning. Flag additions vs changes.
     - Wire formats: request params and response fields relied on, per endpoint or upstream call,
       positionally where the format is positional.
     - Mapping/config/translation files and any generated snapshot, golden or fixture.
     - Public API surface: exported names, signatures, event payloads, CLI flags.
     - Semantics that are not visible in the type: unique keys, "empty clears vs omitted keeps",
       enum identifiers vs labels, ordering guarantees, idempotence.
     NAME THE CONSUMER for every contract — which module parses it, which screen renders it, which
     downstream job or report reads it. A contract with no named consumer is not yet documented. -->

## 7. Environment & production verification

<!-- Where this runs and how a change reaches it: services/processes, how they are started, where
     configuration and secrets come from, the deploy procedure, and the specific environment or
     account this scope is verified against. Include the exact commands for the verification gate
     named in roadmap.md §5. Note any pre-existing system state the change depends on. -->

## 8. Technical conventions

<!-- Cross-cutting guardrails every PR in this scope must respect, as they exist in THIS repo:
     language of comments and commit messages, commit convention, formatting/indentation, input
     validation and escaping rules, secret handling, layering rules (which directories may depend on
     which), patterns that are forbidden here and why. Cite the file that enforces each one where
     there is one. -->

## 9. Scope

**In scope:** <…>

**Out of scope:**
- <item, with the reason it is excluded>

## 10. Security model

<!-- What guards each surface this scope touches: authentication and authorization, input
     validation, injection/escaping sinks, secret exposure, data retention of personal data, rate
     limiting, and anything reachable without credentials. Finish with a matrix:
     capability -> who can reach it. If the scope genuinely touches no security surface, say
     "No change." and say why. -->

## 11. Open questions

<!-- The ONLY place open questions live in this document set. A blocking OP-n left unresolved is a
     stop signal for the delivery workflow, so keep the status column decisive. -->

| ID | Question | Blocks | Status / Resolution |
|---|---|---|---|
| OP-1 | <question> | <PR-NN / nothing> | <Open · or **Resolved (YYYY-MM-DD)**: decision> |

<!-- When none remain, state it explicitly: -->
*No blocking open question remaining.*

## 12. Traceability matrix (master)

<!-- The single copy. Every feature must appear, and every SPEC/US/recette id must be reachable
     from here. -->

| Feature | SPEC | US | Recette | PR |
|---|---|---|---|---|
| F1 <name> | SPEC-FR-<DOMAIN>1..n | [US-1](user-stories.md#us-1) | R1 | PR-01 |
