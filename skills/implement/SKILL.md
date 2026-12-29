---
name: "implement"
description: "Implement the changes with parallel subagents after the plan has been accepted. Runs simplification, code review, and security review after the task is done."
disable-model-invocation: true
arguments: [model, effort]
argument-hint: "[model] [effort]"
---

The user has accepted the plan output from Plan mode.
Dispatch $model subagents with $effort effort level to implement the plan. Run parts of the plan in parallel only when they
are independent of each other and each is a sizeable piece of work. Give small or dependent parts to a single subagent, in order.

Run `/simplify`, `/code-review`, and `/security-review` skills once ready. Consider all the findings from review rounds
and ask user before discarding a finding.
