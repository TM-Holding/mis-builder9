# ROAD-<NN> — Specification (SPEC-<NN>): <Scope title>

> **Status:** DRAFT · **Spec ID:** SPEC-<NN> (attached to **ROAD-<NN>**) · **Last updated:** <YYYY-MM-DD>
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

<!-- The normative scope in a paragraph. Link reference.md for glossary, actors, scope, environment
     and traceability rather than restating them. -->

## 2. Data & interface contracts

<!-- The interface this change must honor, as obligations. Whichever apply:
     - Persistent schema read/written: field | type | rule (naming prefix for additions?).
     - Wire format per affected endpoint or upstream call: request params accepted, response fields
       relied on, positionally where the format is positional, and the consumer.
     - Mapping/config entries and generated snapshots added or changed.
     - Public API surface: exported names, signatures, payloads, CLI flags.
     The authoritative shape is reference.md §6 — reference it, do not copy it. -->

## 3. Functional requirements (normative)

<!-- Group in sub-sections per feature or domain. Ids are `SPEC-FR-<DOMAIN><n>` — a short uppercase
     domain tag plus a number, so they stay citable from roadmap.md, user-stories.md and
     reference.md §12. Atomic: one obligation per id, each independently checkable. -->

### <Feature 1 name>

- **SPEC-FR-<DOMAIN>1** — <the system> MUST <single obligation>. *Check:* <test id / planned test
  file / contract check / R-test>.
- **SPEC-FR-<DOMAIN>2** — … *Check:* …

## 4. State machine (if applicable)

<!-- Only when the scope introduces or changes states: a diagram plus `SPEC-FR-*` requirements for
     the transitions, including the error and retry paths and what is idempotent. If there are none,
     write "Not applicable" and say why in one line. -->

## 5. Non-functional requirements

<!-- Table or list of `SPEC-NFR-<TAG>`: security and input validation, secret handling, performance
     and concurrency limits, idempotence under retry, backward compatibility with existing consumers,
     accessibility and i18n, observability, and the repo conventions from reference.md §8 that this
     scope must not break. Each names its check, like §3. -->

- **SPEC-NFR-<TAG>** — <obligation>. *Check:* <how it is verified>.

## 6. Traceability

See the master matrix in [`reference.md §12`](reference.md#12-traceability-matrix-master). Every
`SPEC-FR-*` and `SPEC-NFR-*` here maps to a Feature and a US there; consistency is maintained in
that one table, not duplicated here.
