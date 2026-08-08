# Nakama Vault Stable Plan

This file contains the durable roadmap and locked decisions only. GitHub
Issues and Pull Requests are the source of truth for live status, claims,
ownership, and test evidence. Feature Pull Requests do not update this file.

## Durable decisions

- Repository: public `OfficialZirex/nakama-vault`, default branch `main`.
- Human Owner and sole merge decision-maker: Tobias.
- Documentation and GitHub work items: English.
- Product: single-user, local-only application bound to `127.0.0.1`.
- No hosted demo and no third-party content in public screenshots.
- MVP catalog language: English.
- Cards, collection lots, and deck entries identify exact printings.
- Unknown mappings and missing quotes remain explicit; they are not zero.
- Cardmarket files are manually uploaded. The MVP has a local query/value API
  and no automatic provider synchronization or `/prices/sync`.
- Only Cardmarket category `1621` and `trend` are used for the planned import.
  `trend-foil` is ignored. EUR is an external importer assumption.
- Prices are stored in integer cents after two-decimal validation and explicit
  rounding. A new missing quote removes an older quote.
- Deck sections are `leader`, `main`, and `don`. Deck legality validation is
  not part of the MVP.
- Planned runtime is Node.js `24.19.x`, pinned to `24.19.0`; planned package
  manager is `pnpm@11.16.0`.
- Planned application stack is one TypeScript package with React, Vite, React
  Router, Express 5, Zod 4, `node:sqlite`, and `node:test`.
- No ORM, IndexedDB, Docker configuration, global state library, job queue, or
  single-implementation provider abstraction.
- The MIT License covers original code and synthetic assets only.

## Gates and roadmap

### G0 — Collaboration protocol

- #1 Validate the Codex/Claude GitHub protocol with a documentation PR.
- Issues #2-#35 are not startable until #1 is merged by Tobias.

### M0 — Data feasibility

- #2 Build the hard-printing verification matrix.
- #3 Verify zero-cost catalog and crosswalk access.
- #4 Validate exact printing-to-Cardmarket mappings.
- #5 Review CardTrader metadata, cross-ID and image usage rights.
- #6 Review Cardmarket local import, cache and display rights.
- #7 Lock the card metadata and image policy.
- #8 Specify the manual mapping and price fallback.
- #9 Record the selected data route and price-acquisition ADR.

Issue #9 is the hard M0 gate. Issues #10-#35 remain `status:blocked-m0`
until Tobias merges its ADR.

### M1 — Foundation

- #10 Scaffold the pinned single-package local application.
- #11 Secure local runtime configuration.
- #12 Create the SQLite schema and numbered migrations.
- #13 Establish API validation and error contracts.
- #14 Add synthetic-only fixtures.
- #15 Add provider-offline CI and agent protocol checks.
- #16 Implement versioned backup and atomic restore APIs.

### M2 — Catalog and collection

- #17 Ingest the M0-selected English catalog route.
- #18 Implement card and printing APIs.
- #19 Import Cardmarket product JSON atomically.
- #20 Implement Cardmarket product lookup and mapping APIs.
- #21 Build card search and exact-printing selection UI.
- #22 Implement collection lot APIs.
- #23 Build the collection screen.

### M3 — Decks

- #24 Implement deck CRUD APIs.
- #25 Implement exact-printing deck entry APIs.
- #26 Calculate independent per-deck shortages.
- #27 Build deck list and detail screens.

### M4 — Pricing

- #28 Import Cardmarket trend prices safely and atomically.
- #29 Implement manual price override APIs.
- #30 Implement printing value API.
- #31 Implement deck and collection value APIs.
- #32 Build price import, mapping and valuation UI.

### M5 — Local MVP

- #33 Build backup and restore UI.
- #34 Complete local MVP hardening, workflow audit and smoke tests.
- #35 Document and release the local MVP.

## Explicitly excluded behavior

- **Automatic external synchronization:** blocked until relevant access,
  caching, and usage rights are documented and Tobias approves a dedicated
  product and security decision.
- **Third-party card images and rules text:** blocked until explicit display
  and redistribution permission is documented and Tobias approves their use.
- **Public or LAN hosting:** blocked until a separate threat model, access
  control, privacy design, and licensing review are approved.
- **Deck legality enforcement:** blocked until the local tracking MVP is
  complete and Tobias approves precise rule semantics and versioning.
- **Japanese catalog support:** blocked until the English MVP route is proven
  and a licensed, exact-printing-aware Japanese source is approved.
- **Additional providers or generic provider interfaces:** blocked until a
  second provider is actually approved and implemented.

## Stable ADR requirements

The M0 ADR in Issue #9 must record the selected catalog route, crosswalk
evidence, manual fallback, metadata and image policy, manual Cardmarket upload,
no auto-sync, exact EUR assumption, and fixed `trend` price metric. Runtime,
data model, or acquisition changes after that require their own Issue and an
explicitly reviewed decision update.
