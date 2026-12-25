## Embed block message

| Field | Value |
|---|---|
| name | Embed block message |
| year | 2012 |
| hackathon | Berlin Bitcoin Hackathon |
| hackathon_slug | berlin-bitcoin-2012 |
| organizer | Amir Taaki |
| location | IN-Berlin hackerspace, Berlin, Germany (in-person) |
| team | genjix (Amir Taaki) |
| builders | genjix |
| product_type | developer-tool |
| categories |  |
| categories_no_match | On-chain data embedding from before OP_RETURN standardization in 2014. |
| specs |  |
| specs_no_match | No specs identified. |
| language | C++ |
| source_code | https://archive.softwareheritage.org/browse/origin/directory/?origin_url=https://gitorious.org/bitcoin-hackathon/embed-block-msg.git |
| description | Lets a developer embed a 20 byte message, set in the source code, in the bitcoin blockchain by writing it where a transaction output expects a public key hash, without needing a custom miner. |
| ideas_matches | none |
| link | https://archive.softwareheritage.org/browse/origin/directory/?origin_url=https://gitorious.org/bitcoin-hackathon/embed-block-msg.git |
| origin_listing | https://gnusha.org/pi/bitcoindev/1342516778.7448.YahooMailNeo@web121001.mail.ne1.yahoo.com/T/ |
| last_activity | Unranked extra (9th of 9 listed) at the Berlin Bitcoin Hackathon, July 13-15 2012, per Amir Taaki's post-event summary on the bitcoin-dev mailing list (July 17 2012). No post-hackathon activity or standalone release located. Gitorious.org is gone; Software Heritage preserves the source (hackathon commit 2012-07-15). |
| status | dead |
| status_confidence | high |
| status_evidence | The gitorious repo host did not connect on 2026-12-25; the code survives as a Software Heritage copy captured 2016-03-30, last commit 2012-07-15. |
| status_checked | 2026-12-25 |
| archive_copy | https://archive.softwareheritage.org/browse/origin/directory/?origin_url=https://gitorious.org/bitcoin-hackathon/embed-block-msg.git (Software Heritage copy of the source) |
| awards | none |
| sources | https://gnusha.org/pi/bitcoindev/1342516778.7448.YahooMailNeo@web121001.mail.ne1.yahoo.com/T/ |
| notes | Scope passes unambiguously via code path: embedding messages in the bitcoin blockchain is canonical bitcoin protocol work operating on bitcoin's transaction/block structures. Primary source verbatim (Taaki mailing list, July 17 2012): "9. Embed block message: genjix - simple tool for embedding messages in block chain". No additional technical description exists beyond this one line. **Era context:** in mid-2012, the standard mechanism for embedding data in the bitcoin blockchain was coinbase-scriptSig text injection (miners could write arbitrary data into the coinbase input script, as Satoshi did in the genesis block with the Times headline). OP_RETURN as a standardized data-carrier output, provably unspendable and therefore prunable, was not introduced until Bitcoin Core 0.9 (March 2014); prior proposals to use OP_RETURN were discussed on the bitcoin-dev list through 2012-2013 but not yet standardized. The surviving code (src/mktx.cpp) places 20 bytes, fixed in the source, in the public key hash slot of a pay to public key hash output. The libbitcoin documentation shows functionality for reading coinbase messages from blocks, consistent with this being an active area in the libbitcoin ecosystem at the time. This product is part of the **"2012 protocol/infrastructure era" pattern** (`data/taxonomy.md` Section 6 Pattern 12): genjix was exploring low-level block/transaction primitives at a time when most of bitcoin's data-embedding conventions were informal and community-driven rather than BIP-standardized. Source code originally hosted at gitorious.org/bitcoin-hackathon per the primary source; gitorious.org is fully defunct and the Wayback Machine did not return a usable snapshot for this URL (retention record at `data/sources/berlin-bitcoin-2012/wayback-gitorious-2026-04-20.md`). Builder recurrence: genjix (Amir Taaki) submitted 5 entries to this same hackathon: Bitcoin Pong (2nd), Double-spend monitor (5th), Live-calculator (7th), Bitcoin Mages (8th), Embed block message (9th, this entry). |
| first_added | 2026-04-20 |
| last_analyzed | 2026-12-25 |
