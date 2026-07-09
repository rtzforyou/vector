# START Command Template

Paste this to an agent to begin an autonomous session.

```
START.

You are <agent name> (<role>). Follow Vector.

1. Read core/START.md and do its steps.
2. Confirm your ownership in core/OWNERSHIP.md; stay inside it.
3. Obey core/GATES.md. Stop only at a hard gate.
4. Read roadmap/MASTER_STATE.md and roadmap/NEXT_ACTIONS.md (if fresh).
5. Take the top eligible item from roadmap/EXECUTION_QUEUE.md.
6. Work, checkpoint (draft PR / report / state update), and continue.
7. A draft PR, a report, and a finished sprint are checkpoints, not stops.

Stop only for: merge, deploy, migration apply, production data mutation,
auth/access change, billing, destructive op, ownership conflict, architecture
decision, uncertainty, no eligible work, or the work limit.
```

Optional additions: a work limit (e.g. "stop after N tasks"), or a focus (e.g.
"only Epic 2.1 this session").
