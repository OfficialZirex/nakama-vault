# M0 - Cardmarket Local Import, Cache and Display Rights Review

Issue: [#6 - Review Cardmarket local import, cache and display rights](https://github.com/OfficialZirex/nakama-vault/issues/6)

Milestone: M0 - Data feasibility

Inspection dates: 2026-08-08, 2026-08-12, and 2026-08-14

**This is an engineering-governance review, not legal advice, and it does not
claim legal certainty.** It records the narrow application use supported by
Cardmarket's published material and keeps every broader use gated.

## 1. Goal

Determine the boundary for a user-supplied Cardmarket catalog and price-file
workflow in a strictly local, single-user, loopback-only application. Keep the
manual download route separate from Cardmarket's authenticated API and from
the MVP-prohibited automatic acquisition route.

## 2. Method and evidence status

- Reviewed Cardmarket's 2024 download announcement and 2025 "Scryfall x
  Cardmarket" article. Together they describe catalog and price files for all
  games as publicly downloadable and say that the data may be imported and
  incorporated into applications without another permission or access point.
- Reviewed the current German One Piece GTC dated 2026-01-26, especially
  section 9. A direct automated request returned HTTP 403, but the current
  official page text was available for inspection through indexed results.
  Section 9 is expressly about authenticated API access; this report does not
  silently extend its API rules to the separately published download files.
- Inspected the official One Piece price-guide JSON schema in memory on
  2026-08-14. The response was JSON with top-level `version`, `createdAt`, and
  `priceGuides` fields. Neither the top level nor the price-row schema contained
  a currency field. No response, row, product ID, or price was saved in or
  copied into the repository.
- Conclusions below are deliberately narrower than the broadest possible
  reading of the sources. Published support for importing data into an
  application is not treated as permission to republish raw files, copy
  provider assets, host a public service, or automate acquisition.

## 3. Official sources

| Source | Status at inspection | Narrow relevance |
|--------|----------------------|------------------|
| [Scryfall x Cardmarket](https://www.cardmarket.com/en/Insight/Articles/scryfall-x-cardmarket) | Published 2025-07-15; indexed official text inspected 2026-08-14 | Says Cardmarket's complete product catalog and price parameters are publicly available and may be imported and incorporated into applications without another permission or access point. |
| [Download announcement](https://news.cardmarket.com/en/DragonBallSuper/were-making-the-price-guide-and-product-catalogue-available-for-download) | Directly reachable 2026-08-14 | Says the price guide and product catalog are downloadable for all games; price data is updated daily and catalog data on new releases, so files can be stale. |
| [German One Piece GTC](https://www.cardmarket.com/de/OnePiece/Policies/GeneralTermsAndConditions) | Terms dated 2026-01-26; indexed official text inspected 2026-08-14; direct automated request returned HTTP 403 | Section 9 governs token/App-Key API access and API-derived external display. Section 10 restricts dissemination and public reproduction of platform or user content; this report does not decide how that rule applies to the separate download files and therefore keeps broader uses gated. |
| [API help page](https://help.cardmarket.com/en/cardmarket-api) | Reachable 2026-08-12 | Says new API-access applications are not currently accepted. It does not establish that existing API users have lost access and is not the basis for the download route. |
| [One Piece price-guide JSON](https://downloads.s3.cardmarket.com/productCatalog/priceGuide/price_guide_18.json) | HTTP 200 and schema inspected in memory 2026-08-14 | Reproducible source for the absence of a currency field; no provider row data is reproduced here. |

## 4. GTC section 9: API rules versus download files

The current German One Piece GTC section 9 is titled "Nutzung der
API-Schnittstelle". It covers permanent access tokens for members and App-Keys
for commercial app developers. Its restrictions are phrased around data access
and display **through the API**, including prior text-form consent for external
display of cards and prices obtained through that API route.

The downloadable-file route is separately described in Cardmarket's later
publications. The 2025 article expressly supports importing and incorporating
the catalog and price data into applications without another permission or
access point. This report therefore records the API and download routes as
distinct sources. It does not claim that section 9 is irrelevant to every use,
that the publications override the GTC, or that either source grants rights to
images, card text, logos, raw-file redistribution, or public hosting.

## 5. Conclusions per use mode

`Supported for the local MVP` means the narrow use follows from Cardmarket's
published application-use statement within this project's stricter local-only
guardrails. It is not a legal guarantee.

| Use mode | MVP conclusion | Basis and boundary |
|----------|----------------|--------------------|
| **Manual import** (a user downloads a public file and uploads it into the local app) | **Supported for the local MVP** | Directly within the published import/incorporation use. This remains the only MVP acquisition path. No Cardmarket account session is assumed or required by this report. |
| **Local persistence / cache** | **Supported for the local MVP** | Narrow implementation consequence of incorporating the data into a local application. Cardmarket states no retention period in the reviewed publications, so the app stores only the current user-supplied snapshot and exposes its date. |
| **Local display** | **Supported for the local MVP** | Limited to downloaded catalog fields and price parameters in a loopback-only, single-user UI. It does not cover provider images, card text, logos, or public display. |
| **Derived valuation** | **Supported for the local MVP** | A locally computed use of imported price parameters. Values remain labelled as reference values; missing mappings or quotes stay visible and never become `0 EUR`. |
| **Automatic download / sync** | **Prohibited by project policy** | The MVP deliberately does not extrapolate public download access into polling or synchronization. It requires a dedicated rights decision and Tobias approval; no `/prices/sync`, scheduler, or server-side fetch is allowed. |
| **Raw-file redistribution / public hosting / hosted demo** | **Blocked and unresolved** | The reviewed application-use statement is not treated as a grant to republish exports or expose a public service. GTC section 10 and other applicable rights would need a separate review and, where necessary, written clarification. |
| **Provider images, card text, or logos** | **Blocked and out of scope** | These assets are not part of the catalog/price-data authorization relied on here and remain excluded by the public-repository guardrail. |

## 6. EUR currency assumption

The official price-guide JSON contains **no currency field** at the top level
or in the row schema. EUR is therefore an **external project assumption**, not
a value derived from the file. The importer fixes the currency to EUR and must
show that assumption to the user. The source inspection proves only that the
currency is absent; this report does not claim that Cardmarket encoded or
contractually guaranteed EUR in the file.

## 7. Cache duration and staleness

- Quotes refresh only after a new manual upload; there is no background fetch.
- The previous Cardmarket quote snapshot is atomically replaced. A new `null`
  or `0` removes the old quote so stale values do not survive as current data.
- The source date is displayed. Cardmarket's announcement warns that the files
  may not always be fully current.
- No reviewed publication sets a cache-retention duration. Any later retention
  or history feature needs its own scoped decision.

## 8. Requires later written clarification or a Human-Owner decision

- Any automatic acquisition, even though the files are publicly reachable.
- Any raw-file redistribution, public/shared instance, hosted demo, or public
  valuation service.
- Any use of provider images, card text, logos, or other assets outside the
  documented catalog and price parameters.
- Any material change in Cardmarket's publications or GTC.
- Before public or commercial use, a separate review of applicable database,
  copyright, trademark, and contract constraints. This is a risk flag, not a
  legal determination.

An unresolved use stays disabled until a later official publication expressly
covers it or written clarification is recorded, and Tobias approves the change.

## 9. Decision supplied to the Issue #9 gate

The evidence supports proposing **manual user upload, local persistence, local
display of catalog/price fields, and derived local reference valuation** as the
MVP route. Tobias accepts or rejects that route at the M0 gate. Automatic
acquisition, redistribution, public hosting, hosted demos, and provider assets
remain blocked. This report is an input to Issue #9, not a standalone approval.

## 10. Public repository boundary

No downloaded catalog, price rows, real product IDs, prices, account
information, images, card text, or logos are committed. Only method, official
source links, inspection dates, conclusions, and publicly documented schema
field names appear here, per [`AGENTS.md`](../../AGENTS.md).

## 11. References

- [`AGENTS.md`](../../AGENTS.md) - durable Cardmarket data rules and M0 reporting boundary.
- [`PLAN.md`](../../PLAN.md) - roadmap and durable decisions.
