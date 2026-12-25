## contributor-autopay

| Field | Value |
|---|---|
| slug | contributor-autopay |
| idea | Auto-pay contributors for a specific unit of work. |
| card_body | Maintainers want to pay open-source contributors in sats when their work ships. Existing options auto-pay in fiat, distribute across dependency trees, or pay sats on merge through a hosted platform. Port the mechanics to bitcoin, open-source the pattern, or ship a reusable GitHub Action that pays sats on merge. |
| body | Maintainers want to pay open-source contributors in sats when their work ships. [Lightning Bounties](https://docs.lightningbounties.com/) does this as a hosted platform. [tip4commit](https://github.com/tip4commit/tip4commit) is an open source precedent for bitcoin tips on code contributions, and hackathon builders have taken their own angles on the idea. [Algora](https://algora.io) auto-pays on pull request merge via Stripe, fiat-only. [thanks.dev](https://thanks.dev) distributes periodically across dependency trees, not per unit of work. [PlanB Network](https://planb.network) runs a Lightning-on-merge flow internally but hasn't open-sourced it. Port Algora's mechanics to bitcoin, open-source a pattern similar to PlanB, or turn the sats on merge workflow in [Bitcoin-PAL](https://github.com/ecurrencyhodler/Bitcoin-PAL) into a reusable GitHub Action. |
| category | commerce |
| archetype | wire,build |
| audiences | builder,creator-merchant |
| first_added | 2026-04-27 |
| last_reviewed | 2026-12-25 |

### Past products (4)

- Bitcoin-PAL (2023, ai4all-2023, dormant) — Lets a bitcoin learner ask a local LLM that answers from a curated open library, while a GitHub Actions workflow pays 85 sats from the team's LND node to the Lightning Address in the title of a closed pull request that changes the library's documents.
- Lightning Bounties (2024, mit-bitcoin-2024, alive) — Lets a maintainer add GitHub Actions that ask each new pull request for a 1 sat Lightning payment against spam, post an LLM summary and security check of the diff when a review is requested, and pay the invoice saved in reward.txt from the maintainer's LNbits wallet when the pull request is merged.
- OpenAutoPay (2025, bitcoinpp-pool-2025) — AI workforce payments using Lightning, L402, Nostr
- Taska (2026, hack4freedom-nairobi-2026, alive) — Lets a company have people who know a language check its AI's answers, with evaluators and reviewers paid to their own Lightning address once a review is approved, from company credit that Taska holds (third party custody).
