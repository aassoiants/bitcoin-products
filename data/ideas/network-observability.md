## network-observability

| Field | Value |
|---|---|
| slug | network-observability |
| idea | See what's actually happening on the bitcoin network. |
| card_body | Analysts and node operators want real-time visibility into mempool, forks, fee dynamics, propagation, and double-spend conflicts. Separate services each cover part of that on their own data. Join them in one observatory, or ship an open feed anyone can subscribe to. |
| body | Analysts, researchers, and node operators want real-time visibility into bitcoin network activity across mempool, forks, fee dynamics, propagation, and double-spend conflicts. [mempool.space](https://mempool.space/) covers several at once: mempool, fees, replacements, block audits, mining pools and Lightning. [forkmonitor.info](https://forkmonitor.info/) tracks forks and how quickly each of its nodes sees a new chain tip, [Bitnodes](https://bitnodes.io/) counts reachable nodes, and [peer-observer](https://github.com/0xB10C/peer-observer) watches for peer to peer anomalies from honeypot nodes. Each runs separately on its own data, so a view of the whole network means reading all four. Join them in one observatory, or build the open feed anyone can subscribe to. |
| category | visibility |
| archetype | wire,build |
| audiences | bitcoin-user,node-operator |
| first_added | 2026-04-27 |
| last_reviewed | 2026-12-25 |

### Past products (3)

- Forkscanner (2023, mit-bitcoin-2023, dormant) — Lets a node operator view chaintips and recent blocks across the bitcoin nodes their Forkscanner backend watches, add nodes, submit a block, and see alerts in the page when one of those nodes reports a fork.
- memepool.cool (2025, bitcoinpp-pool-2025, dormant) — Lets a visitor scroll a feed of transaction hex from a mempool snapshot with inscription overlays so they can see raw transaction structure alongside embedded data.
- Double-spend monitor (2012, berlin-bitcoin-2012, dead) — Lets someone waiting on an unconfirmed payment paste its raw transaction and watch the bitcoin peer to peer network for any relayed transaction that spends the same inputs, stopping with an alert at the first one seen.
