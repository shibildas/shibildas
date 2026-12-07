# Shibil Das — Senior Backend Engineer, Payments

I build payment systems where every rupee balances: idempotent APIs, exactly-once debits, double-entry ledgers, settlement and reconciliation. Node.js, TypeScript and PostgreSQL on AWS.

**Open to senior backend roles in fintech · can join immediately · Bengaluru or ready to relocate**

[Portfolio](https://shibildas.github.io/shibildas/) · [Résumé (PDF)](https://shibildas.github.io/shibildas/Shibil_Das_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/shibil-dev/) · [Email](mailto:shibildas@gmail.com) · +91 96334 50878

---

## What I have shipped

| | |
|:--|:--|
| **INR 1–3 crore / month** | through the payment and billing engine I architected and owned on HDFC Bank SmartGateway (Juspay), with automated ledger reconciliation and 1,000+ GST invoices a month |
| **0 duplicate debits** | under bursts of 5× concurrent duplicate requests in my open-source payments stack |
| **21 engineers** | led as Lead Software Engineer at Packapeer Academy (Brototype), after promotion from Junior to Lead in two years |
| **113 tests in CI** | across 36 suites, with typecheck, lint and Playwright on every push |

## Featured: [Payments infrastructure stack](https://github.com/shibildas/fintech)

Four connected services that model Indian payment rails end to end, in TypeScript on Node.js 24 and PostgreSQL. Banks, acquirers and networks are simulators; the money logic is real and each guarantee has a test that proves it.

- **UPI-style switch and ledger:** six-hop pay flow on an ISO 8583-modelled message layer; exactly-once debit keyed by RRN; timeouts resolved by status check and automatic 0420 reversal; three-way reconciliation with six exception classes.
- **Payment gateway:** idempotent order and payment APIs, hosted checkout, routing that fails over on technical errors only, HMAC-signed webhooks, refunds, MDR and GST ledger, T+1 payouts.
- **Card token vault:** separate service and database, AES-256-GCM; an automated scan of all databases and logs found 0 raw card numbers.
- **Consumer app and risk engine:** Ed25519 device binding; weighted rules at p95 ≈ 4 ms against a 100 ms budget; new rules run in shadow mode before going live.
- **Mandates and billing:** UPI AutoPay and e-NACH style mandates with 24-hour pre-debit notice; 10,000 due cycles in ≈1.3 s with 0 duplicates; retry, dunning and proration.
- **Base:** money in integer paise, append-only double-entry ledger enforced by PL/pgSQL triggers, one schema per service, signed service-to-service calls, Prometheus metrics, ADRs.

[Code](https://github.com/shibildas/fintech) · [Live demo](https://fintech-5yjw.onrender.com) · [Design write-up](https://medium.com/@shibildas/inside-modern-payments-infrastructure-building-all-4-financial-rails-from-first-principles-070c43223de8)

Also: [RelayQueue](https://github.com/shibildas/RelayQueue), a webhook relay with timing-safe HMAC verification, full-jitter retries and a dead-letter queue with replay.

## Experience

**Lead Software Engineer** · Packapeer Academy (Brototype), Bengaluru · Oct 2025 – Nov 2026
Backend architecture for platforms serving 2,800+ daily active users; RabbitMQ event bus across 8+ services (50,000+ events a day); led a team of 21; AI-assisted workflows cut lead time 35%.

**Senior Software Engineer** · Aug 2024 – Oct 2025
Architected the idempotent payment and billing engine on HDFC SmartGateway (INR 1–3 crore a month); assessment platforms used by 2,500+ students; real-time support platform with WebSockets and Redis.

**Junior Software Engineer** · Aug 2023 – Aug 2024 · **Front-End Developer**, MakBig · Jul – Aug 2023

## Writing

- [Inside modern payments infrastructure: building all 4 financial rails from first principles](https://medium.com/@shibildas/inside-modern-payments-infrastructure-building-all-4-financial-rails-from-first-principles-070c43223de8)
- [The Saga pattern explained](https://medium.com/@shibildas/the-saga-pattern-explained-how-microservices-survive-distributed-failures-5d9fd1138f93)
- [CQRS from first principles](https://medium.com/@shibildas/cqrs-explained-from-first-principles-how-a-sales-dashboard-goes-from-11-seconds-to-3-milliseconds-42ae2f39f4ae)
- [Concurrency made easy](https://medium.com/@shibildas/concurrency-made-easy-a-system-design-guide-93c7b02f88b9)
- [API composition explained](https://medium.com/@shibildas/api-composition-explained-how-microservices-fake-an-sql-join-and-when-it-breaks-60a12387e239)
- [More on Medium](https://medium.com/@shibildas)

## Tools

**Payments:** HDFC SmartGateway, Razorpay, UPI and card flows, AutoPay and e-NACH mandates, idempotency, webhooks, double-entry ledgers, reconciliation, ISO 8583, PCI DSS tokenisation
**Backend and data:** Node.js, TypeScript, Express, REST, GraphQL, RabbitMQ, Redis, PostgreSQL, MongoDB, Prisma, Liquibase
**Cloud and delivery:** AWS, Docker, GitHub Actions, Prometheus, Grafana, Playwright
