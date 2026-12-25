## lightning-channel-autopilot

| Field | Value |
|---|---|
| slug | lightning-channel-autopilot |
| idea | Automate all four Lightning channel decisions in one place: opening, closing, rebalancing, and fees. |
| card_body | Lightning node operators make four decisions at once: which peers to open channels with, when to rebalance, what fees to charge, and when to close. Core Lightning has a plugin that stitches opens, rebalancing, and fees together. LND (Lightning Network Daemon) ships an autopilot that only opens channels, and Lightning Terminal automates opens and fees beside it. Port the plugin's pattern, or build the LND autopilot that handles all four. |
| body | Lightning node operators make four liquidity decisions at once: which peers to open channels with, when to rebalance, what fees to charge, and when to close. [Balance of Satoshis](https://github.com/alexbosworth/balanceofsatoshis) and [Thunderhub](https://github.com/apotdevin/thunderhub) provide the levers manually on Lightning Network Daemon (LND). LND's own autopilot only opens channels; [Lightning Terminal](https://docs.lightning.engineering/lightning-network-tools/lightning-terminal/autoopen) automates opens and fees. [charge-lnd](https://github.com/accumulator/charge-lnd) sets fees by policy; [Loop](https://github.com/lightninglabs/loop) swaps between channel balance and on-chain funds, by hand or on rules with Autoloop, [Peerswap](https://github.com/ElementsProject/peerswap) does peer-to-peer swaps but is being retired. [LNDg](https://github.com/cryptosharks131/lndg) automates fees and rebalancing with a web UI but doesn't open or close channels on its own. On Core Lightning, [clboss](https://github.com/ksedgwic/clboss) already stitches open, rebalance, and fees together. Port the pattern to LND, take LND's autopilot past opens, or orchestrate these tools into one daemon. |
| category | sovereignty |
| archetype | wire,build |
| audiences | node-operator |
| first_added | 2026-04-27 |
| last_reviewed | 2026-12-25 |

### Past products (1)

- Lightning Network Autopilot (2019, bitcoin-games-2019, dormant) — Lets a Lightning node operator know which peers to open channels with and how much capital to allocate so their node becomes more useful for routing without manual topology analysis.
