# ROADMAP — ROAD-01: MIS Builder Global Pivot Date

> **Status:** DRAFT · **Roadmap ID:** ROAD-01 · **Last updated:** 2026-08-28 · **Project lead:** Unassigned
>
> **Role:** the **technical delivery view** — context, PR plan, verification strategy, tracker,
> operational rollout, risks. Facts → [`reference.md`](reference.md); reasoning →
> [`adr.md`](adr.md); history → [`decision-log.md`](decision-log.md); requirements →
> [`spec.md`](spec.md). Index: [`README.md`](README.md).

---

## 1. Context

Every `mis.report.instance` in this repository already uses relative periods (`mode=relative`)
computed from its own `pivot_date`. Today each report instance carries its own independent "Base
date" field, so moving the reporting date forward means editing every report one by one. This
roadmap centralizes that single value behind one record so that changing it once updates every
report's `pivot_date` simultaneously, defaults automatically to the 1st of the current month, and
still allows a manual override for exceptional cases (e.g. re-running a closed month). Full
reasoning: [`reference.md §4`](reference.md#4-pivot-date-resolution-order) and
[`reference.md §4 bis`](reference.md#4-bis-sourcing).

**Dependencies & existing components**

| Dependency | Type | Notes |
|---|---|---|
| `mis_builder` (core) | Odoo addon, read-only dependency | Must not be modified — [`adr.md#adr-001`](adr.md#adr-001) |
| `date_range` (OCA `server-ux`) | Existing dependency of `mis_builder`, not extended | Centralizes *period* boundaries, not the pivot date itself — evaluated and rejected as a fit, [`reference.md §4 bis`](reference.md#4-bis-sourcing) |

**Related roadmaps:** none — this is the first roadmap (`ROAD-01`) in this repository.

## 2. Executive summary

After delivery, this repository gains one screen (Accounting > Configuration > MIS Reporting >
Global Pivot Date) holding a single date. Changing it instantly updates every MIS report that uses
relative periods, without touching each report individually. Left alone, it resets itself to the 1st
of the current month at the start of every month — no maintenance required in the common case, and
a manual override remains available for exceptional reruns.

## 3. Feature description

| Feature | Summary | US | SPEC |
|---|---|---|---|
| **F1 — Global pivot date singleton** | One record drives `pivot_date` on every report instance | [US-1](user-stories.md#us-1) | [SPEC-FR-GPD1..7](spec.md#3-functional-requirements-normative) |
| **F2 — Automatic monthly reset** | The singleton resets itself to the 1st of the current month every month | [US-2](user-stories.md#us-2) | [SPEC-FR-AMR1..2](spec.md#3-functional-requirements-normative) |
| **F3 — Manual override screen** | A dedicated form lets a manager force a different date when needed | [US-3](user-stories.md#us-3) | [SPEC-FR-MOV1..2](spec.md#3-functional-requirements-normative) |

## 4. PR plan & execution

### PR-01 — Global pivot date backend (model, cron, report instance linkage)
**Goal:** Introduce the singleton model, its monthly reset cron, and wire every `mis.report.instance` to it reactively.
**Branch:** `feat/ROAD-01-PR-01-mis-builder-global-pivot-date`
**Depends on:** Nothing
**Sourcing:** S3 — [reference.md §4 bis](reference.md#4-bis-sourcing)

| # | Commit | Type | Est. | Description |
|---|---|---|---|---|
| 1 | `[ADD] mis_builder_global_pivot_date: tests for the global pivot date singleton` | ADD | ~30 | Failing tests for `_get_singleton` / create-guard |
| 2 | `[ADD] mis_builder_global_pivot_date: global pivot date singleton model` | ADD | ~60 | Module skeleton, manifest, security, `mis.report.global.date` model |
| 3 | `[ADD] mis_builder_global_pivot_date: tests for the monthly reset cron` | ADD | ~10 | Failing test for `_cron_reset_to_first_of_month` |
| 4 | `[ADD] mis_builder_global_pivot_date: monthly reset cron and initial data` | ADD | ~40 | `_cron_reset_to_first_of_month`, `data/mis_report_global_date_data.xml`, `data/ir_cron.xml` |
| 5 | `[ADD] mis_builder_global_pivot_date: tests for the mis.report.instance linkage` | ADD | ~50 | Failing tests for `global_date_id`, `_compute_pivot_date` override, `post_init_hook` |
| 6 | `[ADD] mis_builder_global_pivot_date: link mis.report.instance to the global pivot date` | ADD | ~35 | `models/mis_report_instance.py`, `post_init_hook` in root `__init__.py` |

**PR-01 total:** ~225

---

### PR-02 — Global pivot date UI and documentation
**Goal:** Expose the manual-override screen, hide the now-superseded per-instance field, and document the module.
**Branch:** `feat/ROAD-01-PR-02-mis-builder-global-pivot-date`
**Depends on:** PR-01 merged
**Sourcing:** S3 — [reference.md §4 bis](reference.md#4-bis-sourcing)

| # | Commit | Type | Est. | Description |
|---|---|---|---|---|
| 1 | `[ADD] mis_builder_global_pivot_date: tests for the global pivot date screen` | ADD | ~25 | Failing tests for the menu/action/hidden field |
| 2 | `[ADD] mis_builder_global_pivot_date: global pivot date form, menu and hide legacy field` | ADD | ~55 | `views/mis_report_global_date_views.xml`, `views/mis_report_instance_views.xml` |
| 3 | `[UPD] mis_builder_global_pivot_date: add module readme` | UPD | ~20 | `readme/DESCRIPTION.md`; `README.rst` generated by `pre-commit run --all-files` (do not hand-edit — [reference.md §6](reference.md#6-data--interface-contracts)) |

**PR-02 total:** ~100

---

## 5. Verification strategy

This repository has an automated test suite that CI gates on — this is the **PRIMARY** gate. The
manual recette (`user-tests.md`) complements it; it does not replace it.

- **Mechanical gate (required):** `pre-commit run --all-files --show-diff-on-failure` — `ruff` +
  `ruff-format` (`.ruff.toml`), `pylint_odoo` mandatory tier (`.pylintrc-mandatory`, blocking) plus
  an informational tier (`.pylintrc`), `oca-checks-odoo-module`, `prettier`, `oca-gen-addon-readme`,
  `whool-init`. Enforced in CI by `.github/workflows/pre-commit.yml`.
- **Automated suite (primary gate):** this module's own `mis_builder_global_pivot_date/tests/test_mis_report_global_date.py`
  (Odoo `TransactionCase`, not pytest), run the same way `mis_builder`'s own suite is — via OCA's
  `oca_run_tests` helper inside the `oca-ci` Odoo 19.0 container against a real Postgres database,
  wired through `.github/workflows/test.yml` (`oca_install_addons` → `oca_init_test_database` →
  `oca_run_tests`). No enforced minimum coverage percentage is configured in this repo (Codecov
  receives the report, but no threshold gates the merge).
- **Contract check:** for each item in [`reference.md §6`](reference.md#6-data--interface-contracts)
  — confirm the `ir.cron` XML id still resolves, the two `ir.model.access.csv` rows still grant the
  intended groups, and the inherited view's xpath (`mis_report_instance_view_form_hide_date`) still
  applies cleanly.
- **Manual recette:** `user-tests.md` R1–R3 — complements the CI-gated automated suite by covering
  what Python tests cannot see (real form rendering, menu navigation, visually confirming report
  columns recompute).
- **Regression watch:** core `mis_builder/tests/test_period_dates.py` sets `instance.date` directly
  and expects `pivot_date` to follow it; this only diverges from its previous behavior in a database
  where `mis_builder_global_pivot_date` is also installed. It is not run as part of this module's own
  CI job and is not modified by this scope ([`reference.md §9`](reference.md#9-scope)).
- **Optional targeted probe:** `python odoo-bin shell -d <db>` after install, then
  `env["mis.report.global.date"]._get_singleton()` and
  `env["mis.report.instance"].search([]).mapped("global_date_id")` to confirm no record was left
  unlinked.

## 6. Delivery tracker

| PR | Status | Branch | Merged | Notes |
|---|---|---|---|---|
| PR-01 | TODO | `feat/ROAD-01-PR-01-mis-builder-global-pivot-date` | — | — |
| PR-02 | TODO | `feat/ROAD-01-PR-02-mis-builder-global-pivot-date` | — | — |

**Completion:** 0 / 2 PRs merged

## 7. Operational rollout & enablement (non-code)

| Action | Owner | Due | Status |
|---|---|---|---|
| Run `pre-commit run --all-files` locally once after adding the module, to generate `setup/mis_builder_global_pivot_date/` and `README.rst` | PR-01 author | PR-01 | TODO |
| Install/upgrade the module on target Odoo instances (`-i mis_builder_global_pivot_date`) | Deployer | PR-02 merged | TODO |
| Communicate to accounting users that "Base date" is now hidden, replaced by Accounting > Configuration > MIS Reporting > Global Pivot Date | Project lead (unassigned) | PR-02 merged | TODO |

## 8. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| A database running core `mis_builder`'s own test suite alongside this module installed would see `test_period_dates.py` fail, since `date` no longer drives `pivot_date` | Low | Low | Documented as an accepted, expected consequence ([`reference.md §9`](reference.md#9-scope), §5 regression watch above); this module's own CI job does not install alongside a run of core's test suite |
| Odoo's `_auto_init` may or may not backfill the new required `global_date_id` field automatically depending on version nuances | Low | Med | `post_init_hook` explicitly backfills any instance left with `global_date_id = False`, independent of ORM auto-default behavior (`test_post_init_hook_backfills_existing_instances`) |
| A future contributor hand-edits `README.rst`, which `oca-gen-addon-readme` then silently overwrites or CI flags as drifted | Low | Low | Documented in [`reference.md §6`](reference.md#6-data--interface-contracts) and §4 above: only `readme/DESCRIPTION.md` is hand-edited |

## 9. User recette

See [`user-tests.md`](user-tests.md) — a **complement** to the automated, CI-gated suite (consistent
with §5), not a substitute for it.
