# ROAD-01 — Decision log (chronological history)

> **Role:** keep the **chronological trace** of scoping revisions. The **current** state lives in
> [`reference.md`](reference.md) (facts) and [`adr.md`](adr.md) (reasoning); this log records
> **how we got there**. Newest first.
>
> Format per entry: title · date · what changed · ADR / sections affected.

---

## Initial scoping — 2026-08-28

- Roadmap created from an earlier brainstorming/design session and its implementation plan:
  `docs/superpowers/specs/2026-08-28-mis-builder-global-pivot-date-design.md` and
  `docs/superpowers/plans/2026-08-28-mis-builder-global-pivot-date.md`.
- Decisions carried over from that session: a single global date for the whole system (no
  multi-group support), all report instances mandatorily linked (no per-report opt-out), automatic
  monthly reset to the 1st of the current month with a manual override retained, delivered as a
  separate extension module to avoid touching core `mis_builder` (which this repo syncs from
  upstream OCA regularly).
- Project lead intentionally left unassigned, per explicit instruction when this roadmap was
  generated.
- Repository profiled to derive the real verification gate: automated test suite gated by CI
  (`.github/workflows/test.yml`, OCA `oca_run_tests`) as the primary gate, `pre-commit` as the
  mechanical gate, no enforced coverage threshold, OCA bracket-tag commit convention
  (`[ADD]`/`[FIX]`/`[IMP]`/`[UPD]`).

**Impact:** `adr.md` (ADR-001, ADR-002, ADR-003); `spec.md` SPEC-01 all sections; `roadmap.md`
PR-01/PR-02 and §5 verification strategy.

---
