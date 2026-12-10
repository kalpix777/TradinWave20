# TradingWave

**Trade Smarter. Automate Better.**

TradingWave is a premium, AI-powered, multi-market algorithmic trading SaaS platform. Traders create strategies (visually, in natural language or in code), backtest them on historical data, rehearse them in paper trading, and deploy them live through supported broker accounts — subject to regulatory and broker permissions.

```
CREATE → BACKTEST → ANALYZE → PAPER TRADE → CONNECT BROKER → DEPLOY → MONITOR → OPTIMIZE
```

- **India first:** NSE Equity, NSE F&O (NFO), BSE, MCX, and permitted exchange-traded currency derivatives.
- **International-ready:** jurisdiction, currency, calendar, charges and eligibility are data-driven, so US/EU/Asian markets, permitted forex and crypto can be added per jurisdiction after legal review.
- **Engineered as distinct services:** strategy, backtest, paper, execution/OMS, market data, broker adapters, risk, WaveAI, billing, notifications, API gateway.
- **Secure, auditable, deterministic, risk-controlled** financial execution.

**Stack:** Next.js · React · TypeScript · Tailwind CSS · Python FastAPI · PostgreSQL + TimescaleDB · Redis · Kafka/Redpanda · async Python execution services (Rust where justified) · Docker/Kubernetes · Prometheus · Grafana · Sentry.

> ⚠️ **Live trading is not enabled.** Regulated live-trading services require professional legal and compliance review (SEBI retail algo framework, exchange procedures, RBI/FEMA, FIU-IND, DPDP) before launch. See [docs/05-compliance-matrix.md](docs/05-compliance-matrix.md).

---

## Phase status

| Phase | Name | Status |
|---|---|---|
| **0** | **Blueprint (documentation)** | **In review — awaiting client approval** |
| 1 | Foundation & Auth | Proposed (scope in [roadmap](docs/06-roadmap.md#proposed-phase-1-scope-for-approval)) |
| 2 | Market Data | Planned |
| 3 | Strategy Builder | Planned |
| 4 | Backtester & Analytics | Planned |
| 5 | Paper Trading | Planned |
| 6 | Broker Adapter (one Indian broker) | Planned |
| 7 | Live Execution (gated by legal review) | Planned |
| 8 | WaveAI | Planned |
| 9 | Strategy Marketplace (legal-gated) | Planned |
| 10 | Subscription & Billing | Planned |
| 11 | Admin (full) | Planned |
| 12 | Hardening & GA | Planned |

Each phase begins only after written client approval of the previous phase.

---

## Document index

### Phase 0 deliverables (in this repo)

| # | Document | What it covers |
|---|---|---|
| 01 | [Product Requirements (PRD)](docs/01-PRD.md) | Personas, 20 modules with user stories and acceptance criteria, MVP vs later scope, success metrics |
| 02 | [Software Requirements (SRS)](docs/02-SRS.md) | Numbered functional and non-functional requirements: latency, availability, determinism, auditability, security, safety |
| 03 | [System Architecture](docs/03-system-architecture.md) | Service catalogue, event flows, order state machine, kill switch, deployment topology (cloud and broker-hosted execution node) |
| 04 | [Data Model](docs/04-data-model.md) | ER diagram, key tables, TimescaleDB hypertables, data classification and retention |
| 05 | [Compliance Implementation Matrix](docs/05-compliance-matrix.md) | SEBI retail algo framework, NSE/BSE/MCX procedures, RBI/FEMA, FIU-IND, DPDP — each mapped to system controls, with sources and verification status |
| 06 | [Development Roadmap](docs/06-roadmap.md) | Phases 0–12 with deliverables, exit criteria and proposed Phase 1 scope |

### Planned deliverables (later phases)

| Deliverable | Planned phase |
|---|---|
| High-fidelity Figma designs | 1–3 |
| UI component library / design system | 1 (v0) → 3 |
| API documentation (OpenAPI 3.1, WebSocket, webhooks) | 1 (internal) → 12 (public) |
| Broker integration architecture (per-broker research pack) | 6 |
| Market data architecture | 2 |
| Execution engine design | 7 |
| Risk management specification | 7 |
| Security architecture | 1 → 12 |
| Testing and quality assurance plan | 1 |
| Deployment and DevOps documentation | 1 |
| Backup and disaster recovery plan | 12 |
| Technical documentation | ongoing |
| Source code and IP handover | per phase / GA |

---

## Repository layout

```
.
├── README.md
├── LICENSE            # proprietary — all rights reserved
├── .gitignore
└── docs/
    ├── 01-PRD.md
    ├── 02-SRS.md
    ├── 03-system-architecture.md
    ├── 04-data-model.md
    ├── 05-compliance-matrix.md
    └── 06-roadmap.md
```

Diagrams are written in [Mermaid](https://mermaid.js.org/) and render directly on GitHub.

## License

Proprietary. Copyright © 2026 TradingWave. All rights reserved. See [LICENSE](LICENSE).
