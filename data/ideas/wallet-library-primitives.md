## wallet-library-primitives

| Field | Value |
|---|---|
| slug | wallet-library-primitives |
| idea | Ship wallet-library support for bitcoin operations, primitives, and features the dev kits don't expose. |
| card_body | Many wallets build on a bitcoin library instead of writing every operation themselves. Each library has the operations it was built around. Operations these libraries don't yet expose need filling in. Pick an unexposed primitive and ship it as a library addition. |
| body | Many wallets build on [Bitcoin Dev Kit](https://bitcoindevkit.org/) (BDK), [Lightning Dev Kit](https://lightningdevkit.org/) (LDK), or [BitcoinJ](https://github.com/bitcoinj/bitcoinj). Each library has the operations it was built around: wallets with [background autosave](https://github.com/bitcoinj/bitcoinj/commit/bc47fccaebe2a2be08af4aedab30e92db99d7ad4) that need no local copy of Bitcoin Core in BitcoinJ, channel management in LDK, descriptor wallets in BDK. Operations outside that core can be missing: BitcoinJ sends to taproot addresses, and its [release notes](https://bitcoinj.org/release-notes) leave receiving to and spending from them for a future release. A wallet that wants to ship one writes from spec, adds a separate library, or drops the operation. Pick an operation your wallet had to write itself and contribute it to the library. |
| category | builder-tools |
| archetype | wire |
| audiences | builder |
| first_added | 2026-04-27 |
| last_reviewed | 2026-12-25 |

### Past products (3)

- BitcoinJ Multisig (2012, berlin-bitcoin-2012, source-not-published) — Lets a BitcoinJ or Android application make multisig transactions, according to the organiser's one line summary of the entry, with no code found to show how it built or sent them.
- Bitcoin-autosave (2012, berlin-bitcoin-2012, alive) — Lets a BitcoinJ wallet application persist state automatically in the background so that a crash or abrupt shutdown does not lose recent transaction history.
- descriptor-encrypt (2025, bitcoin-2025-official, alive) — Lets a wallet author encrypt a bitcoin descriptor so only the keyholders required by its spending policy can recover it.
