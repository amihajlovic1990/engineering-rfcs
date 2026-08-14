# RFC 0001: Capability-oriented provider abstraction

**Status:** Accepted

Applications coupled directly to one model provider inherit deployment names,
limits, failure modes, pricing, and API semantics.

## Decision
Expose a small capability-oriented interface and keep provider adapters behind
it. Abstract only capabilities actually shared by workloads.

## Consequences
Positive: controlled failover, centralized telemetry, cost governance.
Negative: adapter maintenance and explicit escape hatches for provider-specific
features.
