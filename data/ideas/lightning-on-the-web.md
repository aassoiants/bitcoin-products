## lightning-on-the-web

| Field | Value |
|---|---|
| slug | lightning-on-the-web |
| idea | Let a first time visitor pay over Lightning without leaving the page. |
| card_body | Visitors land on pages that ask for sats and bounce when the page wants a connected wallet, which often means installing an extension or copying connection strings. Scanning or copying the invoice into a wallet works too, but it hands the payment to an app outside the page. The primitives exist piece by piece. Pick one step that sends a visitor off the page and ship the version that keeps them on it. |
| body | Visitors land on pages that ask for sats and bounce when the page wants a connected wallet, which often means installing an extension or copying connection strings. Scanning or copying the invoice into a wallet works too, but it hands the payment to an app outside the page. [Bitcoin Connect](https://github.com/getAlby/bitcoin-connect) ships the visitor-side connection for Nostr Wallet Connect wallets, the Alby extension and LNbits, among others, [BTCPay Server](https://btcpayserver.org) handles the merchant accept side, and [Lightning Address](https://lightningaddress.com/) turns username@domain into a paste-anywhere identifier. Each one serves a visitor who arrives with a wallet. Ship the flow that takes a first time visitor from landing to paid without leaving the page. |
| category | reach |
| archetype | wire |
| audiences | bitcoin-user,creator-merchant |
| first_added | 2026-04-27 |
| last_reviewed | 2026-12-25 |

### Past products (5)

- Bitcoin Connect (2023, lol-2-2023, alive) — Lets a webapp author drop a single button into their site so any visitor can connect their Lightning wallet (Alby Hub, LNC, LNbits, any NWC wallet) and pay invoices without installing a browser extension.
- LNbits (2020, fulmo-2020-may + fulmo-2020-jun + fulmo-2020-dec) — Self-hostable Lightning accounts server with LNURL-pay and Lightning Address extensions; v1.0.0 in 2025
- Lightning Browser Extension (2020, fulmo-2020-dec + fulmo-2021-mar) — Browser extension enabling Lightning payments across multiple node implementations; maintained by Alby
- Moneysocket wallet (costanza) (2020, fulmo-2020-dec, dormant) — Lets a user pay/receive Lightning micropayments in a browser via the Moneysocket protocol so other apps can drive the wallet without custodying funds.
- Fedimint-Web (2024, bitcoinpp-ecash-2024) — Browser Lightning/Nostr extension using Fedimint web SDK
