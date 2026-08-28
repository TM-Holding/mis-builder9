# ROAD-<NN> — <Scope title>

> **Status:** DRAFT · **Project lead:** <name> · **Last updated:** <YYYY-MM-DD>

<One or two sentences: what this scope delivers and why.>

## Files

| File | Contents | For whom |
|---|---|---|
| [`reference.md`](reference.md) | **Single source of truth**: facts, parameters, data/interface contracts, environment, scope, security, open questions, traceability. | everyone |
| [`adr.md`](adr.md) | Architecture decisions (the reasoning). | dev / arch |
| [`decision-log.md`](decision-log.md) | Chronological history of revisions. | everyone |
| [`roadmap.md`](roadmap.md) | Context, PR plan, verification strategy, delivery tracker, risks. | dev / PM |
| [`spec.md`](spec.md) | Normative `SPEC-FR/NFR` requirements + data/interface contracts + state machine. | dev / QA |
| [`user-stories.md`](user-stories.md) | User stories + acceptance criteria. | business / PO |
| [`user-tests.md`](user-tests.md) | Manual acceptance recette. | business / QA |

## Suggested reading order

1. README → 2. [`reference.md`](reference.md) → 3. [`user-stories.md`](user-stories.md) →
4. [`adr.md`](adr.md) → 5. [`spec.md`](spec.md) → 6. [`roadmap.md`](roadmap.md) →
7. [`user-tests.md`](user-tests.md). [`decision-log.md`](decision-log.md) as needed.

## Authority rule (on divergence)

- [`reference.md`](reference.md) is authoritative for **facts, parameters, and the environment**.
- [`spec.md`](spec.md) is authoritative for **numbered requirements**.
- [`adr.md`](adr.md) is authoritative for **architecture reasoning**.
- [`roadmap.md`](roadmap.md) is authoritative for the **delivery plan**.
- [`user-stories.md`](user-stories.md) is authoritative for **business intent**.

## Maintenance principle

**No fact is duplicated.** Values, data and interface contracts, environment, and traceability live
**once** in `reference.md`; every other document **links** to it. A decision that changes is updated
in `reference.md` (and `adr.md` if the reasoning evolves) and gets an entry in `decision-log.md`.

<!-- Stack reminder — REQUIRED, and it must be TRUE of this repository. State, in two or three
     sentences: what the verification gate actually is (an automated suite with a coverage/CI gate,
     or only a mechanical check plus a manual recette — say plainly which one is the PRIMARY gate),
     and which contracts in this codebase break SILENTLY when changed (schemas, wire formats,
     mapping/config files, generated snapshots, public API shapes). Never claim a gate the repo does
     not have; the honest negative ("this repo has no automated test suite") is the useful sentence.
     Contract changes are tracked in reference.md. -->

> **Stack reminder:** <the true verification story of this repo, and its silently-breaking contracts>
