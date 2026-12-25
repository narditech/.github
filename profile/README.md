<h1 align="center">Nardi Tech · Francisco Nardi Filho</h1>

<p align="center">
<b>Senior Backend Engineer · Python · Go · .NET · Distributed Systems · FinTech &amp; Capital Markets</b><br>
11+ years building transaction-heavy backends for banks and financial platforms · MSc in Computer Science (UNICAMP)
</p>

<p align="center">
<a href="https://narditech.com"><img alt="narditech.com" src="https://img.shields.io/badge/site-narditech.com-0b5cad"></a>
<a href="https://narditech.com/articles/"><img alt="Articles" src="https://img.shields.io/badge/Articles-narditech.com%2Farticles-0b5cad"></a>
<a href="https://www.linkedin.com/in/francisnardi"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-francisnardi-0a66c2"></a>
<a href="https://www.credly.com/users/francisnardi"><img alt="Credly" src="https://img.shields.io/badge/Credly-badges-ff6b00"></a>
<a href="mailto:francisco@narditech.com"><img alt="email" src="https://img.shields.io/badge/email-francisco%40narditech.com-555"></a>
</p>

---

I design and build backends where correctness matters more than hype: money that must move exactly once, trades that must reconcile to the cent, and audit trails that must survive an incident review. Most of my client work is under NDA, so the repositories below are public reference implementations of the same patterns, each one tested, documented, and runnable with one command.

**Open to:** senior / staff backend roles and contracts, 100% remote (Brazil, UTC-3), CLT, PJ, or international B2B.

## Portfolio

| Project | What it shows | Stack |
|---|---|---|
| **[ledgerpilot](https://github.com/narditech/ledgerpilot)** | Small-business bookkeeping with an LLM finance copilot that calls tools through MCP, shows its trace, and waits for approval before any write. One tool contract served by TypeScript and Python MCP servers, and an eval suite for tool choice, arguments, structured output, and guardrails (prompt injection, cross-tenant access). | TypeScript · Next.js · MCP · Claude API · Python · PostgreSQL · Clerk · Stripe (test mode) |
| **[trade-recon](https://github.com/narditech/trade-recon)** | Trade reconciliation: matches internal bookings to broker confirmations and classifies every break (price in bps, quantity, settlement date, missing, duplicate). Exact `Decimal` math, hash-chained tamper-evident audit trail, Kafka ingestion with a dead-letter queue, 100% test coverage. | Python · FastAPI · Kafka · PostgreSQL · Terraform (AWS ECS / MSK / RDS) |
| **[payments-grpc-lab](https://github.com/narditech/payments-grpc-lab)** | An idempotent payments API that moves money exactly once under retries, races, cache loss, and timeouts. Double-entry ledger in one atomic DynamoDB transaction, idempotency keys at the edge, gRPC deadlines and error mapping. | Python · FastAPI · gRPC · DynamoDB · Redis · Docker |
| **[market-events-go](https://github.com/narditech/market-events-go)** | Market and position events through Kafka with an idempotent consumer, average-cost position math, a PostgreSQL audit trail, and a transactional outbox to S3 that triggers a Go Lambda. Tested against real containers. | Go · Kafka · PostgreSQL · AWS S3 + Lambda · Terraform · Testcontainers |
| **[markets-trade-verify](https://github.com/narditech/markets-trade-verify)** | Trade verification desk for FX, bonds, options, and swaps: compares every economic field of a counterparty confirmation against configurable tolerances and tracks the trade lifecycle. Clean Architecture with a React blotter. | C# · .NET 8 · EF Core · SQL Server · Azure Service Bus · xUnit · React + TypeScript |
| **[lendloop](https://github.com/narditech/lendloop)** | Full-stack tool-lending board: authorization enforced in backend functions, an admin role, overlap-free date rules, and n8n automations over HMAC-signed, idempotent webhooks (request alerts, daily overdue pass). | TypeScript · Next.js · Convex · Clerk · n8n · Vitest |
| **[cert-prep](https://github.com/narditech/cert-prep)** | The tool I study with: original question banks for AWS Cloud Practitioner and PSPO I turned into domain-weighted, reproducible exams (Markdown, LaTeX/PDF, or a terminal quiz with per-domain scoring). | Python · YAML · LaTeX · pytest · GitHub Actions |
| **[pix-django-lab](https://github.com/narditech/pix-django-lab)** | Idempotent Pix payment API on Django/DRF with database-enforced `Idempotency-Key`, transactional outbox to Azure Service Bus, React + TypeScript front-end, and Azure Bicep IaC. | Python · Django · DRF · PostgreSQL · Azure Service Bus · React · TypeScript · Bicep |
| **[payments-django-demo](https://github.com/narditech/payments-django-demo)** | Django templates + HTMX companion front-end for `payments-grpc-lab` (Bank, Alice, Bob, Log, and Tests screens that make idempotent retries and double-entry transfers visible). | Python · Django · HTMX · Docker |
| **[crypto-conversion-lab](https://github.com/narditech/crypto-conversion-lab)** | Quote-and-execute crypto conversion backend with an AI agent guardrail layer, exact decimal math, idempotency, and an eval suite. | Python · FastAPI · Pydantic · LLM Evals · Docker |
| **[ai-book-discovery-mvp](https://github.com/narditech/ai-book-discovery-mvp)** | AI-assisted book discovery proof of concept using hybrid retrieval, grounded recommendations, MCP-style catalog tools, GraphQL contract, and attribution signals on synthetic data. | Python · MCP · Hybrid Search · GraphQL · Pydantic · Next.js |

Also featured on [narditech.com](https://narditech.com): **[AI Engineer Interview Guide (PT-BR)](https://narditech.com/ai-engineer)** — 15 interview concepts from transformers and RAG to agents, MCP, evals, and production.

## Technical Articles

Series write-ups of the same labs, published on [narditech.com/articles](https://narditech.com/articles/).

| Series | Start here | Repo |
|---|---|---|
| [Trade Reconciliation (5 parts)](https://narditech.com/articles/#trade-recon) | [Part 1](https://narditech.com/articles/trade-recon-1-the-business-problem/) | [`trade-recon`](https://github.com/narditech/trade-recon) |
| [Market Events Pipeline in Go (6 parts)](https://narditech.com/articles/#market-events-go) | [Part 1](https://narditech.com/articles/market-events-go-1-duplicates-and-positions/) | [`market-events-go`](https://github.com/narditech/market-events-go) |
| [Idempotent Payments API & Django Demo (7 parts)](https://narditech.com/articles/#payments-grpc-lab) | [Part 1](https://narditech.com/articles/payments-grpc-lab-1-money-moves-exactly-once/) | [`payments-grpc-lab`](https://github.com/narditech/payments-grpc-lab), [`payments-django-demo`](https://github.com/narditech/payments-django-demo) |
| [Pix Exactly-Once on Django & Azure (6 parts)](https://narditech.com/articles/#pix-django-lab) | [Part 1](https://narditech.com/articles/pix-django-lab-1-pix-exactly-once/) | [`pix-django-lab`](https://github.com/narditech/pix-django-lab) |
| [AI Book Discovery (6 parts)](https://narditech.com/articles/#ai-book-discovery) | [Part 1](https://narditech.com/articles/ai-book-discovery-1-discovery-bottleneck/) | [`ai-book-discovery-mvp`](https://github.com/narditech/ai-book-discovery-mvp) |
| [Crypto Conversion Lab (4 parts)](https://narditech.com/articles/#crypto-conversion-lab) | [Part 1](https://narditech.com/articles/crypto-conversion-lab-1-agent-moves-money/) | [`crypto-conversion-lab`](https://github.com/narditech/crypto-conversion-lab) |

## How I build

- **Correctness first.** Exact decimal arithmetic, idempotency keys, atomic writes, and explicit tolerances, never "close enough" floats.
- **Auditability.** Append-only, hash-chained, or outbox-backed records, so every number can be traced back.
- **Failure is a feature to test.** Retries, duplicates, partial failures, and dead letters are covered by tests, not left to production.
- **Ship with the pipeline.** CI on every push, infrastructure as code, containers for local parity.
- **AI-assisted, engineer-owned.** I use Claude, Cursor, GitHub Copilot, and Gemini daily to move faster, and I review, test, and own every line that ships.

## Experience at a glance

- **Tier-1 US financial infrastructure:** backend and microservices for an enterprise shareholder-voting calculation platform (Python, FastAPI, Kafka, PostgreSQL, AWS Lambda/S3).
- **Investment banking and markets operations:** trade-verification and calculation APIs for derivatives, FX, and fixed-income desks; reconciliation dashboards (.NET, Python, React, SQL Server).
- **Global hardware security company:** Go and Python microservices for cryptographic-key telemetry and supply-chain monitoring (Azure Service Bus, PostgreSQL).
- **Retail and quick-service platforms:** backend and integrations at scale (Python, Django).

## Credentials

- MSc in Computer Science, UNICAMP (IC)
- Professional Scrum Product Owner I (PSPO I), Scrum.org
- ANBIMA CPA and C-PRO R (Brazilian financial-market certifications)
- Languages: Portuguese (native), English (advanced), Spanish (intermediate), French (basic)

<details>
<summary>Keywords</summary>

Python, FastAPI, Flask, Django, HTMX, Pydantic, asyncio, Go (Golang), C#, .NET 8, ASP.NET Core, Entity Framework, React, TypeScript, Apache Kafka, gRPC, GraphQL, REST APIs, microservices, event-driven architecture, transactional outbox, idempotency, PostgreSQL, SQL Server, DynamoDB, Redis, AWS (Lambda, S3, ECS Fargate, MSK, RDS, DynamoDB), Azure Service Bus, Azure Bicep, Terraform, Docker, GitHub Actions, Jenkins, pytest, xUnit, Testcontainers, SonarQube, observability, Prometheus, trade reconciliation, payments, ledgers, capital markets, derivatives, FX, fixed income, FinTech, LLMs, AI agents, MCP, RAG, LLM evals, Next.js, Convex, n8n, Claude, Cursor, GitHub Copilot.

</details>
