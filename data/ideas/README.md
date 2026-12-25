# Ideas

35 forward-looking ideas that bitcoin builders could pick up. One `.md` per idea. The slug is the filename (no in-file field for it).

These render as cards on [bitcoinproducts.xyz/ideas.html](https://bitcoinproducts.xyz/ideas.html).

## Schema

| Field | Meaning |
|---|---|
| `slug` | URL-safe identifier; matches the filename. Stable across reorderings. Used as the cross-link key from per-product files (in their `ideas_matches` field) and from the URL pattern `/idea/{slug}`. |
| `idea` | The one-sentence headline of the idea, written as an action verb plus outcome. Renders as the card's `<h2>`. |
| `card_body` | Three or four short sentences shown on the live card: the situation as a fact, what existing products leave open, and the invitation. |
| `body` | Longer body shown when someone opens the card's modal. Names real-world products, says what each one does, and says what they leave open. It never says that nothing exists. |
| `category` | One of: `reach`, `sovereignty`, `visibility`, `commerce`, `builder-tools`, `ai`. |
| `archetype` | One or more of `wire` (connect / integrate), `build` (ship something new), `understand` (explain a concept). Comma-separated for multi. |
| `audiences` | One or more of `bitcoin-user`, `newcomer`, `creator-merchant`, `custodian`, `node-operator`, `builder`, `gamer-game-designer`, `ai-agent-operator`. Comma-separated for multi. |
| `first_added` | ISO date the idea entered the archive. |
| `last_reviewed` | ISO date of the most recent body update. |

## `### Past products` section

Lists the hackathon products in this archive that took on the idea. The heading carries the count, `### Past products (4)`, and each bullet is one product:

```
- ProductName (year, hackathon-slug, status) — what it does
```

The idea file decides which products it lists. Everything a bullet says about a product is copied from that product's own record by script, so the two cannot disagree: the name, year, event, status and description of a deeply analyzed product come from its file in [`../products/`](../products/). To correct one of those, edit the product record, not the bullet.

A product that only has a row in the breadth catalog has a bullet without a status, because the catalog holds none:

```
- Bitcoin Connect (2023, lol-2-2023, alive) — Lets a webapp author drop a single button into their site so any visitor can connect their Lightning wallet
- Lightning Remit (2024, bitcoin-games-2024) — Native iOS app for cross-border remittances on Lightning
```

Status values: `alive`, `dormant`, `dead`, `wound-down`, `source-not-published`, as defined in [`../products/README.md`](../products/README.md). The hackathon-slug points to a per-hackathon file at [`../sources/{slug}.md`](../sources/).

An idea with no products in the archive reads `### Past products (0)` with the single line `- none in the archive yet`. That says what this archive holds. It is not a claim that nobody has tried.

## Connects to

- **[`../products/{slug}.md`](../products/)**: product names in the Past products section reference per-product deep entries.
- **[`../sources/{slug}.md`](../sources/)**: hackathon slugs in Past products bullets reference per-hackathon canonical files.
- **`site/ideas.html`**: cards on bitcoinproducts.xyz/ideas.html are derived from these files.
