# Agents — Three-Agent Project

| Agent | Role | Scope (one line) |
|-------|------|------------------|
| Agent A | Backend / platform | Server logic, data, migrations, security. |
| Agent B | Frontend | UI, components, presentation. |
| Agent C | Docs / coordination | Docs, roadmap upkeep, ADRs, reviews. |

```
Name: Agent A
Role: Backend / platform
Owns: server/, api/, migrations/
Forbidden: web/, docs/

Name: Agent B
Role: Frontend
Owns: web/
Forbidden: server/, migrations/, secrets

Name: Agent C
Role: Docs / coordination
Owns: docs/, roadmap/, adr/, reports/
Forbidden: server/, web/
Reviews: roadmap changes, ADRs, cross-agent consistency
```

Detail in [`../../core/OWNERSHIP.md`](../../core/OWNERSHIP.md).
