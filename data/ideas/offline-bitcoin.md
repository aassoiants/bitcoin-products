## offline-bitcoin

| Field | Value |
|---|---|
| slug | offline-bitcoin |
| idea | Make bitcoin work when the internet isn't. |
| card_body | Most bitcoin payments assume internet. Where a regime cuts the connection or bandwidth is patchy, those payments stop. Ecash tokens can pass between phones offline, but the receiver cannot rule out a double spend until the mint is reachable. Take offline transfer further, in a form other wallets can plug into. |
| body | Lightning assumes internet. So does most of bitcoin's payment flow. Where a regime cuts the connection, or connectivity is patchy, payments stop. Bitcoin has seen Bluetooth offline transactions, SMS bridges, and mesh-network experiments. [Bitchat](https://github.com/permissionlesstech/bitchat) (Jack Dorsey's messaging app, on a Bluetooth mesh offline and on Nostr over the internet, with an optional Cashu ecash wallet) shows how big the design space is. A [Cashu](https://github.com/cashubtc/nuts) token can change hands with no connection, and a receiver can check the mint's signature offline when the token carries the proof for it, but cannot rule out a double spend until the mint is reachable. What would an offline transfer piece that other wallets can plug into look like? |
| category | reach |
| archetype | build |
| audiences | bitcoin-user,builder |
| first_added | 2026-04-27 |
| last_reviewed | 2026-12-25 |

### Past products (4)

- Offline transactions for BitcoinJ/Android wallet (2012, berlin-bitcoin-2012, alive) — Lets a payer hand a signed bitcoin transaction straight to a nearby recipient's phone over Bluetooth, using the Bluetooth address carried in the payment request QR code, so the recipient sees the pending payment before either phone has reached the network to broadcast it.
- TxtCoin (2014, bay-bithack-2014, wound-down) — Lets a person without internet access or a smartphone send and receive bitcoin by SMS commands, using a Blockchain.info wallet the service creates for their phone number and controls with a password stored on its server, which is third party custody.
- Mesh Lightning (2025, satshack-3-2025, dormant) — Prototype for paying Lightning invoices while offline: the app is written to pass the invoice over Bluetooth LE toward a phone with internet, where the published code only simulates the payment.
- AgriMint (2022, lol-1-2022, dormant) — Lets a member of a rural agricultural cooperative hold sats as Fedimint ecash and send them to other members from a feature phone over USSD, with the bitcoin in third party custody with the cooperative's guardians.
