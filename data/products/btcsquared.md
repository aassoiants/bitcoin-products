## BTCSquared

| Field | Value |
|---|---|
| name | BTCSquared |
| year | 2013 |
| hackathon | Bitcoin 2013 Conference Hackathon |
| hackathon_slug | san-jose-bitcoin-2013 |
| organizer | Bitcoin Foundation |
| location | San Jose, California (in-person) |
| team | Joakim Fernstad (under the name Gliph), Nicholas S. Asch |
| builders | Joakim Fernstad, Nicholas S. Asch |
| product_type | protocol-specification, mobile-app |
| categories |  |
| categories_no_match | BLE proximity-payment pattern adjacent to but not within the Optech 20. |
| specs | bluetooth |
| specs_no_match | Self-defined Bluetooth Low Energy service UUIDs for wallet, identification, and service-provider roles, predating LNURL. |
| language | Objective-C (iOS / macOS native) |
| source_code | https://github.com/Gliph/BTCSquared |
| description | Lets two people in the same room find each other's wallet apps over Bluetooth Low Energy and pass a bitcoin address, a payment request and a payment notice without typing or scanning, while the demo app itself builds and sends no bitcoin transaction. |
| ideas_matches | none |
| link | https://github.com/Gliph/BTCSquared |
| origin_listing | https://github.com/Gliph/BTCSquared |
| last_activity | First commit May 19, 2013 UTC ("Initial Commit"; the evening of May 18 in San Jose). Last commit September 14, 2013 ("Added disconnection notification. Fix UI bugs."). 43 commits total on master. Not marked archived by GitHub but dormant for 12+ years; the BLE proximity-payment pattern did not develop into a maintained standard. |
| status | dormant |
| status_confidence | high |
| status_evidence | Last commit on master 2013-09-14 (Joakim Fernstad); Gliph/BTCSquared still opens and is not archived (checked 2026-12-25). |
| status_checked | 2026-12-25 |
| awards | none |
| sources | https://github.com/Gliph/BTCSquared |
| notes | README states verbatim: "the Bitcoin 2013 Conference Hackathon, San Jose, on May 17-19, 2013." Scope-gate passes via purpose path: the artifact is explicitly a bitcoin-transaction protocol specification authored at a bitcoin hackathon and describing BLE services named for the bitcoin-wallet role. Code path is weak (no libbitcoin / bitcoind / ldk dependency; the project defines a transport spec, not a wallet), purpose path is strong per `docs/scope.md` catalog/spec/educational-artifact clause. MIT License 2013 Joakim Fernstad. |
| first_added | 2026-04-20 |
| last_analyzed | 2026-12-25 |
