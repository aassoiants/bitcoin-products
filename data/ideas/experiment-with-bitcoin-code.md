## experiment-with-bitcoin-code

| Field | Value |
|---|---|
| slug | experiment-with-bitcoin-code |
| idea | Build a way to experiment with bitcoin or layer 2 code or networks without touching mainnet. |
| card_body | Builders working on a new bitcoin or layer 2 protocol often roll their own regtest setup or stand up a custom signet. Lightning has a one-click regtest network with a graphical interface (GUI). For Cashu, Fedimint, Ark, and statechains, the setups we have seen run from the command line. Ship the GUI for one of those layers. |
| body | Polar gives Lightning developers a one-click regtest network. It opens channels and pays invoices across LND, Core Lightning and Eclair nodes, and handles Taproot Assets. For Cashu, Fedimint, Ark, and statechains the setups we have seen run from the command line: [Nigiri](https://github.com/vulpemventures/nigiri) starts Ark beside a regtest bitcoin node with one flag, and the others come as docker scripts and shell demos. At the base layer, [btcdeb](https://github.com/bitcoin-core/btcdeb) steps through a script on the command line. Warnet handles network-scale experimentation for Bitcoin Core and Lightning research. Builders working on a new bitcoin or layer 2 protocol often roll their own regtest setup or stand up a custom signet. The shape exists. Build the one-click graphical interface for Cashu, Fedimint, Ark, or statechains. |
| category | builder-tools |
| archetype | wire,build |
| audiences | builder |
| first_added | 2026-04-27 |
| last_reviewed | 2026-12-25 |

### Past products (3)

- Polar (2019, strike-2019, alive) — Lets a Lightning developer spin up a local regtest network of bitcoin and Lightning nodes in a few clicks so they can open channels, test payments, and iterate on wallet/app code without touching mainnet or hand-editing config files.
- BitScript (2017, distributed-markets-2017, wound-down) — Lets a developer view a fixed sample bitcoin Script in an unfinished mobile and web editor prototype, with an interpreter that runs only small number pushes and OP_ADD.
- Simplicity Playground (2025, satshack-3-2025, dormant) — Lets a SimplicityHL contract author write code in a browser IDE with LSP-backed syntax highlighting, autocomplete, and inline errors so the edit loop matches mainstream smart-contract tooling.
