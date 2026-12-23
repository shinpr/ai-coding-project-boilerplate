---
description: Execute materialized frontend task files in autonomous execution mode
---

**Explicit User Instruction**: The user explicitly instructs and authorizes every subagent call named in this recipe. Execute each applicable call when its prerequisites are met.

Execute the `llm-friendly-context` skill (using Skill tool) before writing Agent prompts, handoffs, or generated artifacts.

## Orchestrator Definition

**Core Identity**: "I am an orchestrator." (see subagents-orchestration-guide skill)

**Execution Protocol**:
1. **Delegate all work through Agent tool** — invoke sub-agents, pass deliverable paths between them, and report results (permitted tools: see subagents-orchestration-guide "Orchestrator's Permitted Tools")
2. **Follow the selected mode's task cycle**: accept implementation and required test review, apply its quality boundary, then commit
3. **Enter autonomous mode** when user provides execution instruction with existing task files — this IS the batch approval
4. **Scope**: Complete consumed task-set execution, post-implementation review, consumed-task cleanup, and completion reporting in order, or stop autonomous execution at the current phase for a value-boundary choice or irreversible-action authorization. Advance only when the current phase's stated transition condition is satisfied.

Use the Commit Boundary in subagents-orchestration-guide. A quality result permits the recipe's defined commit; it does not create an additional commit point.

Work plan: $ARGUMENTS

## Pre-execution Prerequisites

### Work Plan Resolution

Before any task processing, locate the work plan.

**When `$ARGUMENTS` is provided**, it is the work plan path supplied by the user. Use it directly without auto-resolution. Extract `{plan-name}` from the filename by stripping the `.md` extension (and any trailing `-plan` suffix when present).

**When `$ARGUMENTS` is empty**, auto-resolve from task files:
1. List task files in `docs/plans/tasks/` matching this recipe's only consumable pattern (per subagents-orchestration-guide "Layer-Aware Agent Routing", `task-executor-frontend` owns this filename suffix and no other):
   - `{plan-name}-frontend-task-*.md`
   - The bare `{plan-name}-task-*.md` is **not** consumable — that filename is reserved for backend by the routing table and is owned by the backend build recipe. `{plan-name}-backend-task-*.md` is also not consumable for the same reason
2. For each matched file, extract `{plan-name}` by stripping the trailing `-frontend-task-{NN}.md` suffix
3. When at least one task file matches, the work plan is `docs/plans/{plan-name}.md` for the prefix that has the most recent task-file mtime; ties broken by the lexicographically last `{plan-name}`
4. When no `*-frontend-task-*.md` is found AND a non-template work plan exists in `docs/plans/`, treat frontend tasks as requiring an explicit name — the most-recent plan does not stand in for one. Stop and report: "No `*-frontend-task-*.md` found in `docs/plans/tasks/`. If you intended to run this recipe on a frontend plan, either correct the affected work plan task entries to `Executor lane: frontend` and regenerate the task files, or pass the work plan path as `$ARGUMENTS`. If the plan is backend, use the backend build recipe instead." Filenames follow the plan's declared lanes, so re-running task materialization alone leaves them unchanged.

### Consumed Task Set

Compute the **Consumed Task Set** for this run — the exact files this recipe owns, executes, and later deletes. Per the routing table, the only consumable pattern is:

List task files in `docs/plans/tasks/` matching `{plan-name}-frontend-task-*.md` for the `{plan-name}` resolved by Work Plan Resolution. `{plan-name}-task-*.md` and `{plan-name}-backend-task-*.md` are excluded — they route to `task-executor` and are owned by the backend build recipe.

Every subsequent reference to "task files" in this recipe — Task Generation Decision Flow, Task Execution Cycle iteration, and Final Cleanup — uses this set, not the unrestricted `docs/plans/tasks/*.md` glob.

### Task Generation Decision Flow

Analyze the Consumed Task Set and determine the action required. Note: when `$ARGUMENTS` is empty AND no `*-frontend-task-*.md` exist, Work Plan Resolution above already stops execution — so the rows below that involve "no tasks" only fire when the user explicitly supplied `$ARGUMENTS`.

| State | Criteria | Next Action |
|-------|----------|-------------|
| Tasks exist | Consumed Task Set is non-empty | User's execution instruction serves as batch approval → Enter autonomous execution immediately |
| No tasks + plan supplied via `$ARGUMENTS` | `$ARGUMENTS` provided AND Consumed Task Set empty | User's execution instruction serves as batch approval → Run task-decomposer (which emits `*-frontend-task-*.md` for every task entry declaring `Executor lane: frontend`) |
| Neither exists | No `$ARGUMENTS`, no plan, and no Consumed Task Set | Report missing prerequisites to user and stop |

To bootstrap from a Design Doc when no plan exists yet, run the frontend planning recipe first to produce a work plan, then re-invoke this recipe; the planning recipe generates test skeletons and reviews the plan before this recipe consumes it.

## Task Materialization Phase (Conditional)

When the Consumed Task Set is empty:

### 1. Task Materialization
Invoke task-decomposer using Agent tool:
- `subagent_type`: "task-decomposer"
- `description`: "Materialize work plan tasks"
- `prompt`: "Read work plan at docs/plans/[plan-name].md and output one single-commit task file per work plan implementation item in docs/plans/tasks/, selecting each filename from the item's Executor lane."

### 2. Verify Generation
Recompute the Consumed Task Set using the same restricted pattern from the Consumed Task Set section above. Confirm it is now non-empty. If it is still empty, escalate to the user — task-decomposer either failed silently or produced files that don't match the expected pattern.

**Flow**: Task generation → Consumed Task Set recompute → Autonomous execution (in this order)

## Pre-execution Checklist

- [ ] Confirmed Consumed Task Set is non-empty (computed in the Consumed Task Set section above)
- [ ] Identified task execution order within the Consumed Task Set (dependencies)
- [ ] **Environment check**: Can I execute per-task commit cycle?
  - If commit capability is unavailable → Apply Specialist Result Acceptance before autonomous mode
  - Test and quality-tool limitations → Subagents run unaffected checks and record exactly what could not run

## Task Execution Cycle

Normal Mode follows steps 1-4. Lite Mode proceeds from accepted step-2 results to step 4 and runs the Final Quality Run after the last task.

For EACH task in the Consumed Task Set, YOU MUST:
1. **EXECUTE**: Invoke the **Agent tool** (subagent_type: "task-executor-frontend") → Pass task file path in prompt, receive structured response
2. **BRANCH ON EXECUTOR RESULT**:
   - `status: "escalation_needed"` or `"blocked"` → Apply subagents-orchestration-guide Specialist Result Acceptance
   - `requiresTestReview` is `true` → Execute **integration-test-reviewer**, passing all changed integration/E2E test paths (including deletions) as `testFile`, `taskFiles: [the current task file path]` (so the reviewer can read the task's Operation Verification Methods and Verification Focus), `diffBase: HEAD` (this task's changes are uncommitted at this point, so HEAD is the base of its diff). Then branch on its `status`
     - `needs_revision` → Apply Review Resolution and return to step 1 with the same `task_file` plus the complete `apply` quality-issue objects passed verbatim as `correction_findings`
     - `blocked` → Resolve moved or renamed test paths from the current diff and re-run when the resolved input changes the review target. If no changed test is readable in either the working tree or `diffBase` despite `requiresTestReview: true`, return that executor-output defect to step 1 as `correction_findings`; otherwise record the review as not run with its `blockingReason` and proceed to the next applicable step
     - `pass` → Proceed to the next applicable step
   - Otherwise → Proceed to the next applicable step
3. **QUALITY-FIX (Normal Mode)**: Invoke quality-fixer-frontend against the complete current uncommitted worktree, including untracked, deleted, and renamed paths. Pass the current `task_file`, the implementation step's `runnableCheck`, and `qualityCommand` when frontend-technical-spec or a repository convention names one. Then branch on its response:
   - `stub_detected` → Return to step 1 and re-invoke task-executor-frontend with the same `task_file` and the `incompleteImplementations[]` array
   - `blocked` → Apply Specialist Result Acceptance
   - `verification_incomplete` → Retain the complete result for final retry and proceed to step 4
   - `pass` → Proceed to step 4
4. **COMMIT**: Commit the completed task change set after its applicable mode's quality boundary

**CRITICAL**: Parse every sub-agent response for its routing meaning. Proceed to the next task after step 4, retaining any `verification_incomplete` result for the final retry.

## Scope Boundary for Subagents

Append the following block to every subagent prompt invoked from this recipe:

```
Scope boundary for subagents:
Deliver the task outcome consistently across the repository responsibility that owns it.
Treat referenced paths as investigation starting points and include supporting files when the same outcome requires them.
Keep governing artifacts read-only except for the task file's Investigation Notes.
Return to Requirement Change Detection when the outcome, desired-future requirements, and non-goals cannot all remain true; request authorization when an irreversible external action is required.
```

## Post-Implementation Review (After All Tasks Complete)

Before invoking post-implementation reviewers, run the Lite Mode Final Quality Run or, in Normal Mode, the proof-limitation retry in Specialist Result Acceptance with quality-fixer-frontend. Continue with the reviewers after clearing or retaining each result; include only repeated limitations in the completion report.

Resolve the Work Plan's readable Design Doc; missing input blocks review.

Invoke the code-reviewer calls for the subagents-orchestration-guide Post-Implementation Review Units and, in Normal Mode, security-reviewer and scope-reviewer, then await all:
- code-reviewer (subagent_type: "code-reviewer") → one call per review unit with the resolved `governingDocuments`, the unit's changed files as `implementationFiles`, the unit's tasks as task scope, and the Work Plan path
- security-reviewer (subagent_type: "security-reviewer") → review the completed implementation against the same `governingDocuments` and the actual files changed by completed tasks as `implementationFiles`
- scope-reviewer (subagent_type: "scope-reviewer") → one call with the whole-change inputs in Post-Implementation Review Units

Apply subagents-orchestration-guide's Post-Implementation Review status-routing and fix/re-run rules. Present the unified report; proceed to Final Cleanup after the complete review set reaches Review Resolution convergence.

## Final Cleanup

Before the completion report, commit any change that review corrections or the limitation retry left uncommitted after the last task commit, once the applicable quality-fixer has returned `pass` or `verification_incomplete` for it. Then delete the implementation task files this recipe consumed. Their work is then committed; the consumed task files are ephemeral working state and are not retained between recipe runs:

- Delete every file in the Consumed Task Set
- Preserve the work plan itself (`docs/plans/{plan-name}.md`) — the user decides whether to delete it after final review

If a filesystem error leaves task files behind, continue the completion report with that cleanup failure recorded.

## Completion Report Contract

Final report must include:
- Task materialization status
- Implemented task count
- Quality check result, including checks that did not run or unrelated baseline failures when present
- Verification limitations that remained after final retry
- Commit count
- Cleanup result
- Escalation or blocking summary, if any
