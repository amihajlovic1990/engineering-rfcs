# RFC 0003: Models are not authorization boundaries

**Status:** Accepted

No security-sensitive action is authorized solely because a model requested it.

```text
model proposal -> deterministic policy check -> scoped tool execution
```

Prompt injection may influence a proposal, but cannot grant a new capability.
