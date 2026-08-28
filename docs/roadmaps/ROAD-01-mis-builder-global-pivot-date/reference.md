# ROAD-01 — Canonical reference (single source of truth)

> **Status:** DRAFT · **Roadmap ID:** ROAD-01 · **Last updated:** 2026-08-28
>
> **Role:** hold the facts shared by the whole document set **exactly once**. **No value, contract,
> or rule on this page is copied** elsewhere: the other files link to it by anchor
> (e.g. `reference.md#3-parameters`).
>
> Companions: [`README.md`](README.md) · [`adr.md`](adr.md) · [`decision-log.md`](decision-log.md) ·
> [`roadmap.md`](roadmap.md) · [`spec.md`](spec.md) · [`user-stories.md`](user-stories.md) ·
> [`user-tests.md`](user-tests.md).

## 1. Sources

- Design spec written earlier in this workstream: `docs/superpowers/specs/2026-08-28-mis-builder-global-pivot-date-design.md`.
- Implementation plan already validated: `docs/superpowers/plans/2026-08-28-mis-builder-global-pivot-date.md`.
- Core code read directly: `mis_builder/models/mis_report_instance.py` (fields `date`, `pivot_date`,
  methods `_compute_pivot_date`, `_compute_dates`, constants `MODE_REL`/`MODE_FIX`/`MODE_NONE`).
- `mis_builder/security/res_groups.xml`, `mis_builder/security/ir.model.access.csv` (existing access
  pattern for `mis.report.instance`).
- `mis_builder/views/mis_report.xml` (menu `mis_report_conf_menu`), `mis_builder/views/mis_report_instance.xml`
  (form view `mis_report_instance_view_form`).
- `mis_builder_budget/` directory layout, used as the reference convention for an extension module
  (`readme/`, `security/`, `models/`, `views/`, `tests/`).
- Repo tooling read directly: `.github/workflows/test.yml`, `.github/workflows/pre-commit.yml`,
  `.coveragerc`, `.pre-commit-config.yaml`, `.ruff.toml`, `.pylintrc`, `.pylintrc-mandatory`,
  `oca_dependencies.txt`, `test-requirements.txt`, `checklog-odoo.cfg`.
- `git log --oneline` (commit message convention).

## 2. Glossary

| Term | Definition |
|---|---|
| Pivot date | The reference date (`mis.report.instance.pivot_date`) that every `mode=relative` period of a report instance is computed against. |
| Base date | The legacy per-instance `date` field on `mis.report.instance` that used to feed `pivot_date`; superseded by the global singleton in this scope, hidden but not removed. |
| Global pivot date | The single `mis.report.global.date` record introduced by this scope, which now feeds every report instance's `pivot_date`. |
| Singleton | A model deliberately restricted to holding exactly one record, enforced in code. |
| Relative period (`MODE_REL`) | A `mis.report.instance.period` configured with `mode="relative"`, whose `date_from`/`date_to` are computed as an offset from the pivot date rather than stored manually. |
| YTD (`is_ytd`) | A period flag (unchanged by this scope) that forces `date_from` to January 1st of the year of the computed `date_to`. |

## 3. Parameters

| Parameter | Value / authority | Notes |
|---|---|---|
| Global pivot date value | `mis.report.global.date` singleton record, field `date` | Exactly one row, enforced by the model's `create()` override — see [§4 bis](#4-bis-sourcing) and [§4](#4-pivot-date-resolution-order) |
| Reset schedule | `ir.cron` record `mis_builder_global_pivot_date.ir_cron_reset_global_pivot_date`; `interval_type="months"`, `interval_number=1` | Fires monthly; action resets `date` to the 1st of the current month |
| Read access | `base.group_user` | `ir.model.access.csv` row `access_mis_report_global_date_user` |
| Write / create / unlink access | `account.group_account_manager` | `ir.model.access.csv` row `access_mis_report_global_date_manager`; mirrors `mis.report.instance`'s own access rows in `mis_builder/security/ir.model.access.csv` |
| Context override | `mis_pivot_date` context key | Already defined in core `mis_builder/models/mis_report_instance.py`; unchanged by this scope, still takes priority over the global date |

## 4. Pivot date resolution order

1. If `self.env.context.get("mis_pivot_date")` is set, it wins — unchanged core behavior.
2. Otherwise, `pivot_date = global_date_id.date` — new behavior introduced by this scope.
3. `global_date_id` is required on every `mis.report.instance`; a record without one only occurs
   transiently before the default/`post_init_hook` runs.
4. The legacy `date` field on `mis.report.instance` is no longer read by `_compute_pivot_date`. It is
   hidden in the form but the database column is left in place — no data migration or column removal.

<a id="4-bis-sourcing"></a>
## 4 bis. Sourcing (standard → existing component → new development)

| Step | Question | Outcome if yes |
|---|---|---|
| **S1 — Standard capability** | Is this already covered by the platform/framework/product we run — an existing feature, or mere configuration? | Configuration — no code |
| **S2 — Existing component** | Otherwise, does an existing library / package / module / plugin cover it, adaptable at **low cost**? | Component adopted as-is, or extended rather than reimplemented |
| **S3 — New development** | Only if S1 and S2 fail | New-development decision, recorded with the S1/S2 findings as justification |

| Feature | Verdict | Evidence (what was searched, what was found, why rejected) |
|---|---|---|
| F1 — Global pivot date singleton | S3 | S1: no built-in Odoo/`mis_builder` mechanism centralizes the base/pivot date across `mis.report.instance` records — each instance's `date` field is fully independent (`mis_builder/models/mis_report_instance.py`, `_compute_pivot_date`/`pivot_date`/`date` fields); no config toggle exists. S2: the repo's only relevant existing dependency is OCA `date_range` (`server-ux`, declared in `mis_builder/__manifest__.py`), which centralizes *period* boundaries (already used per-column via `mode=relative, type=date_range`), not an arbitrary shared "pivot"/"base" date per report instance; no module among this repo's own dependencies (`oca_dependencies.txt`: reporting-engine, server-ux, web) or sibling addons (`mis_builder_budget`, `mis_builder_demo`) provides this. Rejected: ~100% functional gap. → New development. |
| F2 — Automatic monthly reset | S3 | Same search as F1 — no existing scheduled action or config in `mis_builder`/`date_range` resets any date field monthly; `mis_builder/datas/ir_cron.xml` only defines an unrelated report-vacuum cron (`_vacuum_report`, every 4 hours). → New development, bundled with F1's model. |
| F3 — Manual override screen | S1 (considered, rejected) then S3 | S1: Odoo's native list-view multi-edit (select several `mis.report.instance` rows, edit the "Base date" column, apply to selection) was evaluated first during brainstorming and rejected — it only lets a user type the same value N times per action, does not stay in sync for reports created afterward, and does not give one live, reactive source of truth. S2: no existing addon in this repo's dependency graph exposes a settings-style singleton form for this. → New development: a minimal dedicated form + server action. |

## 5. Pivot date computation flow

1. Entry point: any read of `mis.report.instance.pivot_date` — used internally by
   `mis.report.instance.period._compute_dates` (`mis_builder/models/mis_report_instance.py`, depends
   on `report_instance_id.pivot_date`).
2. `MisReportInstance._compute_pivot_date` (overridden by this module) checks context key
   `mis_pivot_date` first (§3).
3. Otherwise it reads `record.global_date_id.date` (§3).
4. `@api.depends("global_date_id.date")` means writing a new `date` on the singleton invalidates and
   recomputes `pivot_date` on every instance pointing to it — cascading into
   `mis.report.instance.period._compute_dates` (core, unchanged) for every relative period of every
   report, with no further action.
5. Monthly, `ir.cron` calls `MisReportGlobalDate._cron_reset_to_first_of_month()`, which writes `date`
   on the singleton (via `_get_singleton()`), retriggering step 4 for the whole system.

## 6. Data & interface contracts

- New model `mis.report.global.date`: field `date` (Date, required). Consumer:
  `mis.report.instance._compute_pivot_date` (this module) and the manual-override form
  (`views/mis_report_global_date_views.xml`).
- New field `mis.report.instance.global_date_id` (Many2one to `mis.report.global.date`, required).
  Consumer: `_compute_pivot_date` (this module); read implicitly by any report/preview/export flow in
  core `mis_builder` that reads `pivot_date`.
- `ir.cron` XML id `mis_builder_global_pivot_date.ir_cron_reset_global_pivot_date`: consumer is
  Odoo's cron dispatcher — renaming or removing this id silently stops the monthly reset (no error,
  simply no more automatic recompute).
- `security/ir.model.access.csv` rows `access_mis_report_global_date_manager` /
  `access_mis_report_global_date_user`: consumer is Odoo's ACL layer — the `model_id:id` column must
  resolve to `model_mis_report_global_date`; a typo here silently leaves the model with zero access
  for everyone except the superuser.
- Inherited view `mis_report_instance_view_form_hide_date` (xpath on
  `mis_builder.mis_report_instance_view_form`): consumer is the report instance form. If core
  `mis_builder` ever renames/removes the `date` field's XML node, the xpath errors loudly on view
  load (not silent) — acceptable per Odoo view-inheritance semantics.
- `readme/DESCRIPTION.md` → consumed by the `oca-gen-addon-readme` pre-commit hook to generate
  `README.rst`; hand-editing `README.rst` is silently overwritten at the next `pre-commit run`.

## 7. Environment & production verification

- Runs inside the same Odoo 19.0 process as `mis_builder` — no new service, no new environment
  variable, no secret.
- Deploy: install/upgrade like any other Odoo addon (`-i mis_builder_global_pivot_date` on first
  deploy, `-u` on later changes); no data migration script beyond the module's own `post_init_hook`.
- Build step every contributor must run before pushing: `pre-commit run --all-files` locally at
  least once after adding the module files, so the `whool-init` hook generates
  `setup/mis_builder_global_pivot_date/` (OCA per-addon packaging stub) and `oca-gen-addon-readme`
  generates `mis_builder_global_pivot_date/README.rst` from `readme/DESCRIPTION.md`. Both are
  enforced by CI (`.github/workflows/pre-commit.yml` fails the build if generated files are missing
  or stale).
- Verification gate (full breakdown in [`roadmap.md §5`](roadmap.md#5-verification-strategy)): CI's
  `.github/workflows/test.yml` job runs this module's own `tests/` via OCA's `oca_run_tests` inside
  the `oca-ci` Odoo 19.0 container against a real Postgres database — this is the environment new
  tests must pass in, not just a local run.

## 8. Technical conventions

- Commit messages: OCA bracket-tag convention observed in `git log` (`[FIX]`, `[IMP]`, `[UPD]`), not
  Conventional Commits — see [`roadmap.md §4`](roadmap.md#4-pr-plan--execution).
- License header on every Python/XML file: `# License AGPL-3.0 or later (https://www.gnu.org/licenses/agpl.html).`,
  matching every file in `mis_builder/` and `mis_builder_budget/`.
- Translatable strings via `self.env._(...)`, matching `mis_builder/models/mis_report_instance.py`'s
  own usage (not a bare `_()`).
- No file under `mis_builder/` (core) may be modified by this scope — see [§9](#9-scope) and
  [`adr.md#adr-001`](adr.md#adr-001).
- Formatting/linting enforced by `.pre-commit-config.yaml`: `ruff` + `ruff-format` (`.ruff.toml`,
  target py310), `pylint_odoo` mandatory tier (`.pylintrc-mandatory`, blocking) plus an informational
  tier (`.pylintrc`, `--exit-zero`), `oca-checks-odoo-module`, `prettier` (XML/JSON/MD/YAML),
  `oca-gen-addon-readme`, `whool-init`. All run in CI via `.github/workflows/pre-commit.yml` and must
  be clean before merge.

## 9. Scope

**In scope:** the new `mis_builder_global_pivot_date` module — singleton model, monthly cron,
`mis.report.instance` linkage, manual-override form/menu, hiding the legacy `date` field,
`post_init_hook` migration of pre-existing instances, tests, and module documentation.

**Out of scope:**
- Multiple named "date groups" per report — the user explicitly chose a single global date for the
  whole system (see `decision-log.md`).
- Any modification to a file under `mis_builder/` (core) — extension module only, to avoid conflicts
  with upstream OCA syncs (`adr.md#adr-001`).
- Changes to the YTD (`is_ytd`) or column-comparison (`cmpcol`) mechanisms — both already work purely
  off `pivot_date` and need no change.
- A per-report opt-out from the global date — explicitly rejected; all reports are mandatorily
  linked.
- Data migration or removal of the now-unused `mis.report.instance.date` column — left in place,
  only hidden in the UI.

## 10. Security model

- Authentication/authorization: standard Odoo ACL via `security/ir.model.access.csv` —
  `base.group_user` read-only, `account.group_account_manager` full CRUD on
  `mis.report.global.date`, mirroring `mis.report.instance`'s own access rights in core
  (`mis_builder/security/ir.model.access.csv`, rows `manage_mis_report_instance` /
  `access_mis_report_instance`).
- No new input surface beyond a single Date field — no injection/escaping concern (the Odoo ORM
  parameterizes all field writes).
- No secrets, no personal data, no externally reachable endpoint introduced.
- The `create()` guard (`UserError` on a second record) is an application-level invariant, not a
  security control — an `account.group_account_manager` user can still edit the date freely; that is
  the intended, authorized "manual override" path (F3).

| Capability | Who can reach it |
|---|---|
| Read the global pivot date | Any internal user (`base.group_user`) |
| Edit / reset the global pivot date | Accounting Manager (`account.group_account_manager`) only |
| Create a second global date record | No one — blocked for everyone, including managers, by the model's own `create()` override |

## 11. Open questions

*No blocking open question remaining.*

## 12. Traceability matrix (master)

| Feature | SPEC | US | Recette | PR |
|---|---|---|---|---|
| F1 — Global pivot date singleton | [SPEC-FR-GPD1..7](spec.md#3-functional-requirements-normative) | [US-1](user-stories.md#us-1) | R1 | PR-01 |
| F2 — Automatic monthly reset | [SPEC-FR-AMR1..2](spec.md#3-functional-requirements-normative) | [US-2](user-stories.md#us-2) | R2 | PR-01 |
| F3 — Manual override screen | [SPEC-FR-MOV1..2](spec.md#3-functional-requirements-normative) | [US-3](user-stories.md#us-3) | R3 | PR-01, PR-02 |
