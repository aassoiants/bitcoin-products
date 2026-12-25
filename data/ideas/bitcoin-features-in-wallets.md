## bitcoin-features-in-wallets

| Field | Value |
|---|---|
| slug | bitcoin-features-in-wallets |
| idea | Add bitcoin features that already have a reference implementation to the wallets people already use. |
| card_body | Reference implementations for bitcoin features ship faster than wallets adopt them. The bottleneck is integration, one wallet at a time. Pick a feature, pick a wallet, and ship it. |
| body | Reference implementations ship faster than wallet adoption. Payjoin is the canonical example: [Payjoin Dev Kit](https://payjoindevkit.org/) exists, [Bull Bitcoin](https://www.bullbitcoin.com/) and [Cake Wallet](https://cakewallet.com/) have shipped v2 integrations, and [Cove](https://github.com/bitcoinppl/cove/pull/772) has merged a v2 sender. What is left is integration, one wallet at a time: Sparrow sends payjoin v1 and has no v2, and Electrum tracks payjoin as an open issue. Silent payments need the same wallet by wallet work: the [wallet support table](https://silentpayments.xyz/docs/wallets/) lists Sparrow and Cake Wallet among the wallets that send and receive, and a second group that only sends. Pick a feature, pick a wallet, and open the pull request. |
| category | builder-tools |
| archetype | wire |
| audiences | builder |
| first_added | 2026-04-27 |
| last_reviewed | 2026-12-25 |

### Past products (0)

- none in the archive yet
