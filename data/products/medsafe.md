## MedSafe

| Field | Value |
|---|---|
| name | MedSafe |
| year | 2026 |
| hackathon | Hack4Freedom 2026 (Lagos) |
| hackathon_slug | hack4freedom-lagos-2026 |
| organizer | Hack4Freedom / Evento |
| sponsors | Btrust, Vinteum |
| team | Grace Odah, Susannah Adebola, Oluwatimilehin Alarape |
| builders | Grace Odah, Susannah Adebola, Oluwatimilehin Alarape |
| product_type | app, service |
| categories | lightning, payments |
| specs | bolt11, adj:nostr |
| language | TypeScript |
| source_code | https://github.com/oyingrace/medsafe |
| description | Consumers check a medicine batch's authenticity over WhatsApp, manufacturers pay a Lightning invoice to register each batch, and only a confirmed payment publishes the batch record as a Nostr event tagged with an identifier hashed from the invoice. |
| ideas_matches | none |
| link | https://medsafe-app.vercel.app |
| origin_listing | https://github.com/hack-4-freedom/lagos-2026/blob/main/projects/medsafe.md |
| last_activity | Repo created 2026-05-27, last commit 2026-05-30, aligned with the demo-day window; 43 commits. Deployed link exists; no post-event activity observed at review. |
| status | dormant |
| status_confidence | high |
| status_evidence | Last builder commits are dated 2026-05-30, more than six months before 2026-12-25; no release; medsafe-app.vercel.app loads on 2026-12-25. |
| status_checked | 2026-12-25 |
| awards | none |
| first_added | 2026-07-08 |
| last_analyzed | 2026-12-25 |

Scope gate: PASS (code-verified, Lightning load-bearing). `lib/breez.ts` runs a Breez SDK (Spark) wallet whose network is set by BREEZ_NETWORK and defaults to regtest; it issues BOLT11 invoices when set to mainnet and Spark invoices on regtest, and a mock mode exists. `app/api/register-batch/route.ts` returns the invoice as the registration response, and `app/api/register-batch/confirm/route.ts` blocks the Nostr publish until `checkPaymentStatus` returns paid, tagging the resulting Nostr event with an identifier hashed from the invoice string. Payment structurally gates the core action, so bitcoin is not decorative. Not a non-bitcoin chain and not Nostr-only. A same-named Devpost project (TAMUhack 2025 hardware) was ruled out as an unrelated name collision.

