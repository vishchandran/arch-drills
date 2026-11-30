# Topic 3 — Rate Limiter

[Back to Architecture Drills](../README.md)

**Status:** Complete

A bank's Balance API handles **8,000 RPS normally** and **20,000 RPS at peak** through twelve API Gateways and 30 service instances. All twelve gateways must enforce one customer quota. Giving each gateway a full counter multiplies that quota; checking one Redis counter on every request solves coordination but violates the latency goal.

The final design keeps live decisions at the gateway and uses Redis only to coordinate asynchronous shared-quota allocation:

- **Normal request:** Client → Gateway → local quota check → allow or 429 → Banking Service.
- **Quota refill:** Gateway low on quota → Regional Allocator → Redis shared pool → new grant → Gateway.

The Banking Service still protects downstream capacity. Exact vendors, SLOs, grant durations, regional recovery objectives, and named owners remain implementation decisions rather than claims established by the drill.

## Contents

- [Problem & Requirements](#problem--requirements)
- [Rate-Limiting Fundamentals](#rate-limiting-fundamentals)
- [Final Architecture](#final-architecture)
- [End-to-End Flow](#end-to-end-flow)
- [Component Responsibilities](#component-responsibilities)
- [Algorithms](#algorithms)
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

Rate limiting and concurrency limiting solve different problems:

```text
1,000 RPS × 10-second request duration ≈ 10,000 active requests
```

A **rate limit** controls traffic over time and protects fairness. A **concurrency limit** controls work active now. Backpressure and load shedding protect downstream capacity when accepted work becomes unsafe.

### Fairness and capacity are separate controls

A global `Balance API = 20,000 RPS` ceiling protects aggregate capacity but does not create fairness. One customer could consume 18,000 RPS and leave little for everyone else while remaining under the global limit. The design therefore layers limits:

- **Authenticated user or employee** is the primary identity for normal banking traffic.
- **Tenant or API key** protects contractual entitlement and isolates customers or partners.
- **Account** supplies a broader safety ceiling, but is not the primary identity when many employees legitimately share one account.
- **Endpoint** distinguishes operations with different cost and risk, such as balance, login, payment, and OTP.
- **IP address** is a coarse abuse signal, especially before authentication. It is not a reliable person or machine identity.

A shared corporate NAT or proxy can make thousands of legitimate users appear under one public IP. A strict per-IP quota would punish the entire office. Likewise, a shared corporate account may have hundreds of authorized employees. The practical rule is to enforce trusted authenticated identity first, then add account, tenant, endpoint, IP, and global ceilings for the risks each dimension can actually represent.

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
2. **Identify the caller.** The gateway authenticates the request and derives the trusted user or employee identity.
3. **Determine the applicable limits.** It selects the user, tenant/API key, account, endpoint, IP-abuse, and global or downstream-safety rules that apply.
4. **Load policy locally.** The gateway uses its cached, versioned policy. It does not fetch policy during the request.
5. **Check local quota.** It verifies that its current grant is valid and that locally available quota remains.
6. **Allow or reject.** If quota exists, the gateway atomically consumes one unit and forwards the request. If quota is exhausted, it returns **HTTP 429 Too Many Requests**.
7. **Protect the service.** The Banking Service still applies concurrency limits, backpressure, load shedding, or circuit breakers.

Rate limiting happens before expensive downstream work where possible. Service protection is still required because internal traffic may bypass the gateway, requests can remain within quota while a dependency is overloaded, and long-running requests can create high concurrency even at acceptable RPS.

### HTTP 429 and retry behavior

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 5
```

A 429 means the client exhausted an applicable quota. `Retry-After` may indicate when capacity should become available, but clients should add random jitter and progressively back off. If every client retries exactly five seconds later, the system receives another synchronized burst.

**Quota exhaustion and limiter failure are different.** Known quota exhaustion produces 429. If Redis or the allocator is unavailable, the gateway first uses its still-valid local quota; after that it follows the endpoint-specific failure policy described later.

### Quota replenishment flow

Suppose a gateway starts with **1,000 local tokens**. When only **200–300 remain**, it asks for more before customer traffic consumes the rest.

1. **Detect low local quota.** The gateway reaches the exercise's **20–30% low-water mark**.
2. **Request asynchronously.** The gateway asks the regional quota allocator for another chunk while customer requests continue locally.
3. **Reserve shared capacity.** The allocator atomically checks and subtracts capacity from the Redis-backed shared pool.
4. **Return a grant.** The response states how much quota the gateway may use and when it expires. This time-limited grant is also called a **lease**.
5. **Install locally.** The gateway adds the valid chunk to local quota and continues making real-time allow/reject decisions.

Customer requests continue locally while replenishment happens. Refilling early prevents allocator latency from becoming request latency. A grant, or **lease**, is simply a temporary amount of shared quota assigned to one gateway.

### Why keep part of the quota shared?

Consider a **12,000 RPS customer budget across twelve gateways**. A static split gives each gateway 1,000 RPS. If Gateway A receives 3,000 RPS while Gateway B receives 200 RPS, A rejects requests while B still has 800 RPS unused. One gateway has run out while another still has quota. This is **quota fragmentation**.

The selected design gives gateways some quota locally and keeps some in a shared pool. Busy gateways can request more. Large refill chunks create fewer Redis calls but strand more quota if a gateway fails. Small chunks strand less quota but require more coordination.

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

## Algorithms

| Algorithm | How it works, best use, and main drawback |
|---|---|
| Fixed Window | One counter per interval. Simple and cheap; permits bursts across a window boundary. |
| Sliding Window Log | Stores each request timestamp. Accurate rolling limit; expensive storage and cleanup. |
| Sliding Window Counter | Weights aggregate time buckets. Scalable approximation; not exact. |
| Token Bucket | Spends tokens that refill over time. Good for controlled interactive bursts; distributed allocation still needs coordination. Selected for the balance example. |
| Leaky Bucket | Queues and drains work at a fixed rate. Smooths traffic for the legacy fraud service; adds bounded queue latency. |

**Bucket capacity = allowed burst. Refill rate = sustained rate.**

## Data & Consistency

### Why independent gateway counters fail

In the earlier `12 × 120 = 1,440 requests/minute` example, local counters are individually correct but collectively enforce the wrong policy. The earlier per-request design could coordinate an atomic counter with a key such as `rate:user123:balance:2026-09-13T10:51`; the final request path does not update that key on every request.

### Atomic enforcement

Concurrency alone does not prevent races. Suppose two gateways read `119`, both decide the request fits under a limit of 120, and then both increment. The system admits two requests into one remaining slot. The check and state change must be atomic: **one indivisible state change**.

In the earlier fixed-window model, Redis `INCR` serializes the updates: Gateway A receives 120 and allows; Gateway B receives 121 and rejects. Counting only admitted work requires one atomic check-and-consume operation. Counter creation and expiry must also be one safe operation so a failure cannot leave an immortal key.

### Atomic shared allocation

If only 500 shared tokens remain and two gateways request them, both cannot receive the same capacity. The allocator must check and reserve the shared quota as one atomic operation.

### Time-bounded grants and partitions

A gateway receives 1,000 tokens, consumes 200, and then the network breaks. The allocator cannot know whether the gateway crashed or is isolated but still serving traffic. It must not immediately give the remaining 800 to another gateway.

The grant therefore has an expiry. The allocator waits until the first gateway's right to spend has safely ended before moving capacity. A newer generation number marks the new owner, and the old gateway must reject its expired generation if it reconnects. Preventing the old gateway from spending after a newer gateway takes over is called **fencing**.

**Production clarification:** expiry does not reveal how many tokens were spent. Reclaim only provably unused capacity, or conservatively wait for the accounting window to end. Gateways must stop using expired grants; a fencing number alone cannot stop an isolated local decision unless validity is enforced. Clock safety, grant retry deduplication, restart recovery, and failover accounting must be specified before promising exact enforcement. Cached policy does not extend an expired lease.

**Multi-region.** Split a global **100,000/min** into Canada **30,000**, US **50,000**, and Europe **20,000**, enforced with regional counters. This keeps decisions local and allows regions to operate independently. Canada can reject at 30,000 while Europe uses only 5,000, so unused quota can still be stranded.

During a partition, the global quota may be slightly inaccurate if the design relaxes coordination or uses fallback capacity. The drill tolerates limited approximation for **balance inquiry**. **OTP at 20/min** needs conservative regional allocations or tighter coordination.

## Scaling

The main scaling problem is not only total Redis throughput. Distribution can be uneven: some gateways receive much more of one customer's traffic than others, and some customers concentrate a large fraction of all quota checks on one key.

| Pressure | Response and trade-off |
|---|---|
| 20,000 RPS with multiple policy dimensions | Per-request shared checks may exceed 20,000 Redis operations/sec. Consume local chunks and measure coordination cost. |
| One customer causes 40% of checks | Ordinary sharding and consistent hashing retain a single-key hotspot. Use local allocations, bounded subkeys, and hierarchical accounting. |
| Fleet growth | Reallocate the existing budget; new gateways must not mint a new full customer quota. |
| Slow fraud service | Cap in-flight work at the example's 2,000; release slots on completion, failure, or timeout. An RPS limit alone does not bound active work. |

Adding a gateway must redistribute the existing customer budget—it must not mint another full quota.

A **hot key** is different. If one customer generates 40% of shared-quota traffic, consistent hashing still maps that key to one Redis shard. Adding shards does not split one key. Consistent hashing distributes many keys and reduces movement when nodes change; it does not solve one hot customer. Local grants and bounded sub-allocations reduce how often that customer needs Redis coordination.

**Mental model:** sharding distributes many customers; local allocation reduces repeated coordination for one hot customer.

## Reliability & Failure Modes

![Failure response when the allocator, Redis, policy control plane, or local grant becomes unavailable](assets/failure-flow.svg)

[Open the scalable failure-flow diagram](assets/failure-flow.svg)

### Redis or quota allocator outage

The failure sequence is:

1. **Valid local quota remains:** continue serving locally. Refill attempts use a short timeout and stay outside the customer request path.
2. **The allocator recovers before quota runs out:** reserve a new chunk and resume normal replenishment.
3. **Local quota also runs out:** apply the endpoint-specific fallback.

| Endpoint | Fallback and reason |
|---|---|
| Balance inquiry | May fail open or use a limited local allowance. Temporary over-admission can be safer than an unnecessary outage; downstream limits still apply. |
| Payment initiation | Use a small predefined emergency allowance only if explicitly designed and tested; otherwise fail closed. |
| Login | Fail closed because limiter state is part of brute-force protection. |
| OTP | Fail closed because abuse history must not reset into a fresh allowance. |

### Control-plane outage

Gateways continue with the last-known-good cached policy, so a ten-minute management outage does not stop normal traffic. They track policy version and age, alert on staleness, and apply stricter maximum-age rules to high-risk policies. Cached policy does not renew or extend a grant: an expired grant remains expired.

### Gateway crash, expiry, and network partition

When a gateway crashes, some granted quota may remain unused. The allocator waits for safe expiry before making capacity available again. During a partition, a missing heartbeat cannot distinguish a dead gateway from an isolated one that is still serving requests. Immediate reassignment can double-spend quota. Expiry and the newer generation number prevent the old gateway from continuing after capacity moves.

### Regional failure and state loss

Regional budgets allow another region to continue independently, but they can strand capacity. During a partition, the global count may become slightly inaccurate. Balance inquiry accepts limited approximation in exchange for availability. OTP needs conservative regional allocation or tighter coordination. If Redis state is lost, OTP must not reset its counter to zero and give an attacker a fresh allowance; use trustworthy recent state, a restrictive fallback, or fail closed.

### Bad policy and retry storms

A policy such as `OTP = 0/min` can block every customer even when all infrastructure is healthy. Validate ranges and references, require approval for sensitive changes, version every policy, canary it, monitor customer outcomes, and restore the last-known-good version when checks fail.

Synchronized retries can create another spike. The normal-flow section defines the `Retry-After`, jitter, and backoff behavior.

## Security

These controls solve different problems:

- **Authentication:** who are you?
- **Authorization:** what may you do?
- **Rate limiting:** how often may you try?
- **Payment idempotency:** how do we avoid duplicate execution?

Login and OTP quotas are abuse controls, so state loss and cross-region duplication require conservative handling. Policy changes need validation, versioning, approval where sensitive, canary rollout, audit, and rollback. Rate limiting does not replace the other controls.

## Observability

| Signals | What they reveal |
|---|---|
| Gateway p95/p99 overhead, request rate, errors | Whether local admission meets the latency budget. |
| Allows, 429 rate, quota exhaustion by endpoint/tenant | Abuse versus unintended customer denial; avoid uncontrolled identity-label cardinality. |
| Local grant utilization, shared-pool depletion, refill latency/failures | Fragmentation, starvation, and late replenishment. |
| Redis latency, shard load, hot keys, state recovery | Shared coordination saturation or loss of trustworthy accounting. |
| Policy version/age, stale-policy alerts, grant expiry/renewal failures | Configuration divergence and attempts to use expired grants. |
| Downstream concurrency, saturation, OTP/payment success, customer impact | Whether quotas actually protect services without unacceptable denial. |

Agree SLI/SLO definitions, alert thresholds, and rollback triggers before launch. None of the exercise values is evidence that a production system passed these checks.

Diagnostic combinations matter more than isolated metrics:

- **High 429 rate + healthy gateway and downstreams** can mean the policy is too strict or legitimate demand changed.
- **High Redis latency + healthy gateway request latency** shows that local enforcement is successfully isolating the request path.
- **Shared pool depletion** points to an entitlement, demand, allocation, or platform-capacity problem—not merely a Redis problem.

## Key Architecture Decisions

| Decision / disposition | Rationale and trade-off |
|---|---|
| **Accepted:** authenticated user first, layered limits | Preserves fairness across shared networks and accounts; IP remains a coarse abuse signal. |
| **Accepted:** gateway enforcement plus service protection | Rejects early while protecting slow dependencies and paths that bypass the gateway. |
| **Rejected:** full quota on every gateway | Multiplies one customer quota across the fleet; allocate portions of one shared budget instead. |
| **Refined:** Redis shared counter per request | Correctly coordinates one quota, but couples every request to Redis latency and availability. Use asynchronous shared allocation. |
| **Rejected:** read, decide, then increment | Concurrent callers can spend the same final slot; use one atomic state change. |
| **Accepted:** local quota, shared pool, asynchronous refill | Keeps live decisions local and lets busy gateways borrow finite shared capacity. |
| **Rejected:** Redis routes traffic | Redis coordinates quota; the load balancer and gateway own routing. |
| **Accepted:** expiring grants and generation checks | Limits stranded quota and prevents an older grant from becoming valid again. A missing heartbeat alone proves nothing. |
| **Rejected:** consistent hashing fixes one hot customer | One key still maps to one shard; local grants reduce repeated coordination. |
| **Accepted:** regional budgets and last-known-good policy | Supports low latency and regional independence with explicit staleness and partition trade-offs. |
| **Rejected:** critical always means fail closed | Fallback follows endpoint risk: balance, payment, login, and OTP have different consequences. |
| **Accepted:** asynchronous AI only | AI recommends governed changes; deterministic rules decide live requests. |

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
| What if a gateway crashes while holding quota? | Its grant expires; unused capacity moves only after the old gateway's right to spend has ended. |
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

Use **shadow → small canary → selected tenants or traffic → progressive expansion → full enforcement**.

Shadow mode records whether traffic would be allowed or rejected without actually blocking customers. Compare those results with expected behavior before enabling enforcement. Freeze or reduce exposure if 429s, latency, customer failures, refill health, or abuse controls breach agreed limits.

Policy rollback does not reconstruct lost quota history or make an expired grant valid. **Policy rollback, state recovery, and traffic rollback are different operations.**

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

- One customer quota must stay one quota across all gateways.
- The gateway decides each request; Redis coordinates shared quota.
- The normal customer request does not wait for Redis.
- Refill before local quota reaches zero.
- Full local quotas multiply; allocated local quota divides one shared budget.
- 429 means quota exhaustion, not limiter infrastructure failure.
- A missing heartbeat does not prove a gateway stopped spending.
- Sharding distributes many keys; it does not split one hot key.
- Being within entitlement does not mean the downstream can safely accept the request.
- Login and OTP rate limits are abuse controls.
- AI may recommend policy changes; deterministic rules enforce them.

---

**Chapter provenance:** Completed Topic 3 Rate Limiter drill, including accepted/rejected choices, architecture evolution, constraint mutations, AI intersection, and TPM delivery/readiness. Production clarifications and unresolved implementation contracts are labeled explicitly. Previous: [Topic 2 — URL Shortener](../02-url-shortener/README.md). Next: [Topic 4 — API Gateway & Global Load Balancing](../04-api-gateway-global-load-balancing/README.md).
