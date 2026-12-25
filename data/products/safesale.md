## SafeSale

| Field | Value |
|---|---|
| name | SafeSale |
| year | 2026 |
| hackathon | Hack4Freedom 2026 (Lagos) |
| hackathon_slug | hack4freedom-lagos-2026 |
| organizer | Hack4Freedom / Evento |
| sponsors | Btrust, Vinteum |
| team | Egbala Joy, Arowolo Feyisara |
| builders | Egbala Joy, Arowolo Feyisara |
| product_type | service, web-app |
| categories | payments, merchant-tools |
| specs | adj:nostr |
| language | TypeScript |
| source_code | https://github.com/JSE19/safe-sales |
| description | Third party custody escrow for social-commerce sellers on Instagram, WhatsApp and Telegram: buyers pay naira by bank transfer, funds are held as bitcoin via MavaPay, and seller identity is on Nostr. |
| ideas_matches | p2p-marketplace |
| link | https://safe-sales-wgr8.vercel.app/ |
| origin_listing | https://github.com/hack-4-freedom/lagos-2026/blob/main/projects/safesales.md |
| last_activity | The Cashu NUT-11 P2PK escrow was built and live-verified on a Railway production deploy against testnut.cashu.space (2026-05-22 test: wrong key rejected, correct key redeemed), then the team swapped the settlement layer to a MavaPay bitcoin bridge for the final demo-day state. Frontend live on Vercel; backend deploy down at review. Last commit 2026-06-04. |
| status | dormant |
| status_confidence | high |
| status_evidence | Last commit to JSE19/safe-sales was 2026-06-04, repo not archived; on 2026-12-25 the frontend loads but its Railway backend returns 404 'Application not found'. |
| status_checked | 2026-12-25 |
| awards | none |
| first_added | 2026-07-08 |
| last_analyzed | 2026-12-25 |

Scope gate: PASS (code-verified, with drift noted). A real Cashu NUT-11 P2PK escrow using `@cashu/cashu-ts` against a live mint was built and end-to-end tested in production before the team pivoted the money-movement layer to MavaPay (a BTC-denominated bridge, Lightning as payment method) for shipping. Extensive genuine Nostr protocol work (custom order/dispute event kinds, NIP-15/17/32/44) throughout. Not a non-bitcoin chain and not fabricated; the Cashu path is verified-but-historical rather than the currently deployed mechanism.
