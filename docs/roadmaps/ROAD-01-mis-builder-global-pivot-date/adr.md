# ROAD-01 — Architecture decisions (ADR)

> **Role:** carry the **reasoning** behind decisions (Context / Options / Decision / Consequences).
> The **facts** that follow from them live in [`reference.md`](reference.md); the **history** of
> revisions in [`decision-log.md`](decision-log.md). Every ADR carries a `Status:`.
>
> **Naming:** `ADR-001`, `ADR-002`, … numbered within this roadmap.
>
> **Status values:** `Accepted` · `Proposed` · `Superseded` · `Rejected`. A delivery workflow may
> refuse to implement a PR that depends on an ADR not yet `Accepted`.

---

<a id="adr-001"></a>
## ADR-001 — Ship as a separate extension module, not a core `mis_builder` change

**Status:** Accepted

**Context:** The pivot-date centralization requires changing how `mis.report.instance.pivot_date` is
computed. This repository (`TM-Holding/mis-builder9`) tracks the upstream OCA `mis-builder` project
and regularly merges from it (Weblate translation commits, merged upstream PRs — see `git log`).

**Options considered:**
- Option A — Modify `mis_builder/models/mis_report_instance.py` directly. Rejected: any future
  upstream merge touching the same lines (`date`, `pivot_date`, `_compute_pivot_date`) would conflict
  with this local change, and the change would need to be re-applied or re-resolved on every sync.
- Option B — New extension module `mis_builder_global_pivot_date` that `_inherit`s
  `mis.report.instance` and fully overrides `_compute_pivot_date`.

**Decision:** Option B. This matches the pattern this repository already uses for its own
extensions (`mis_builder_budget`, `mis_builder_demo` are both separate addons, not core edits).

**Consequences:**
- ✅ Zero risk of merge conflicts with upstream OCA `mis_builder` syncs.
- ⚠️ The module must fully replace `_compute_pivot_date` (new `@api.depends`) rather than incrementally
  extend it, since the core method does not call any override hook.

---

<a id="adr-002"></a>
## ADR-002 — A dedicated singleton model, not `ir.config_parameter` or a `res.company` field

**Status:** Accepted

**Context:** The global date needs to (a) be editable through a normal Odoo form, and (b) participate
in Odoo's reactive compute graph, so that changing it recomputes `pivot_date` on every
`mis.report.instance` without any manual action or button.

**Options considered:**
- Option A — `ir.config_parameter` holding the date as a string. Rejected: not a relational field, so
  `@api.depends` cannot traverse it to trigger a reactive recompute on `mis.report.instance`; would
  require a manual "push" action (button/cron forcing recompute), which is a weaker guarantee than a
  native dependency graph.
- Option B — A `date` field directly on `res.company`. Rejected: the user explicitly asked for **one**
  global date for the whole system, not one per company (see `decision-log.md`); would also
  conflate an operational reporting setting with company master data.
- Option C — A new model `mis.report.global.date` with exactly one record, linked from
  `mis.report.instance` via a Many2one (`global_date_id`), and `_compute_pivot_date` declared with
  `@api.depends("global_date_id.date")`.

**Decision:** Option C.

**Consequences:**
- ✅ Editing the singleton's `date` field reactively recomputes `pivot_date` on every linked instance
  — no button, no cron needed for the "push" itself.
- ✅ Consistent with this codebase's existing pattern of centralizing a value in one small model and
  referencing it via Many2one (e.g. `date.range` for period boundaries).
- ⚠️ Requires an explicit `create()` guard to actually enforce "exactly one record", since Odoo does
  not have a native singleton model type.

---

<a id="adr-003"></a>
## ADR-003 — Monthly cron reset on a stored, overridable field — not a purely computed value

**Status:** Accepted

**Context:** The default behavior wanted is "always the 1st of the current month, with no manual
action". A purely computed (non-stored) `date` field recalculated on every access would achieve that
with zero data and zero cron — but the user also explicitly asked to keep the ability to force a
different date manually (e.g. to re-run a closed month's reports).

**Options considered:**
- Option A — Non-stored computed `date`, always `= first day of current month`, never overridable.
  Rejected: removes the manual-override capability required by US-3.
- Option B — Stored `date` field, defaulted to the 1st of the current month at install time, reset
  monthly by an `ir.cron`, editable at any time in between.

**Decision:** Option B.

**Consequences:**
- ✅ Satisfies both "automatic by default" (US-2) and "manual override when needed" (US-3).
- ⚠️ A manual override made mid-month is implicitly cleared at the next monthly cron run (the 1st of
  the following month) — this is the intended, self-clearing behavior for a "temporary" override, not
  a bug.

---
