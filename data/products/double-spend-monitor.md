## Double-spend monitor

| Field | Value |
|---|---|
| name | Double-spend monitor |
| year | 2012 |
| hackathon | Berlin Bitcoin Hackathon |
| hackathon_slug | berlin-bitcoin-2012 |
| organizer | Amir Taaki |
| location | IN-Berlin hackerspace, Berlin, Germany (in-person) |
| team | genjix (Amir Taaki) |
| builders | genjix |
| product_type | developer-tool |
| categories | security |
| specs |  |
| specs_no_match | No specs identified. |
| language | C++ |
| source_code | https://archive.softwareheritage.org/browse/origin/directory/?origin_url=https://gitorious.org/bitcoin-hackathon/dblsp.git |
| description | Lets someone waiting on an unconfirmed payment paste its raw transaction and watch the bitcoin peer to peer network for any relayed transaction that spends the same inputs, stopping with an alert at the first one seen. |
| ideas_matches | network-observability |
| link | https://archive.softwareheritage.org/browse/origin/directory/?origin_url=https://gitorious.org/bitcoin-hackathon/dblsp.git |
| origin_listing | https://gnusha.org/pi/bitcoindev/1342516778.7448.YahooMailNeo@web121001.mail.ne1.yahoo.com/T/ |
| last_activity | 5th Place at the Berlin Bitcoin Hackathon, July 13-15 2012, per Amir Taaki's post-event summary on the bitcoin-dev mailing list (July 17 2012). No post-hackathon activity or standalone release located. The tool may have been absorbed into the libbitcoin ecosystem (libbitcoin-node / libbitcoin-server handle mempool and relay logic), but no direct attribution from the hackathon prototype to a specific libbitcoin commit was found. Gitorious.org is gone; Software Heritage preserves the source (one commit, 2012-07-15). |
| status | dead |
| status_confidence | high |
| status_evidence | gitorious.org/bitcoin-hackathon/dblsp did not connect on 2026-12-25; the code survives as a Software Heritage copy captured 2016-03-30, last commit 2012-07-15. |
| status_checked | 2026-12-25 |
| archive_copy | https://archive.softwareheritage.org/browse/origin/directory/?origin_url=https://gitorious.org/bitcoin-hackathon/dblsp.git (Software Heritage copy of the source) |
| awards | 5th Place, Berlin Bitcoin Hackathon 2012 |
| sources | https://gnusha.org/pi/bitcoindev/1342516778.7448.YahooMailNeo@web121001.mail.ne1.yahoo.com/T/ |
| notes | Scope passes unambiguously via code path: monitoring the bitcoin network mempool for conflicting (double-spend) transactions is canonical bitcoin protocol work. Primary source verbatim (Taaki mailing list, July 17 2012): "Double-spend monitor: tool to monitor double spends" attributed to genjix. No additional technical description exists in the primary source beyond this one line. Source code originally hosted at gitorious.org/bitcoin-hackathon per the primary source; gitorious.org is fully defunct and the Wayback Machine did not return a usable snapshot for this URL in the fetch attempted 2026-04-20. Builder recurrence: genjix (Amir Taaki) submitted 5 entries to this same hackathon: Bitcoin Pong (2nd), Double-spend monitor (5th), Live-calculator (7th), Bitcoin Mages (8th), Embed block message (9th). product_type set to developer-tool because the primary source describes it as a monitoring "tool"; insufficient evidence to classify it as a library or service. Wayback Machine retry was performed via user-paste fallback on 2026-04-20 (orchestrator blocked this session) for 3 URL patterns covering the gitorious.org/bitcoin-hackathon project; all returned zero snapshots. Retention record at `data/sources/berlin-bitcoin-2012/wayback-gitorious-2026-04-20.md`. |
| first_added | 2026-04-20 |
| last_analyzed | 2026-12-25 |
