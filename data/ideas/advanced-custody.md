## advanced-custody

| Field | Value |
|---|---|
| slug | advanced-custody |
| idea | Make advanced custody usable without being a cryptographer. |
| card_body | Advanced bitcoin custody uses multisig and timelocks to survive key loss. The options run from free wallets that leave setup and recovery to the user, to paid plans and bundled hardware where a third party holds a key. Build the version that's as easy as password managers, self-serve on recovery, and works with hardware people already own. |
| body | Advanced custody uses multisig and miniscript timelocks to survive key loss while supporting inheritance. Free wallets leave setup and recovery to the user ([Sparrow](https://sparrowwallet.com/), [Specter](https://specter.solutions/), and the free editions of [Liana](https://wizardsardine.com/liana/) and [Nunchuk](https://nunchuk.io/)). Paid collaborative custody services charge recurring fees for assisted setup and recovery and hold part of the key set ([Casa](https://casa.io/), [Unchained](https://unchained.com/), [Anchorwatch](https://anchorwatch.com/), Nunchuk's assisted plans). [Onramp](https://onrampbitcoin.com/) is third party custody across three institutions, and the client holds no key. [Bitkey](https://bitkey.world/) sells a 2-of-3 multisig with its own hardware: a phone key, a device key and a key on Bitkey's server. Liana already recovers by timelock, with no provider, on hardware people own. Build the version that is as easy as a password manager. |
| category | sovereignty |
| archetype | wire,build |
| audiences | bitcoin-user |
| first_added | 2026-04-27 |
| last_reviewed | 2026-12-25 |

### Past products (4)

- descriptor-encrypt (2025, bitcoin-2025-official, alive) — Lets a wallet author encrypt a bitcoin descriptor so only the keyholders required by its spending policy can recover it.
- Munstr (2023, mit-bitcoin-2023, wound-down) — Lets a group of signers coordinate an n-of-n MuSig key aggregation spend over Nostr on testnet so the resulting transaction looks on-chain like a single key P2TR spend.
- Glacier Wallet (2025, lightning-plus-plus-berlin-2025, dormant) — Demo self custody wallet that builds a PSBT sweeping a wallet's coins into a P2SH output locked with OP_CHECKLOCKTIMEVERIFY until a block height two blocks ahead, marks the lock with an OP_RETURN, and signs and broadcasts the unlock transaction once that height has passed, running on testnet4 by default.
- GhostKey (2026, hack4freedom-lagos-2026, alive) — Lets an owner save bitcoin with self custody in a Taproot vault they can spend from at any time, while a named heir can claim each deposit by PSBT once a relative timelock counted from that deposit's confirmation runs out, unless the owner refreshes it on chain first.
