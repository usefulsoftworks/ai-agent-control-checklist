# Agent Session Checklist

A phase-by-phase checklist for supervising AI coding agents in real development workflows.

Adapt this to your tools and team. Not every item applies to every session.

---

## Before starting an agent session

- [ ] Define a specific, bounded objective for this session -- not "improve the app," but "add pagination to the `/users` endpoint"
- [ ] Identify which files and directories the agent is expected to touch
- [ ] Create a dedicated branch or worktree for this session
- [ ] Confirm the base branch is clean and up to date
- [ ] Check for any open PRs or in-progress changes that could conflict
- [ ] Verify no secrets, API keys, or credentials are present in the working tree
- [ ] Note any areas the agent should NOT touch (migrations, config files, generated files, etc.)
- [ ] Set a time or scope limit for the session
- [ ] Know how to pause or stop the agent if needed

---

## While agents are running

- [ ] Periodically check what files have been modified
- [ ] Watch for edits outside the expected scope
- [ ] If the agent is generating tests, verify the tests are meaningful (not just passing vacuously)
- [ ] Look for any newly written environment variables, hardcoded values, or config changes
- [ ] Check that the agent is not silently modifying logic it was not asked to touch
- [ ] If multiple agents are running, verify there are no overlapping files being edited
- [ ] If the agent pauses or asks a question, respond before it self-resolves and continues
- [ ] Note any significant decisions the agent makes that you would want to review later

---

## Before accepting changes

- [ ] Read the full diff -- do not just check that tests pass
- [ ] Confirm changes match the original objective
- [ ] Review any files touched that were not in scope
- [ ] Look for behavior changes that are not reflected in tests
- [ ] Check for any new dependencies, packages, or imports added
- [ ] Verify no secrets, tokens, passwords, or credentials were written
- [ ] Confirm no commented-out or dead code was introduced
- [ ] Check for hardcoded values that should be configurable
- [ ] Verify error handling is present where needed
- [ ] Run tests locally if you have not already
- [ ] Check that any new tests actually fail when the feature is broken

---

## Before merging

- [ ] At least one human has reviewed the diff with full context
- [ ] CI checks pass
- [ ] Any new environment variables are documented
- [ ] Breaking changes to public interfaces or APIs are identified
- [ ] Migration steps or deployment notes are written if needed
- [ ] The PR description accurately reflects what changed and why
- [ ] Changes are approved in your team's normal review process -- not bypassed because an agent wrote the code

---

## After the session

- [ ] Log what the agent worked on and what files it touched
- [ ] Note any decisions it made that surprised you
- [ ] Record any scope creep or unexpected edits
- [ ] Update task status or tickets to reflect what was completed
- [ ] If the session failed or produced unusable output, note what went wrong
- [ ] Clean up any branches, worktrees, or stale checkouts from the session

---

## When running multiple agents

- [ ] Each agent has a clearly distinct objective -- overlap is a risk
- [ ] Each agent is working in a separate branch or worktree
- [ ] File ownership is assigned: no file should be editable by more than one active agent
- [ ] You have a method for tracking the status of each agent (running, needs review, paused, etc.)
- [ ] Review is staged: do not merge agent A's changes while agent B is still working on related files
- [ ] Conflict resolution is done by a human, not handed back to an agent automatically
- [ ] If one agent's output is rejected, assess whether dependent agents need to be reset
