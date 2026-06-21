# Worktrees vs. Control

Git worktrees are a useful tool for agent-assisted development. This document explains what they solve, what they do not, and why conflating the two causes problems.

---

## What worktrees do

A git worktree lets you check out multiple branches simultaneously in separate directories. Each directory has its own working tree. Changes in one do not affect the others until you explicitly merge.

When you are running an agent, this means the agent's changes stay contained. You do not have to stash and switch. You can run multiple agents in different worktrees without their file edits colliding at the filesystem level.

This is a real and meaningful benefit. Worktrees are underused.

---

## What worktrees do not do

Code isolation is one layer of the problem. There are several others.

The agent working in a worktree still has no enforced task boundary. It can still modify files outside its intended scope. It can still run for too long, produce unexpected output, or make decisions that should have been reviewed by a human first.

Nothing about the worktree structure tells you:

- Which agent is responsible for which task
- Whether a human has reviewed the output
- Whether changes have been approved to merge
- When human intervention is needed
- What the agent's current status is
- What happened in a prior session

These are operating-layer concerns. They require process, not just filesystem isolation.

---

## The table

| Problem | Worktrees help? | What is still missing |
|---------|----------------|-----------------------|
| **Code isolation** | Yes -- each branch/worktree is independent at the filesystem level | Nothing; this is exactly what worktrees are for |
| **Task ownership** | Partially -- each worktree maps to a branch and implicitly to a task | No enforced assignment of which agent or human owns a task; must be tracked separately |
| **Review state** | No | No native way to know whether a worktree's changes have been reviewed; requires tooling or manual process |
| **Approval checkpoints** | No | Worktrees do not enforce any gate before changes are merged; approval is a process concern |
| **Agent memory** | No | Agents do not carry context between sessions; a new session in the same worktree starts cold |
| **Parallel sessions** | Partially -- separate worktrees prevent filesystem conflicts | File ownership across worktrees still must be managed manually; agents do not know about each other |
| **Human intervention** | No | Nothing in git signals when a session needs human review or is blocked; must be surfaced externally |
| **Audit trail** | Partially -- git log records what was committed and when | The log does not capture what the agent was instructed to do, what was rejected, or what review occurred |

---

## Why this matters

The instinct to reach for worktrees is correct. Isolation is foundational. But isolation is not the whole job.

A well-structured worktree setup with no review process is still a setup where:

- Agents can run out of scope
- Changes can be merged without adequate human review
- Status across multiple sessions is unknown
- Security-relevant changes can land quietly

None of these problems are solved by where the files live on disk.

---

## Use worktrees. Just do not mistake isolation for supervision.

The controls you need are not in conflict with worktrees -- they sit on top of them. The checklist in this repo ([`checklist.md`](checklist.md)) is designed to work alongside whatever branching strategy you already use.
