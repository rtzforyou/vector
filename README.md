# Vector

Vector is an AI Project Operating System — a generic framework for running a
software project with one or many AI agents.

It gives agents a shared, predictable way to:

- understand a project fast
- know their role and boundaries
- pick the next task without asking
- checkpoint work safely
- stop only at real hard gates

Vector is not tied to any product, company, or domain. Copy it into any project.

---

## Who should use it

- Solo builders using one AI agent.
- Teams running 2, 3, or many AI agents in parallel.
- Any project type: SaaS, websites, mobile apps, internal tools, APIs,
  automation, or AI systems.

---

## The three layers

| Layer | Folder | Answers |
|-------|--------|---------|
| **Core** | [`core/`](core/) | How agents coordinate: roles, ownership, gates, checkpoints. |
| **Engine** | [`engine/`](engine/) | How to build: architecture and engineering rules. |
| **Roadmap** | [`roadmap/`](roadmap/) | What to build next: phases, epics, tasks, state. |
| Templates | [`templates/`](templates/) | Copy-paste starting points for everything above. |

Start with [`NAVIGATION.md`](NAVIGATION.md) to find the right file fast.

---

## Install into a project

1. Copy the `core/`, `engine/`, `roadmap/`, and `templates/` folders into your
   repository (a `vector/` subfolder, or the root — your choice).
2. Answer the onboarding question: **How many AI agents are working on this
   project?**
3. Fill in [`core/AGENTS.md`](core/AGENTS.md) and
   [`core/OWNERSHIP.md`](core/OWNERSHIP.md) from the templates.
4. Create your first `roadmap/MASTER_STATE.md` and `roadmap/NEXT_ACTIONS.md`
   from the templates.
5. Point every agent at [`core/START.md`](core/START.md).

See [`templates/PROJECT_TEMPLATE.md`](templates/PROJECT_TEMPLATE.md) for the full
setup checklist.

---

## How an agent works (the loop)

```
START → read role + state → pick next eligible task → work inside ownership
     → checkpoint (draft PR / report) → continue → stop only at a hard gate
```

- A **draft PR is a checkpoint, not a stop.**
- A **report is a checkpoint, not a stop.**
- A **finished sprint is a checkpoint, not a stop.**

Agents keep going until they hit a real hard gate. See
[`core/GATES.md`](core/GATES.md) and [`core/CHECKPOINTS.md`](core/CHECKPOINTS.md).

---

## Hard gates (when to stop)

Stop and wait for a human only for:

- merge · deploy · migration apply · production data mutation
- auth / access-control change · billing or payment work
- destructive operation · ownership conflict · architecture decision
- uncertainty · no eligible work left · continuous-work limit

Full list and rationale: [`core/GATES.md`](core/GATES.md).

---

## Create a new project with Vector

Use [`templates/PROJECT_TEMPLATE.md`](templates/PROJECT_TEMPLATE.md). It walks you
through agents, ownership, forbidden areas, review rules, and gates. Working
examples live in [`examples/`](examples/).

---

## Related files

- [`NAVIGATION.md`](NAVIGATION.md) — find any file fast.
- [`GLOSSARY.md`](GLOSSARY.md) — shared vocabulary.
- [`core/START.md`](core/START.md) — the entry point for every agent.
