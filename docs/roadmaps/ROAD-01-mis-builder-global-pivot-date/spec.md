# ROAD-01 — Specification (SPEC-01): MIS Builder Global Pivot Date

> **Status:** DRAFT · **Spec ID:** SPEC-01 (attached to **ROAD-01**) · **Last updated:** 2026-08-28
>
> **Role:** the **normative, verifiable "what"** — numbered, atomic, testable requirements
> (`SPEC-FR-*` / `SPEC-NFR-*`), data & interface contracts, state machine. The underlying **facts**
> live in [`reference.md`](reference.md) — this spec **references** them without copying.
>
> **Conventions:** "**MUST**" = required · "**SHOULD**" = recommended · "**MAY**" = optional.
> Every requirement **names its check** — a test id or planned test file, a contract check against
> [`reference.md §6`](reference.md#6-data--interface-contracts), or an R-test in
> [`user-tests.md`](user-tests.md). A requirement with no named check is not yet a requirement.

---

## 1. Object & scope

This spec covers the new `mis_builder_global_pivot_date` module: a single system-wide pivot date
that drives `pivot_date` on every `mis.report.instance`, replacing the need to edit each report's
own "Base date" individually. See [`reference.md §9`](reference.md#9-scope) for the full in/out of
scope list, and [`reference.md §2`](reference.md#2-glossary) for terms.

## 2. Data & interface contracts

The authoritative shape is [`reference.md §6`](reference.md#6-data--interface-contracts) — this
section references it, it does not repeat it: the new model `mis.report.global.date`, the new field
`mis.report.instance.global_date_id`, the `ir.cron` XML id, the two `ir.model.access.csv` rows, and
the inherited form view xpath.

## 3. Functional requirements (normative)

### Global Pivot Date (GPD)

- **SPEC-FR-GPD1** — The system MUST allow exactly one `mis.report.global.date` record to exist;
  creating a second one MUST be rejected. *Check:* `test_create_second_record_raises`.
- **SPEC-FR-GPD2** — `mis.report.global.date._get_singleton()` MUST return the existing record, and
  MUST create it (defaulted to the 1st day of the current month) only if none exists yet.
  *Check:* `test_get_singleton_creates_one_if_missing`, `test_get_singleton_returns_existing_record`.
- **SPEC-FR-GPD3** — Every `mis.report.instance` MUST be linked to the global singleton via a
  required `global_date_id` field. *Check:* `test_new_instance_is_linked_to_singleton`.
- **SPEC-FR-GPD4** — `mis.report.instance.pivot_date` MUST be computed from `global_date_id.date`
  when no `mis_pivot_date` context key is present. *Check:* `test_instance_pivot_date_follows_global_date`.
- **SPEC-FR-GPD5** — Changing the `date` field on the global singleton MUST reactively update
  `pivot_date` on every linked report instance, with no further action required.
  *Check:* `test_changing_global_date_updates_all_instances`.
- **SPEC-FR-GPD6** — The existing `mis_pivot_date` context override (core `mis_builder`) MUST
  continue to take priority over the global singleton when present.
  *Check:* `test_context_pivot_date_still_takes_priority`.
- **SPEC-FR-GPD7** — `mis.report.instance` records already present before this module's installation
  MUST be backfilled to reference the singleton, via `post_init_hook`.
  *Check:* `test_post_init_hook_backfills_existing_instances`.

### Automatic Monthly Reset (AMR)

- **SPEC-FR-AMR1** — A scheduled action MUST reset the global singleton's `date` to the 1st day of
  the current calendar month, on a monthly recurrence, per the cron schedule parameter in
  [`reference.md §3`](reference.md#3-parameters).
  *Check:* `test_cron_resets_to_first_of_month`; contract check on `data/ir_cron.xml`.
- **SPEC-FR-AMR2** — The initial singleton record created at install time MUST default to the 1st
  day of the current month. *Check:* `test_get_singleton_creates_one_if_missing`.

### Manual Override Screen (MOV)

- **SPEC-FR-MOV1** — A menu entry under the existing MIS Reporting configuration menu
  (`mis_builder.mis_report_conf_menu`) MUST open the singleton record directly in form view, without
  exposing create/delete actions. *Check:* `test_menu_and_action_are_registered`,
  `test_open_action_returns_singleton_form`.
- **SPEC-FR-MOV2** — The now-superseded `date` ("Base date") field on the `mis.report.instance` form
  MUST be hidden. *Check:* `test_report_instance_form_hides_date_field`.

## 4. State machine (if applicable)

Not applicable: the singleton carries a single scalar `date` field with no status/lifecycle field,
and no state transitions are introduced by this scope.

## 5. Non-functional requirements

- **SPEC-NFR-COMPAT** — This module MUST NOT modify any file under `mis_builder/` (core).
  *Check:* diff review of PR-01 and PR-02 — every changed path is under `mis_builder_global_pivot_date/`.
- **SPEC-NFR-SEC** — Access to `mis.report.global.date` MUST follow the read/write authority split
  defined in [`reference.md §3`](reference.md#3-parameters) and [`§10`](reference.md#10-security-model).
  *Check:* `security/ir.model.access.csv` review + recette R3.1.
- **SPEC-NFR-I18N** — User-facing strings (field labels, menu, error message) MUST use translatable
  calls (`self.env._()`, `fields.Date(string=...)`), consistent with
  `mis_builder/models/mis_report_instance.py`'s own convention.
  *Check:* `pylint_odoo` mandatory tier (`.pylintrc-mandatory`), enforced by the `pre-commit.yml` CI
  job.
- **SPEC-NFR-PKG** — The new addon MUST carry a valid OCA metapackage stub under
  `setup/mis_builder_global_pivot_date/` (generated via the `whool-init` pre-commit hook), and
  `README.rst` (generated via `oca-gen-addon-readme` from `readme/DESCRIPTION.md`) MUST NOT be
  hand-edited. *Check:* `pre-commit run --all-files --show-diff-on-failure`, enforced by
  `.github/workflows/pre-commit.yml`.

## 6. Traceability

See the master matrix in [`reference.md §12`](reference.md#12-traceability-matrix-master). Every
`SPEC-FR-*` and `SPEC-NFR-*` here maps to a Feature and a US there; consistency is maintained in
that one table, not duplicated here.
