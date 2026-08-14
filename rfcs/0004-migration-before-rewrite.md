# RFC 0004: Migration design before replacement design

**Status:** Accepted

A cleaner target architecture can still fail if cutover is unsafe or state
transitions are incompatible.

Replacement projects must include:
- compatibility matrix
- state ownership
- dual-run or shadow strategy where useful
- cutover criteria
- rollback criteria
- data reconciliation plan
