## monetize-per-use

| Field | Value |
|---|---|
| slug | monetize-per-use |
| idea | Charge per use for content or services in bitcoin, with no payment backend to run. |
| card_body | Creators want to charge for one article or song without asking readers to commit to a monthly subscription. Tipping flows exist but don't gate content. Build the per-use paywall creators and AI services can drop in with no payment backend to run. |
| body | Most creator monetization comes through subscriptions. Substack asks readers to commit to a monthly fee, even if they only want one article. Nostr zaps let readers tip a creator per post, but tipping isn't a paywall: the reader gets the content for free either way. A creator (or AI service) who wants to charge for one specific piece has places to start: the [Lightning Publisher](https://github.com/getAlby/lightning-publisher-wordpress) plugin from Alby puts a paywall on a WordPress post, and [Aperture](https://github.com/lightninglabs/aperture) is a reverse proxy for Lightning HTTP 402 (L402) that charges for an API per request or per prepaid bundle. One needs a WordPress site, the other a proxy to operate. Build the paywall that drops into any page or API with no payment backend to run. |
| category | commerce |
| archetype | wire,build |
| audiences | creator-merchant |
| first_added | 2026-04-27 |
| last_reviewed | 2026-12-25 |

### Past products (10)

- BitWall (2013, san-jose-bitcoin-2013, wound-down) — Lets an online publisher monetize individual articles via bitcoin micropayments without the credit-card fee minimum that makes sub-dollar pricing unviable.
- Bittunes (2013, san-jose-bitcoin-2013, dead) — Lets an independent musician get paid in bitcoin directly for every copy of their music propagating through a peer-to-peer distribution network, without surrendering royalties to a streaming-service middle layer.
- Payable Links (2019, lightning-hack-day-hk-2019, source-not-published) — Lets people sell digital goods for Lightning payments, using their own node, a bitcoin address or the OpenNode API.
- Super-Sat (2024, bitcoin-games-2024, dormant) — Lets a YouTube live viewer try a Lightning superchat in a Lightspark regtest prototype, where the app's own node issues the BOLT11 invoice and pays it when Pay Now is pressed, then posts the message to the live chat, with the creator's Lightning address only written into the invoice metadata.
- Knowledge Vault (2026, mit-bitcoin-2026, dormant) — Lets a knowledge holder encrypt documents on their own machine and answer queries from them through an API that returns HTTP 402 with an invoice per query, where payment is simulated in the default demo mode and is a real Lightning invoice from the holder's LNbits wallet when configured.
- Satosh-E (2023, mit-bitcoin-2023, dormant) — Lets a visitor turn a text prompt into a DALL-E image in a demo web app funded by Lightning deposits to one shared wallet held by the operator (third party custody), where the 10 sat price per image is counted against that shared balance and enforced only by the submit button in the browser.
- ChatBTC (2024, satshack-2-2024, dormant) — Lets a user chat with a Gemini assistant that prices each reply at one sat per token and creates a Lightning invoice for it on a Lightspark node in third party custody, with the demo paying that invoice from a second Lightspark test node instead of the user's own wallet.
- ANZA (2026, hack4freedom-nairobi-2026, dormant) — Lets a creator running it locally sign license terms for uploaded content as a Nostr event and have a brand pay by Lightning invoice into the server operator's single local LND test node (third party custody for any creator who does not run that node), after which a signed license record can be issued.
- SatsMeter (2026, hack4freedom-sao-paulo-2026, dormant) — Lets an energy supplier meter a load with an ESP32, charge it in sats as it consumes through payments between LNbits wallets held in third party custody, and cut or restore power by relay.
- Sauti (2026, hack4freedom-nairobi-2026, dormant) — A prototype publishing app where a person can browse a library, read free chapters and connect a Nostr key as a pen name, while paid chapter checkout, written to request Lightning invoices from one fixed team address, fails in this build because its screens use values the code does not define.
