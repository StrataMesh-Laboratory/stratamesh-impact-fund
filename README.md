# StrataMesh Impact Fund

**Live:** [node.spencer-morais.pt/fund](https://node.spencer-morais.pt/fund/)<br>
**Operator entity:** [AMCM ENI](https://github.com/amcmorais/amcm-eni)  
**Laboratory:** [StrataMesh-Laboratory](https://github.com/StrataMesh-Laboratory)

> The Fund does not attempt to replace GitHub as the record of software development.  
> It consumes publicly verifiable GitHub data, normalizes it, derives transparent statistics,  
> and adds the financial layer required to remunerate contributors.

## Principle

| Layer | Role |
|-------|------|
| **GitHub** | Evidence of contribution |
| **Fund** | Interpretation + GitHub Sponsors and per-recipient grants now; pooled grants later |

**V0 does not use:** STRATA · GDA · AI impact scores · autonomous on-chain settlement.

## Six jobs (V0)

1. Discover StrataMesh repositories  
2. Import GitHub contribution data  
3. Aggregate by contributor  
4. Generate comparable contributor profiles  
5. Let contributors claim profiles and register payout details  
6. Point grantors to GitHub Sponsors and paying each recipient individually; pooled fund later  


## Today vs later

**Today (operational money rails):** [GitHub Sponsors](https://github.com/sponsors/amcmorais) (`@amcmorais`) plus per-recipient payments on registered accounts. There is no live pooled EUR/USD grant pool in this cut.

**Later:** Phase 3 pooled epochs stay documented below as a future release — not live.

## Phases

| Phase | Goal |
|-------|------|
| **1 — Explorer** | GitHub ingestion, profiles, statistics, snapshots (no money) |
| **2 — Registration** | GitHub OAuth claim, payout registration, privacy |
| **3 — Fund** | Donations, epochs, allocation methodology, payment provider |
| **4 — Verification** | CI/benchmark/milestone evidence, human review, impact *indicators* |
| **5 — Cryptographic transparency** | Epoch hashes, Merkle roots, optional StrataMesh anchor |

## Metrics (descriptive, not “value”)

Commits · PRs opened/merged · reviews · issues · additions/deletions · repositories touched · active weeks · merge rate  

Every public number should link back to GitHub source evidence.

## Docs

- [docs/architecture.md](./docs/architecture.md)  
- [docs/metrics.md](./docs/metrics.md)  
- [docs/methodology.md](./docs/methodology.md)  
- [docs/privacy.md](./docs/privacy.md)  
- [docs/payouts.md](./docs/payouts.md)  
- [methodology/v0.1.json](./methodology/v0.1.json)  

## Lab posture

This is laboratory infrastructure for funding the people building StrataMesh.  
Not an investment product. Not a token sale. Not mainnet economics.

## Strategic contributor funnel

The Fund is one incentive rail for people already expert in **P2P, edge, distributed compute, agents, IoT, simulation** — see the laboratory outreach map:

- [COMMUNITY-OUTREACH-MAP.md](https://github.com/StrataMesh-Laboratory/stratamesh-core/blob/main/docs/COMMUNITY-OUTREACH-MAP.md)
- Live challenges: https://node.spencer-morais.pt/fund/challenges

Prefer **problem-shaped** grants (objective metrics on Issues) over “pay random commits.”
