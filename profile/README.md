# LabQuorum

**Open-Science & Curriculum Replication Bounty Protocol on Stellar & Soroban**

LabQuorum lets university departments, research labs, and open-courseware maintainers lock USDC bounties against SHA-256 commits of code, datasets, or lab manuals. Student researchers stake a refundable anti-sybil bond to replicate and submit verification reports, and accredited domain reviewers settle rewards and mint permanent replication certificates via M-of-N quorum consensus.

## Repositories

| Repository | Stack | Role |
|---|---|---|
| [`labquorum-contracts`](https://github.com/Labquorum/labquorum-contracts) | Rust / Soroban (`soroban-sdk 30.0.0`) | `reviewer_registry`, `replication_registry`, `bounty_escrow`, `test_faucet` |
| [`labquorum-indexer`](https://github.com/Labquorum/labquorum-indexer) | Go 1.25 / PostgreSQL | Soroban RPC event poller, state hydrator, REST API |
| [`labquorum-web`](https://github.com/Labquorum/labquorum-web) | TypeScript / Next.js 16 | `@labquorum/sdk`, web app, SVG badge API, and documentation |

## Live Resources

- **Documentation**: https://labquorum.github.io/labquorum-web/
- **BountyEscrow (Testnet)**: https://stellar.expert/explorer/testnet/contract/CDOM3BBCQ3PAODJLF77S4D2VUCYPWKS5LJ47ERNH7CB65KX7RHZZNNLT
- **Seeded Certificate #1 Settlement**: https://stellar.expert/explorer/testnet/tx/17f7d3e1bbe90748f563da5a659a2f65df8ba304e064ba295e8c77e2df598367
