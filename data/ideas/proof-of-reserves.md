## proof-of-reserves

| Field | Value |
|---|---|
| slug | proof-of-reserves |
| idea | Prove bitcoin reserves without revealing UTXOs, ledgers, or per-customer balances. |
| card_body | Bitcoin custodians must prove adequate reserves without revealing unspent transaction outputs, ledgers, or per-customer balances. The Merkle and zero-knowledge proofs that exchanges publish cover what they owe customers. The reserve side tends to rest on addresses shown to the public or to an accountant. Build a reserve proof anyone can check against their own node without seeing which outputs the custodian holds. |
| body | Bitcoin custodians must prove they hold adequate bitcoin reserves without revealing unspent transaction outputs, ledgers, or per-customer balances. [Kraken](https://www.kraken.com/proof-of-reserves) publishes Merkle-tree inclusion proofs with liability verification via an independent accountancy; [Binance](https://www.binance.com/en/proof-of-reserves) ships Merkle-tree and zero-knowledge proofs of customers' net balances. [OKX](https://www.okx.com/proof-of-reserves) uses zero-knowledge proofs to hide individual customer balances while showing reserves exceed liabilities, and publishes its wallet addresses; [Backpack](https://learn.backpack.exchange/articles/proof-of-reserves-at-backpack) publishes daily zero-knowledge proofs anyone can verify. These proofs cover what a custodian owes its customers. On the reserve side, Kraken gives an accountant signatures for its addresses and OKX publishes its addresses. Ship a reserve proof that anyone can check against their own node, without the custodian revealing which outputs it holds. |
| category | sovereignty |
| archetype | wire,build |
| audiences | custodian |
| first_added | 2026-04-27 |
| last_reviewed | 2026-12-25 |

### Past products (1)

- zkpoor (2025, bitcoinpp-scaling-2025, dormant) — A hackathon prototype for proving bitcoin holdings without revealing addresses or UTXOs; the web app mocks proof generation and verification, and a separate Cairo program that checks a UTXO is unspent is not wired into it.
