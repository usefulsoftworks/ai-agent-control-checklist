# Sample Agent Review Log

This is a fictional example showing one way to track agent sessions across a project. Adapt the format to your workflow.

**Project:** `demo-agent-workspace`
**Date:** 2025-06-15
**Reviewer:** (human)

---

## Session Log

### Session 001

| Field | Value |
|-------|-------|
| **Agent** | Planner Agent |
| **Status** | Accepted |
| **Objective** | Generate task breakdown for the new onboarding flow |
| **Branch** | `agent/planner-onboarding-001` |
| **Worktree** | `worktrees/planner-onboarding-001` |
| **Files touched** | `README.md` |
| **Risk level** | Low |
| **Human review needed** | Yes -- confirm task scope before handing off to Builder |
| **Approval decision** | Approved |
| **Notes** | Plan looks reasonable. Decided to skip the email verification step for MVP. Builder Agent should start from this plan. |

---

### Session 002

| Field | Value |
|-------|-------|
| **Agent** | Builder Agent |
| **Status** | Needs Review |
| **Objective** | Implement onboarding API endpoint per Planner output |
| **Branch** | `agent/builder-onboarding-002` |
| **Worktree** | `worktrees/builder-onboarding-002` |
| **Files touched** | `src/App.tsx`, `src/api/client.ts` |
| **Risk level** | Medium |
| **Human review needed** | Yes -- API client changes touch auth headers |
| **Approval decision** | Pending |
| **Notes** | Agent modified `client.ts` beyond the stated scope -- added a new request interceptor that was not in the plan. Flagged for review. Do not merge until the interceptor logic is understood. |

---

### Session 003

| Field | Value |
|-------|-------|
| **Agent** | Builder Agent |
| **Status** | Rejected |
| **Objective** | Write unit tests for onboarding endpoint |
| **Branch** | `agent/builder-tests-003` |
| **Worktree** | `worktrees/builder-tests-003` |
| **Files touched** | `tests/demo.test.ts` |
| **Risk level** | Low |
| **Human review needed** | Yes |
| **Approval decision** | Rejected |
| **Notes** | Tests passed but were mocking the entire API client. No assertion would fail if the endpoint returned a 500. Sent back for revision with instruction to use the real client against a test server. |

---

### Session 004

| Field | Value |
|-------|-------|
| **Agent** | Builder Agent |
| **Status** | Accepted |
| **Objective** | Revise tests per Session 003 rejection notes |
| **Branch** | `agent/builder-tests-004` |
| **Worktree** | `worktrees/builder-tests-004` |
| **Files touched** | `tests/demo.test.ts` |
| **Risk level** | Low |
| **Human review needed** | Yes |
| **Approval decision** | Approved |
| **Notes** | Revised tests now hit a local test server. Manually confirmed that breaking the endpoint causes test failure. Merged. |

---

### Session 005

| Field | Value |
|-------|-------|
| **Agent** | Reviewer Agent |
| **Status** | Paused |
| **Objective** | Cross-review all onboarding changes before final merge to main |
| **Branch** | `agent/reviewer-final-005` |
| **Worktree** | `worktrees/reviewer-final-005` |
| **Files touched** | `src/App.tsx`, `src/api/client.ts`, `tests/demo.test.ts`, `README.md` |
| **Risk level** | Medium |
| **Human review needed** | Yes -- waiting for human sign-off before agent continues |
| **Approval decision** | Waiting for Approval |
| **Notes** | Reviewer Agent flagged a potential issue in `client.ts`: the new interceptor does not handle token refresh on 401. Paused session. Human needs to decide whether to fix now or defer. |

---

## Status Summary

| Session | Agent | Status | Risk | Files |
|---------|-------|--------|------|-------|
| 001 | Planner | Accepted | Low | `README.md` |
| 002 | Builder | Needs Review | Medium | `src/App.tsx`, `src/api/client.ts` |
| 003 | Builder | Rejected | Low | `tests/demo.test.ts` |
| 004 | Builder | Accepted | Low | `tests/demo.test.ts` |
| 005 | Reviewer | Paused | Medium | All of the above |

---

## Notes on this format

- This log is a flat markdown file. It could also be a table in a ticket, a database record, a shared doc, or a structured JSON file.
- The key fields are: objective, files touched, risk level, human review needed, approval decision, notes.
- "Paused" and "Waiting for Approval" are distinct states. Paused means the agent stopped. Waiting for Approval means the agent finished but a human decision is required before the next step.
- Rejected outputs should include enough notes to brief the next session.
- This format is illustrative. Use whatever works for your team.
