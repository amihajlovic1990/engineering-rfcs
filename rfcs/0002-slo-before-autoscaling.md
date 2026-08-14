# RFC 0002: Define SLOs before autoscaling policy

**Status:** Accepted

Capacity automation should optimize against an explicit service objective,
not CPU utilization alone. CPU is an implementation signal; users experience
latency, errors, and availability.

Load tests should report p50/p95/p99, errors, queue depth, saturation, and cost
per successful request.
