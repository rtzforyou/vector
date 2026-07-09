# Agents — Two-Agent Project

| Agent | Role | Scope (one line) |
|-------|------|------------------|
| Agent A | Backend / platform | Server logic, data, migrations, security, infra. |
| Agent B | Frontend | UI, components, presentation, client state. |

```
Name: Agent A
Role: Backend / platform
Owns: server/, api/, migrations/, config
Forbidden: web/
Reviews: contract changes that affect the frontend

Name: Agent B
Role: Frontend
Owns: web/
Forbidden: server/, migrations/, secrets
Reviews: UI/UX consistency
```

Detail in [`../../core/OWNERSHIP.md`](../../core/OWNERSHIP.md).
