# CoopQuorum

A shared treasury for farmer and worker co-operatives. Members pay dues into it, propose spending (seeds, equipment, transport), vote, and the treasury pays out only when a proposal passes quorum. Members without smartphones vote by SMS through a bot.

## Repositories

| Repo | What it is |
| --- | --- |
| [`coopquorum-contracts`](https://github.com/coopquorum/coopquorum-contracts) | Soroban smart contracts (Rust) |
| [`coopquorum-web`](https://github.com/coopquorum/coopquorum-web) | Web front end (Next.js, TypeScript) |
| [`coopquorum-sms-bot`](https://github.com/coopquorum/coopquorum-sms-bot) | TypeScript service (Fastify, PostgreSQL) |

## Contributing

Every repo has a `CONTRIBUTING.md`, open issues written with acceptance criteria, and a `HANDOFF.md` that says what is being worked on now. Start with an issue labelled `good first issue`.

Status: in development on Stellar testnet. Not audited; do not use with real funds.
