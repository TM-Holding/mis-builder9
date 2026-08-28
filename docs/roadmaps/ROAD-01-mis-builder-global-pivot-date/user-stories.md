# ROAD-01 — User stories (functional view)

> **Role:** the **functional "what"** — one *user story* per feature + acceptance criteria. The
> technical **"how"** is in [`spec.md`](spec.md) and [`adr.md`](adr.md); the **facts** in
> [`reference.md`](reference.md). Mapping: **US-N ↔ Feature N**.
>
> Acceptance criteria stay GitHub task-list checkboxes (`- [ ]`) — the delivery workflow ticks them
> as they are demonstrably met, so keep one verifiable claim per line and tag the `SPEC` id it
> checks.

---

<a id="us-1"></a>
## US-1 — One date drives every report

**As an** accounting user who prints MIS reports, **I want** to change a single date and have every
MIS report's pivot date follow it, **so that** I don't have to edit each report instance's Base date
one by one.

**Acceptance criteria:**
- [ ] Changing the global pivot date updates `pivot_date` on every existing report instance without
  any further action (SPEC-FR-GPD5)
- [ ] A newly created report instance is automatically linked to the same global date (SPEC-FR-GPD3)
- [ ] A report opened with an explicit `mis_pivot_date` context override still honors that override
  over the global date (SPEC-FR-GPD6)

---

<a id="us-2"></a>
## US-2 — The date stays current on its own

**As an** accounting user, **I want** the reporting date to automatically be the 1st of the current
month without me touching anything, **so that** monthly reports are always current without manual
maintenance.

**Acceptance criteria:**
- [ ] At the start of each month, the global pivot date is automatically reset to the 1st of that
  month (SPEC-FR-AMR1)
- [ ] A freshly installed system already has the global pivot date set to the 1st of the current
  month (SPEC-FR-AMR2)

---

<a id="us-3"></a>
## US-3 — I can still force a specific date

**As an** accounting manager, **I want** to be able to manually force a different global pivot date
when I need to re-run a closed month's reports, **so that** I am not stuck with only the current
month's automatic value.

**Acceptance criteria:**
- [ ] I can open a single dedicated screen (Accounting > Configuration > MIS Reporting > Global
  Pivot Date) and edit the date (SPEC-FR-MOV1)
- [ ] I cannot accidentally create a second, conflicting global date record (SPEC-FR-GPD1)

---
