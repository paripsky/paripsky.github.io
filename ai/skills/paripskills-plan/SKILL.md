---
name: paripskills-plan
description: Write implementation plans with a file tree, proposed changes, acceptance criteria, and implementation context.
---

# Plan

Use ASD-STE100 Simplified Technical English for the plan's prose.

Inspect the request, available context, repository guidance, and comparable implementations before planning. Verify contracts against source code, types, and schemas. Label mocks, fixtures, and assumptions.

Start the plan with the proposed file structure. Prefix each affected file with `A` for addition, `D` for deletion, or `M` for modification.

```text
src/
├── A tools.ts
├── M index.ts
└── D legacy-tools.ts
```

- Explain the problem, current behavior, intended outcome, acceptance criteria, and proposed changes. For a bug, show failing input and expected behavior.
- Include code examples for critical logic, interfaces, and integrations. Include UI examples or ASCII sketches when relevant.
- Explain important tradeoffs and decisions that need approval. Show relevant flag-on/off behavior and rollout changes. Put scope and behavior decisions above Context.

## Context

- Add exact files, symbols, existing utilities, dependencies, and implementation steps in dependency order. Verify existing paths and label proposed ones.
- Use subagents for independent research or review when it can speed up planning. Identify implementation tasks that subagents can do in parallel and note their dependencies.
- Map acceptance criteria to existing checks, with commands and expected results. Add tests only for extremely complex logic or required coverage. Respect repository execution limits and separate planned checks from completed evidence.
- Include relevant UI states, realistic mocks, themes, sizes, and a local review URL. For performance work, compare representative inputs before and after.
- For migrations and rollouts, include execution order, risks, and rollback.
- Maintain one current plan per task. Follow the repository's planning workflow when one exists. Replace superseded decisions, preserve evidence, and keep unresolved decisions visible.

Keep the plan proportional to the change. Use Context for details needed to implement and verify the plan. Skip boilerplate phases and estimates.
