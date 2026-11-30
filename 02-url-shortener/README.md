# Topic 2 — URL Shortener

[Back to Architecture Drills](../README.md)

**Status:** Complete

A bank launches a campaign with a short link. It may receive a few thousand clicks, then millions if it spreads on social media. Creating that link must be durable and safe to retry; opening it must remain fast through traffic spikes, cache loss, and database failover.

The design revolves around two flows:

- **Create:** client → Creation Service → primary DB generates a numeric ID → Creation Service Base62-encodes it → optional cache warm → short URL returned.
- **Redirect:** browser → Redirect Service → Base62 decode → cache → read replica on miss → HTTP 301/302 → browser requests the destination.

The baseline uses a stateless service fleet, one logical relational writer with high-availability replicas, a distributed cache, and read replicas. Distributed ID generation, database sharding, edge caching, and active-active writes remain deferred until evidence justifies their complexity.

## Contents

- [Problem & Requirements](#problem--requirements)
- [Final Architecture](#final-architecture)
- [End-to-End Flow](#end-to-end-flow)
- [Component Responsibilities](#component-responsibilities)
- [Data & Consistency](#data--consistency)
- [Scaling](#scaling)
- [Reliability & Failure Modes](#reliability--failure-modes)
- [Security](#security)
- [Observability](#observability)
- [Key Architecture Decisions](#key-architecture-decisions)
- [Constraint Mutations](#constraint-mutations)
- [Adversarial Architecture Review](#adversarial-architecture-review)
- [AI Intersection](#ai-intersection)
- [TPM Delivery](#tpm-delivery)
- [Program Risks](#program-risks)
- [TPM Constraint Mutations](#tpm-constraint-mutations)
- [Production Readiness](#production-readiness)
- [Rollout & Rollback](#rollout--rollback)
- [Concepts Learned](#concepts-learned)
- [Mental Models](#mental-models)

## Problem & Requirements

The campaign team submits `https://bank.example/offers/summer` and receives `https://go.bank/Wir`. When a customer opens the short address, the service returns the destination in an HTTP redirect. The browser then makes a new request to the campaign site; the shortener does not fetch or launch that page.

The drill assumes:

- **10 million creations/day:** about 116 writes/sec on average.
- **1 billion redirects/day:** about 11,574 reads/sec on average.
- **Read/write ratio:** roughly 100:1.
- **Peak exercise:** 5× average redirects, or about 58,000 RPS.
- **Redirect goal:** very low latency and high availability.
- **Creation goal:** durable mappings and retry-safe results.
- **Public endpoint:** controls for bots, spam, phishing, and malicious URLs.

Creation is a relatively low-volume write path. Redirect is a very high-volume read path. That asymmetry drives the architecture: keep writes authoritative and simple; use cache and replicas to scale reads.

Custom aliases, expiry, editable destinations, accounts, billing, private links, and click analytics are optional extensions. Exact vendors, node counts, SLO thresholds, retention, cache policy, and recovery objectives were not established by the drill.

## Final Architecture

![URL shortener baseline showing separate create and redirect paths through stateless services, cache, primary database, and replicas](assets/url-architecture.svg)

[Open the scalable architecture diagram](assets/url-architecture.svg)

Clients and browsers enter through a gateway/load balancer and reach stateless URL Service instances. Create writes to the primary DB. Redirect checks distributed cache and uses a healthy read replica on a miss. The primary copies committed data to eligible replicas.

Keep four ideas separate:

- **Service instances** run application logic and can be replaced.
- **Cache nodes** hold disposable lookup copies.
- **DB replicas** copy authoritative data for reads or failover.
- **Future DB shards** would each own a different subset of mappings.

The baseline is not active-active and does not require sharding. Active-passive regional recovery is a failure extension; hot-key replication and edge caching are scale extensions.

## End-to-End Flow

### 1. Create flow

![Create flow showing the client, Creation Service, primary DB numeric ID generation, Base62 encoding, cache warming, and returned short URL](assets/create-flow.svg)

[Open the scalable create-flow diagram](assets/create-flow.svg)

1. The client sends `POST /urls` with the long URL and may include an idempotency key.
2. The Creation Service validates the URL and request.
3. It checks durable shared storage for a completed operation with that idempotency key.
4. If the operation already succeeded, it returns the original result.
5. Otherwise, it inserts the long URL into the authoritative primary DB.
6. The **DB generates the unique numeric primary key** and waits until the required durability policy is satisfied.
7. The **Creation Service Base62-encodes that number**, constructs the public short URL, and records the operation result.
8. After the durable write, it may warm cache with `numeric ID → long URL`.
9. It returns the short URL. Cache-warm failure does not undo the committed mapping.

```text
Primary DB generates:       125789
Creation Service encodes:   125789 → Base62 → Wir
Public URL:                  https://go.bank/Wir
```

Base62 does not generate uniqueness; it only changes how the DB-generated number is represented. With a stable alphabet, the code is deterministic and reversible, so the baseline persists the numeric ID and long URL rather than storing `Wir` separately.

#### Idempotency belongs inside creation

Suppose the client sends `Idempotency-Key: request-123`. The DB creates ID `125789`, the service returns `https://go.bank/Wir`, and the response is lost. When the client retries with `request-123`, the service finds `request-123 → 125789` in durable shared storage and returns the same short URL.

- **Idempotency:** the same logical operation is retried and returns the same result.
- **Deduplication:** separate requests containing the same long URL may reuse one result.

The selected behavior allows every distinct intentional create request to produce a new short URL. Only a retry of the same operation must return the original result. Instance memory, gateway memory, and Redis cannot be the sole source of truth. The operation record should be transactionally coupled with URL creation so concurrent instances cannot create two results.

### 2. Redirect flow

![Redirect flow showing browser request, Redirect Service decoding, cache and replica lookup, HTTP redirect response, and browser request to the destination](assets/redirect-flow.svg)

[Open the scalable redirect-flow diagram](assets/redirect-flow.svg)

1. A browser requests `https://go.bank/Wir`.
2. The Redirect Service extracts `Wir` and Base62-decodes it to `125789`.
3. It checks cache for `125789 → long URL`.
4. On a hit, it immediately has the destination.
5. On a miss, it performs an indexed lookup by numeric ID on a healthy read replica.
6. If found, it populates the cache and uses the long URL.
7. It returns an HTTP redirect containing the destination in the `Location` header.
8. The browser reads that header and makes a **new request directly to the destination website**.

The shortener does not download the destination or render it for the browser. Its job ends after returning the redirect response.

#### Choose 301 or 302 at the response step

**301 — permanent redirect.** Browsers and intermediaries may cache it more aggressively. Repeat clicks may bypass the shortener, reducing load but also reducing service-side analytics and making destination changes or emergency takedowns harder. Use it when the destination is effectively permanent.

**302 — temporary redirect.** More repeat requests continue through the shortener. It provides better control for mutable destinations and click analytics, at the cost of more traffic. Use it when control and visibility matter more than minimizing repeat load.

The lean V1 discussion accepted 301 because mutable destinations and complete analytics were not requirements. If those requirements change, 302 is usually safer. Explicit cache headers still matter because client behavior is not perfectly uniform.

## Component Responsibilities

### Gateway / load balancer

Routes traffic to healthy instances, applies admission controls, and may require an idempotency key. It can validate or forward the key, but it does not own the durable operation result.

### Creation Service

Validates create requests, coordinates durable idempotency, calls the primary DB, Base62-encodes the returned numeric ID, constructs the short URL, and optionally warms cache.

### Redirect Service

Extracts and decodes the short code, looks up the numeric ID in cache, calls a read replica on a miss, and returns the selected 301/302 response. Both responsibilities may run in one deployable URL Service for V1.

### Primary DB

Owns the authoritative mapping, generates numeric IDs, stores durable idempotency state, and accepts creation writes. One logical writer may still use several physical DB machines for HA.

### Read and failover replicas

Serve ordinary redirect cache misses and may be eligible for safe promotion. They can lag behind the primary, so a brand-new link may not be visible immediately.

### Distributed cache

Stores `numeric ID → long URL` for fast lookup. It is a disposable copy, not durable truth. Cache loss must not lose an issued link.

### Browser

Receives the 301/302, reads `Location`, and calls the destination website.

### Operations and optional analytics

SRE operates capacity, telemetry, alerts, failover, and runbooks. Analytics or AI evaluates traffic asynchronously and must not block redirects.

## Data & Consistency

### Minimal data model and Base62

The primary DB stores the numeric ID and long URL, plus the durable idempotency relationship. Creation time, owner, status, expiry, and policy metadata are optional. The primary-key value identifies a row; its index makes lookup efficient.

Base62 uses URL-friendly digits and letters to represent a number compactly. It is reversible, but it is not encryption, uniqueness generation, or secure hiding of sequential IDs. With alphabet `0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz`, `125789` encodes to `Wir`. The earlier `X7d` example was illustrative, not verified.

### Cache-aside and creation-time warming

```text
cache lookup → hit: redirect
             → miss: read replica → populate cache → redirect
```

This is **cache-aside**: the application owns the lookup sequence. After a create is safely committed, the Creation Service may proactively insert `125789 → long URL`. This **cache warming** helps an immediate click while a replica catches up. It improves visibility; it does not make the mapping durable.

### Durability versus visibility

- **Durability:** will an acknowledged mapping survive a failure?
- **Visibility:** can this particular replica see the new mapping yet?

The selected example waits for the primary and at least one eligible replica before creation succeeds. It does not wait for every read replica. Established, mostly immutable mappings can tolerate slightly stale readers. Fresh links are different: a replica may not have applied the new row yet.

If a brand-new link is missing from a lagging replica, the service may allow a **limited read from the primary DB**. Only a controlled number are admitted. If that budget is exhausted, return a temporary failure rather than overloading the writer. This is a **bounded freshness fallback**, not unlimited primary fallback for every miss.

### Safe database failover

If the primary fails, established redirects may continue from cache and readable replicas, but creation pauses. Promote only an eligible replica, fence the old writer, make sure only one DB accepts writes, then resume creation. **Split brain** means two DB nodes both believe they are the writer.

## Scaling

### Cache effectiveness controls replica demand

```text
replica demand ≈ redirect RPS × (1 − cache hit ratio)
```

At 58,000 RPS and 95% cache hits, about `58,000 × 0.05 = 2,900` reads/sec reach replicas. At 80% hits, about 11,600 reads/sec reach them—**4× more demand with the same customer traffic**. Retries and special fallback traffic are excluded.

Cache hit ratio is therefore a DB-capacity signal. More application instances do not fix a saturated cache owner, replica tier, connection pool, or writer.

### Hot keys

A **hot key** is one URL receiving a disproportionate share of requests. Normal sharding spreads different keys; consistent hashing still sends one viral key to its owning node. Adding nodes alone does not split that traffic.

Replicate or fan out the hot mapping, add application-local caching, or use edge/CDN caching where appropriate. **Sharding spreads many keys; replication spreads reads for one key.**

### Sharding remains a future extension

Start with a relational DB because writes are modest, the schema is simple, lookup is indexed, and transactions make idempotency straightforward. A distributed key-value store was considered but deferred; relational storage is not universally better.

Shard only when measured writer throughput, storage, latency, connection, replication, or recovery limits require separate ownership. The numeric ID can become routing input. `ID % N` is simple but remaps many records when `N` changes. Consistent hashing reduces remapping; it does not eliminate migration work or solve one hot key.

## Reliability & Failure Modes

![Failure behavior for cache, replicas, primary database, and active-passive regional recovery](assets/failure-flow.svg)

[Open the scalable failure-flow diagram](assets/failure-flow.svg)

### Cache outage or hit-ratio collapse

At 58,000 RPS, 95% hits send about 2,900 RPS to replicas. With no cache, as many as 58,000 RPS can arrive—20× the former load before retries. Do not send everything to the DB. Admit only the volume the read tier has proven it can serve and temporarily fail excess work.

### Slow read replica

Slow can be more dangerous than dead because calls keep holding threads, connections, and memory. Use timeouts, capped concurrency, backpressure, circuit breakers, and load shedding. A circuit breaker temporarily stops calls to a repeatedly failing dependency while limited probes test recovery.

### Primary failure or network partition

Continue reachable established redirects where safe. Pause creation until an eligible replica is promoted and the old writer is fenced. Unreachable does not mean dead; starting a second writer without authority risks split brain.

### Viral link

Detect key concentration rather than trusting average utilization. Replicate the mapping, add local or edge copies, and protect downstream tiers if those copies miss together.

### Regional failure

The selected extension is **active-passive**. Region A normally owns creation; Region B holds replicated state and recovery capacity. If A fails, established redirects may continue where data exists. Creation resumes only after B safely establishes one writer.

Active-active was rejected because it adds ID coordination, conflicts, ordering problems, split-brain risk, and reconciliation complexity. Recovery time, data-loss bounds, promotion eligibility, and failback remain production decisions.

## Security

Public creation attracts bots, spam, phishing, and malicious destinations. The first accepted control is rate limiting. Add account/API-key quotas, CAPTCHA or challenges, domain reputation, malware checks, and suspicious-domain blocking where justified.

**CORS is not bot protection.** Direct clients and scripts can bypass browser CORS restrictions.

Base62 does not make sequential IDs secret, so public codes may be enumerable. Future mitigations include non-sequential IDs, reversible obfuscation, enumeration detection, and rate limits. None replaces authorization for private links.

## Observability

Monitor the two paths separately:

- Create and redirect RPS, errors, and p95/p99 latency.
- Cache hit ratio, latency, evictions, memory, and key concentration.
- Replica lag, apply health, query latency, and read QPS.
- DB CPU, IOPS, connections, log throughput, and failover events.
- Service CPU, memory, concurrency, queues, and pool waiting.
- Rate-limit, abuse-control, recovery, and regional-routing activity.

```text
cache hit ratio drops
→ replica QPS rises
→ DB connections and CPU rise
→ redirect latency rises
```

If cache and DB stay healthy while service CPU rises, investigate application code, runtime, or concurrency.

## Key Architecture Decisions

### Accepted

- Relational DB first for simple schema, modest writes, indexed lookup, and transactions.
- DB-generated numeric ID; Creation Service performs Base62 encoding.
- One logical writer with HA replicas and a stateless service fleet.
- Cache-aside, creation-time warming, and numeric ID cache keys.
- Durable, transactionally coupled idempotency.
- Active-passive regional recovery as the regional extension.

### Deferred

- Snowflake-style or other distributed ID generation.
- Database sharding and distributed ownership.
- Edge/CDN caching as a general baseline.
- Editable destinations, expiry, private links, and full click analytics.

### Rejected or corrected

- Base62 provides uniqueness or secrecy.
- CORS protects the public API from bots.
- One cache node or more hash shards solve a viral key.
- Every read replica must acknowledge creation.
- Active-active writes are required for HA.
- Every cache or replica miss may fall back to the primary.
- Gateway memory, instance memory, or Redis alone guarantees idempotency.
- A synchronous LLM belongs in the redirect path.

## Constraint Mutations

- **Create traffic grows 10×:** benchmark writer, replication log, and transaction latency; do not shard automatically.
- **Redirect traffic grows 100×:** scale cache throughput, network, and proven replica miss capacity.
- **One viral link dominates:** replicate that mapping or add local/edge copies; ordinary shard growth is insufficient.
- **Cache disappears:** limit admission, protect connections, and fail temporarily beyond replica capacity.
- **Replica becomes slow:** tighten timeouts, cap concurrency, open the breaker, and shed load.
- **Primary fails:** preserve established reads; fence and promote before resuming creation.
- **Region fails:** route surviving reads, verify data and capacity, establish one writer, then resume creation.

## Adversarial Architecture Review

**Why not remove cache and use replicas?** Cache removes most reads and cheaply absorbs popular mappings; replicas remain the miss path.

**Why one writer?** Average creation is about 116 writes/sec. One logical writer is the simplest hypothesis, backed by HA replicas; capacity must still be tested.

**Why not two active primaries?** Multiple physical nodes improve HA. Multiple writers add coordination, conflicts, and split-brain handling.

**Why not Snowflake immediately?** DB allocation supplies uniqueness now. Snowflake adds worker-ID and clock operations before distributed creation is required.

**Does Base62 guarantee uniqueness?** No. The allocator does; Base62 is formatting.

**Can gateway or cache guarantee idempotency?** No. The result belongs in shared durable storage coupled to creation.

**Does consistent hashing solve a viral URL?** No. It assigns the key to an owner; replicas or other cache layers must spread its reads.

**Does replication make every replica current?** No. Acknowledgement protects durability; apply state determines visibility.

**Are multiple service instances over-engineering?** No. They remove an application single point of failure. Premature DB sharding is the larger complexity leap.

**Is sharding justified now?** Not from redirect volume alone. Cache and replicas absorb reads; measure writer and storage limits first.

## AI Intersection

AI may asynchronously support hot-link detection, unusual traffic analysis, cache-effectiveness analysis, capacity prediction, and abuse classification. Keep deterministic fallback and human review where false positives can block legitimate links.

Do not place a model in the redirect critical path. It adds latency, cost, nondeterminism, and another failure dependency to a deterministic lookup. Privacy, retention, quality, and inference budget remain implementation decisions.

## TPM Delivery

Engage these workstreams early and in parallel:

- **Architecture/product:** scope, retry behavior, redirect policy, SLOs, and acceptance criteria.
- **API/application:** validation, create, redirect, encoding, idempotency, and bounded calls.
- **DB/data:** schema, IDs, operation state, indexes, replication, backup, and promotion.
- **Cache/platform:** key contract, capacity, eviction, redundancy, warming, and outage behavior.
- **Infrastructure:** environments, networking, load balancing, deployment, and recovery.
- **InfoSec:** abuse controls, malicious destinations, enumeration, and residual risk.
- **QA/integration:** test strategy, contracts, functional integration, load, and failure testing.
- **SRE/observability:** telemetry, capacity, alerts, runbooks, on-call, and failover evidence.
- **Analytics, if scoped:** asynchronous events and reporting.
- **Operational readiness:** HOTO/MOR, rollout, rollback, and Go/No-Go evidence.

Security, SRE, QA planning, architecture, DB, API, cache, and infrastructure should not wait for mid-development. Use mocks during dependency delay, then replace them with phased integration. Component completion is not readiness; performance, resilience, security, DR, and operational gates need integrated evidence.

## Program Risks

- **DB platform delay:** isolate the blocker, request partial delivery, and use mocks without calling them integration evidence.
- **Cache hides weak replicas:** exercise cache loss and hit-ratio collapse before launch.
- **Durability and lag assumptions diverge:** validate acknowledgement, routing, and promotion together.
- **Viral traffic defeats averages:** test skew and one-key concentration.
- **Late security or operations engagement:** make requirements and evidence visible from inception.
- **High p99 near launch:** tune and retest; a canary limits exposure but does not waive the SLO.
- **Serious abuse issue:** validate controls and assign residual-risk ownership; delay launch if none is acceptable.
- **Unproven regional recovery:** do not claim it until data, routing, capacity, and recovery are demonstrated.

## TPM Constraint Mutations

### DB platform slips three weeks

Identify whether schema, endpoint, writes, or replication gates integration. Keep application work moving with contracts, mocks, and unit tests; negotiate partial delivery and phased integration. Mocks do not replace end-to-end evidence.

### Redirect p99 is high while cache and DB are healthy

Inspect service CPU, code, runtime/GC, concurrency, and capacity. Tune and retest. A canary limits blast radius; it does not make an unmet critical target acceptable.

### A serious security issue appears before launch

Security, Engineering, Product, and Operations assess exploitability and blast radius. Apply valid controls, document residual risk and its owner, and delay launch when no acceptable control exists. The TPM coordinates but does not personally accept risk.

## Production Readiness

Required evidence—not claims that testing is complete:

- Base62 compatibility, stable alphabet, and URL validation.
- Concurrent idempotency, lost-response retry, and payload mismatch.
- Create followed by immediate redirect.
- Cache hit, miss, warming, eviction, and outage.
- Replica lag, slow replica, and limited primary fallback.
- Primary failover, fencing, allocator continuity, backup, and restore.
- Representative peak load and viral hot-key concentration.
- Rate-limit and abuse-control tests.
- Regional failover if regional resilience is claimed.
- Dashboards, alerts, capacity assumptions, runbooks, on-call, and rollback rehearsal.

Do not invent release thresholds not established by the drill. Assign measurable thresholds and owners before Go/No-Go.

## Rollout & Rollback

```text
internal validation
→ limited canary
→ progressive traffic
→ full rollout
```

Freeze or reverse expansion when agreed latency, error, saturation, data, or security limits are breached. Mirrored traffic must not duplicate creation writes.

Application rollback does not automatically remove cached 301 redirects, restore lost DB data, rebuild idempotency state, or invalidate stale cache. Code rollback, traffic rollback, data recovery, and cache invalidation are separate actions.

## Concepts Learned

- **RPS vs daily volume:** divide by 86,400 for average RPS; peaks still need a duration.
- **Base62 vs ID generation:** representation versus source of uniqueness.
- **Primary key vs index:** row identity versus the structure that finds it.
- **Idempotency vs deduplication:** retry one operation versus reuse across separate requests.
- **Cache-aside vs warming:** fill after miss versus seed a new mapping.
- **Replica vs shard:** copy of data versus a different ownership subset.
- **Durability vs visibility:** surviving failure versus whether a reader sees the write.
- **Hot key:** one key receives disproportionate traffic.
- **Consistent hashing:** reduces remapping; does not fan out one key.
- **301 vs 302:** permanent and cacheable versus temporary and controllable.
- **Split brain:** two nodes both believe they are writer.
- **Timeout:** bounds waiting; does not prove an operation failed.
- **Backpressure:** limits admitted work to protect dependencies.
- **Circuit breaker:** stops repeated calls to an unhealthy dependency.
- **Active-passive:** one region owns writes while another holds recovery capacity.

## Mental Models

- DB creates the unique number; Base62 changes how it looks.
- Creation encodes; redirect decodes.
- Idempotency protects retries, not duplicate business requests.
- Cache is a fast copy, not durable truth.
- A new link can exist on the primary before a replica sees it.
- The service returns a redirect; the browser follows it.
- Cache hit ratio is also a DB-capacity signal.
- Sharding spreads many keys; replication can spread one hot key.
- One logical writer can still have multiple physical DB nodes.
- Existing redirects can survive failures that stop new creation.
- Limited fallback protects the writer during a partial outage.
- AI may advise asynchronously; deterministic lookup stays deterministic.

---

**Chapter provenance:** Completed Topic 2 URL Shortener drill, including accepted choices, rejected proposals, corrections, failure behavior, and delivery reasoning. Numerical scenarios are teaching assumptions, not measured benchmarks. Previous: [Topic 1 — Architecture Foundations](../01-architecture-foundations/README.md). Next: [Topic 3 — Rate Limiter](../03-rate-limiter/README.md).
