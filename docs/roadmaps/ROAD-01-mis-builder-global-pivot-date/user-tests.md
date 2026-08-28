# ROAD-01 — User test battery (recette)

> **Role:** the **manual recette** (user tests R1–Rn), in *Action → Expected result* form. The "Run
> as" column names the vantage point the tester adopts; the "PR" column notes where each test first
> applies.
>
> Companions: [`reference.md`](reference.md) · [`spec.md`](spec.md) · [`user-stories.md`](user-stories.md).
> Mapping: **Rx ↔ US-x / Feature x**.

> This repository has an automated test suite that CI gates on (`.github/workflows/test.yml`, via
> OCA's `oca_run_tests`) — this recette **complements** that suite; it covers what the automated
> Python tests cannot see (real form rendering, menu navigation, visually confirming report columns
> recompute). Run against a local or staging Odoo 19.0 instance with `mis_builder` and
> `mis_builder_global_pivot_date` installed, logged in as a user in the
> `account.group_account_manager` group, with at least one existing MIS report instance using
> relative periods.

---

## R1 — Global pivot date drives all reports (US-1)

| # | Run as | Action | Expected result | PR | Result |
|---|---|---|---|---|---|
| R1.1 | Accounting Manager | Open Accounting > Configuration > MIS Reporting > Global Pivot Date, note the current date, change it to a different month's 1st, save | The field saves without error | PR-01 | — human |
| R1.2 | Accounting Manager | Open any existing MIS report instance using relative periods and click Preview | The report's columns (e.g. "M", "M-1") reflect the newly set date, with no manual edit made on that report instance | PR-01 | — human |
| R1.3 | Accounting Manager | Repeat R1.2 on a second, different report instance | Same result: it also reflects the new date | PR-01 | — human |

## R2 — Automatic monthly reset (US-2)

| # | Run as | Action | Expected result | PR | Result |
|---|---|---|---|---|---|
| R2.1 | Accounting Manager | From Settings > Technical > Scheduled Actions, locate "Reset MIS Builder global pivot date to 1st of month" and run it manually, then reopen the Global Pivot Date screen | The date shown is the 1st day of the current calendar month | PR-01 | — human |

## R3 — Manual override stays accessible and safe (US-3)

| # | Run as | Action | Expected result | PR | Result |
|---|---|---|---|---|---|
| R3.1 | Accounting Manager | From the Global Pivot Date screen or via a generic duplicate/create action, attempt to create a second `mis.report.global.date` record | Odoo blocks it with an error message stating only one record is allowed | PR-01 | — human |
| R3.2 | Accounting Manager | On an existing MIS report instance's form, look for the old "Base date" field | It is no longer visible/editable on the form | PR-02 | — human |
