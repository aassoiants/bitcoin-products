## node-operator-mempool-policy

| Field | Value |
|---|---|
| slug | node-operator-mempool-policy |
| idea | Give bitcoin node operators policy control over their own mempool. |
| card_body | Every bitcoin node operator has the right to choose which transactions their node relays. Going beyond a few built-in settings means running a fork. Ship a plugin system, design policy profiles, and explain the consequences of these decisions. |
| body | Every bitcoin node operator has the right to decide which valid transactions their node accepts and relays. That's policy, not consensus: the transactions stay valid on the network either way; the node just chooses what to propagate. bitcoin.conf exposes some policy: relay fees, a handful of standardness knobs like `permitbaremultisig`. But the policies operators actually argue over, like filtering inscription-shaped witnesses or rejecting specific script patterns, aren't among Bitcoin Core's options. [Bitcoin Knots](https://bitcoinknots.org/) and Peter Todd's [Libre Relay](https://github.com/petertodd/bitcoin) (the libre-relay branches of that repository) exist as forks because new policy logic has to be patched into the code. Knots then offers its filters as options such as `rejectparasites`, but only inside the fork. A [Pluggable Filter Framework proposal](https://delvingbitcoin.org/t/proposal-pluggable-filter-framework/2064) on Delving Bitcoin sets out a design without code, and a draft [Lua filter pull request](https://github.com/bitcoinknots/bitcoin/pull/119) takes a similar route inside Knots. Pick up the proposal, ship a plugin system, design policy profiles that don't require running a fork, and explain the consequences of each policy choice. |
| category | sovereignty |
| archetype | wire,build |
| audiences | node-operator |
| first_added | 2026-04-27 |
| last_reviewed | 2026-12-25 |

### Past products (2)

- garbageman (2025, bitcoinpp-pool-2025, alive) — Lets a Bitcoin Knots operator masquerade as a Libre Relay node so garbage-relaying peers connect and then have their spam transactions silently dropped instead of forwarded.
- Runtime BTC Knots policy changes (2025, bitcoinpp-pool-2025, dormant) — Patches a Bitcoin Knots node to run Lua scripts from a folder whenever it checks a transaction for the mempool and reject it if a script returns false, as a proof of concept in which the scripts receive no transaction details and the folder path is hardcoded.
