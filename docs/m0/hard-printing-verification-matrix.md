# M0 — Hard-Printing Verification Matrix (Method)

Issue: [#2 — Build the hard-printing verification matrix](https://github.com/OfficialZirex/nakama-vault/issues/2)
Milestone: M0 — Data feasibility
Status: case selection fixed; no provider testing performed in this document

This document is the **public method** for a private verification set. It is
written before any provider is tested, as required by Issue #2. It intentionally
contains no card images, no card text, no real provider IDs, no raw rows, and no
reconstructable crosswalk. Only method, category composition, outcome
definitions, and an aggregate-result template are published here, consistent
with the M0 reporting rule in [`AGENTS.md`](../../AGENTS.md).

## 1. Goal

Define a representative set of difficult printing cases that can expose catalog
and exact-printing mapping failures **before** a provider route is chosen. The
matrix is a test instrument, not a data set to publish.

## 2. Public / private boundary

- **Public (this file):** the method, selected category counts, inspection date,
  the identity-evidence column definitions, the outcome taxonomy, and the
  aggregate-result template.
- **Private (never committed):** the populated matrix with 22 selected cases
  lives only in the ignored workspace `research-private/m0/` and is excluded by
  `.gitignore`. It records text-only identity observations, official source
  URLs and asset filenames, and inspection metadata. It stores no copied card
  images, card text, provider rows, or test results, and it must not enter the
  repository, an Issue, or a Pull Request.

Publicly documented schema field names and category constants (for example
Cardmarket product category `1621`) are permitted. Concrete `idProduct` values,
offer rows, prices, artwork, and rules text are not.

## 3. Core identity rule (non-negotiable)

A case is identified by an **exact local printing**, never by card number or
name. Card number plus name is explicitly **insufficient**: within a single
category, two distinct products can share visible name, expansion, and grouping
metadata and still be different printings that differ only by the provider's
internal product identity. Any method that would resolve such a pair by name,
number, finish, artwork guess, or price is invalid and is treated as a
false match (see §5).

Each case must therefore record the *distinguishing observable evidence* that a
correct mapping must rely on, and must state why number/name alone cannot
separate it from its nearest neighbour.

## 4. Required categories and minimum composition

Every category below must be represented, each case must carry a **distinct test
objective** (no duplicate objectives), and the total is at least **20 cases**.
Counts are minimums.

| # | Category | Min cases | Selected | Test objective (what failure it exposes) |
|---|----------|----------:|---------:|-------------------------------------------|
| C1 | Base art | 3 | 3 | Baseline: the ordinary printing resolves without ambiguity. |
| C2 | Multiple alternate arts of the same card number | 4 | 4 | Two or more alt-art printings that share number/name must map to *different* products. Highest-risk collision. |
| C3 | Manga rare | 2 | 2 | A manga-style variant is a separate printing, not the base. |
| C4 | Special / treasure rare | 2 | 2 | A special/treasure variant is distinct from base and alt-art. |
| C5 | Promo | 2 | 2 | A promotional printing is separate from set printings of the same card. |
| C6 | Pre-release | 2 | 2 | A pre-release/event printing is distinct from the later set printing. |
| C7 | Reprint across sets/products | 3 | 3 | The same card reprinted in another set/product is a different printing. |
| C8 | Finish edge case (foil vs non-foil) | 2 | 2 | Finish is metadata only; it must never *select* or fabricate a distinct match on its own. |
| C9 | Japanese negative control | 2 | 2 | A JP printing must **not** match an English printing. A correct explicit rejection scores `pass`. |

Selection was fixed on **2026-08-14**: **22 cases**, all nine categories, and
**0 duplicate test objectives**. Each case has a stable internal ID and fixed
text-only source evidence in the private workspace. Provider execution and
aggregate outcomes remain work for Issues #3–#4.

## 5. Outcome taxonomy (defined before testing)

Each case, when later tested against a candidate provider route (Issues #3–#4),
resolves to exactly one outcome:

- **pass** — for C1–C8, the candidate resolves the case to the single correct
  exact printing on independent identity evidence. For C9, the candidate has
  enough language and printing evidence to explicitly reject the incompatible
  JP-to-EN candidate and produces no mapping.
- **ambiguous** — the candidate exposes two or more plausible printings but
  cannot prove which is correct. For C9, it cannot prove the language exclusion;
  no confident mapping is produced.
- **missing** — the candidate lacks the target row or required identity evidence.
  For C9, absence alone is `missing`, not proof that a language mismatch was
  correctly rejected.
- **false-match** — the candidate confidently maps to the wrong printing. For
  C9, any JP-to-EN mapping (or the reverse) is a false match.

Metric rules:

- **`false-match` count is a hard-failure metric. The required value is `0`.** A
  single false match fails the candidate regardless of coverage.
- **Coverage** = `pass / total`. Coverage is reported **separately** and is
  **not** treated as proof of correctness. A high coverage number with any
  false match is still a failure.
- `ambiguous` and `missing` are acceptable, visible non-results; they never
  degrade into a guessed mapping or a `0 EUR` value.

## 6. Private identity-evidence columns

The populated matrix in `research-private/m0/` uses these columns. Values are
synthetic placeholders in this public document; real evidence stays private.

- `case_id` — stable internal identifier (e.g. `CASE-01`).
- `category` — one of C1–C9.
- `local_printing` — the exact local printing identity under test
  (set/release, variant descriptor, finish, language).
- `nearest_neighbour` — the most similar other printing it must not be confused
  with.
- `distinguishing_evidence` — the observable signal a correct mapping must use.
- `why_number_name_insufficient` — the reason number/name alone cannot separate
  it from `nearest_neighbour`.
- `expected_outcome` — always `pass` for a correct candidate; C9 uses the
  explicit-rejection rule in §5.
- `observed_outcome` — filled during Issues #3–#4 execution.

### Illustrative template (synthetic placeholders only)

| case_id | category | local_printing | nearest_neighbour | distinguishing_evidence | expected_outcome |
|---------|----------|----------------|-------------------|-------------------------|------------------|
| CASE-01 | C1 | `CARD-A / base / non-foil / EN` | `CARD-A / alt-1` | artwork-variant marker | pass |
| CASE-02 | C2 | `CARD-A / alt-1 / EN` | `CARD-A / alt-2` | distinct variant marker per alt | pass |
| CASE-03 | C9 | `CARD-A / base / JP` | `CARD-A / base / EN` | language attribute | pass |

The placeholders above are fictional and carry no relation to any real card,
product, price, or artwork.

## 7. Aggregate-result template (populated during execution)

Reported publicly once the matrix is executed against a candidate route. No
results are claimed in this document.

- Inspection date: _to be filled_
- Candidate route inspected: _to be filled_
- Cases total / by category (C1–C9): _to be filled_
- `pass` / `ambiguous` / `missing`: _to be filled_
- **`false-match` count (must be 0):** _to be filled_
- Coverage (`pass / total`, reported separately): _to be filled_
- Official source links used: _to be filled_
- Decision handed to Issue #9 gate: _to be filled_

## 8. Out of scope

- Choosing the winning provider route (Issue #9).
- Publishing the private matrix or any restricted material.
- Implementing imports or any application code (blocked until Issue #9 merges).

## 9. References

- [`AGENTS.md`](../../AGENTS.md) — operating rules and M0 reporting boundary.
- [`PLAN.md`](../../PLAN.md) — roadmap and durable decisions.
- Cardmarket, "We're Making the Price Guide and Product Catalogue Available for
  Download" — method reference (official source):
  <https://news.cardmarket.com/en/Magic/were-making-the-price-guide-and-product-catalogue-available-for-download>
