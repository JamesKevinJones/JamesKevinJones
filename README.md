## Kevin Jones

I build backend systems, distributed infrastructure and evaluated AI systems, and every number in these READMEs comes from a command you can rerun.

[Portfolio](https://portfolio-website-eight-kappa-iwtiz3w2ef.vercel.app) · [LinkedIn](https://linkedin.com/in/jameskevinjones) · [X](https://x.com/KevinJo65718435)

### Featured systems

| Project | Architecture focus | Production proof |
|---|---|---|
| [frontier-platform](https://github.com/JamesKevinJones/frontier-platform) | Three services: grounded retrieval that refuses on weak evidence, a cost-budgeted multi-agent workflow, and a shared guardrail library | A CI quality gate fails the build on regressions. Retrieval: precision@k 0.885, recall@k 1.00 on 16 golden questions. Guardrails: 0.00 false-positive rate on 23 golden and red-team cases. Pipeline metrics use a mock LLM, as the README states. [Live](https://frontier-platform-lovat.vercel.app) |
| [seatflow](https://github.com/JamesKevinJones/seatflow) | Ticket reservation under contention: atomic conditional updates in PostgreSQL, transactional outbox to Kafka, Redis holds. Java 21, Spring Boot | k6, 1,000 VUs against 100 seats: 75,868 requests at 1,018 req/s, p95 953 ms, exactly 100 seats sold |
| [hybrid-rag](https://github.com/JamesKevinJones/hybrid-rag) | Local-first tiered RAG with a 3-tier routing gate, governance envelopes and a hash-chained audit ledger, sized for a 6 GB GPU | 442 tests plus `ruff` and `mypy --strict` in CI. I picked the reranker by measuring it: 21 ms vs 552 ms |
| [starmatch](https://github.com/JamesKevinJones/starmatch) | Face detection and 128-d embeddings run entirely client-side across 2,066 faces, so photos never leave the tab | Held-out top-1 accuracy is 8/10, reported with its 95% interval (49–94%). [Live](https://starmatch-liard.vercel.app) |
| [Memoryvault-ai](https://github.com/JamesKevinJones/Memoryvault-ai) | Agent memory on CockroachDB and AWS Bedrock. Retrieval stays on the hot path; memory writes run off the reply path | Hackathon build. [Live](https://memoryvault-ai-delta.vercel.app) |
| [rate-limiter](https://github.com/JamesKevinJones/rate-limiter) | Distributed limiter for FastAPI. Each decision is one atomic Redis Lua script (sliding window or token bucket). A failure-rate circuit breaker with a fail-open or fail-closed mode, plus load shedding | k6 in CI with 500 VUs against 2 replicas. A hot key with a limit of 1,000 admitted exactly 1,000 in 3 of 3 runs, with 0 fail-open responses. Warm runs served 756–847 req/s at p99 85–100 ms. The cold first run hit p99 1.6 s, and 19–27% of requests were shed. Testcontainers and Trivy also run in CI. [Demo](https://rate-limiter-beige.vercel.app) |

### Open-source contributions

- [aiwatchdogsindia/aiwatchdogs.in#120](https://github.com/aiwatchdogsindia/aiwatchdogs.in/pull/120) (merged): added the structured dataset for the Chennai Metro Phase II Porur project that the public-spending audit agents check against.

### Stack

- **Backend and distributed systems:** Java 21 and Spring Boot, Python and FastAPI, Kafka, Redis, transactional outbox, Testcontainers, k6
- **Applied AI and evaluation:** hybrid retrieval (BM25 + vectors, rerankers), Ollama local models, AWS Bedrock, MCP, CI eval gates (citation hit rate, faithfulness, red-team guardrails)
- **Data and infrastructure:** PostgreSQL, CockroachDB, Qdrant, Docker, GitHub Actions, Vercel. Frontends in TypeScript, React and Next.js

<details>
<summary>Recent activity</summary>

<br/>

<!--START_SECTION:activity-->
1. 💪 Opened PR [#3](https://github.com/JamesKevinJones/rate-limiter/pull/3) in [JamesKevinJones/rate-limiter](https://github.com/JamesKevinJones/rate-limiter)
2. ❌ Closed PR [#1](https://github.com/JamesKevinJones/JamesKevinJones/pull/1) in [JamesKevinJones/JamesKevinJones](https://github.com/JamesKevinJones/JamesKevinJones)
3. 🎉 Merged PR [#2](https://github.com/JamesKevinJones/rate-limiter/pull/2) in [JamesKevinJones/rate-limiter](https://github.com/JamesKevinJones/rate-limiter)
4. 💪 Opened PR [#2](https://github.com/JamesKevinJones/rate-limiter/pull/2) in [JamesKevinJones/rate-limiter](https://github.com/JamesKevinJones/rate-limiter)
<!--END_SECTION:activity-->

</details>
