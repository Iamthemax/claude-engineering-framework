---
paths:
  - "**/*.sql"
  - "**/{migrations,migrate,db,database,prisma,schema,models}/**"
  - "**/*.prisma"
---

# Database and data integrity standards

- Inspect the existing schema, relationships, constraints, and indexes before changing anything.
- Preserve data integrity: enforce invariants with constraints, not only application code.
- Check transaction boundaries and isolation; consider concurrent writes and lost updates.
- Write migrations that are compatible with existing production data and with the currently deployed code during rollout.
- Prefer additive, backward-compatible migrations (add, backfill, switch, then remove later).
- Never assume a migration is reversible. Document the rollback path, or state that there is none.
- Never run destructive migrations (drop, truncate, type narrowing, data rewrites) without explicit authorization.
- Never drop, truncate, or overwrite data to work around a development issue.
- Add indexes for new query patterns; consider lock time for large tables.
- Test with realistic data: nulls, duplicates, legacy values, and large volumes.
