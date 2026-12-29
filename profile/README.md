<h1 align="center">Nardi Tech · Francisco Nardi Filho</h1>

<p align="center">
<b>Senior Backend Engineer · Python · Go · .NET · Distributed Systems · FinTech &amp; Capital Markets</b><br>
12+ years in software engineering, with transaction-heavy backends for banks and financial platforms · MSc in Computer Science (UNICAMP)
</p>

<p align="center">
<a href="https://narditech.com"><img alt="narditech.com" src="https://img.shields.io/badge/site-narditech.com-0b5cad"></a>
<a href="https://narditech.com/articles/"><img alt="Articles" src="https://img.shields.io/badge/Articles-narditech.com%2Farticles-0b5cad"></a>
<a href="https://www.linkedin.com/in/francisnardi"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-francisnardi-0a66c2"></a>
<a href="https://www.credly.com/users/francisnardi"><img alt="Credly" src="https://img.shields.io/badge/Credly-badges-ff6b00"></a>
<a href="mailto:francisco@narditech.com"><img alt="email" src="https://img.shields.io/badge/email-francisco%40narditech.com-555"></a>
</p>

---

I design and build backends where correctness matters more than hype: money that must move exactly once, trades that must reconcile to the cent, and audit trails that must survive an incident review. Most of my client work is under NDA, so the repositories below are public reference implementations of the same patterns, each one tested and documented, with setup steps in its README.

**Open to:** senior / staff backend roles and contracts, 100% remote (Brazil, UTC-3), CLT, PJ, or international B2B.

## Portfolio

| Project | What it shows | Stack |
|---|---|---|
| **[payments-grpc-lab](https://github.com/narditech/payments-grpc-lab)** | An idempotent payments API that moves money exactly once under retries, races, cache loss, and timeouts. Double-entry ledger in one atomic DynamoDB transaction, idempotency keys at the edge, gRPC deadlines and error mapping. | Python · FastAPI · gRPC · DynamoDB · Redis · Docker |
| **[trade-recon](https://github.com/narditech/trade-recon)** | Trade reconciliation: matches internal bookings to broker confirmations and classifies every break (price in bps, quantity, settlement date, missing, duplicate). Exact `Decimal` math, hash-chained tamper-evident audit trail, Kafka ingestion with a dead-letter queue, 90% coverage gate in CI. | Python · FastAPI · Kafka · PostgreSQL · Terraform (AWS ECS / MSK / RDS) |
| **[market-events-go](https://github.com/narditech/market-events-go)** | Market and position events through Kafka with an idempotent consumer, average-cost position math, a PostgreSQL audit trail, and a transactional outbox to S3 that triggers a Go Lambda. Tested against real containers. | Go · Kafka · PostgreSQL · AWS S3 + Lambda · Terraform · Testcontainers |
| **[markets-trade-verify](https://github.com/narditech/markets-trade-verify)** | Trade verification desk for FX, bonds, options, and swaps: compares every economic field of a counterparty confirmation against configurable tolerances and tracks the trade lifecycle. Clean Architecture with a React blotter. | C# · .NET 8 · EF Core · SQL Server · Azure Service Bus · xUnit · React + TypeScript |
| **[ledgerpilot](https://github.com/narditech/ledgerpilot)** | Small-business bookkeeping with an LLM finance copilot that calls tools through MCP, shows its trace, and waits for approval before any write. One tool contract served by TypeScript and Python MCP servers, and an eval suite for tool choice, arguments, structured output, and guardrails (prompt injection, cross-tenant access). [Live demo with sample books](https://ledgerpilot.apps.grok.bot/preview), no account needed. | TypeScript · Next.js · MCP · Claude API · Python · PostgreSQL · Clerk · Stripe (test mode) |

**More labs**

- **[pix-django-lab](https://github.com/narditech/pix-django-lab):** idempotent Pix payment API on Django/DRF, with a transactional outbox to Azure Service Bus or OCI Queue, a React + TypeScript front-end, Azure Bicep, and Terraform for Oracle Cloud.
- **[powerapps-pix-migration-lab](https://github.com/narditech/powerapps-pix-migration-lab):** Pix payment rules in Azure Functions, in Python and C#, on one Azure SQL database, tested on Azure for one day. The Power Apps screens are a design, not a deployed app (Python, C#, .NET 10, Azure Bicep).
- **[pqc-instant-payments-lab](https://github.com/narditech/pqc-instant-payments-lab):** hybrid post-quantum sealing of Pix- and TIPS-style payment instructions, with measured latency (Go).
- **[pqc-crypto-custody-lab](https://github.com/narditech/pqc-crypto-custody-lab):** size and throughput costs of post-quantum signatures, and a fail-closed key migration (Go).
- **[crypto-conversion-lab](https://github.com/narditech/crypto-conversion-lab):** quote-and-execute conversion backend an AI agent can call, with server-side guardrails and an eval suite (Python, FastAPI).
- **[lendloop](https://github.com/narditech/lendloop):** full-stack lending board with backend authorization and n8n automations over HMAC-signed webhooks (TypeScript, Next.js, Convex).
- **[payments-django-demo](https://github.com/narditech/payments-django-demo):** Django + HTMX front-end that makes the retries in `payments-grpc-lab` visible.
- **[ai-book-discovery-mvp](https://github.com/narditech/ai-book-discovery-mvp):** proof of concept for hybrid retrieval and grounded recommendations on synthetic data (Python, MCP-style tools, GraphQL).

Also featured on [narditech.com](https://narditech.com): **[AI Engineer Interview Guide (PT-BR)](https://narditech.com/ai-engineer)**, 15 interview concepts from transformers and RAG to agents, MCP, evals, and production.

## Technical Articles

Series write-ups of the same labs, published on [narditech.com/articles](https://narditech.com/articles/).

| Series | Start here | Repo |
|---|---|---|
| [Trade Reconciliation (6 parts)](https://narditech.com/articles/#trade-recon) | [Part 1](https://narditech.com/articles/trade-recon-1-the-business-problem/) | [`trade-recon`](https://github.com/narditech/trade-recon) |
| [Market Events Pipeline in Go (6 parts)](https://narditech.com/articles/#market-events-go) | [Part 1](https://narditech.com/articles/market-events-go-1-duplicates-and-positions/) | [`market-events-go`](https://github.com/narditech/market-events-go) |
| [Idempotent Payments API & Django Demo (7 parts)](https://narditech.com/articles/#payments-grpc-lab) | [Part 1](https://narditech.com/articles/payments-grpc-lab-1-money-moves-exactly-once/) | [`payments-grpc-lab`](https://github.com/narditech/payments-grpc-lab), [`payments-django-demo`](https://github.com/narditech/payments-django-demo) |
| [Pix Exactly-Once on Django, Azure & Oracle Cloud (7 parts)](https://narditech.com/articles/#pix-django-lab) | [Part 1](https://narditech.com/articles/pix-django-lab-1-pix-exactly-once/) | [`pix-django-lab`](https://github.com/narditech/pix-django-lab) |
| [Power Apps Pix Migration (3 parts)](https://narditech.com/articles/#powerapps-pix-migration-lab) | [Part 1](https://narditech.com/articles/powerapps-pix-migration-1-front-door-not-ledger/) | [`powerapps-pix-migration-lab`](https://github.com/narditech/powerapps-pix-migration-lab) |
| [AI Book Discovery (6 parts)](https://narditech.com/articles/#ai-book-discovery) | [Part 1](https://narditech.com/articles/ai-book-discovery-1-discovery-bottleneck/) | [`ai-book-discovery-mvp`](https://github.com/narditech/ai-book-discovery-mvp) |
| [Crypto Conversion Lab (4 parts)](https://narditech.com/articles/#crypto-conversion-lab) | [Part 1](https://narditech.com/articles/crypto-conversion-lab-1-agent-moves-money/) | [`crypto-conversion-lab`](https://github.com/narditech/crypto-conversion-lab) |

## How I build

- **Correctness first.** Exact decimal arithmetic, idempotency keys, atomic writes, and explicit tolerances, never "close enough" floats.
- **Auditability.** Append-only, hash-chained, or outbox-backed records, so every number can be traced back.
- **Failure is a feature to test.** Retries, duplicates, partial failures, and dead letters are covered by tests, not left to production.
- **Ship with the pipeline.** CI on the main labs, infrastructure as code, containers for local parity.
- **AI-assisted, engineer-owned.** I use Claude, Cursor, GitHub Copilot, and Gemini daily to move faster, and I review, test, and own every line that ships.

## Experience at a glance

- **Tier-1 US financial infrastructure:** backend and microservices for an enterprise shareholder-voting calculation platform (Python, FastAPI, SQLAlchemy, Kafka, PostgreSQL, AWS Lambda/S3).
- **Investment banking and markets operations:** trade-verification and calculation APIs for derivatives, FX, and fixed-income desks; internal operations screens (.NET, Entity Framework, Python, TypeScript, DevExpress, SQL Server).
- **Global hardware security company:** Go microservices and React dashboards for the device supply chain (GORM, Azure Service Bus, PostgreSQL).
- **Retail and quick-service platforms:** backend and integrations for self-service ordering (Python, FastAPI, Django, SQLAlchemy, SQLite, including legacy Python 2).

## Credentials

- MSc in Computer Science, UNICAMP (IC)
- [Oracle Cloud Infrastructure Certified Architect Associate](https://catalog-education.oracle.com/ords/certview/sharebadge?id=E4AAD60C11791E762BFAAA8E5E2DE4D5761AAA388B63FF1312F50F805ADEF732), 2026
- [Oracle Cloud Infrastructure Certified Foundations Associate](https://catalog-education.oracle.com/ords/certview/sharebadge?id=FA59304715D83BFF3BD05A0D04895F14C4585C5ED33D2BBFF70FAA842325C468), 2026
- Professional Scrum Product Owner I (PSPO I), Scrum.org
- ANBIMA CPA and C-PRO R (Brazilian financial-market certifications)
- Languages: Portuguese (native), English (advanced), Spanish (intermediate), French (basic)

<details>
<summary>Keywords</summary>

Python, FastAPI, Flask, Django, HTMX, Pydantic, asyncio, Go (Golang), C#, .NET 8, ASP.NET Core, Entity Framework, SQLAlchemy, GORM, React, TypeScript, Apache Kafka, gRPC, GraphQL, REST APIs, microservices, event-driven architecture, transactional outbox, idempotency, PostgreSQL, SQL Server, DynamoDB, Redis, AWS (Lambda, S3, ECS Fargate, MSK, RDS, DynamoDB), Azure Service Bus, Azure Bicep, Terraform, Docker, GitHub Actions, Jenkins, pytest, xUnit, Testcontainers, SonarQube, observability, Prometheus, trade reconciliation, payments, ledgers, capital markets, derivatives, FX, fixed income, FinTech, LLMs, AI agents, MCP, RAG, LLM evals, Next.js, Convex, n8n, Claude, Cursor, GitHub Copilot.

</details>
