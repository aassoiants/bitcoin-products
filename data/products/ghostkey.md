## GhostKey

| Field | Value |
|---|---|
| name | GhostKey |
| year | 2026 |
| hackathon | Hack4Freedom 2026 (Lagos) |
| hackathon_slug | hack4freedom-lagos-2026 |
| organizer | Hack4Freedom / Evento |
| sponsors | Btrust, Vinteum |
| team | Jolade Okunlade |
| builders | Jolade Okunlade |
| product_type | app, service |
| categories | backup-recovery, contract-protocols, scripts-addresses, lightning |
| specs | taproot, miniscript, descriptors, psbt |
| language | Rust, TypeScript |
| source_code | https://github.com/Jolah1/ghostKey |
| description | Lets an owner save bitcoin with self custody in a Taproot vault they can spend from at any time, while a named heir can claim each deposit by PSBT once a relative timelock counted from that deposit's confirmation runs out, unless the owner refreshes it on chain first. |
| ideas_matches | advanced-custody |
| link | https://www.ghostkeyapp.com |
| origin_listing | https://github.com/hack-4-freedom/lagos-2026/blob/main/projects/ghostKey.md |
| last_activity | Actively developed beyond the hackathon window: most recent builder commit 2026-12-05. Repo carries `bdk_wallet`, `bitcoin`, and `miniscript` as core Rust dependencies. Live app link served the GhostKey landing page on 2026-12-25; not confirmed fully functional end to end. |
| status | alive |
| status_confidence | high |
| status_evidence | Latest builder commit to Jolah1/ghostKey is dated 2026-12-05, and https://www.ghostkeyapp.com served the GhostKey landing page on 2026-12-25. |
| status_checked | 2026-12-25 |
| awards | none |
| first_added | 2026-07-08 |
| last_analyzed | 2026-12-25 |

Scope gate: PASS (code-verified). `crates/ghostkey-core/src/descriptor.rs` builds the standard vault as the Taproot descriptor `tr(OWNER, and_v(v:pk(HEIR), older(N)))`, where the owner spends by key path and the heir by script path after a BIP68 relative timelock; older vaults use `tr(NUMS, or_d(pk(OWNER), and_v(v:pk(HEIR), older(N))))` with an unspendable internal key, and locked goals use two `after()` leaves (BIP65 absolute locks) under the NUMS key. The guardian variant (heir plus one of two guardians) was retired. Bitcoin logic is load-bearing, not a pitch. Standard Rust bitcoin toolchain (`bdk_wallet`, `bdk_esplora`, `rust-bitcoin`, `miniscript`); no non-bitcoin chain dependencies.
