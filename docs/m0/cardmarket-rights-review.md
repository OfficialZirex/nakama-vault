# M0 — Cardmarket Local Import, Cache and Display Rights Review

Issue: [#6 — Review Cardmarket local import, cache and display rights](https://github.com/OfficialZirex/nakama-vault/issues/6)
Milestone: M0 — Data feasibility
Inspection dates: 2026-08-08 (download announcement, price-file schema), 2026-08-12 (API terms page, GTC page)

**This is an engineering-governance review, not legal advice, and it does not
claim legal certainty.** It records what the official, publicly reachable
sources do and do not state, and which uses require written clarification before
they may be relied on. Any use the published terms do not clearly cover stays
gated on written permission and a Human-Owner decision.

## 1. Goal

Determine the permitted boundary for a **user-supplied** Cardmarket catalog and
price-file workflow in a strictly local, single-user, loopback-only application.
Separate the safe local uses from those that need explicit permission.

## 2. Method and evidence status

- Reviewed the official download announcement and the official API help page.
- Attempted to machine-read the One Piece General Terms and Conditions (GTC)
  page; it returned **HTTP 403** (bot protection) and could **not** be
  machine-verified at inspection. Its URL is recorded; its clauses must be read
  manually by the Human-Owner, and any use they do not clearly permit stays
  gated.
- No catalog file, price rows, real product IDs, prices, or account data were
  downloaded into the repository. Schema-level facts (for example, the price
  file has no currency field; the only accepted product category is `1621`) are
  public constants and are stated without any row data.

## 3. Official sources

| Source | Status at inspection | Relevance |
|--------|----------------------|-----------|
| Download announcement (price guide + product catalogue opened to all users; price guide daily; catalogue on new releases; "may not always be 100% up to date") | Reachable (2026-08-08) | Establishes that access was widened beyond API users. |
| API help page — "Currently, we are not accepting applications for access to the Cardmarket API" | Reachable (2026-08-12) | The keyed API is not an available route; it does not restrict the downloads. |
| One Piece General Terms and Conditions (GTC) | **HTTP 403** (2026-08-12) | Not machine-verified; reuse/redistribution language unread; treat unresolved uses as requiring written clarification. |

Links:

- <https://news.cardmarket.com/en/Magic/were-making-the-price-guide-and-product-catalogue-available-for-download>
- <https://help.cardmarket.com/en/cardmarket-api>
- <https://www.cardmarket.com/en/OnePiece/Policies/GeneralTermsAndConditions>

**Key gap:** opening the downloads for access grants access, not an explicit
reuse, caching, or redistribution licence. No source reviewed grants one.

## 4. Conclusions per use mode

Scope of every "permitted" conclusion below: **strictly local, single-user,
loopback-only, non-redistributed** use, where a human performs the download.

| Use mode | Conclusion | Basis and condition |
|----------|------------|---------------------|
| **Manual import** (user downloads the file under their own Cardmarket session and uploads it into the local app) | Permitted for local personal use | The human performs the terms-relevant download; the app ingests a user-supplied file. Lowest exposure. This is the only acquisition path in the MVP. |
| **Local persistence / cache** | Permitted for local personal use | Parsed data stored in the user's own local database for their own use; never redistributed. Loopback-only. |
| **Local display** (values shown in the single user's own UI) | Permitted for local personal use | Private, single-user rendering; **not** a public display. |
| **Derived valuation** (deck/collection totals) | Permitted for local personal use | Transformed, derived personal figures labelled as a reference value; missing prices stay visible and never become `0 EUR`. |
| **Automatic download / sync** (app or server fetching Cardmarket files) | **Prohibited in the MVP** | Requires explicit permission **and** Human-Owner approval. Matches the durable `AGENTS.md` rule: no `/prices/sync`, no scheduled download, no automatic external sync. |
| **Redistribution / public hosting / hosted demo** | **Blocked** | No reviewed source grants reuse or redistribution. Requires written permission before any non-local exposure. |

## 5. EUR currency assumption

The price file contains **no currency field**. EUR is an **external assumption**
based on Cardmarket being a EUR-denominated marketplace; it is **not** encoded in
the file. The importer fixes the currency to EUR and must document this as an
external assumption at the point of import (consistent with `AGENTS.md`).

## 6. Cache duration and staleness

- Quotes refresh only on a new manual import; there is no time-based background
  refresh.
- On import, the previous Cardmarket quote snapshot is atomically replaced; a
  product whose new value is `null` or `0` loses its old quote (`missing_quote`),
  so stale values never survive.
- The displayed "as-of" date is the file's own date, surfaced to the user; the
  file may not be fully current per the announcement.

## 7. Requires written clarification / Human-Owner decision

- Exact reuse/caching/display language in the GTC (403 at inspection) — read
  manually; confirm nothing there contradicts §4.
- Any future non-local exposure (public hosting, shared instance, hosted demo).
- A separate, unresolved risk to raise with counsel before any public/commercial
  use: EU sui-generis **database rights** may protect systematic reuse of a
  substantial part of Cardmarket's catalog/price database independently of
  copyright. Flagged as a risk to clarify, **not** a legal determination here.
- Automatic acquisition of any kind — remains prohibited until explicit
  permission and Human-Owner approval are documented.

## 8. Decision fed to the Issue #9 gate

For the local, single-user MVP: **manual user import + local persistence + local
display + derived reference valuation are the approved path.** Automatic
download and any redistribution/public hosting are **out of scope and blocked**
pending written permission and a Human-Owner decision. This conclusion is an
input to the M0 gate (#9), not a standalone approval.

## 9. Boundary note

No downloaded catalog, price rows, real product IDs, prices, or account
information are committed. Only method, official source links, inspection dates,
and conclusions appear here, per the M0 reporting rule in
[`AGENTS.md`](../../AGENTS.md).

## 10. References

- [`AGENTS.md`](../../AGENTS.md) — durable Cardmarket data rules and M0 reporting boundary.
- [`PLAN.md`](../../PLAN.md) — roadmap and durable decisions.
