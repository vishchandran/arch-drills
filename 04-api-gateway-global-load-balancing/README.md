# Topic 4 — API Gateway + Global Load Balancing

[Back to Architecture Drills](../README.md)

**Status:** Complete

A bank serves customers in Canada, the United States, and Europe. A Canadian customer opens mobile banking and requests `GET /accounts/123/balance`. The platform must choose a region, find a healthy gateway, apply API policy, route to the Balance Service, select a healthy service instance, and confirm that the customer may access account 123.

The design revolves around two flows:

- **Normal request:** client → DNS/global entry → Global Traffic Manager → Regional Load Balancer → API Gateway → internal load balancing/service discovery → Banking Service → dependencies → response.
- **Regional failover:** Canada becomes unhealthy → evaluate policy, security, data, write authority, dependencies, and spare capacity in the US → shift only eligible traffic → shed or degrade overflow → fail back after sustained recovery.

The baseline uses stateless gateway fleets across three availability zones (AZs), region-local identity and dependencies, a warm US standby, versioned configuration, and regional data planes that continue with last-known-good policy during a control-plane outage. Exact vendors, SLOs, recovery-point objectives, retry budgets, and regulatory rules remain production decisions.

## Contents

- [Problem & Requirements](#problem--requirements)
- [Final Architecture](#final-architecture)
- [End-to-End Flow](#end-to-end-flow)
- [Component Responsibilities](#component-responsibilities)
- [Key Architecture Decisions](#key-architecture-decisions)
- [DNS & Global Traffic Steering](#dns--global-traffic-steering)
- [Data & Consistency](#data--consistency)
- [Scaling](#scaling)
- [Reliability & Failure Modes](#reliability--failure-modes)
- [Security](#security)
- [Configuration Safety](#configuration-safety)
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

The platform exposes mobile and web banking, login, one-time passwords (OTP), balances, payments, beneficiaries, cards, partner APIs, and internal operational APIs. Callers include browsers, mobile apps, ATMs, merchants, fintechs, partner banks, and batch systems.

The drill requires:

- Multiple regions and AZs without making one global component a synchronous dependency for every request.
- API authentication, coarse authorization, validation, version routing, rate limits, and quotas.
- Account- and transaction-level authorization inside banking services.
- Health-, capacity-, policy-, and residency-aware regional selection.
- Explicit failover capacity, priority traffic, load shedding, and safe failback.
- Versioned configuration, regional enforcement, rollback, and last-known-good behavior.
- End-to-end metrics, logs, traces, runbooks, and evidence-based launch gates.

The numerical exercises are separate teaching scenarios. The 40,000 RPS example sizes one regional gateway fleet. The Canada–US 80,000/120,000 RPS example tests failover capacity. The later 200K → 2M RPS mutation tests global scale. They are not one production forecast.

## Final Architecture

### 1. Normal request flow

![Normal request flow from client and global entry through regional and service-instance selection](assets/regional-request-path.svg)

[Open the scalable normal-flow diagram](assets/regional-request-path.svg)

The responsibility ladder is:

```text
DNS                                  Where should the client connect?
Global Traffic Manager / GLB         Which region is allowed and preferred?
Regional Load Balancer               Which healthy gateway instance?
API Gateway                          Is the API request allowed, and which service owns it?
Internal LB / Service Discovery      Which healthy service instance?
Banking Service                      May this customer perform this business operation?
```

These are logical responsibilities, not a requirement for a separate product at every line. A provider may combine DNS, proxying, WAF, and load balancing while the ownership boundaries remain distinct.

### 2. Regional failover flow

![Regional failover eligibility and capacity flow](assets/failover-flow.svg)

[Open the scalable failover-flow diagram](assets/failover-flow.svg)

An **eligible region** is allowed by policy and residency, healthy enough to serve, equipped with working identity and certificates, connected to required data and dependencies, within safe capacity, and—when the operation writes—permitted to accept those writes.

A green health check satisfies only one part of this decision. The complete evaluation is the **region-eligibility decision**.

### 3. Control and data planes

![Versioned configuration distribution from the global control plane to regional data planes](assets/control-plane.svg)

[Open the scalable control/data-plane diagram](assets/control-plane.svg)

The **data plane** serves live traffic: gateway instances authenticate, enforce policy, rate-limit, and route requests. The **control plane** defines and distributes routes, auth policy, rate-limit policy, regional weights, certificates, versions, and rollout state.

If the control plane fails, regional data planes keep serving with locally available last-known-good configuration. New changes pause. Cached policy does not extend certificate validity or make stale security rules safe forever.

## End-to-End Flow

### 1. Normal balance request

1. A Canadian customer requests `GET /accounts/123/balance` from the mobile app.
2. DNS resolves `api.bank.com` to a global entry or a region-directed endpoint.
3. The global traffic layer removes regions that are not allowed, unhealthy, unready, or short on safe capacity. It selects Canada from those that remain.
4. The Canadian Regional Load Balancer selects a healthy gateway instance.
5. The gateway validates the token, checks general Balance API permission, validates the request, applies rate limits, and maps the path to the Balance Service.
6. Internal load balancing or service discovery selects a healthy Balance Service instance.
7. The Balance Service verifies that the customer is entitled to account 123, reads the required state, and calls regional dependencies.
8. The response returns through the established path with trace context and outcome telemetry.

The gateway chooses **Balance Service**. It should not hard-code **Balance Service instance 2**. Service-instance selection belongs to internal load balancing or service discovery.

### 2. Regional failover

1. Canada breaches the regional failure threshold.
2. The traffic layer stops sending new work there; one failed probe alone is insufficient.
3. The platform checks whether the US is allowed by residency and routing policy.
4. It verifies US identity, certificates, required data, downstream dependencies, and safe spare capacity.
5. For writes, it makes sure only the permitted region/database may accept writes. This is **write authority**.
6. It shifts only eligible traffic and preserves capacity for payment, login, and OTP flows.
7. It rejects, defers, or degrades lower-priority overflow rather than overloading the US.
8. After Canada remains healthy for a defined period, traffic returns gradually. This stability rule is **hysteresis**.

Traffic redirection does not promote a database, repair replication, restore certificates, or settle an uncertain payment outcome. Those capabilities must report readiness before the region becomes eligible.

## Component Responsibilities

### DNS

Resolves a hostname to an entry point. With DNS steering, the answer can direct the client toward a region. With a global proxy, DNS resolves the proxy and the proxy chooses the backend region. DNS does not forward the HTTP request.

### Global Traffic Manager / Global Load Balancer

Chooses an eligible region using residency, security and data readiness, health, safe capacity, priority, latency, and weights. It consumes readiness signals; it does not replicate data or establish write authority itself.

### Regional Load Balancer

Balances the regional gateway pool—Gateway 1, Gateway 2, Gateway 3—and removes unhealthy instances. Its question is: **which healthy gateway?**

### API Gateway

Integrates authentication, enforces coarse API authorization, validates requests, applies rate limits and quotas, selects API versions, and routes to the owning service. It does not own account rules, payment eligibility, fees, fraud decisions, balance correctness, or beneficiary eligibility.

### Internal load balancing / service discovery

Balances the selected application's instances—Balance 1, Balance 2, Balance 3. Its question is: **which healthy instance of this service?** This is not duplicate balancing; the regional and internal balancers target different pools.

### Banking services

Own resource authorization, domain rules, transaction semantics, idempotency, and downstream interaction. The gateway may decide that a caller can invoke Payments; the Payment Service decides whether that caller may debit this account for this transaction.

### Control plane and regional data planes

The control plane validates, versions, distributes, and audits desired configuration. Regional data planes enforce it on live traffic without a central per-request call.

### WAF and DDoS protection

DDoS protection protects infrastructure from high-volume attacks. A web application firewall (WAF) filters malicious application-layer requests. They may be integrated in one provider, but a WAF alone is not full volumetric DDoS protection.

## Key Architecture Decisions

### Accepted

- Separate global region selection from regional and service-instance selection.
- Place a Regional LB before the gateway fleet and internal balancing after it.
- Keep gateways stateless and avoid sticky sessions by default.
- Apply residency and safety constraints before latency optimization.
- Use a warm active-passive US standby for the five-minute, single-writer drill scenario.
- Keep authentication, certificates, configuration, and required dependencies regionally usable.
- Continue with last-known-good regional configuration during control-plane outage.
- Validate, version, canary, observe, progressively roll out, and roll back configuration.
- Assign bounded retries deliberately and require idempotency for retryable writes.
- Keep AI asynchronous and advisory.

### Rejected or corrected

- One component owns DNS, global steering, WAF, API policy, and all balancing.
- Business rules belong in the gateway to save a service hop.
- Sticky sessions are the default for ordinary banking APIs.
- A DNS change instantly moves every client.
- All failed-region traffic may move regardless of destination capacity.
- US traffic may synchronously authenticate through Canada.
- Every layer may retry independently.
- An uncertain payment may be blindly replayed in another region.
- A green regional health check proves failover readiness.
- A synchronous AI model chooses the region for each request.

## DNS & Global Traffic Steering

### DNS and TTL

Suppose a client receives:

```text
api.bank.com → Canada
TTL = 60 seconds
```

If Canada fails ten seconds later, the resolver may keep returning the cached Canadian answer until it expires. Changing authoritative DNS therefore does not instantly move every client.

- **Low TTL:** potentially faster refresh, more DNS lookups, still no hard recovery guarantee.
- **High TTL:** fewer lookups and more stability, but slower routing changes.
- **Global proxy:** DNS resolves the proxy; the proxy can change backend regions without waiting for every client cache.

DNS publication and effective client convergence are different moments. Existing connections and resolvers that retain answers longer than requested can extend recovery.

### Regional selection policies

- **Geographic:** prefer a nearby region.
- **Latency-based:** prefer the lowest-latency eligible region.
- **Weighted:** send an explicit share, such as Canada 80% / US 20% during migration.
- **Priority:** use Canada normally and US only when the primary is unavailable.
- **Health-aware:** remove a failed destination.
- **Capacity-aware:** avoid a region near its safe limit.
- **Tenant-specific:** apply a tenant's approved regions, quotas, or partner route.

Use one decision order:

1. Residency and regulatory eligibility.
2. Security, data, dependency, and write safety.
3. Region health.
4. Safe spare capacity.
5. Availability policy and priority.
6. Latency and weight optimization.

If Canada is 95% utilized, the US is 45% utilized, the US adds only 20 ms, and no residency rule prevents it, the US is the safer destination. Latency is optimized only after eligibility and safety.

### Data residency

If a scenario requires Canadian traffic and data to remain in Canada, the US is not eligible even when it is healthy, faster, cheaper, and has spare capacity. Use another approved Canadian region or return controlled unavailability. Residency narrows the destination set before latency optimization begins; the drill does not claim a universal legal rule.

## Data & Consistency

### Stateless gateway

Customer request processing does not depend on one gateway's local memory. If Gateway 1 fails, Gateway 2 can process the next request. Sessions, identity data, rate-limit state, databases, and other shared state still exist elsewhere. Stateless gateway does not mean stateless platform.

### Active-passive baseline

Canada normally serves and owns production writes. The US is a warm standby with deployed infrastructure, approved configuration, valid identity and certificates, replicated data, dependencies, and tested capacity. If Canada fails, the US becomes active only after those capabilities are ready and write authority is safely established.

This is **active-passive**. It was selected because the five-minute drill scenario favors simple write ownership and lower split-brain risk. It is not universally superior.

### Active-active serving versus writes

Canada and the US may both serve read-only traffic while only Canada accepts writes. That is active-active application serving with single-writer data ownership.

If both regions write the same financial state, the design must define ownership, ordering, conflict handling, reconciliation, and split-brain prevention. Where applications serve and where data may be written are separate decisions.

**Write authority** means only the permitted region/database may accept writes for the same financial state. Promotion and failback must fence the previous writer before another begins.

**RTO** is the recovery-time objective. **RPO** is the acceptable data-loss objective. The drill selected a five-minute RTO for one scenario but did not establish a final RPO or replication-lag limit.

## Scaling

### Gateway fleet after an AZ failure

The exercise assumes 40,000 RPS peak, 10,000 safe RPS per gateway, and three AZs.

```text
8 gateways split 3 / 3 / 2
Worst AZ loss: 3 gateways
Remaining: 5 gateways
Remaining capacity: 5 × 10,000 = 50,000 RPS
Peak demand: 40,000 RPS
```

Six gateways split 2/2/2 would leave exactly 40,000 RPS after an AZ loss and no reserve. Eight leave 10,000 RPS above the modeled peak. This is capacity **after failure** under the exercise assumptions, not universal sizing.

### Regional failover capacity

```text
Canada traffic:       80,000 RPS
US current traffic:  120,000 RPS
US safe limit:       150,000 RPS
US spare capacity:    30,000 RPS
```

The US cannot absorb all 80,000 Canadian RPS. Sending everything would create 200,000 RPS against a 150,000 RPS safe limit. Only safe priority traffic may move; lower-priority work must be rejected, deferred, or degraded. Autoscaling may help later but does not manufacture instant capacity.

The spare capacity remaining after the modeled failure is **failure headroom**. Plan for capacity after failure, not only normal capacity.

Priority order in this exercise is payment initiation, login/OTP, balance inquiry, statements, marketing/content, then analytics. Synchronous payment requests should be rejected cleanly beyond safe admission unless their contract explicitly supports asynchronous acceptance.

### 10× traffic mutation

At 2 million global RPS, do not assume the global or regional load balancer fails first. Authentication/introspection, Redis-backed rate-limit state, databases, downstream services, TLS or CPU-heavy gateway policy, and telemetry may saturate earlier. The first bottleneck must be measured.

## Reliability & Failure Modes

### Health and failover readiness

A successful health check means a component responded. It does not prove that the customer journey works, identity is available, certificates are valid, data is ready, dependencies are healthy, capacity is available, or write authority is safe.

Failover readiness is **health + policy + security + data + authority + dependencies + capacity**.

### Regional self-sufficiency

US traffic should not require a synchronous authentication call to Canada. Otherwise Canada's failure also breaks US authentication, and every request would add cross-region latency. Keep identity capability and required configuration/state regionally usable where appropriate. This is **regional self-sufficiency**.

### Hysteresis and failback

Do not send all traffic back after one successful Canadian health check. Require sustained recovery, prove capacity, send a small share of new traffic, observe it, and increase gradually. This prevents Canada → US → Canada → US oscillation. The stability rule is called **hysteresis**.

Payments already accepted in the US normally finish there; failback does not move in-flight work between regions.

### Retries and uncertain payments

If client, gateway, and service each make three total attempts, one customer operation can produce up to `3 × 3 × 3 = 27` downstream attempts. If each makes three retries after its first attempt, the illustration becomes `4 × 4 × 4 = 64` attempts.

Prefer one controlled retry owner, one total deadline, bounded attempts, retryable-error rules, exponential backoff, jitter, circuit breakers, and a retry budget. A health heartbeat cannot prove whether a specific payment committed.

A payment may commit in Canada and lose its response. Timeout means **unknown outcome**, not failure. Reuse the same idempotency key and reconcile authoritative operation status before replay. Blindly retrying in the US can duplicate the payment.

### Overload protection

- **Admission control:** stop accepting more work than the system can safely process.
- **Backpressure:** signal upstream callers to slow down.
- **Bounded queues/concurrency:** prevent waiting work from consuming every resource.
- **Circuit breaker:** fail fast while a dependency is persistently unhealthy.
- **Load shedding:** remove lower-priority work instead of hiding overload in an unbounded queue.

## Security

### Authentication and authorization

For `POST /accounts/123/payments`:

1. The gateway validates the token and general `payments:create` permission.
2. Rate limits and quotas decide whether the request may consume API capacity now.
3. The Payment Service confirms that the customer may debit account 123 and that business rules permit this transaction.

The gateway answers **may this caller invoke Payments?** The service answers **may this caller debit this account for this transaction?** Authentication at the gateway does not eliminate resource authorization in the service.

### Transport and edge controls

- Terminate external TLS at the selected edge or gateway boundary and protect onward transport.
- Use mTLS or workload identity for internal or partner trust where appropriate; it does not grant business permission.
- Rotate certificates progressively and prove standby-region validity before failover.
- Apply least privilege to routes, service identities, data, and operational controls.
- Place volumetric DDoS protection upstream; use the WAF for application-layer attacks.

Do not make cross-region authentication a normal synchronous dependency.

## Configuration Safety

Global configuration can create a global outage. A syntactically valid route such as `/payments → MarketingService` can still be operationally wrong.

![Safe configuration validation, canary, rollout, and rollback](assets/config-safety.svg)

[Open the scalable configuration-safety diagram](assets/config-safety.svg)

Use this flow:

```text
validate → version → canary → observe → progressive rollout
                                      ↘ rollback to last-known-good
```

Schema validation checks structure. Static and semantic validation check route conflicts, referenced services, policies, certificates, quota bounds, and intended critical paths. Roll out to one bounded cohort and region before broader expansion.

If the control plane fails during a partial rollout, freeze changes. Regional gateways continue with their current approved local version when policy semantics permit. After recovery, identify the declared target and reconcile deliberately rather than blindly resuming.

Last-known-good helps recover from a bad change. It does not prevent an uncontrolled rollout from reaching every region, and it does not extend certificate or token validity.

## Observability

Monitor:

- DNS and global-steering health, decisions, traffic share, and failover events.
- Region eligibility, dependency readiness, safe capacity, and failure headroom.
- Regional LB target health and gateway p95/p99, CPU, memory, connections, queues, 4xx/5xx/429.
- Token-validation failures, 401/403, identity/JWKS latency, certificate expiry, and rotation.
- Service-instance health, downstream latency/errors, and payment/login/OTP success.
- Configuration version, age, drift, rollout cohort, and control-plane distribution.
- End-to-end customer outcomes and traces across ingress, gateway, service, and dependencies.

**Metrics** show that something is wrong. **Logs** show events and detail. **Traces** show where latency or failure occurred across the request path. Protect sensitive banking data and control diagnostic cardinality and volume.

## Constraint Mutations

- **200K → 2M global RPS:** measure auth, rate-limit stores, gateway CPU/TLS, databases, downstreams, and telemetry; do not assume ingress fails first.
- **Strict Canada residency:** route only to approved Canadian regions. If none is safe, return controlled unavailability rather than use the US.
- **Canada at 90% under residency:** scale within Canada, preserve critical capacity, and shed lower-priority work. Jitter spreads retries; it does not fix saturation.
- **Failover under ten seconds:** ordinary DNS caching may be too slow. Consider active destinations and global-proxy/Anycast-style ingress, then test the full recovery path.
- **Control plane unavailable for one hour:** continue from last-known-good regional state; pause changes and monitor staleness, certificates, security updates, and capacity.

## Adversarial Architecture Review

**Why both Regional LB and internal LB?** They balance different pools: gateways versus application-service instances.

**Why not authenticate US through Canada?** Canada's failure would also break US, and every request would add cross-region latency.

**Why not let every layer retry?** Attempts multiply and overload the same dependency the system is trying to recover.

**Why not fail over after three failed probes?** A brief disturbance can create a false positive and a failover storm. Use broader readiness and thresholds.

**Why not sticky sessions?** Stateless gateways balance, scale, drain, restart, and fail over more safely.

**Why not put domain logic in the gateway?** Account, payment, fee, beneficiary, and fraud rules belong to the services that own the domain.

**Why is green health insufficient?** It says a probe responded, not that identity, data, dependencies, capacity, certificates, and write safety are ready.

**Why is last-known-good insufficient by itself?** It supports recovery but does not validate or contain the next bad rollout.

**Why does DNS not move everyone immediately?** Resolvers, clients, and existing connections may retain the old destination.

## AI Intersection

Use asynchronous AI analysis for regional saturation prediction, anomaly detection, attack-pattern analysis, capacity forecasting, configuration-risk scoring, incident correlation, and recommended traffic shifts.

![Asynchronous AI recommendation with deterministic policy and controlled rollout](assets/ai-intersection.svg)

[Open the scalable AI-governance diagram](assets/ai-intersection.svg)

Do not call a model synchronously to choose the region for each request. That adds latency, nondeterminism, a new serving dependency, harder auditability, and potentially global blast radius.

```text
telemetry → asynchronous AI analysis → recommendation / risk score
          → deterministic eligibility checks → approval → canary → observe
```

Low-risk changes may use predefined automated guardrails. Higher-risk or regulated changes require an operator or formal approval. AI advises; deterministic policy governs production routing.

## TPM Delivery

### Workstreams

- **Global traffic management:** DNS/proxy strategy, steering policy, and health integration.
- **Regional gateway/LB platform:** multi-AZ fleets, scaling, target health, and failure capacity.
- **Security/IAM/certificates:** WAF/TLS, regional identity, authorization contracts, and rotation.
- **Application onboarding:** routes, domain authorization, idempotency, and dependency readiness.
- **Data and DR:** replication, write authority, regional failover, and failback.
- **E2E and UAT:** representative login, balance, OTP, and payment journeys.
- **Performance and capacity:** peak load, AZ loss, regional loss, and overload behavior.
- **SRE and operational readiness:** SLOs, alerts, runbooks, ownership, and handover.

Dependencies must be explicit. Regional IAM and valid certificates gate failover. Data replication and write readiness gate write recovery. A production-like environment gates meaningful performance testing. Regulatory routing approval gates region eligibility.

### Critical path

![Delivery critical path from global traffic foundation through mandatory launch gates](assets/critical-path.svg)

[Open the scalable critical-path diagram](assets/critical-path.svg)

The likely path is global traffic foundation → regional gateway platform → security integration → first application slice → performance and failover validation → mandatory launch gates → production.

High effort does not automatically mean critical path. An activity is critical when its delay moves the launch date after considering slack and alternatives. Under schedule compression, parallelize independent work, test stable vertical slices early, and phase regions/APIs where safe. Do not remove mandatory security, DR, performance, rollback, or SRE gates.

## Program Risks

### RAID classification

- **Risk — may happen:** the GLB vendor may miss its committed date.
- **Assumption — believed but unproven:** the US can absorb 30% of Canadian failover traffic.
- **Issue — happening now:** Canadian certificate deployment is failing.
- **Dependency — needed elsewhere:** performance testing needs a production-like environment.
- **Dependency/risk:** cross-region routing approval remains unconfirmed; it becomes an issue when timing or rejection blocks delivery.

Important risks require probability, impact, owner, mitigation, trigger, contingency, and residual risk. “Monitor closely” is not a mitigation.

Primary program risks are vendor/environment delay, missing routing approval, insufficient US failover capacity, unready standby identity/TLS/data, global configuration blast radius, duplicate payments/retry storms, and scope pressure that removes launch safeguards.

## TPM Constraint Mutations

### Nine months becomes five

Parallelize platform, security, onboarding, and observability foundations. Start E2E and performance testing on stable vertical slices. Phase regions or APIs where safe. Do not compress InfoSec approval, certificate readiness, failover, critical performance, rollback, or minimum SRE readiness.

### Europe slips eight weeks

Launch Canada/US first only when their security, capacity, routing, data, operational, and regulatory gates pass independently. Prevent accidental European routing and isolate later European configuration changes.

### Canary p99 rises 35% at 5%

Pause expansion and hold the bounded canary while comparing gateway, LB, auth, network, dependency, and saturation signals. Roll back if customer SLOs worsen or diagnosis exceeds the agreed safe window.

### Partner APIs arrive two weeks before launch

Protect the committed launch and phase partner APIs, or explicitly move the date. Partner mTLS, quotas, external connectivity, threat modeling, certification, contracts, and capacity are launch scope—not “just more routes.”

## Production Readiness

Go/No-Go evidence must cover:

- DNS/global entry, regional steering, gateway routing, and internal balancing.
- Token validation, coarse authorization, account/resource authorization, and rate limits.
- Peak performance, safe gateway capacity, AZ loss, and target-region failure headroom.
- Regional failover/failback, residency, identity, certificates, data, dependencies, and write authority.
- Unknown payment outcomes, idempotency, retry budgets, load shedding, and degraded modes.
- Invalid configuration rejection, canary delivery, rollback, last-known-good, and control-plane outage.
- Customer SLIs/SLOs, dashboards, alerts, traces, runbooks, on-call ownership, and SRE handover.
- Security testing, InfoSec approval, accepted residual risks, and rollback ownership.

The drill does not establish final latency/error thresholds, observation windows, certificate margins, RPO, or failover reserve. Accountable owners must set and prove them.

## Rollout & Rollback

Use **observe/shadow → small canary → limited region/traffic → progressive expansion → full production**. Shadow banking writes only when side effects are suppressed.

- **Code rollback:** restore the prior gateway or service build.
- **Configuration rollback:** restore the versioned last-known-good policy.
- **Traffic failback:** gradually return new traffic to a recovered eligible region.
- **Data reconciliation:** resolve uncertain or partially completed business operations.

These are different operations. A gateway rollback does not undo a committed payment, and a traffic-weight change cannot bypass write-state reconciliation.

Rollback or stop expansion on invalid auth/routes, customer SLO breach, unsafe saturation, residency/security violation, or uncertain write behavior. Resume only after end-to-end evidence—not merely green gateway health—shows the path is safe.

## Concepts Learned

| Concept | Working meaning |
|---|---|
| DNS | Resolve a hostname to an entry point; it does not proxy the request. |
| GLB / GTM | Choose the allowed and preferred region. |
| Regional LB | Choose a healthy gateway instance in one region. |
| API Gateway | Enforce API policy and choose the owning service. |
| Internal LB / discovery | Choose a healthy instance of that service. |
| Coarse authorization | May this caller invoke the API? |
| Resource authorization | May this caller act on this account/resource? |
| Stateless gateway | Request handling does not depend on one gateway's local memory. |
| Active-active / active-passive | Multiple serving regions / primary serving region with standby. |
| RTO / RPO | Recovery-time target / acceptable data-loss target. |
| Failure headroom | Spare safe capacity remaining after the modeled failure. |
| Hysteresis | Require sustained recovery before reversing a traffic shift. |
| Idempotency | Repeating one logical operation does not duplicate its effect. |
| Control / data plane | Define and distribute policy / enforce it on live traffic. |
| RAID | Risks, assumptions, issues, and dependencies. |
| Critical path | Work whose delay moves the launch date after slack and alternatives. |

## Mental Models

- DNS resolves where to connect; it does not proxy the request.
- Global routing chooses the region; local balancing chooses the instance.
- The gateway chooses the service; internal balancing chooses the service instance.
- Gateway authorization protects APIs; service authorization protects accounts and resources.
- A healthy region is not automatically a safe failover target.
- Residency narrows allowed destinations before latency optimizes them.
- Plan for capacity after failure, not only normal capacity.
- Active-active serving does not automatically mean active-active writes.
- US should not need Canada to authenticate US traffic.
- DNS changes do not instantly move cached clients.
- Failover must not duplicate an uncertain payment.
- AI advises; deterministic policy changes production routing.

---

**Chapter provenance:** Completed Topic 4 API Gateway + Global Load Balancing drill, including accepted/rejected choices, constraint mutations, adversarial review, AI intersection, TPM delivery, and final E2E review. Numerical examples are teaching assumptions; unresolved production contracts remain explicit. Previous: [Topic 3 — Rate Limiter](../03-rate-limiter/README.md).
