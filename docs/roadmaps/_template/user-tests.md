# ROAD-<NN> — User test battery (recette)

> **Role:** the **manual recette** (user tests R1–Rn), in *Action → Expected result* form. The "Run
> as" column names the vantage point the tester adopts; the "PR" column notes where each test first
> applies.
>
> Companions: [`reference.md`](reference.md) · [`spec.md`](spec.md) · [`user-stories.md`](user-stories.md).
> Mapping: **Rx ↔ US-x / Feature x**.

<!-- State the recette's standing here, consistently with roadmap.md §5 and README.md's stack
     reminder — and truthfully:
     - If the repo has an automated suite that CI gates on, this recette COMPLEMENTS it and covers
       what tests cannot see (live system state, rendering, contents of an external system).
     - If the repo has no such suite, this recette IS the primary acceptance gate — say so, and say
       what environment it must run against.
     Then name the environment and the credentials/role needed. -->

> <standing of this recette + the environment it runs against>

---

## R1 — <title> (US-1)

| # | Run as | Action | Expected result | PR | Result |
|---|---|---|---|---|---|
| R1.1 | <vantage point> | <concrete action a tester can follow without reading the code> | <observable result> | PR-01 | — human |
| R1.2 | <vantage point> | <action> | <observable result> | PR-01 | — human |

<!-- Duplicate a section per feature. Every feature that a user can observe needs at least one
     R-test; a feature with no observable effect should say so in the traceability matrix instead of
     getting a hollow test.

     The `Result` column is written by the delivery workflow (ai-dev-skills:ship-roadmap), never by
     hand at authoring time — leave every row at `— human`:
       ✅ auto   the test was driven through a real browser and the expected result was OBSERVED
       ❌ auto   the test was driven and the expected result did NOT happen
       — human   still owed to a human: not executable in a browser (external system, scheduled
                 job, physical device, unavailable role), or the recette was never run
     A row may only leave `— human` on the strength of something actually observed. Reasoning that a
     test "would pass" never marks it. Each run appends its own block at the end of this file:

     ### Run <YYYY-MM-DD> — browser (integration branch <branch>, PR #<n>)
     <n> R-tests: <n> passed, <n> failed, <n> left to a human.
     - R1.2 — <what was observed instead of the expected result>
-->
