# Nakama Vault

Nakama Vault is a planned local-first tracker for One Piece Card Game
collections, exact card printings, decks, shortages, and reference values. It
is currently in the **pre-M0 data-feasibility phase**: this repository contains
governance and planning material only, not an application or usable card
catalog.

The project is unofficial and is not affiliated with, endorsed by, or
sponsored by Bandai, Cardmarket, CardTrader, or any other rights holder or data
provider.

## Intended MVP

The local application is intended to let one user:

- maintain collection lots for exact printings;
- build decks with `leader`, `main`, and `don` sections;
- see independent per-deck shortages without reserving cards between decks;
- import locally obtained Cardmarket product and price JSON files manually;
- map an exact local printing to an exact Cardmarket product;
- query printing, deck, and collection values through a local API;
- inspect cards in an accessible React interface when the approved metadata
  policy permits it;
- back up and atomically restore local data.

Deck legality checking, automatic provider synchronization, public hosting,
and a hosted demo are not part of the MVP.

## Data and pricing decisions

The M0 gate must establish a trustworthy catalog and exact-printing mapping
route before application code begins. No provider is assumed to be a complete
or legally sufficient source merely because it is technically accessible.

The locked Cardmarket pricing behavior is deliberately narrow:

- the user manually uploads files; there is no `/prices/sync`;
- only One Piece Singles category `1621` is accepted;
- one exact local printing maps to one exact `idProduct`;
- only the `trend` field is used, never `trend-foil`;
- `null` and `0` mean no quote, not `0.00 EUR`;
- positive values with at most two decimal places are converted to integer
  cents with `Math.round(value * 100)` after a cents-integrality check;
- EUR is a documented importer assumption because the source file does not
  declare a currency;
- a newer missing quote removes the old quote instead of leaving a stale
  value visible.

Values are reference information, not financial advice or guaranteed sale
prices.

## Privacy and public-repository boundary

The planned server runs on `127.0.0.1` and stores data in a local SQLite
database. Each working checkout uses separate ignored runtime data.

This public repository must never contain provider dumps or responses, real
product or offer IDs, crosswalk rows, card images or text, personal inventories
or backups, SQLite databases, secrets, or screenshots containing third-party
card content. Publicly documented schema field names and category constants
such as Cardmarket category `1621` are allowed. Public examples and tests are
synthetic.

The MIT License applies only to original project code and synthetic project
assets. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Collaboration

Codex, Claude, and future agents work through a GitHub audit protocol:

- one claimed Issue and one owner per active file or module;
- an isolated clone and branch for each implementation agent;
- a Draft Pull Request with exact test and commit evidence;
- review by an agent who authored none of the commits, bound to exact head and
  base SHAs;
- fixes by the branch owner followed by a new review;
- final merge decision and merge performed only by Tobias.

The agents currently share one GitHub account, so this is an organizational
audit trail rather than GitHub-enforced identity separation. Full rules are in
[AGENTS.md](AGENTS.md). The stable roadmap is in [PLAN.md](PLAN.md); live
status and ownership belong in [GitHub Issues](https://github.com/OfficialZirex/nakama-vault/issues)
and Pull Requests.

## Status

Issue #1 validates the collaboration protocol. Issues #2-#9 form the M0 data
gate. Issues #10-#35 remain blocked until Tobias merges the M0 decision in
Issue #9. Do not begin application code before that merge.
