<h1 align="center">Nardi Tech · Francisco Nardi Filho</h1>

<p align="center">
<b>Senior Backend Engineer · Python · Go · .NET · Distributed Systems · FinTech &amp; Capital Markets</b><br>
11+ years building transaction-heavy backends for banks and financial platforms · MSc in Computer Science (UNICAMP)
</p>

<p align="center">
<a href="https://narditech.com"><img alt="narditech.com" src="https://img.shields.io/badge/site-narditech.com-0b5cad"></a>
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
- Languages: Portuguese (native), English (advanced), Spanish and French (basic)

<details>
<summary>Keywords</summary>

Python, FastAPI, Flask, Django, Pydantic, asyncio, Go (Golang), C#, .NET 8, ASP.NET Core, Entity Framework, React, TypeScript, Apache Kafka, gRPC, REST APIs, microservices, event-driven architecture, transactional outbox, idempotency, PostgreSQL, SQL Server, DynamoDB, Redis, AWS (Lambda, S3, ECS Fargate, MSK, RDS, DynamoDB), Azure Service Bus, Terraform, Docker, GitHub Actions, Jenkins, pytest, xUnit, Testcontainers, SonarQube, observability, Prometheus, trade reconciliation, payments, ledgers, capital markets, derivatives, FX, fixed income, FinTech, LLMs, AI agents, MCP, LLM evals, Next.js, Convex, n8n, Claude, Cursor, GitHub Copilot.

</details>
