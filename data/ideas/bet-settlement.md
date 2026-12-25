## bet-settlement

| Field | Value |
|---|---|
| slug | bet-settlement |
| idea | Settle a bet between friends in bitcoin without a house holding the stakes. |
| card_body | Friends settle bets on sports, elections, and weather every day. In bitcoin that often means trusting a sportsbook to hold the stakes or rolling your own Discreet Log Contract setup. The contract rails exist, but every bet needs an oracle to sign the outcome. Ship the consumer product. |
| body | Friends settle bets on sports, elections, and weather every day. In bitcoin, that often means trusting a sportsbook to hold the stakes or building your own Discreet Log Contract (DLC) setup. [Thunderpick](https://thunderpick.io/) and its peers take custody. [Polymarket](https://polymarket.com/) proved prediction markets under self custody work at scale, but on Polygon with a token backed by USDC, not bitcoin. DLC Markets brought DLCs to institutional derivatives. [dlcdevkit](https://github.com/bennyhodl/dlcdevkit) is one developer toolkit, and it credits [rust-dlc](https://github.com/p2pderivatives/rust-dlc) as the original implementation. Atomic Finance shipped a consumer DLC app, since wound down. [Son of Liberty](https://web.archive.org/web/20251212070448/https://benschroth.com/blog/dlcdevkit-beyond/) was announced as a DLC app built on dlcdevkit for Umbrel and Start9 users. The contract rails exist, but every bet needs an oracle to sign the outcome. There's room for a consumer-friendly take. |
| category | commerce |
| archetype | wire,build |
| audiences | bitcoin-user |
| first_added | 2026-04-27 |
| last_reviewed | 2026-12-25 |

### Past products (4)

- Bitcoin DLC (2025, bitcoinpp-beach-2025, dormant) — A front end demo of how two users might set up and settle a DLC that bets on the bitcoin price; signing, broadcast and the oracle outcome are all simulated.
- Side₿et (2023, bitcoin-olympics-2023, dead) — Lets two players lock bitcoin stakes on a game outcome in a P2WSH script spent with a revealed secret, built as regtest scripts alongside data models for a DLC settled by an oracle.
- Discord DLC (2021, tabconf-2021, dormant) — Lets members of a Discord channel propose an event with a list of outcomes and have the bot act as a DLC oracle on testnet, announcing it through a local bitcoin-s oracle server and signing the last character of the latest block hash as the result, with no contract funded or settled by the bot.
- OPIDoki (2015, miami-bitcoin-2015, dormant) — Lets anyone schedule an oracle feed that loads a web page at a set time, runs their JavaScript against it and publishes the result as a Counterparty broadcast in a bitcoin transaction, which Counterparty bets can settle against as long as both sides trust the OPIDoki server and the page it reads.
