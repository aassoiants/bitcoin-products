## small-merchant-acceptance

| Field | Value |
|---|---|
| slug | small-merchant-acceptance |
| idea | Build a point of sale for small merchants that turns bitcoin sales into a clean sales report. |
| card_body | Most bitcoin wallets give merchants a receive screen. A real point of sale has preset items, a keypad, payment history, and clean accounting export. Server setups and phone apps cover that list between them, and one open source phone app reconciles sales only through a Square account. Bring that sales report to its standalone point of sale, or add your angle to the open source apps. |
| body | Most bitcoin wallets give merchants a receive screen, not a point of sale (POS) with preset items, a keypad, notes, payment history, and a way to export it all. [BTCPay Server](https://btcpayserver.org/) has this but needs a server, your own or a shared one, and [Square](https://squareup.com/us/en/press/block-to-roll-out-bitcoin-payments-on-square) takes Lightning payments for US sellers outside New York (third party custody through Square). [Wallet of Satoshi](https://www.walletofsatoshi.com/) ships a mobile POS, and [Coinsnap](https://coinsnap.io/pos/) ships one in self custody with sales reports and accounting exports. [sattle.me](https://github.com/SwissBitcoinPay/app), successor to Swiss Bitcoin Pay, is open source, holds no keys and exports transactions for the accountant. [ZEUS](https://github.com/ZeusLN/zeus) comes close with an open source standalone point of sale (products, keypad, fiat or bitcoin prices), but its reconciliation screen and order export read sales from a Square account, and the standalone point of sale exports only a wallet activity log. Bring that reconciliation to the standalone point of sale, or add your angle to the open source apps. |
| category | commerce |
| archetype | wire,build |
| audiences | creator-merchant |
| first_added | 2026-04-27 |
| last_reviewed | 2026-12-25 |

### Past products (7)

- Live-calculator (2012, berlin-bitcoin-2012, dead) — Lets a restaurant or merchant accepting bitcoin get live price calculations so that they can quote correct amounts to customers without manual conversion.
- acceptbit.com (2012, berlin-bitcoin-2012, dormant) — Lets a merchant accept bitcoin payments from a web server without placing private keys on that server, so a compromised server cannot spend funds.
- ZapCart (2026, hack4freedom-lagos-2026) — mobile point-of-sale for small traders with Lightning QR checkout, inventory, and offline mode
- KoboSats (2026, hack4freedom-lagos-2026) — self-custody Lightning payments for informal market traders over app and USSD, with tamper-proof records on Nostr
- OwnStack (2026, hack4freedom-lagos-2026) — bitcoin-native business tools for WhatsApp and Instagram sellers: invoices, Lightning payments, and records
- Talk2Pay (2026, hack4freedom-lagos-2026) — lightweight bitcoin merchant payments via QR, payment links, WhatsApp, and USSD
- Safaripap (2026, hack4freedom-nairobi-2026, dormant) — Lets matatu passengers pay a fare by M-Pesa from the web or a USSD menu (Safaricom's sandbox unless configured otherwise), after which the operator's treasury wallet pays the equivalent sats over Lightning into a wallet for that vehicle on the operator's LNbits account (third party custody).
