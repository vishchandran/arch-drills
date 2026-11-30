# Topic 3 — Rate Limiter

[Back to Architecture Drills](../README.md)

**Status:** Complete

A bank's Balance API handles **8,000 requests per second normally** and **20,000 RPS at peak**. One corporate customer has hundreds of employees using the same account, while a misconfigured application begins sending thousands of unnecessary requests. The bank must contain the noisy client without unfairly blocking legitimate users or adding material latency to every balance request.

That creates the central design question: **how can twelve API Gateways enforce one fair customer quota while remaining fast and available?** A counter on each gateway is fast but multiplies the quota. A shared Redis counter coordinates the fleet but puts a network dependency on every request. The selected design gives each gateway a portion of quota to spend locally. When it runs low, it asynchronously requests another chunk from a regional shared pool. Later sections name this pattern **guaranteed local quota + shared burst capacity**.

Customer requests are decided locally at the gateway. Policy distribution and shared-quota allocation happen outside that normal path. Later sections separate these responsibilities into the data plane and control plane. Banking services still enforce concurrency and downstream safety because a request can be within customer quota and still overload a dependency. Exact vendors, SLOs, grant durations, regional recovery objectives, and named owners remain implementation decisions rather than claims established by the drill.

## Contents

- [Problem & Requirements](#problem--requirements)
- [Rate-Limiting Fundamentals](#rate-limiting-fundamentals)
- [Final Architecture](#final-architecture)
- [End-to-End Flow](#end-to-end-flow)
- [Component Responsibilities](#component-responsibilities)
- [Key Architecture Decisions](#key-architecture-decisions)
- [Algorithms](#algorithms)
- [Data & Consistency](#data--consistency)
- [Scaling](#scaling)
- [Reliability & Failure Modes](#reliability--failure-modes)
- [Security](#security)
- [Observability](#observability)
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

Protect `GET /accounts/{id}/balance` against runaway clients, bots, abuse, and unfair consumption without blocking legitimate corporate users. The service can handle aggregate traffic in the initial exercise; fairness and abuse protection motivate the limiter.

| Requirement | Decision and consequence |
|---|---|
| Baseline | 8,000 RPS normal; 20,000 RPS peak; 12 gateways; 30 Balance Service instances<br>**Consequence:** Enforce before downstream work and coordinate quota across gateways. |
| Primary identity | Authenticated employee/user; example 120 requests/min total<br>**Consequence:** One user cannot multiply quota by changing gateway or IP. |
| Layered protection | IP as coarse abuse signal; account as broader ceiling; tenant/API key and endpoint policies<br>**Consequence:** A global 20,000 RPS ceiling alone allows one customer to monopolize traffic. |
| Legitimate sharing | Hundreds of employees can share an account; thousands can share a NAT/proxy IP<br>**Consequence:** Neither account nor public IP is a reliable individual identity. |
| Client response | Allow or reject; HTTP 429 on quota exhaustion<br>**Consequence:** Supply Retry-After where meaningful; clients add jitter and progressive backoff. |
| Latency mutation | Gateway overhead below 5 ms p95 while Redis reaches 25 ms p95<br>**Consequence:** Decide locally and replenish quota asynchronously before exhaustion. |

The distributed problem appears immediately. If each of twelve gateways independently enforces the full `120 requests/minute` user quota, the fleet can admit `12 × 120 = 1,440 requests/minute`. Each gateway is locally correct, but all twelve together enforce the wrong limit. The system must coordinate one customer budget without making every request wait for shared state.

**Scope boundary.** Exact production quotas, SLOs, lease durations, clock tolerance, emergency budgets, Redis topology, durability policy, and regional recovery targets were not finalized. The later 10-gateway and 100,000 RPS scenarios change assumptions deliberately; they are not baseline forecasts. Authentication and payment correctness remain separate controls.

## Rate-Limiting Fundamentals

Rate limiting controls **how much traffic a subject may send during a period**. A rule such as `120 balance requests per user per minute` protects fairness and abuse boundaries. Throttling is the enforcement response: delay, shape, or reject traffic once a limit is reached. In this design, the gateway normally rejects excess synchronous API traffic with **HTTP 429 Too Many Requests** rather than building an unbounded queue.

Rate limiting is also different from concurrency limiting. A rate limit might allow 1,000 requests per second, but if each request takes ten seconds, the service can accumulate roughly 10,000 in-flight requests. A concurrency limit caps the work active at one moment. The gateway manages customer traffic over time; services use concurrency limits, backpressure, load shedding, and circuit breakers to protect downstream capacity.

### Fairness and capacity are separate controls

A global `Balance API = 20,000 RPS` ceiling protects aggregate capacity but does not create fairness. One customer could consume 18,000 RPS and leave little for everyone else while remaining under the global limit. The design therefore layers limits:

- **Authenticated user or employee** is the primary identity for normal banking traffic.
- **Tenant or API key** protects contractual entitlement and isolates customers or partners.
- **Account** supplies a broader safety ceiling, but is not the primary identity when many employees legitimately share one account.
- **Endpoint** distinguishes operations with different cost and risk, such as balance, login, payment, and OTP.
- **IP address** is a coarse abuse signal, especially before authentication. It is not a reliable person or machine identity.

A corporate NAT or proxy can make thousands of legitimate users appear under one public IP. A strict per-IP quota would punish the entire office. Likewise, a shared corporate account may have hundreds of authorized employees. The practical rule is to enforce trusted authenticated identity first, then add account, tenant, endpoint, IP, and global ceilings for the risks each dimension can actually represent.

## Final Architecture

The design has two flows. The first serves customer requests entirely at the gateway. The second replenishes local quota in the background. Keeping them separate is the central latency decision.

### Normal request path

![Request path from client identity through local rate-limit enforcement to downstream services](assets/request-path.svg)

[Open the scalable diagram](assets/request-path.svg)

The load balancer routes traffic to a healthy gateway. The gateway identifies the subject, reads cached policy, and consumes locally available quota. **The normal request does not wait for Redis.** If quota exists, the request reaches the Banking Service. If quota is exhausted, the gateway returns HTTP 429.

### Quota replenishment path

![Asynchronous quota replenishment and control-plane policy distribution](assets/quota-control-plane.svg)

[Open the scalable diagram](assets/quota-control-plane.svg)

Gateways keep enough quota locally for normal traffic. When one starts running low, it asks the regional allocator for another chunk from the shared pool. The allocator reserves that quota atomically in Redis and returns it as a time-limited **quota grant**, also called a lease. The gateway installs the grant and continues making local decisions.

Redis coordinates shared quota. The gateway enforces requests. The load balancer routes traffic. Redis does not route requests.

## End-to-End Flow

### Normal request flow

1. **Receive the request.** The load balancer sends it to a healthy gateway.
2. **Identify the subject.** The gateway authenticates the caller and derives the trusted user, tenant/API key, account, endpoint, and relevant IP signal.
3. **Load policy locally.** The gateway uses its cached, versioned rate-limit policy.
4. **Check local quota.** It verifies that its current grant is valid and that local quota remains.
5. **Allow or reject.** Available quota is consumed atomically and the request is forwarded. Exhausted quota returns **HTTP 429 Too Many Requests**.
6. **Protect the service.** The Banking Service applies concurrency limits, backpressure, load shedding, or circuit breakers where needed.

Rate limiting happens before expensive downstream work where possible. Service protection is still required because internal traffic may bypass the gateway, requests can remain within quota while a dependency is overloaded, and long-running requests can create high concurrency even at acceptable RPS.

### HTTP 429 and retry behavior

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 5
```

A 429 means the client exhausted an applicable quota. `Retry-After` may indicate when capacity should become available, but clients should add random jitter and progressively back off. If every client retries exactly five seconds later, the system receives another synchronized burst.

**Quota exhaustion and limiter failure are different.** Known quota exhaustion produces 429. If Redis or the allocator is unavailable, the gateway first uses its still-valid local quota; after that it follows the endpoint-specific failure policy described later.

### Quota replenishment flow

1. **Detect low local quota.** The exercise proposes refilling when roughly **20–30% remains**, rather than waiting for zero.
2. **Request asynchronously.** The gateway asks the regional quota allocator for another chunk while customer requests continue locally.
3. **Reserve shared capacity.** The allocator atomically checks and subtracts capacity from the Redis-backed shared pool.
4. **Return a grant.** The response states how much quota the gateway may use and when that ownership expires.
5. **Install locally.** The gateway adds the valid chunk to local quota and continues making real-time allow/reject decisions.

Refilling early keeps allocator latency away from customer requests. Waiting until zero would make the next request depend on Redis and allocator response time.

### Why Redis-per-request was not the final design

The first distributed design was `Gateway → Redis counter → Banking Service`. It was attractive because all gateways updated one shared counter and therefore enforced one real quota. It was rejected as the final request path because every request inherited Redis latency and availability.

At 20,000 RPS, Redis would receive at least 20,000 operations per second, and potentially more when user, account, tenant, endpoint, and global rules are checked. The decisive mutation raised Redis latency from about **1 ms to 25 ms p95**, while gateway overhead had to remain below **5 ms p95**. Redis therefore moved from the synchronous request path to asynchronous quota allocation.

### Control plane and data plane

The **data plane** is the gateway's real-time work: receive policy, keep valid local quota, consume a token, allow or reject, and return 429. The **control plane** defines and versions policy, distributes it, allocates regional budgets, issues or renews grants, governs rollout and rollback, and records audit history.

Redis stores shared quota and allocation state for allocator/control-plane logic. It is not a load balancer, request router, or Banking Service.

## Component Responsibilities

| Component | Responsibility / boundary |
|---|---|
| Edge / load balancer | Coarse abuse checks and routing to healthy gateways<br>**Boundary:** Entry-tier failure can block otherwise healthy services. |
| Gateway data plane | Authenticate, apply cached policy, consume local quota, allow/reject, return 429<br>**Boundary:** Lost local state requires conservative recovery; independent full quotas over-admit. |
| Control plane | Define quotas, publish/version policies, allocate regional budgets, issue/renew/revoke leases, audit and govern rollout<br>**Boundary:** Cached policy can continue, but freshness and grant validity are separate concerns. |
| Regional allocator / Redis | Reserve shared capacity atomically and hold shared quota and allocation state<br>**Boundary:** Slowness impairs replenishment; state loss can invalidate accounting. Redis does not route requests. |
| Banking services | Enforce in-flight limits, load shedding, backpressure and circuit breakers<br>**Boundary:** A customer within quota can still overload a slow dependency. |
| Telemetry / asynchronous AI | Detect anomalies and recommend governed policy changes<br>**Boundary:** Analysis can lag or stop without blocking requests. |

Policy distribution and lease issuance/renewal belong to the **control plane** in this drill. Receiving policies and consuming granted tokens belong to the **data plane**.

## Key Architecture Decisions

| Decision / disposition | Rationale and trade-off |
|---|---|
| **Accepted:** authenticated user first, layered limits | Preserves fairness across shared corporate networks/accounts<br>**Trade-off:** IP remains useful for abuse, but a strict shared-IP quota can block healthy users. |
| **Accepted:** gateway enforcement plus service protection | Rejects early while protecting bypass/internal paths<br>**Trade-off:** Clients cannot be trusted to enforce their own quotas. |
| **Rejected:** full policy independently on each gateway | Multiplies the customer quota across the fleet; ten burst-100/refill-20 buckets permit burst 1,000 and 200 RPS<br>**Alternative:** Allocate portions of the policy or coordinate shared state. |
| **Baseline, then refined:** shared Redis per request | One logical counter closes the fleet-wide accounting gap<br>**Trade-off:** Network latency, availability coupling, operations per request and hot keys motivate local grants. |
| **Rejected:** GET → decide → INCR; polling who asked first | Concurrent callers can spend the same final slot<br>**Alternative:** Atomic updates/reservations establish one allocation outcome. |
| **Accepted:** guaranteed local quota + shared burst | Keeps normal requests local and helps busy gateways borrow<br>**Trade-off:** Static slices strand capacity; shared capacity remains finite. |
| **Rejected:** Redis redirects to quiet gateways | Quota coordination is distinct from request routing<br>**Alternative:** Load balancer/gateway owns routing. |
| **Accepted:** time-limited grants, renewal and generation checks | Limits stranded ownership and prevents an old grant from becoming valid again<br>**Trade-off:** Heartbeat loss alone does not prove a gateway is dead. |
| **Rejected:** consistent hashing fixes one hot customer | One key still maps to one shard<br>**Alternative:** Split bounded allocations and reduce coordination with local consumption. |
| **Accepted:** regional quotas and cached policy | Supports low latency and regional independence<br>**Trade-off:** Fragmentation, stale policy and explicit consistency choices remain. |
| **Rejected:** critical always means fail closed; AI decides requests | Endpoint risk differs; model calls add latency and nondeterminism<br>**Alternative:** Govern fallback per endpoint and keep AI advisory. |

## Algorithms

| Algorithm | Use and trade-off |
|---|---|
| Fixed Window Counter | Count requests in a named interval, such as 10:51–10:52<br>**Best fit:** Simple, inexpensive policies where boundary bursts are acceptable. |
| Sliding Window Log | Store each request timestamp and count only entries inside the rolling interval<br>**Best fit:** Precise, lower-volume policies where memory and cleanup cost are acceptable. |
| Sliding Window Counter | Weight aggregate counts from the current and previous intervals<br>**Best fit:** High-volume policies needing smoother boundaries without per-request timestamp storage. |
| Token Bucket | Spend accumulated tokens; refill them at a fixed rate<br>**Best fit:** Interactive APIs that should allow controlled short bursts. Selected for the mobile-balance example. |
| Leaky Bucket | Queue arrivals and release them at a controlled output rate<br>**Best fit:** Downstreams that need smooth traffic and can tolerate bounded queuing. Selected for the legacy-fraud example. |

### Fixed window counter

- **What it does:** Stores one counter for a named interval. For `120 requests/minute`, values through 120 are admitted and later requests are rejected; TTL removes obsolete state.
- **Best use:** Simple, inexpensive policies where exact rolling behavior is unnecessary.
- **Main drawback:** The boundary burst. A client can send 120 requests at `10:51:59` and another 120 at `10:52:01`, producing 240 requests in about two seconds.

### Sliding window log and counter

**Sliding window log**

- **What it does:** Stores every request timestamp and counts only entries inside the rolling interval.
- **Best use:** Precise, lower-volume policies.
- **Main drawback:** At 20,000 RPS, timestamp storage and cleanup become expensive.

**Sliding window counter**

- **What it does:** Estimates rolling use from aggregate buckets. Halfway through a minute, `100 previous × 0.5 + 40 current = 90`.
- **Best use:** High-volume policies needing smoother boundaries without per-request timestamps.
- **Main drawback:** The result is approximate. Log versus counter means individual timestamps versus aggregate totals, not milliseconds versus seconds.

### Token bucket

- **What it does:** Spends tokens and refills them over time. A bucket with **10 tokens** and a **2-token/second refill** permits ten immediate requests, then sustains roughly two per second.
- **Best use:** Interactive APIs where short legitimate bursts are normal. This was selected for the mobile-balance example.
- **Main drawback:** Distributed buckets still need coordinated allocation; giving every gateway a full bucket multiplies the policy.

**Bucket capacity = allowed burst. Refill rate = sustained rate.**

### Leaky bucket

- **What it does:** Holds arrivals in a bounded queue and drains them at a fixed rate. Ten arrivals with a two-per-second drain reach the downstream two at a time.
- **Best use:** Downstreams such as the legacy fraud service that require smooth traffic.
- **Main drawback:** Queueing adds latency and must be bounded; overflow needs a clear rejection/drop contract.

Token bucket permits a controlled burst. Leaky bucket reshapes a burst into steady output.

## Data & Consistency

### Why independent gateway counters fail

In the earlier `12 × 120 = 1,440 requests/minute` example, local counters are individually correct but collectively enforce the wrong policy.

A shared Redis key such as `rate:user123:balance:2026-09-13T10:51` identifies the subject, endpoint, and window. Every gateway updates the same logical state. The key's value records usage; the TTL removes obsolete window state.

### Atomic enforcement

Concurrency alone does not prevent races. Suppose two gateways read `119`, both decide the request fits under a limit of 120, and then both increment. The system admits two requests into one remaining slot. The check and state change must be atomic.

In the fixed-window baseline, Redis `INCR` serializes the updates: Gateway A receives 120 and allows; Gateway B receives 121 and rejects. This version counts attempts, including denied ones. Counting only admitted work requires one atomic check-and-consume operation, often implemented with a server-side script or equivalent transaction.

**Production clarification:** counter creation and expiry must be safe together; separate increment and expiry steps can leave immortal keys after a failure. Window identity determines the reset boundary; TTL cleans up obsolete state. Keep previous buckets long enough for sliding-window overlap. Token refill and consumption also need atomicity wherever concurrent workers share state.

### Guaranteed local quota and shared burst capacity

For **10,000 requests/min across ten gateways**, allocate **800 locally to each gateway = 8,000**, leaving **2,000 in a shared pool**. These are two parts of the same 10,000-request budget, not additive entitlements. Normal traffic consumes local quota without a Redis call.

When a busy gateway approaches its low-water mark, it asynchronously requests a chunk from the shared pool. If only 500 tokens remain and two gateways each ask for 400, the allocator must atomically reserve the capacity. One can receive 400, leaving at most 100 for the other. Merely polling “who asked first” cannot prevent both gateways from spending the same capacity.

### Time-bounded grants and partitions

A gateway granted 500 requests may use 50 and then crash. Without expiry, the remaining 450 stay stranded forever. The allocator therefore issues a time-bounded grant, and the gateway renews it while healthy.

A missing heartbeat creates suspicion, not proof of death. During a network partition, the gateway may still be alive and serving customers while the allocator can no longer hear it. If the allocator immediately reassigns the same quota, both gateways can spend it. A short expiry limits how long ownership lasts. **Fencing prevents an old or isolated gateway from continuing to spend quota after ownership has moved.** The gateway must stop using an expired grant even when it cannot reach the allocator.

**Production clarification:** expiry does not reveal how many tokens were spent. Reclaim only provably unused capacity, or conservatively wait for the accounting window to end. Gateways must stop using expired grants; a fencing number alone cannot stop an isolated local decision unless validity is enforced. Clock safety, grant retry deduplication, restart recovery, and failover accounting must be specified before promising exact enforcement. Cached policy does not extend an expired lease.

**Multi-region.** Split a global **100,000/min** into Canada **30,000**, US **50,000**, and Europe **20,000**, enforced with regional counters. This avoids a cross-region request-path call. Canada can reject at 30,000 while Europe uses only 5,000; periodic rebalancing or governed overflow reduces fragmentation at added coordination cost.

Strict, non-overlapping regional allocations can preserve a global cap if accounting and transfers are safe. Approximation or over-admission enters through relaxed coordination, fallback, or unsafe reallocation; it is not inherent to partitioning a budget. The drill tolerates slight cross-region over-admission for **balance inquiry**, while **OTP at 20/min** needs tighter coordination or conservative allocations. Exactness, low latency, availability, and regional independence cannot all be maximized during partitions.

## Scaling

The main scaling problem is not only total Redis throughput. Distribution can be uneven: some gateways receive much more of one customer's traffic than others, and some customers concentrate a large fraction of all quota checks on one key.

Suppose a customer receives **12,000 RPS across twelve gateways** and each gateway gets a static 1,000 RPS allocation. Gateway A may receive 3,000 RPS while Gateway B receives only 200. Gateway A rejects after 1,000 even though Gateway B still has 800 unused. One gateway has run out while another has unused quota; this is **quota fragmentation**.

| Pressure | Response and trade-off |
|---|---|
| 20,000 RPS with multiple policy dimensions | Per-request shared checks may exceed 20,000 Redis operations/sec. Consume local chunks and measure coordination cost. |
| One customer causes 40% of checks | Ordinary sharding and consistent hashing retain a single-key hotspot. Use local allocations, bounded subkeys, and hierarchical accounting. |
| Uneven traffic | Static 1,000/gateway rejects a gateway receiving 3,000 while another receiving 200 leaves 800 idle. Shared overflow helps until depleted; rebalancing is still needed. |
| Chunk size | Larger grants reduce Redis calls but increase stranded capacity and recovery exposure; smaller grants increase coordination. |
| Fleet growth | Reallocate the existing budget; new gateways must not mint a new full customer quota. |
| Slow fraud service | Cap in-flight work at the example's 2,000; release slots on completion, failure, or timeout. An RPS limit alone does not bound active work. |

Shared burst borrowing recovers some stranded quota without returning Redis to every request. Larger chunks reduce Redis calls but strand more quota when a gateway crashes; smaller chunks reduce stranded quota but increase coordination traffic. Adding a gateway must redistribute the existing customer budget—it must not mint another full quota.

A **hot key** is different. If one customer generates 40% of all checks, ordinary sharding still maps that one key to one Redis shard. Consistent hashing reduces key movement when cluster membership changes; it does not split one hot key. Gateway-local grants and bounded hierarchical sub-allocations spread consumption while the shared allocator coordinates less frequently.

## Reliability & Failure Modes

![Failure response when the allocator, Redis, policy control plane, or local grant becomes unavailable](assets/failure-flow.svg)

[Open the scalable failure-flow diagram](assets/failure-flow.svg)

Failure policy follows the consequence of admitting too much traffic versus denying legitimate traffic. **Fail open** allows the request when the limiter cannot establish a decision. **Fail closed** rejects it. **Bounded emergency capacity** admits only a small, predefined local allowance while shared enforcement is unavailable. “Critical” does not automatically mean fail closed; the endpoint's abuse, financial, availability, and downstream risks determine the choice.

### Redis or quota allocator outage

The gateway first continues consuming its valid local grant. Replenishment attempts use a short timeout and stay outside the request path. If the allocator recovers before local capacity is exhausted, the gateway installs the new grant and continues normally. If capacity runs out, the endpoint fallback applies: balance inquiry can fail open within downstream safety controls; payment initiation uses bounded emergency capacity if that mechanism was designed, otherwise fails closed; login and OTP fail closed without trustworthy enforcement.

### Control-plane outage

Gateways continue with the last-known-good cached policy, so a ten-minute management outage does not stop normal traffic. They track policy version and age, alert on staleness, and apply stricter maximum-age rules to high-risk policies. Cached policy does not renew or extend quota ownership: an expired grant remains expired.

### Gateway crash, expiry, and network partition

When a gateway crashes, some granted quota may remain unused. The allocator waits for the grant's safe expiry before making capacity available under the recovery contract. During a partition, the absence of heartbeats cannot distinguish a dead gateway from an isolated gateway that is still serving requests. Immediate reassignment can double-spend quota, so ownership transfer must respect expiry, fencing/version rules, and conservative recovery.

### Regional failure and state loss

Regional budgets allow another region to continue independently, but they can strand capacity and create temporary global approximation. Balance inquiry accepts limited over-admission in exchange for availability. OTP needs conservative regional allocation or tighter coordination. If Redis state is lost, OTP must not reset its counter to zero and give an attacker a fresh allowance; use trustworthy recent state, a restrictive fallback, or fail closed.

### Bad policy and retry storms

A policy such as `OTP = 0/min` can block every customer even when all infrastructure is healthy. Validate ranges and references, require approval for sensitive changes, version every policy, canary it, monitor customer outcomes, and restore the last-known-good version when checks fail.

Synchronized retries can turn a controlled rejection into another spike. Return `Retry-After` where meaningful, but require client jitter and progressive backoff so thousands of clients do not retry at the same instant.

Known quota exhaustion and inability to establish safe enforcement are different conditions. The drill chose 429 for exhaustion; dependency-failure response codes and retry contracts remain implementation decisions.

## Security

Use authenticated user identity as the primary corporate-banking subject, account limits as broader ceilings, and IP as a coarse abuse layer. Combine tenant/API-key and endpoint policies where relevant; avoid treating a shared NAT address as a machine identity or one composite key as a substitute for independent safety ceilings.

Login and OTP quotas are abuse controls, so state loss and cross-region duplication require conservative handling. Guard policy changes with validation, approval for high-risk changes, versioning, canaries, auditability, and local sanity checks. A suspicious drop from 20/min to zero should trigger explicit review/authorization rather than blind global enforcement. Rate limiting does not replace authentication, authorization, or payment idempotency.

These controls solve different problems. Authentication establishes who is calling; authorization decides what that identity may do; rate limiting bounds how often it may try; tenant and global ceilings protect fairness and shared capacity; concurrency limits and load shedding protect saturated services. Observability connects them by showing whether a rise in 429s represents abuse, a bad policy, exhausted shared capacity, or legitimate customer demand.

## Observability

| Signals | What they reveal |
|---|---|
| Gateway p95/p99 overhead, request rate, errors | Whether local admission meets the latency budget. |
| Allows, 429 rate, quota exhaustion by endpoint/tenant | Abuse versus unintended customer denial; avoid uncontrolled identity-label cardinality. |
| Local grant utilization, shared-pool depletion, refill latency/failures | Fragmentation, starvation, and late replenishment. |
| Redis latency, shard load, hot keys, state recovery | Shared coordination saturation or loss of trustworthy accounting. |
| Policy version/age, stale-policy alerts, lease expiry/renewal failures | Configuration divergence and invalid ownership. |
| Downstream concurrency, saturation, OTP/payment success, customer impact | Whether quotas actually protect services without unacceptable denial. |

Agree SLI/SLO definitions, alert thresholds, and rollback triggers before launch. None of the exercise values is evidence that a production system passed these checks.

Diagnostic combinations matter more than isolated metrics:

- **High 429 rate + healthy gateway and downstreams** can mean the policy is too strict or legitimate demand changed.
- **High Redis latency + healthy gateway request latency** shows that local enforcement is successfully isolating the request path.
- **Shared pool depletion** points to an entitlement, demand, allocation, or platform-capacity problem—not merely a Redis problem.

## Constraint Mutations

| Changed constraint | Response and correction |
|---|---|
| Redis rises from 1 ms to 25 ms p95; gateway must stay below 5 ms p95 | Make request decisions locally; replenish chunks asynchronously at a low-water mark; bound timeout and fallback<br>**Correction:** Redis rebalancing may relieve a shard but does not remove synchronous dependency latency. Waiting until zero is too late. |
| Tenant A legitimately produces 60% of 100,000 RPS | Reserve up to 60,000 RPS for A, protect capacity for others, enforce a tenant ceiling, and govern optional overflow<br>**Correction:** Simply allocating more tokens can still starve other tenants. |
| Tenant A has 60,000 RPS entitlement; the payment service supports only 40,000 total | The downstream safety ceiling wins; add concurrency limits, load shedding and backpressure<br>**Correction:** Contractual quota is not a promise to admit unsafe work. Capacity and entitlement must be reconciled operationally. |

The priority is **downstream safety ceiling → tenant quota → individual-user quota**: admission must satisfy applicable constraints. Reserved quota provides isolation only within provisioned safe capacity.

## Adversarial Architecture Review

| Challenge | Outcome retained |
|---|---|
| Why not give every gateway the full quota? | Twelve gateways would multiply 120/min into 1,440/min. Allocate portions of one shared budget. |
| Why not check Redis on every request? | It enforces one counter but makes gateway latency and availability depend on Redis. Local quota keeps Redis out of the normal path. |
| What if two gateways see 119/120? | One atomic check-and-update admits only one final request. |
| What if two gateways request the same shared 500? | Atomic reservation prevents both from receiving the same quota. |
| What if a gateway crashes while holding quota? | Its grant expires; unused capacity is reclaimed only under the safe ownership-transfer contract. |
| Does a missing heartbeat prove the gateway is dead? | No. It may be partitioned and still serving. Expiry and fencing prevent stale spending. |
| Does consistent hashing fix one hot customer? | No. It distributes many keys but still places one key on one shard. Local grants reduce repeated coordination. |
| What if the OTP counter disappears? | Do not reset abuse history into a fresh allowance. Use trustworthy state, restrictive fallback, or fail closed. |
| What if policy accidentally changes OTP to zero? | Validation, approval, canary, monitoring and rollback constrain the blast radius. |
| Why not let AI decide each request? | Synchronous AI adds latency, nondeterminism, cost, availability coupling and governance risk. |

## AI Intersection

**Selected:** gateway telemetry/events feed asynchronous analysis of bots, unusual tenant behavior, IP rotation, credential stuffing, and traffic-shape changes. AI emits a risk signal or recommendation; deterministic control-plane rules govern any policy update. Token buckets, counters, quotas, and concurrency limits continue to decide requests.

![Asynchronous AI recommendations pass deterministic safeguards before policy rollout](assets/ai-policy-flow.svg)

[Open the scalable AI and policy flow](assets/ai-policy-flow.svg)

For a proposed **20,000 → 500 RPS** cut, validate contracted entitlement, historical usage, seasonal peaks, incident context, minimum quota floors, and maximum percentage change. Require human or policy-engine approval for large reductions, canary the change, and automatically roll back if 429s, errors, or customer-impact signals spike. Model confidence is insufficient authorization. Synchronous AI adds latency, cost, nondeterminism, and a new availability dependency.

## TPM Delivery

Organize by cross-team outcomes rather than naming teams alone.

| Outcome-based workstream | Evidence and accountable function |
|---|---|
| Enforcement & Gateway Integration | Subjects, algorithms, endpoint fallback, 429 behavior and service protection<br>**Accountable function:** Gateway with Security and service teams. |
| Distributed Quota & Platform Reliability | Atomic reservations, leases, local grants, shared burst, hot-key mitigation, regional strategy and failover<br>**Accountable function:** Redis/Platform with Gateway and SRE. |
| Service Protection | Concurrency limits, backpressure, load shedding, circuit breakers and coverage for bypass traffic<br>**Accountable function:** Banking-service owners with SRE. |
| Policy & Security | Policy lifecycle, validation, sensitive-change approval, versioning, audit and rollback<br>**Accountable function:** Control-plane with Security. |
| QA, Performance & Resilience | Bursts, uneven distribution, Redis latency/outage, gateway crash, partitions, state loss and regional scenarios<br>**Accountable function:** QA/Performance with Gateway, Platform and service owners. |
| SRE & Operational Readiness | Dashboards, alerts, runbooks, capacity, operational handover and rollout monitoring<br>**Accountable function:** SRE with all service owners. |

Workstreams describe outcomes rather than team names. Dates, staffing, named individuals and numerical acceptance thresholds were not assigned in the drill.

## Program Risks

| Risk consolidated from the drill | Mitigation / accountable function |
|---|---|
| Gateway/allocator contracts disagree on ownership | Gateway + Platform verify reservation, retry, expiry, and recovery together. |
| Redis latency violates gateway budget | Platform + SRE measure peak/skewed traffic and prove local replenishment behavior. |
| Tenant entitlement exceeds downstream capacity | Service + capacity/business owners reconcile provisioning, isolation, and safe admission. |
| Bad policy or AI recommendation blocks customers | Control-plane + Security enforce guardrails, canaries, audit, and rollback. |
| Failover restores availability but loses quota history | Platform + Security verify conservative login/OTP recovery. |
| One hot customer overloads a Redis shard | Platform reduces coordination with local grants and tests bounded sub-allocation strategies. |
| Regional quota remains stranded during demand shifts | Platform monitors utilization and uses safe rebalancing or a governed overflow pool. |
| Rollout produces excessive 429s | Gateway + SRE use shadow results, canaries, customer-impact signals and immediate rollback criteria. |
| Launch gates omit real customer impact | TPM + SRE + service owners validate success metrics and rollback before expansion. |

This consolidates architectural risks into delivery responsibilities; it is not a formally staffed risk register.

## TPM Constraint Mutations

No separate schedule-slip, staffing, or deadline mutation was completed for Topic 3. The completed delivery exercise defined workstreams and readiness gates; the Redis latency, tenant isolation, and downstream capacity mutations above supply the resilience and capacity evidence those workstreams must produce.

## Production Readiness

These are **release requirements, not completed implementation tests or signoffs**. Evidence and accountable owners must be assigned before Go/No-Go.

| Gate | Evidence required before Go |
|---|---|
| Development / unit validation | Algorithm and token arithmetic; identity selection; atomic counter/reservation; TTL and grant expiry; local exhaustion and refill thresholds. |
| E2E integration | Gateway, allocator, Redis, control plane and service dependencies work together; 429, Retry-After, cached policy and asynchronous refill are verified. |
| Performance / resilience | Representative peak and concurrent traffic, bursts, uneven gateway distribution, hot keys, Redis slow/unavailable, gateway crash, partitions, expired grants, state loss and regional degradation. |
| Implementation readiness | Configuration, ownership, runbooks, feature flags, policy versions and executable rollback steps. |
| Security / InfoSec | Abuse scenarios, login/OTP state recovery, tenant isolation, sensitive-policy approval, audit controls and explicit approval. |
| Operational readiness | Support model, incident procedures, alert thresholds, dashboards and capacity assumptions. |
| SRE / observability handover | SLIs/SLOs, 429s, Redis latency, quota exhaustion, hot keys, stale policy and lease failures. |
| Final Go / No-Go | Gate evidence, accepted residual risk, named decision owner, customer-impact criteria and rollback readiness. |

Exact thresholds for latency, errors, over-admission, policy staleness, shared-pool depletion and rollback timing remain to be defined. The exercise values are scenarios, not production acceptance criteria.

## Rollout & Rollback

Use **observe/shadow → small canary → partial traffic or selected tenants → progressive expansion → full enforcement**. Shadow mode records decisions without blocking customers; it must not duplicate downstream operations. Compare observed would-block traffic against expected customer behavior before enforcement begins.

| Trigger | Action and recovery check |
|---|---|
| Invalid policy or failed validation | Block deployment<br>**Recovery check:** Correct and validate a new version before retrying. |
| Canary 429s or customer failures rise unexpectedly | Freeze expansion and compare baseline with canary<br>**Recovery check:** Resume only after policy, identity dimensions and capacity assumptions are verified. |
| Gateway latency, Redis refill failures or pool depletion breach agreed limits | Reduce exposure or restore last-known-good policy/grants<br>**Recovery check:** Confirm local decision latency and safe allocator capacity before expanding again. |
| Login, OTP or payment abuse controls weaken | Stop affected exposure and invoke security incident controls<br>**Recovery check:** Restore trustworthy state and conservative enforcement before resuming. |
| Rollout is healthy | Increase exposure gradually while monitoring customer and downstream outcomes<br>**Recovery check:** Preserve a usable last-known-good version throughout expansion. |

**Production clarification.** Rolling back policy does not reconstruct lost quota history or make an expired grant valid. State recovery, policy rollback and traffic exposure are separate operations with separate safety checks.

## Concepts Learned

| Concept | Working meaning / correction |
|---|---|
| Rate limit / quota | Traffic per time interval / entitlement to consume. |
| Concurrency limit | Simultaneous active work; release on every terminal path. |
| Backpressure / load shedding | Ask upstream to slow / reject work to preserve health. |
| Circuit breaker / retry | Stop calls to an unhealthy dependency / attempt work again under bounded policy. |
| Token / leaky bucket | Permit controlled bursts / smooth output through bounded queuing. |
| Sliding log / counter | Individual timestamps / approximate aggregate buckets. |
| Atomicity | One indivisible state transition; “concurrency” alone does not close a race. |
| TTL / lease | State retention / time-bounded ownership; neither proves unused quota. |
| Fragmentation / hot key | Unused capacity trapped elsewhere / concentrated demand on one owner. |
| Control / data plane | Define and distribute rules/grants / enforce them on requests. |
| Fail open / fail closed | Allow on limiter uncertainty / reject on limiter uncertainty. |

## Mental Models

- A quota needs an identity, a scope, and a time model.
- Local full quotas multiply; local allocated quotas divide a shared budget.
- Bucket capacity controls bursts; refill rate controls sustained traffic.
- Redis allocates capacity; the gateway routes requests.
- Borrow early, before local capacity is empty.
- Missing heartbeats do not prove a gateway has stopped spending.
- Cached policy can survive an outage; expired ownership cannot.
- Sharding many keys does not fix one hot key.
- Being within entitlement does not override downstream safety.
- AI recommends; deterministic controls govern and enforce.
- Delivery readiness requires cross-team evidence and controlled customer exposure.

---

**Chapter provenance:** Completed Topic 3 Rate Limiter drill, including accepted/rejected choices, architecture evolution, constraint mutations, AI intersection, and TPM delivery/readiness. Production clarifications and unresolved implementation contracts are labeled explicitly. Previous: [Topic 2 — URL Shortener](../02-url-shortener/README.md). Next: [Topic 4 — API Gateway & Global Load Balancing](../04-api-gateway-global-load-balancing/README.md).
