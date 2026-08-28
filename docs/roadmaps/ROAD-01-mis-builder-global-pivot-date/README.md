# ROAD-01 — MIS Builder Global Pivot Date

> **Status:** DRAFT · **Project lead:** Unassigned · **Last updated:** 2026-08-28

Centralizes the pivot date used by every MIS Builder report instance behind one record, so that
changing it once updates all reports at once, resets automatically to the 1st of the current month,
and still allows a manual override.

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

> **Stack reminder:** this repository (Odoo 19.0 OCA-style addons) has an automated test suite that
> CI gates on (`.github/workflows/test.yml`, running each addon's own `tests/` via OCA's
> `oca_run_tests` inside the `oca-ci` container) — that is the **primary** verification gate; there
> is no enforced minimum coverage threshold. A separate `pre-commit.yml` CI job enforces linting,
> formatting, and OCA module structure checks (`ruff`, `pylint_odoo` mandatory tier,
> `oca-checks-odoo-module`, `oca-gen-addon-readme`, `whool-init`). Contracts that break **silently**
> here: `__manifest__.py` data/demo file lists (wrong order or a missing entry silently fails to
> load), `security/ir.model.access.csv` rows keyed by exact id/model references, and XML `record`
> external ids referenced by `ref()` elsewhere. All tracked in [`reference.md §6`](reference.md#6-data--interface-contracts).
