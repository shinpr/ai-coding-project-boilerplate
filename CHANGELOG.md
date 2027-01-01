# Changelog

All notable changes to this project will be documented in this file.

## [2.3.2] - 2027-01-01

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Changed

- The workflow considers existing tests together before adding regression cases. A one-time check can verify a change that does not need lasting coverage.
- A Property annotation describes what must hold. It no longer requires a new integration test or fast-check. Known counterexamples still run every time.
- Reviewers check for tests that reject valid results as well as tests that miss regressions.

### Fixed

- Test planning distinguishes a completed selection with no new cases from a missing prerequisite that prevents selection or generation.
- Japanese agent descriptions containing colons now parse correctly as YAML.
- Test-only work stops and reports product defects instead of changing application code to make a test pass.
- CLI and artifact checks verify the requested result when a successful exit alone is insufficient.

## [2.3.1] - 2026-12-24

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Changed

- Property-based testing guidelines now require checking known counterexamples on every run. Existing tests can cover these cases without a separate unit test for each one.

## [2.3.0] - 2026-12-23

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Added

- After planned work is complete, an independent reviewer checks the whole change for unnecessary requirements, design choices, and maintenance costs. Lite Mode skips this review.

### Changed

- Reviewers can run a focused test or exercise the implementation directly to resolve an important question. The main session weighs the user benefit of optional corrections against their ongoing cost.
- Quality checks address existing defects that make required verification unreliable. A passing retry alone no longer clears a known intermittent failure.
- Design Docs explain what ensures compatibility when an upgrade depends on a transition condition.

### Fixed

- Quoted the Japanese document reviewer's description so its YAML header parses correctly.

## [2.2.24] - 2026-12-17

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Changed

- Design Docs describe each integration once and include UI state and API tables only when the change calls for them.
- Design Docs identify what to verify and the prerequisites for early verification. Work plans assign checks to tasks. Exact commands stay in the design when they support a decision or define the contract under test.
- Quality checks with the same source, scope, and adoption decision can share one entry. The template no longer requires `executable_check` or `passive_constraint` labels.

## [2.2.23] - 2026-12-17

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Fixed

- Integration and E2E reviews check for gaps in planned coverage and tests lost through deletion. Pending cases assigned to later tasks can stay in the same file.
- Work plans schedule each test case when its dependencies are ready. Plan reviewers receive the original skeleton paths to catch missing cases.
- PRD updates follow changed requirements across related documents and preserve existing quality guarantees.

### Changed

- New projects use pnpm 12.29.0 and updated development tools, including Biome 2.6.11, Vite 8.4.4, and Vitest 5.1.2.
- The workflow distinguishes user decisions from agent assumptions and asks about newly discovered recurring costs when existing behavior covers part of a request.
- Test review results no longer include the per-file `reviewBasis` field. Document versions and history entries follow the applicable template and project conventions.

## [2.2.22] - 2026-12-16

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Fixed

- `design-sync` runs once per consistency check. After the document owners correct accepted conflicts, the workflow continues without repeating the comparison. Unresolved corrections are reported as incomplete.
- Review Resolution treats a design choice as binding only where narrowing or removing it would violate a requirement, a preserved contract, or a repository rule.

### Changed

- The `design-sync` report drops `carried_forward_docs`. It still reports how many documents were compared and which sources could not be read.

## [2.2.21] - 2026-12-13

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Fixed

- Code and security reviews now include uncommitted changes and untracked files. Re-reviewers receive the correction diff or affected paths for each applied finding.
- Code re-reviews check whether a fix breaks existing behavior in the affected operation and report direct regressions under the original finding ID.

### Changed

- Task executors look for existing code that makes the same decision and record only candidates that could change the implementation choice.
- Frontend guidance covers operations that outlive a view and tests for transitions that can break expected behavior.

## [2.2.20] - 2026-12-12

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Fixed

- A decision repeated across several Design Docs could generate separate findings, with the implementation impact left outside the finding sent to the author. `design-sync` now groups passages by the decision they require and includes the effect on implementation or testing in each finding. It checks which guarantees still apply when an operation partially fails or data is incomplete.
- Review Resolution now routes an accepted conflict to the author of each Design Doc that needs correction. Both technical designers update misleading instructions where readers encounter them and retain guarantees and rationale that still apply.

### Changed

- The `design-sync` report replaces severity counts, paired source and target fields, and the separate impact section with a description, an evidence list and an effect per finding. The report keeps its two status values, separate counts for documents read and carried forward, access limitations and precedence evidence.
- UI analysis, specification and review now follow affected tasks across existing and changed controls. They check how users identify the target, complete the task and recognize the result. Prototypes remain optional.

## [2.2.19] - 2026-12-10

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Fixed

- The design template asked every Design Doc for an implementation approach and an ordered list of implementation steps, and work-planner, the plan template, and subagents-orchestration-guide had the planner follow them, although work-planner and documentation-criteria give dependency order to the Work Plan. The order was decided twice, and the copy in the Design Doc went stale once the change was built. The template drops Implementation Approach and Technical Dependencies and Implementation Order; Main Components, Integration Points, Prerequisite ADRs, and the Early Verification Point already supply the dependencies the plan orders by. technical-designer, technical-designer-frontend, and document-reviewer name dependencies among the details a design supplies instead of an implementation order, work-planner and the plan template no longer apply an order from the Design Doc, and implementation-approach returns its decision structure in the planning handoff only.

### Changed

- Migration Strategy becomes Existing Data and In-Flight Processing at Upgrade (When Applicable): how the changed code reads records, files, and configuration written by the previous version, and what it does with processing still in flight when it starts. The open-ended heading could collect release steps or merge order, and whatever the Design Doc contains becomes implementation work.
- documentation-criteria says to write only the sections a template defines, even where an existing document has one the template lacks. Design Docs written from the earlier template stay in user repositories, and a new document modeled on one would carry its extra sections forward as work.

## [2.2.18] - 2026-12-09

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Fixed

- design-sync could report a conflict that exists only under a premise neither document states, such as one reading of a term the documents leave open or a possible timing order. Review Resolution applies a confirmed governing-source contradiction regardless of cost, so such a reading became a required design change. The Decision Flow and the classification table also recorded a conflict whenever names matched and values differed, against the Detection Boundary's rule that the two obligations cannot both hold. A conflict is now reported only when both Design Docs establish the shared identity and require obligations that cannot both hold, and each confirmed conflict carries a `reason` that cites both passages. Candidate conflicts, `confidence`, `match_basis`, the per-item extraction output, and the Decision Flow are removed, and the classification criteria name the same shared entity and an incompatible value. `sync_status`, `precedence_evidence`, `[IMPACT]`, and the bounded rerun are unchanged.
- quality-fixer and quality-fixer-frontend listed `resolutionSteps` for each missing prerequisite in a `verification_incomplete` result. No consumer reads the field, and a remedy chosen by the fixer can steer recovery toward work outside the task. The field is removed, and the `stub_detected` example now describes the missing result instead of how to implement it.

## [2.2.17] - 2026-12-01

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Fixed

- Review Resolution confirmed a finding's reported behavior and its effect, but had no condition for a finding that read its source as a stronger commitment than the source makes. Such a finding could be applied as a violated requirement and add mechanisms nobody requested. When a finding relies on a governing source, Review Resolution now judges the behavior against what that passage commits to, under the conditions it covers, and declines a finding that depends on a stronger commitment. Findings that do not rely on a governing source are judged as before.
- document-reviewer and design-sync still proposed corrections, which Review Resolution forwards unchanged with an applied finding. document-reviewer also reported the effect of making the correction, while Review Resolution weighs the effect of leaving the behavior unchanged. In document-reviewer, `effect` replaces `expectedEffect`, the `correction` field is removed, and observations are grouped by basis and cause. In design-sync, `precedence_evidence` replaces the `recommendation` of a confirmed conflict and names the governing source that determines precedence or the evidence needed to resolve it. The candidate `recommendation`, `priority_order`, `suggested_action`, and the rule limiting recommendations are removed, and `affected_implementations` moves from `[RECOMMENDATIONS]` to `[IMPACT]`. The technical designers' sentence about a finding's proposed correction is removed.
- code-verifier grouped locations only when they shared both a cause and a correction, while its `relatedLocations` field and completion check grouped them by cause alone. The extra condition made the verifier consider corrections it does not choose, and one cause could become several discrepancies. Locations that share one cause are now one discrepancy.

## [2.2.16] - 2026-11-29

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Fixed

- integration-test-reviewer still attached the smallest correction that restores the selected proof to every issue as `suggestion`, after 2.2.15 removed the same field from code-reviewer and security-reviewer. "Smallest" is measured from the test as written, so the proposed fix keeps the test's premise and adds to it, and the executor tends to build what the reviewer chose. Each issue now describes its proof gap and the selected claim it leaves unproven, and the `suggestion` field, the improvement-proposal responsibility, and the fix line in the placeholder-assertion note are removed. What counts as an issue, the status rules, and the correction re-review are unchanged.

## [2.2.15] - 2026-11-29

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Fixed

- code-reviewer and security-reviewer attached a smallest sufficient correction to every finding as `suggestion`. Review Resolution forwards an applied finding unchanged, so the executor received the reviewer's fix as the route to follow, although choosing the correction is the executor's job. Findings now describe the problem, its evidence, its basis, and its effect, and the `suggestion` field is removed from both outputs. What counts as a finding, the verdict rules, and the correction re-review are unchanged.

## [2.2.14] - 2026-11-28

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Fixed

- In a correction re-review, code-reviewer, integration-test-reviewer, and security-reviewer marked an applied finding `resolved` when current evidence showed the finding was satisfied or the correction held. Evidence that the original failure would also produce met that condition, so a correction with no effect could pass re-review. An applied finding is now `resolved` only when the evidence distinguishes the corrected behavior from the failure the finding described; for integration-test-reviewer, the current tests must make that distinction. Otherwise the finding stays `maintained` with what the evidence leaves open. The reviewer still chooses the evidence, and declined findings are handled as before.

## [2.2.13] - 2026-11-28

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Fixed

- codebase-analyzer and ui-analyzer asked every focus area for a `risk` and a `decisionEffect`, which gave a possible safeguard the same weight as the observed behavior. An analyzer could then hand the designer a proposed safeguard or a section assignment instead of the behavior and what depends on it. Both fields are removed. A codebase focus area now records existing behavior that the requested change affects and that a caller relies on or a repository contract defines, with what happens today and which caller or contract depends on it. Focus areas in both analyzers group facts the designer or document owner can address with one decision, instead of facts the analyzer expects to share one disposition.

## [2.2.12] - 2026-11-27

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Fixed

- code-reviewer raised a `reliability` finding for any changed-path failure possible under stated conditions, including conditions no supported use reaches. Applying such a finding added a defensive control that code-reviewer's own scope economy check would reject. A `reliability` finding now requires a failure that a supported use can reach and that violates the approved outcome or a preserved contract.

## [2.2.11] - 2026-11-25

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Fixed

- typescript-testing and frontend-typescript-testing listed time, randomness, and environment values as what a test controls, so a test that relied on which concurrent operation finished first, or shared a port or file with a test running beside it, still met the rule. Each test now also controls the order of concurrent work, and passes in isolation, in any order, and alongside the tests the runner executes concurrently with it. integration-test-reviewer's reproducibility check names the same sources.

## [2.2.10] - 2026-11-24

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Changed

- coding-standards judges a change by what remains after it, not the work to reach it: agents take on a larger change when it leaves less to maintain. Implementation effort no longer counts as cost in implementation-approach, codebase analysis, document review, or Review Resolution.
- Code a change adds or extends keeps what a later edit must agree with in one definition, a type, an exhaustive branch, or a failing check, so only valid state combinations can be expressed. A failing compiler, type, or lint check is fixed by changing the structure, not by suppressing it. code-reviewer judges added suppressions, and quality fixers change the flagged code for lint failures and no longer add optional chaining.
- When existing code the change connects to has a problem, such as a fact written in two places or a shape the new case must work around, it is revised in the same change if that leaves the final state simpler. Designers include these revisions in the design and check that every change keeps the outcome, requirements, and non-goals instead of limiting scope to the requirements. Executors reshape a structure the case does not fit.
- Received findings are traced to what produces them, and findings that share a cause are corrected once at that cause. Designers no longer follow a fixed remove, reuse, then add order.
- Task executors find similar implementations through coding-standards' change-boundary guidance instead of five fixed indicators. A frontend class component the change modifies follows the function-component rule when that revision belongs in the change.

### Removed

- `target_paths` and the task file's Target Files and Implementation Steps, which were read as write boundaries.
- `findingsOutsideChange`, `reportedObservations`, and the completion-report item for unhandled findings, which no step acted on.
- coding-standards' anti-pattern lists, Evidence-Bounded Refactoring, and refactoring-technique section; the Design Doc's Data Representation Decision table; and the 5 Whys guideline in implementation-approach.

## [2.2.9] - 2026-11-23

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Fixed

- quality-fixer-frontend detected E2E tests by `*.e2e.test.ts`, which the lane file names (`*.fixture-e2e.test.ts`, `*.service-e2e.test.ts`) never match, so Playwright tests were not run. It now finds them by the names and location in the E2E reference or the repository's Playwright configuration.
- `vitest.config.mjs` excludes `tests/e2e/`, whose Playwright files also matched Vitest's `*.test.ts` pattern. The E2E reference states the same exclusion for projects with their own Vitest config.

### Changed

- coding-standards takes limits, timeouts, and thresholds from an existing requirement, contract, measurement, or repository value, and marks a value with no such source as assumed in a comment.
- Code that branches on the same closed set of values in more than one place types the set as a union of literals, handles each member, and ends with a `never` check, so adding a value fails type checking at every branch.
- Names, keys, paths, closed value sets, and data shapes that several places must agree on are listed as commonalization cases.
- acceptance-test-generator's output example uses the documented test locations (`__tests__/` for integration, `tests/e2e/` for E2E).

## [2.2.8] - 2026-11-20

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Changed

- Work Plan tasks take their verification method and Verification Focus from any governing source they cite, such as a UI Spec, not only the Design Doc. The plan template's verification field now matches the task template.

## [2.2.7] - 2026-11-13

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Changed

- Existing code is found by responsibility as well as by reference: code that already holds the same responsibility may share no name with the change, so it is reached through position, role, input, and purpose. Analyzers, the verifier, executors, and implementation-approach stop once the candidates that could change the result are judged, and a search that finds nothing is not treated as evidence of absence.
- `separate` reuse decisions require evidence of different contracts or change reasons. A second implementation of a responsibility that already has an owner, including one added earlier in the same change, counts as added design surface.
- CLAUDE.md states that the agent owns how the codebase is built and maintains what it leaves behind, alongside the existing rule that the user's outcome, requirements, and non-goals form the value boundary.
- Task executors report problems they observed but left unhandled in `findingsOutsideChange`. Items in work the workflow produced reach the owning code-reviewer as `reportedObservations`, and the rest are listed in the completion report.
- A passed review is re-checked, scoped to the correction's diff, when a correction for another finding invalidates the evidence it relied on. The review recipes follow the same rule.
- Code comments state their reasoning directly instead of referring to documents or sections.
- `check:deps` detects import cycles with Biome's `noImportCycles` rule instead of dpdm, removing the only path to a minimatch version affected by GHSA-g3hv-75wg-m249.

### Removed

- Generic "AI assistant" role lines at the top of agent definitions, the unused Design Doc line in test skeletons, and quality fixers' instructions to record observations that no output field carried.

## [2.2.6] - 2026-11-08

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Changed

- Post-implementation review of a Large change runs one code-reviewer per review unit of Work Plan tasks, at most 3 at a time. Medium changes keep one reviewer.
- code-reviewer judges the changed code and tests against its criteria without inventorying every acceptance criterion; the `acceptanceCriteria` output field is removed.
- code-reviewer, integration-test-reviewer, investigator, verifier, and solver load the frontend rules or frontend testing skill, and the two reviewers read the browser E2E reference before reviewing.
- Agents and recipes name the reference file they depend on (E2E criteria, convergence criteria, document templates) at the step that uses it.
- Task executors implement the behaviors a task delivers instead of iterating task-file checkboxes, and unused progress-tracking rules and the `progressUpdated` output field are removed. Task files list only the test files the Work Plan fixes.

## [2.2.5] - 2026-11-03

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Changed

- Requirements, outcomes, and scope are described by their source instead of as "confirmed"; `confirmed_requirement_context` is renamed to `requirement_context`.
- Evidence from the first codebase analysis that the requirements stop did not present can reopen a requirement once.
- requirement-analyzer returns scope and cost evidence only; the hearing forms the questions.
- Work Plan tasks are limited to repository work. Quality levels the requirements leave unset are selected at the lowest sufficient level and shown at ADR and Design approval.
- Reverse engineering uses the unit inventory as its coverage baseline, with `otherEntryPoints` for capabilities that have no route or public export.
- design-sync reports only incompatible obligations for the same shared entity and records access limitations.
- Fixed counts, size thresholds, and the Rule of Three become decision-relevance rules or review signals.
- Skill optimization checks that required context is available where it is used, that applying or checking a rule keeps its treatment of missing evidence, and that a modification review covers the sources and uses of changed information. skill-creator's BP-001 exception now matches skill-optimization.

## [2.2.4] - 2026-10-22

### Changed

- Requires Node.js 26.12.1+ and updates pnpm to 11.28.7 for security fixes.

## [2.2.3] - 2026-10-22

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Changed

- Design and update-doc flows rerun only the reviewer whose findings were corrected.
- Design Docs exclude release, production, account, and approval work.
- The Design Doc template drops production, staging, rollout, and dashboard examples.
- Requires Node.js 26.12+. Development dependencies are at their latest releases, and TypeScript targets ES2025.

## [2.2.2] - 2026-10-15

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Changed

- Task executors no longer run Red-Green-Refactor for each implementation item. A task delivers its behavior with the tests that prove it, and verification level L2 means those tests pass rather than that new tests were added.
- Code review reads the changed code and tests instead of re-running checks, maps each changed test to the claim it proves, and reports an addition as `scope_excess` when omitting it, narrowing it, or reusing existing code or tests would serve the same result. Tests that prove the same claim twice now surface in review.
- A test can be removed when another retained test fails for every regression it detects.
- acceptance-test-generator adds skeletons to the feature's existing test file for the lane, leaving its tests unchanged, instead of overwriting the file or creating a sibling.

### Removed

- The guidance that unit tests are the most numerous test type, and duplicated test-quality and Playwright structure guidance in integration-e2e-testing.

## [2.2.1] - 2026-10-12

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Changed

- Implementation checks an unverified premise that could invalidate the chosen approach by the cheapest sufficient means before building dependent work on it, and reconsiders the approach when the result contradicts the premise. This covers premises about existing code, library behavior, or data, not only new technology.

### Removed

- The certainty evaluation recorded at the beginning of task files, and the duplicate anti-pattern for optimistic implementation of uncertain technology.

## [2.2.0] - 2026-10-03

Workflow changes apply across English, Japanese, and Simplified Chinese.

### Added

- Lite Mode skips independent design verification, cross-design consistency checks, and separate security review. Planned work uses one final quality run per layer before code review, while focused checks, required test reviews, and approval gates remain.
- Save the project's default with `node scripts/set-workflow-mode.js lite` and restore Normal Mode with `normal`. Project updates retain the saved mode; explicit session selections take precedence.

### Changed

- Document and security re-reviews reconcile prior findings within the boundaries changed by their corrections, with separate initial-review and re-review outputs.
- Final quality runs check committed task changes and all supplied verification methods. Executors continue completed tasks when correction or incomplete implementation items are supplied.

### Removed

- Unused document type wrappers, rollback metadata, and prescribed phase layouts. Plans follow the approved implementation approach, dependencies, and earliest executable verification.

## [2.1.1] - 2026-09-23

### Changed

- **Effect-weighed review resolution** (agents, commands, skills) — Discretionary review findings are applied only when leaving them unchanged has a material effect that outweighs the cost of the response, and review can remove a mechanism a Design Doc selected when the confirmed outcome does not need it. Reviewer and checker results return `pass` instead of `approved`. Applied across en/ja/zh-CN.
- **User-owned requirement wording** (agents, commands, skills) — requirement-analyzer returns repository evidence only, requests are classified from the user's own wording, and an explicitly selected option counts as the user's answer. Applied across en/ja/zh-CN.

### Fixed

- **Workflow handoffs** (agents, commands, skills) — Corrected missing or mismatched inputs and results across reverse-engineering, review, planning, diagnosis, and skill creation, the implement recipe loads requirement-convergence before the requirements hearing, and quality checks now report required proof that cannot run as `verification_incomplete`. Applied across en/ja/zh-CN.

### Removed

- **Work-generating rules** (agents, commands, skills) — Removed re-approval and blanket stop rules in build recipes, the optional test-skeleton question in planning, fixed discovery and coverage quotas, mandatory impact reports, and stale security detection patterns. Applied across en/ja/zh-CN.

## [2.1.0] - 2026-09-12

### Added

- **Evidenced simplification candidates** (agents, commands, skills) — Codebase and UI analysis report changes that can be omitted while the confirmed outcome still holds, and the scope-confirmation stop presents each candidate with the condition that keeps it valid. Applied across en/ja/zh-CN.

### Changed

- **Convergent review and verification** (agents, commands, skills) — A reviewer that returned a passing result is never re-run, re-runs are limited to the reviewer owning a corrected finding, and code-verifier and design-sync accept prior feedback so a rerun rechecks only what the correction changed. Applied across en/ja/zh-CN.
- **Workflow entry and commit points** (commands, skills) — Flows start at the phase the user requested instead of rechecking earlier approval records, commits are authorized by `approved` or `verification_incomplete` at recipe-defined commit points, and post-review corrections are committed before cleanup. Applied across en/ja/zh-CN.
- **Aligned verification contracts** (agents, commands, skills) — Verification levels follow implementation-approach, integration and E2E tests run once their proof boundary and dependencies are executable, quality gates verify the direct-scope path, and a type assertion is judged by whether a runtime check or existing contract backs it rather than by how often it appears. Applied across en/ja/zh-CN.

### Removed

- **rule-advisor lineage** (breaking; agents, commands, skills, tooling) — Removed the rule-advisor agent, the task-analyzer skill and its skills index, and the index validator with its pre-commit hook and npm script; skill descriptions already drive selection. The `/sync-skills` command is no longer available. Applied across en/ja/zh-CN.
- **Redundant process restatements** (agents, commands) — Removed execution-gate text where an explicit per-skill mapping already states the same thing, the obsolete rule-advisor subagent constraint, diagnosis problem-type classification with its blocking hearing, and count-based limits on PRD assumptions and questions. Applied across en/ja/zh-CN.

## [2.0.2] - 2026-09-06

### Changed

- **LLM maintenance baseline** — Strengthened Biome contract checks, expanded lint and test type-check coverage, pinned Biome, consolidated strict TypeScript settings with declaration checking, and clarified existing type-safety guidance across en/ja/zh-CN.

## [2.0.1] - 2026-09-04

### Fixed

- **Prototype-backed UI specifications** — Clarified binding/reference handling, required display value sources without enumerating volatile visual attributes, and kept UI Spec-driven data contracts complete across en/ja/zh-CN.

## [2.0.0] - 2026-09-01

### Added

- **Simplified Chinese support** — Added complete Simplified Chinese variants of the Claude instructions, commands, agents, skills, and user guides, including project creation, language switching, and update support.

### Changed

- **Cross-language prompt quality** — Aligned English, Japanese, and Simplified Chinese prompt contracts, references, terminology, and machine-readable values, and removed context that violated command, agent, and skill dependency boundaries.
- **pnpm by default** — Migrated repository tooling and newly generated projects to pnpm, including CI, hooks, dependency policy, setup guidance, and the committed lockfile. Existing project updates retain their current package manager.
- **Versioning documentation** — Removed declarations that this changelog follows external versioning and changelog conventions.

## [1.28.0] - 2026-08-28

### Changed

- **Repository quality standards in project context** (commands, agents, skills) — `/project-inject` now records evidence-backed, user-confirmed quality standards in `project-context`, so implementation and review use the same repository-specific acceptance criteria. Applied across en/ja and documented across en/ja/zh-CN.
- **Value-boundary autonomy** (CLAUDE, agents, commands, skills) — Technical design, contract, architecture, dependency, persistence, and implementation conflicts are resolved within the workflow while confirmed outcomes, desired-future requirements, and non-goals remain intact. User interaction is reserved for value-boundary conflicts and irreversible external actions. Applied across en/ja.
- **Focused review and verification routing** (agents, commands, skills) — Reviewers return only evidence-backed must-fix findings, correction handoffs preserve reviewer evidence, and unavailable verification is retained, retried once before final review, and reported without blocking unrelated work. Applied across en/ja; review documentation updated across en/ja/zh-CN.

## [1.27.5] - 2026-08-24

### Changed

- **Evidence-bounded design convergence** (CLAUDE, agents, commands, skills) — Design and review now retain confirmed scope and the selected design, compare total complexity, verify decision-changing premises with one bounded probe per premise, and end exhausted-evidence paths without retry loops or user escalation. PRDs keep confirmed exclusions in Out of Scope while speculative signals remain transient. Applied across en/ja.

## [1.27.4] - 2026-08-19

### Changed

- **Current toolchain and behavior-focused testing** — Updated the starter baseline to TypeScript 7, Node.js 24 LTS, npm 12, and current development tools; removed bundled coverage reporting and metric-driven testing guidance. Applied across en/ja.

## [1.27.3] - 2026-08-18

### Changed

- **Work-proportional Claude workflows** (CLAUDE, agents, commands, skills) — Replaced obsolete task-tool tracking with outcome gates and bounded recipe-declared subagent authorization, and made skill creation and review converge through BP-009, evidence-guided procedure, compression-first content, and explicit finding dispositions. Applied across en/ja.
- **Starter-kit documentation** — Refocused the README on setup, updates, repository contents, workflow behavior, and common entry points. Applied across en/ja.
- **Development dependencies** — Updated Vitest, Vite, and TSX to patched releases.

## [1.27.2] - 2026-08-09

### Changed

- **Evidence-driven autonomous workflows** (skills, agents, commands) — Workflow decisions now use governing sources, repository ownership, observable changes, and proof obligations instead of fixed file-count, iteration, ROI, and template constraints. Correction review advances only with changed artifacts or new evidence, and quality limitations reach final reports. Applied across en/ja.

## [1.27.1] - 2026-08-08

### Changed

- **Scale and ADR routing follow decision burden** (skills, agents, commands) — Structural Scale replaces file-count thresholds, and an ADR is created only when a decision point passes both the Choice and Durability filters. Qualifying ADRs are written and reviewed as one batch before the Design Doc. Applied across en/ja.
- **Reviewers return one routing signal and one correction list** (agents, commands) — `integration-test-reviewer` reports `status` with `qualityIssues` as its only fix list, `security-reviewer` reports `confirmed_risk` and `defense_gap` only, and `code-verifier` reports evidence-backed discrepancies. `/review` presents Review Resolution dispositions instead of a per-finding route choice. Applied across en/ja.
- **Executors resolve local ambiguity instead of escalating** (agents, commands) — reuse decisions and dependency-version ambiguity are settled and recorded by the executor, missing task files and stale investigation targets resolve the moved path first, and a test review that stays blocked is recorded as not run so the run continues. Applied across en/ja.
- **Work skills carry criteria, not artifact structure** (skills, agents) — testing and coding skills state self-contained judgment criteria; the agent that reads a Design Doc or UI Spec owns the mapping from its sections. Applied across en/ja.

### Removed

- **Scale escalation conditions and option quotas** (skills) — the enumerated ADR creation conditions, the three-option ADR minimum, and file-count scale bands are gone. Applied across en/ja.
- **Duplicate routing and unreachable branches** (commands, skills, agents) — the `/review` route table and its c/d/s prompt, `code-verifier`'s `verbose` parameter, and the work-plan Phase 0 branch that no producer creates. Applied across en/ja.

## [1.27.0] - 2026-08-05

### Added

- **Review Resolution contract** (skills, agents, commands) — a new `subagents-orchestration-guide` reference defines `apply` / `decline` / `user_decision_required` per finding, verbatim hand-off of applied findings, `prior_feedback` reconciliation, and the convergence and escalation conditions. The four reviewers gain a correction re-review scoped to the findings they received. Applied across en/ja.

### Changed

- **Plans cite sources instead of copying them** (skills, agents, commands) — work plans and task files carry Governing Sources, Operation Verification Methods, and an optional Verification Focus; the traceability, reference-contract, failure-mode, ADR-binding, connection-map, and proof-obligation tables are gone. Task decomposition becomes a one-to-one hand-off, and executors accept an explicit prompt as execution scope. Applied across en/ja.
- **Review scoring dropped** (agents, commands) — compliance percentages, review scores, and `approved_with_conditions` give way to verdicts stated as conditions on the remaining findings. The orchestration guide keeps only the signal to branch on and the action each value selects. Applied across en/ja.

### Removed

- **`/prepare-implementation`** (commands) — **BREAKING**: its readiness criteria read plan sections this release removes. Use `/plan` to create and review a work plan, or `/build` to execute an approved one. Small scale now produces no work plan and no task file. Applied across en/ja.

## [1.26.0] - 2026-08-01

### Added

- **Requirement convergence before design** (skills, agents, commands) — a new `requirement-convergence` skill separates the outcome a change must produce from the requirements proposed to reach it, labels each requirement `current-state` / `desired-future` / `speculative`, records user-authored non-goals, and bands cost from structure rather than behavior. `requirement-analyzer` judges the four fields with readiness labels, the orchestrator runs the hearing at the requirements stop point, and the record persists to the PRD's Success Criteria and Future / Out of Scope or to the Design Doc's new Requirement Convergence section. Structural Escalation raises the confirmed scale to Medium at minimum whenever an ADR Creation Condition applies, so a two-file contract change no longer skips the Design Doc and work plan. Applied across en/ja.

### Changed

- **Work plan owns task boundaries** (skills, agents, commands) — task granularity is decided once, in the work plan, from implementation outcome, rollback boundary, and executor lane instead of file counts. Each entry carries a stable `Phase X Task Y` ID; materialization emits exactly one task file per entry and keys every plan-to-task propagation on `Source Work Plan Task` instead of matching by name. Applied across en/ja.
- **Leaner planning and review surface** (skills, agents, commands) — dropped the plan-side First-Pass Risk Coverage machinery, since `security-reviewer` already enumerates irreversible operations itself; removed `security-reviewer`'s unused `workPlan` input; and cut reviewer gates, checklist echoes, and clarifications that restated rules held elsewhere. Skills state their criteria inline rather than pointing at other skills. Applied across en/ja.

## [1.25.6] - 2026-07-30

### Fixed

- **Agent hand-off contracts** (agents, commands, skills) — closed defects where a producer and its consumers disagreed on the field to read. `integration-test-reviewer` reports `verdict.decision`, but four consumers branched on a bare `status` whose enum could never match, and its `requiredFixes` was defined outside the single-JSON-object contract; `code-verifier`'s verdict is `summary.status`, not the per-finding `discrepancies[].status` the orchestration guide pointed at; `blocked` verdicts fell through to the next stage instead of escalating; consolidated fix task files leaked into `docs/plans/` across runs; design-side `document-reviewer` calls omitted `doc_type`, silently skipping the DesignDoc gates; and `quality-fixer` / `-frontend` used Grep without declaring it. Applied across en/ja.

### Changed

- **Contracts carried end to end** (agents, commands, skills) — ported the hand-off concepts that have a local requirement and a live consumer, wiring producer, orchestrator and consumer together rather than adding local rules: `taskFiles`, `qualityCommand`, `diffBase`, `review_context`, `workPlan`, `unresolved_input` split into requirement-decision vs implementation-detail so an agent stops instead of settling an undecided product question, `proofObligationCoverage` resolved per task across files, irreversible-operation risk coverage copied verbatim from plan through task to review, Route Parity for shared mutations, and Capability Probe postconditions. Design Convergence stays owned by the Design Doc; the executor only checks correspondence. Applied across en/ja.
- **Leaner skills** (skills) — removed framework call shapes the model already knows (Vitest, RTL, Playwright, MSW), `Pick`/`satisfies` typing examples, and directory trees written for human scanning, keeping only token contracts other agents parse. Rules now state the required behavior instead of a prohibition, with the authorizing condition kept where one exists. Net 165 fewer lines across en/ja.

## [1.25.5] - 2026-07-26

### Changed

- **Design Convergence replaces Minimal Surface Alternatives** (skills, agents, commands) — design converges on the smallest surface that delivers the current outcome: `implementation-approach` Phase 2 records Direct MVP, Failed Items, Adopted Additions, and Rejected Additions, and one subtraction test replaces the former conditional gate, comparison table, and tiebreaker ranking. Failed Items admit only current requirements, verified constraints, observed in-scope problems, and evidence-backed material risks, so speculative edge cases no longer justify new surface. Quality fixes stay within the current task scope, and PRDs converge on MVP / Future / Out of Scope. Net 90 fewer lines with no added decision branches. Applied across en/ja.

## [1.25.4] - 2026-07-19

### Changed

- **Evidence-driven skill execution guidance** (skills) — made pure skills more self-contained and deterministic with repository-backed prerequisite detection, explicit phase and completion evidence, risk-aware task sizing, bounded verification loops, clearer test-boundary and ROI rules, and aligned natural Japanese translations. Applied across en/ja.

## [1.25.3] - 2026-07-16

### Added

- **Adopted design validity review** (agents, commands) — `document-reviewer` now checks that a Design Doc's adopted design actually satisfies the confirmed requirements and decisions. It gains `requirements_verbatim` / `confirmed_decisions` inputs, an effective-requirements derivation step (apply the confirmed decisions to the verbatim requirements), a `confirmed_decisions` clause in the LLM-facing clarity check, an Adopted design validity check block (each effective requirement is reachable by an adopted flow or backed by design/verification evidence; producer/consumer, side-effect ownership, and reused-component contracts are verified), and a matching Self-Validation entry. `design` / `front-design` wire the confirmed scope and user answers into the Design Doc review and pass them to the technical designer. Applied across en/ja.

### Changed

- **Leaner skill generation and review** (skills, agents) — refined `skill-optimization` and its `skill-creator` / `skill-reviewer` agents so generated and reviewed skills come out less over-constrained and easier to follow: vague wording is clarified with the least-restrictive option that still adds the needed precision, examples default to the minimal necessary set instead of forced variety, context guidance also removes duplicated or distracting material, decomposed steps must state an observable completion output and the condition to proceed, and uncertainty is handled by stopping for the specific evidence or decision required. Applied across en/ja.

## [1.25.2] - 2026-07-07

### Added

- **Behavioral claim verification** (agents, skills) — Design Docs now back the behavioral/factual claims they rely on but do not themselves define — framework/library defaults, capabilities assumed already provided, features assumed already implemented — with evidence at design time, or bind them to a follow-up. `technical-designer` / `-frontend` gain a Behavioral Claim Verification step (Gate 1) that records each material claim in a new Agreement Checklist "Assumed Behaviors" slot: evidence + `Confirmed: Yes`, or `Confirmed: No` with a matching Risks and Mitigation row propagated downstream as `verify at [step or artifact]`; a framework/library default requires the official doc paired with the resolved package version. Routing defers to the Fact Disposition Table (Codebase Analysis facts) and Cross-Layer Assumptions (prior-layer claims). `document-reviewer` gains a matching evidence check (`important` / `feasibility`). Incidentally trimmed redundant skill cues, the Change Impact example, and duplicated Fact Disposition prose. Applied across en/ja.

## [1.25.1] - 2026-06-29

### Added

- **Unimplemented-dependency handling** (agents) — `task-executor` / `-frontend` gain a rule for a dependency the task requires that is absent or unimplemented: it is a stop condition only when preserving the required contract needs it and no local, reversible construct (a vertical slice, or a contract-preserving stub/adapter scoped to the Target Files) can stand in. The required contract is established from an already-read source first — a missing `Dependencies:` deliverable whose contract no read source defines escalates as `design_compliance_violation`; one or more interchangeable constructs proceed with the integration handoff recorded in Investigation Notes; no viable construct, or constructs that differ on an architectural trade-off, escalate (reusing the existing escalation type, no new enum). Applied across en/ja.

## [1.25.0] - 2026-06-25

### Added

- **LLM-friendly context skill** (agents, skills, commands) — added the `llm-friendly-context` skill so prompts, handoffs, and generated artifacts state explicit inputs, output structure, success criteria, decisions, and blocking unresolved items, wired into the 11 artifact-producing agents and invoked by the 15 orchestrator commands before they construct Agent prompts, handoffs, or generated artifacts. `document-reviewer` gains an LLM-facing artifact clarity check (`clarity` category); `task-decomposer` gains self-checks for unresolved alternatives/optional behavior, placeholder output, commit-boundary viability, and decision preservation, and records resolved choices and blocking unresolved items in a new `Decisions and Unresolved Items` task-template section. The redundant task-decomposer recap section was trimmed losslessly. Applied across en/ja.

## [1.24.2] - 2026-06-23

### Added

- **Failure-mode and spec-completeness coverage** (agents, skills) — added a ninth domain-independent failure category (`missing-sort-key ordering`), a mode × branch AC-expansion step in technical design, and reset/clear state captured as a `state-lifecycle-negative` contract. Failure Mode Checklist categories now propagate from the work plan to task Proof Obligations and are verified in review (`code-reviewer`, `integration-test-reviewer`), with a deterministic fallback when task files are absent so AC-less obligations are not silently treated as verified. Applied across en/ja.

## [1.24.1] - 2026-06-21

### Changed

- **Skill rule consistency** (skills) — resolved conflicting rules across skills: aligned the ADR file-count matrix with the automation rule in `documentation-criteria`, unified the comment policy (code-first, comment the "why") between `coding-standards` and `typescript-rules`, and added the Error Boundary exception to the class-component rule in `frontend-technical-spec`. Applied across en/ja.

## [1.24.0] - 2026-06-18

### Added

- **Observable-contract propagation** (agents, skills) — Design Doc binding observable values (column/label order, derived-display rules, state-lifecycle negatives) and serialized boundaries (Serialized Format + Consumer Parse Rule) now travel verbatim across plan → task → executor → review, enforced by the executor exit gate, `document-reviewer`, and `code-reviewer` (`dd_violation`). Mirrors the existing ADR Bindings lane.

### Changed

- **Japanese parity and naturalness** — localized the above into ja, plus a corpus-wide Japanese naturalness and terminology pass across agents, skills, and commands (acceptance criteria unified to 受入条件 (AC) → AC).
- **Self-contained prompts** (agents, skills) — worker agents and skills no longer reference other agents or skills by name (en/ja); the orchestration layer (commands, `subagents-orchestration-guide`, `task-analyzer`) is unchanged.

## [1.23.5] - 2026-06-14

### Changed

- **Adjacent-case sweep** (agents, skills) — bug-fix / regression / state-change / boundary-change tasks carry a `Change Category` that drives a scoped sweep of sibling cases sharing the change's path, contract, state, or boundary: `task-decomposer` extends Investigation Targets, `task-executor` / `-frontend` fold in-scope residuals into tests and escalate confirmed out-of-scope siblings, `code-reviewer` adds an `adjacent_residual` finding (with optional `taskFiles` input and a self-classification fallback), and `verifier` / `solver` trace adjacent cases. Applied across en/ja.
- **Frontend rules modernization** (skills) — `frontend-typescript-rules` adopts bundler-agnostic env access (Vite / Next.js / CRA prefixes), React Compiler-aware memoization, a `useEffect` race/cleanup guard, RSC Server/Client boundary guidance, and a project-defined bundle budget in place of a fixed size.
- **Coverage reframed as a signal** (agents, skills) — coverage is a diagnostic signal rather than a target (Goodhart's Law), with any threshold deferred to the project's CI config; removed an invented standard label and a dangling ADR reference across the testing/spec skills.

## [1.23.4] - 2026-06-09

### Changed

- **Implementation Readiness gate → optional preflight** (agents, commands, skills) — The work plan no longer carries an `Implementation Readiness` marker and the build / front-build / implement recipes no longer halt on it. Verifying a plan is implementable end-to-end is now an optional, user-invoked preflight via `prepare-implementation`, which presents its Readiness Report in-session (instead of persisting it into the plan or promoting a header marker) and records committed Phase 0 tasks as done so `task-decomposer` does not regenerate them. `plan` surfaces the preflight as a conditional suggestion; `subagents-orchestration-guide` describes it as optional. Applied across en/ja.
- **Test skeletons stay green under static gates** (agents, skills) — `acceptance-test-generator` and `integration-e2e-testing` bound skeleton generation so a committed skeleton imports only the test framework (no module under test, assertions, or mocks); the implementing task adds executable code alongside the implementation, keeping a freshly committed skeleton green under typecheck / compile / test-load gates.
- **Removed decorative emojis** (agents, commands) — Stripped pictographic emojis from prompt files and simplified `task-executor` progress states to `[ ] → [x]`. Functional symbols (`[ ]` / `[x]` checkboxes, `→` flow arrows, check / cross marks) are retained.

## [1.23.3] - 2026-06-06

### Added

- **Requirement-boundary fidelity gates** (agents) — Behavior changes are specified, proven, and verified at the requirement boundaries where regressions hide (a behavior can hold on the main path while regressing on a separate branch / state / input / lifecycle / fallback dimension). `technical-designer` / `-frontend` draft each AC value-first and expand it across requirement boundaries before scoping; `acceptance-test-generator` records a boundary-path proof obligation so the generated test traverses the path that would otherwise stay green through a regression; `task-executor` / `-frontend` add a Step 4 Core Mechanism Preservation Check that escalates `design_compliance_violation` when a required mechanism would be replaced by a weaker substitute or is infeasible; `code-reviewer` verifies boundary-path evidence, core-mechanism preservation, and publication-boundary state at AC verification

### Changed

- **technical-designer prompt trimming** (agents) — Compressed the Gate Ordering section to a single serial-gate line, with gate membership and applicability conditions retained in each subsection's `[Gate N — ...]` heading; removed the inline React implementation sample from `technical-designer-frontend` in favor of the loaded `frontend-typescript-rules` skill
- **Frontend skill alignment across en/ja** (skills) — `frontend-typescript-rules` is a rules-first, self-contained rewrite (thresholds, boundary type safety, component/state rules, and `Result` / `AppError` / Error Boundary idioms; generic syntax examples and `React.FC` dropped); `frontend-typescript-testing` unifies the en/ja structure, routes E2E to `references/e2e.md`, and uses MSW v2 (`http` / `HttpResponse`); `frontend-technical-spec` uses the `VITE_` prefix for client-exposed environment variables

## [1.23.2] - 2026-06-01

### Added

- **Proof-quality review gate** (agents, skills) — Verification is raised from "tests exist" to "tests prove the claim's primary failure mode." `acceptance-test-generator` emits `Primary failure mode` / `Proof obligation` annotations on every skeleton; `work-planner`, `task-decomposer`, plan-template, and task-template carry per-claim Proof Obligations into task files; `integration-test-reviewer` adds a Claim Proof Adequacy check with a `proof_insufficient` issue type; `code-reviewer` requires AC-coverage tests to turn red under the recorded primary failure mode and exercise the claimed boundary directly
- **Planning-fidelity review gate** (agents, commands, skills) — The work plan now gets the same automated review the Design Doc does, before implementation starts. `document-reviewer` gains a `WorkPlan` doc_type semantic gate (Design-to-Plan traceability, early-verification placement, real-boundary coverage, Failure Mode Checklist, Review Scope) with a verdict mapping and a `design_doc` input; `work-planner` and plan-template add a Proof Strategy, Review Scope, and Failure Mode Checklist; the plan / front-plan recipes review the plan and self-heal `needs_revision` (re-plan and re-review) while escalating `rejected`; front-build reviews a plan it creates from a Design Doc before decomposition; `subagents-orchestration-guide` wires WorkPlan review into the Medium/Large planning flow and moves the `document-reviewer` output contract to `verdict.decision`

## [1.23.1] - 2026-05-28

### Added

- **Acceptance evidence discipline** (agents, skills) — Substance check rejects cited test evidence that is hollow (skipped, TODO-only, always-true, or 0-match). `task-executor` reports `runnableCheck.substance` / `substanceIssue`; `quality-fixer` gates on it and routes unrecoverable hollow tests via `stub_detected` with new `incompleteImplementations[].type` (`missing_logic` / `hollow_test`). `code-reviewer` §3-3 and `integration-test-reviewer` add matching inspection criteria
- **`test_environment_not_ready` escalation** (agents, skills) — `task-executor` / `-frontend` escalate with a typed reason when the required test toolchain is unavailable. Registered in `subagents-orchestration-guide`
- **Frontend executor symmetry** (agents) — `task-executor-frontend` gains Reference Representativeness (IF-THEN by repository-wide file count) and `dependency_version_uncertain` escalation, matching the backend executor

### Changed

- **Reference Representativeness rule** (agents, skills) — Rewritten as explicit IF-THEN (3+ adopt / 1-2 investigate canonical-vs-legacy / 0 justify) so a canonical pattern with only 1-2 nearby files can still be adopted instead of being forced to escalate
- **Frontend quality-fixer guidance** (agents) — Replace obsolete patterns (manual `cleanup()`, snapshot-first thinking) with current RTL practice (auto-cleanup, behavior assertions over snapshots, mock at the existing network boundary)
- **Prompt tightening** (agents, skills) — Compressed Similar Function / Component Duplication Check; removed redundant Special Considerations (`code-reviewer`) and Important Principles (`quality-fixer`); added a Policy References hub to Fix Execution Policy; split `quality-fixer` `blocked` example into Variant A (specification conflict) and Variant B (missing prerequisites); `subagents-orchestration-guide` task-executor Output and quality-fixer Input contracts updated to carry `runnableCheck` through

## [1.23.0] - 2026-05-22

### Added

- **ui-analyzer agent** (agents) — Read-only UI fact-gathering agent for frontend design and adjustment preparation. Reads the `project-context` skill's External Resources section, fetches external sources (design origin, design system, guidelines, visual verification environment) via MCP or URL, and analyzes the existing UI codebase across twelve steps (component structure, props/variant patterns, CSS layout, state × display matrix, display conditions, i18n, accessibility, generated-artifact readiness, candidate write set). Outputs a single consolidated UI context JSON consumed by `ui-spec-designer` and `technical-designer-frontend`; design decisions and code modifications are out of scope. Registered in `subagents-orchestration-guide` and wired into the front-design recipe as a dedicated UI fact-gathering step
- **ADR binding decision propagation** (agents, commands, skills) — Implementation-binding ADR decisions now flow end to end. `work-planner` resolves referenced ADRs and builds an ADR Bindings table mapping each binding decision (classified on one of five axes: placement, dependency direction, contract/schema shape, data flow, persistence) to the tasks it constrains. `task-decomposer` propagates matching rows into each task file's Binding Decisions section. `task-executor` and `task-executor-frontend` run a Binding Decision Check before the TDD cycle and re-evaluate it at the Exit Gate, escalating `binding_decision_violation` when a planned or final implementation violates a decision. plan-template and task-template carry the new sections
- **Standards Identification for frontend technical design** (agents) — `technical-designer-frontend` gains a Gate 0 Standards Identification subsection (project standards classified explicit/implicit, quality assurance mechanisms classified adopted/noted), aligning the frontend designer with the backend `technical-designer`
- **Completion Report Contract for build recipes** (commands) — build / front-build replace the prose Output Example with an explicit completion-report contract enumerating required fields (task decomposition status, implemented task count, quality check result, commit count, cleanup result, escalation/blocking summary)

### Changed

- **Codebase-first linear design recipes** (commands) — design and front-design are reworked into a fixed linear flow with no orchestrator branching. The flow starts from a lightweight scope bootstrap (locating seed files) → `codebase-analyzer` → user scope confirmation → design document creation → verification chain. When the design involves an architecture decision, an ADR is created as a prerequisite to the Design Doc rather than a substitute for it; the Design Doc and the full verification chain (`code-verifier` → `document-reviewer` → `design-sync`) always run. `design-sync` runs before the final user approval, consistent with the Workflow Overview
- **Design-to-Plan Traceability: Design Doc column** (skills) — The traceability table gains a `Design Doc` column so downstream task generation resolves the source design document unambiguously; `task-decomposer` propagates the resolved (Design Doc, DD Section) pair into task Investigation Targets
- **Prompt context trimming for reviewer and designer agents** (agents) — Redundant or duplicated sections removed from code-reviewer, code-verifier, document-reviewer, technical-designer, and technical-designer-frontend without behavior loss. document-reviewer's Step 5 Self-Validation is upgraded to a blocking gate that re-verifies Gate 0 / Gate 1 coverage before output

## [1.22.1] - 2026-05-16

### Added

- **Minimal Surface Alternatives design gate** (agents, skills) — Gate-1 sub-gate for `technical-designer` and `technical-designer-frontend` requiring each new maintenance-surface-bearing element (persistent state; public-contract elements or cross-boundary fields/props; behavioral modes/flags/variants; reusable abstractions or component splits) to be evaluated against subtractive alternatives via a 5-step procedure: Fix Requirements (referencing the Design Doc, PRD, or UI Spec by AC ID, AC heading, EARS clause, or constraint ID) → Diverge with at least one subtractive alternative → Compare in a context-adaptive table → Converge on the smallest surface using a 5-column resolution priority → Record Rejected Alternatives. Context-specific in-scope sets distinguish backend (fields crossing module/service boundaries, concept/mode/flag) from frontend (ownership boundary crossings — public API props of exported reusable components, Context values, state lifted across ownership boundaries — plus props/modes/variants that change observable behavior). `document-reviewer` enforces section existence at Gate 0 and per-element quality at Gate 1 (AC reference present, subtractive alternative present, rationale anchored to a current requirement smaller alternatives fail to cover, rejected log present). `code-reviewer` escalates when implementation introduces in-scope elements absent from the Design Doc's section. `technical-designer` Reverse-Engineer Mode skips the gate (documenting existing elements, not introducing new ones)
- **Minimum Surface for Required Coverage principle** (skills) — New `coding-standards` Basic Principle, distinct from YAGNI: YAGNI is a time-axis check (refuse work for future-only needs); this principle constrains surface area at a fixed coverage point. Adoption is justified by naming a current requirement or constraint that smaller alternatives fail to cover; value-based arguments (reusable, future-ready, convenient for implementation) serve as tiebreakers only
- **Design Doc template: Minimal Surface Alternatives and Future Extensibility sections** (skills) — `design-template.md` gains a per-element 5-step output template (fixed requirements, alternatives table with column-name adaptation guidance for backend/frontend contexts, resolution priority for selecting "smallest", selection rationale, rejected alternatives log) and a Future Extensibility section recording capabilities excluded from the current design surface (Deferred possibilities tied to a current requirement, Intentional limitations, Extension points limited to existing interfaces with named current consumers). The two sections are distinguished by record granularity — Step 5 records element-level rejections, Future Extensibility records capability-level exclusions
- **CLAUDE.md Scope Discipline rule** (project rules) — New section in `CLAUDE.md` defining how to keep edits within the user's specified scope

### Changed

- **`documentation-criteria` Design Doc Includes list** (skills) — Adds "Minimal Surface Alternatives" as required Design Doc content when introducing maintenance-surface elements, keeping the required-content list in sync with `document-reviewer` enforcement

## [1.22.0] - 2026-05-10

### Added

- **External Resources section in project-context skill** (skills) — Captures access methods for resources outside the repository (design source, design system, schema source, secret store, IaC source, deployment trigger) across four domains: frontend, backend, API contract, infrastructure. Each domain reference (`references/external-resources-{frontend,backend,api,infra}.md`) defines four structured axes plus a self-declaration phase. Per-axis output schema records three fields: Source type, Location, Access method. Multiple-instance and cross-axis-reference rules cover primary/analytics splits and resources shared across domains
- **Template-driven /project-inject command** (commands) — Section catalog and hearing protocol live in `.claude/skills/project-context/references/template.md`; new dimensions are added by editing the template. Section-level hearing supports five dispositions (`add` / `keep` / `update` / `remove` / `skip`) for incremental updates without re-running the full flow. Vagueness rejection filter sends back subjective rules for measurable rephrasing during hearing

### Changed

- **project-context skill scope** (skills) — Expanded from domain constraints / development phase / directory conventions to also cover external-resource access methods. Description frontmatter advertises all four axes with explicit "Use when" trigger phrases (session start, project structure check, domain rules, external resources). Configured SKILL.md is shaped by /project-inject from the catalog; unconfigured stub ships as a minimal one-line invitation to run /project-inject
- **skills-index validator: dynamic-content skills allowed** (tooling) — `scripts/check-skills-index.mjs` treats yaml entries with no sections as dynamic content (logged, skipped) rather than failing. Releases the prior implicit requirement that every skill have at least one static section, removing the need for stub-padding workarounds for skills whose content is populated at runtime

## [1.21.0] - 2026-05-03

### Added

- **prepare-implementation recipe** (commands) — New optional readiness phase between work-plan approval and the build/implement phase. Verifies five readiness criteria (Verification Strategy references, E2E preconditions, Phase 1 observability, UI rendering surface, local lane procedure), generates Phase 0 prep tasks through the standard 4-step cycle when gaps exist, and exits no-op when readiness is already satisfied. Routes prep-only targets (`docs/**`, `scripts/**`, `tests/fixtures/**`, `tests/e2e/data/**`) to the backend executor; mixed/unrecognized targets escalate. Persists `## Implementation Readiness Report` into the work plan body and promotes the header marker to `ready` or `escalated`
- **Implementation Readiness gate** (agents, commands) — work-planner emits `Implementation Readiness: pending` in the plan header for medium/large scale. build / front-build / implement read the marker and halt-and-confirm via AskUserQuestion when the status is `pending` or `escalated`. subagents-orchestration-guide describes the marker contract abstractly (values: `pending` | `ready` | `escalated`)
- **E2E lane split (fixture-e2e / service-integration-e2e)** (agents, skills) — fixture-e2e: browser harness with mocked backend / fixture-driven state, MAX 3 per feature, runs alongside the UI feature phase, ROI ≥ 20 floor for non-reserved slots. service-integration-e2e: against a running local stack, MAX 1-2 per feature, executed only in the final phase, ROI > 50 beyond the reserved slot. acceptance-test-generator output schema replaces `generatedFiles.e2e` with `generatedFiles.{integration, fixtureE2e, serviceE2e}`; `e2eAbsenceReason` becomes a per-lane object whose enum is lane-specific (`no_real_service_dependency` is service-lane-only). work-planner E2E gap check evaluates each lane independently. integration-e2e-testing skill, e2e-design reference, and frontend-typescript-testing/references/e2e updated with lane definitions, ROI thresholds by lane, and Fixture-Based Backend patterns (`page.route()` interception, fixture loaders)
- **UI Spec Component → Task Mapping** (agents, skills) — work-planner produces a UI Spec Component → Task Mapping table when a UI Spec is among the inputs. task-decomposer propagates matching component sections (with state hints) into each task's Investigation Targets. ui-spec-designer enforces component heading uniqueness with a disambiguation rule. plan-template / ui-spec-template carry the new sections
- **Connection Map** (agents, skills) — work-planner produces a Connection Map table when implementation crosses runtime/deployment boundaries (with strict inclusion criteria — separate processes, serialized contract, observable failure signal — and explicit exclusion of in-process imports). task-decomposer propagates boundary context to implementation tasks on each side via Investigation Targets and a "Boundary Context" note
- **Per-finding routing in review recipes** (commands) — review / front-review Step 4 changes from a single fix-all toggle to per-finding routing: `c` (code-side fix), `d` (design-side update), `s` (skip), with an "accept all recommended" default offer. New Step 5d invokes technical-designer (update mode) → document-reviewer → design-sync (when multiple Design Docs exist) before code-side fixes. Recommendation rule keys off existing code-reviewer schema only (`acceptanceCriteria` status, `identifierMismatches` rename pattern, `qualityFindings` categories) — no fuzzy intent inference. Early exit when verdict is `pass` and all finding arrays are empty
- **Consumed Task Set restriction** (commands) — build / front-build / implement compute a restricted Consumed Task Set excluding prep, overview, completion, review-fix, and integration-test patterns. Layer-aware consumption per the routing table: build owns `*-task-*` and `*-backend-task-*`; front-build owns only `*-frontend-task-*`. `$ARGUMENTS` takes priority over auto-resolution. Auto-resolution to most-recent plan requires positive backend-signal verification (Target Files match backend markers, Design Doc filename identifies as backend, or title/objective explicitly says backend) AND zero frontend signals; otherwise stops and asks for `$ARGUMENTS`
- **Final Cleanup pattern** (commands) — Each task-creating recipe (build / front-build / implement / review / front-review / add-integration-tests / prepare-implementation) deletes its consumed task files at completion. implement is scale-agnostic and cleans all three layer patterns
- **subagents-orchestration-guide: Orchestrator's Permitted Tools subsection** (skills) — Explicit table of orchestrator-permitted tools (Agent / AskUserQuestion / TaskCreate / TaskUpdate / Bash / Read) with the constraint that all implementation work is performed by subagents
- **subagents-orchestration-guide: Implementation Readiness Marker subsection** (skills) — Documents the marker contract abstractly (values, producer, consumer) with the explicit note that promotion beyond `pending` and consumption before execution are external orchestration concerns
- **scripts/check-skills-index.mjs** (tooling) — Deterministic consistency checker that walks every entry in `.claude/skills-{en,ja}/task-analyzer/references/skills-index.yaml`, extracts H2 headings from each corresponding `SKILL.md`, and exits non-zero on any order or text mismatch. Scope is narrow (sections are deterministic; tags / typical-use remain manual). Wired as `npm run check:skills-index` and registered in `.husky/pre-commit`

### Changed

- **acceptance-test-generator: lane-aware ROI selection** (agents) — Phase 3 push-down analysis adds a lane assignment step (default fixture-e2e for UI journeys; promote to service-integration-e2e only when verification depends on real cross-service behavior). Phase 4 selection algorithm reserves slots per lane (fixture-e2e reserved for any user-facing journey; service-integration-e2e reserved only when real cross-service correctness is required) and applies per-lane ROI gates. Generation Report contract expanded to per-lane fields with a per-lane absence-reason matrix
- **work-planner: scale-aware readiness emission and lane-aware test placement** (agents) — Header MUST include `Implementation Readiness: pending` for medium/large. E2E gap check evaluates fixture-e2e and service-integration-e2e independently. Test placement rules split into integration / fixture-e2e (alongside UI feature phase) / service-integration-e2e (final phase only). Quality Checklist gains UI Spec Component → Task Mapping, Connection Map, and the readiness-marker entry
- **task-decomposer: layer-aware naming convention clarified** (agents) — Bare `*-task-*` is reserved for backend single-layer per Layer-Aware Agent Routing. Frontend single-layer must use `*-frontend-task-*`. Multi-layer uses both `*-backend-task-*` and `*-frontend-task-*`. Investigation Targets gain rows for frontend component implementation, frontend integration / fixture-e2e tests, and cross-package boundary implementation. UI Spec Propagation and Connection Map Propagation sections describe how table rows flow into task files
- **subagents-orchestration-guide: per-lane test info routing and security-reviewer fix runbook** (skills) — acceptance-test-generator → work-planner handover documents per-lane paths and absence reasons plus timing guidance. The security-reviewer row replaces the prior cross-recipe reference with an inline runbook (consolidated fix task file → routed executor in Fix Mode → quality-fixer → re-invoke security-reviewer; on `blocked`, escalate)
- **plan-template: Implementation Readiness header line and new section blocks** (skills) — Header carries the readiness marker on its own line for medium/large scale so downstream parsers extract a bare status (small scale uses task-template instead). New `## UI Spec Component → Task Mapping` and `## Connection Map` sections with reference-key rules and gap status semantics
- **ui-spec-template: component heading uniqueness call-out** (skills) — `### Component: [ComponentName]` (Japanese: `### コンポーネント: [ComponentName]`) carries a uniqueness rule that downstream agents reference components by exact heading text
- **All command files: $ARGUMENTS-honoring resolution** (commands) — When `$ARGUMENTS` is provided it is used directly. Auto-resolution from task files is the fallback; the resolution table cleanly separates `$ARGUMENTS`-supplied paths from layer-verified auto-resolved paths. front-build stops rather than auto-fallback when only frontend tasks are missing
- **integration-e2e-testing: ROI thresholds by lane** (skills) — Replaces the single E2E threshold with a per-lane table. Reserved slot rules apply per lane and override the threshold; below-floor candidates beyond the reserved slot are not emitted (budget intentionally unfilled rather than padded with low-value tests). Includes worked examples for both lanes
- **frontend-typescript-testing/references/e2e: lane selection guidance** (skills) — New Lane Selection table maps each lane to its backend setup and applicable patterns. Fixture-Based Backend (fixture-e2e) section documents `page.route()` interception and fixture loader patterns. E2E Environment Prerequisites section now explicitly scopes to service-integration-e2e
- **Dependency direction enforcement** (skills) — subagents-orchestration-guide no longer names specific recipes in the security-reviewer row; the actionable runbook is inline. acceptance-test-generator, task-decomposer, ui-spec-designer, work-planner reference cross-cutting concerns abstractly via guide section names

### Fixed

- **skills-index drift between yaml and SKILL.md headings** (tooling) — pre-commit `check:skills-index` catches future drift before commit. All 26 skills (13 en + 13 ja) currently consistent
- **Dangling section references in command files** (commands) — Command files referencing `subagents-orchestration-guide "Orchestrator's Permitted Tools"` resolve to a real section in the guide
- **acceptance-test-generator integration test example budget header** (agents) — Updated from the pre-lane-split `Budget Used: 2/3 integration, 0/2 E2E` to the new schema (`2/3 integration, 0/3 fixture-e2e, 0/2 service-integration-e2e`)
- **front-build orphan command line** (commands) — Removed an isolated `! ls -la docs/plans/*.md | head -10` left between the Scope Boundary block and the autonomous-mode prompt
- **frontend-typescript-testing/references/e2e Skeleton Comment Format** (skills) — Skeleton format requires the `@lane:` annotation and shows lane-specific `@dependency` choices (`full-ui (mocked backend)` for fixture-e2e, `full-system` for service-integration-e2e), matching the lane contract

## [1.20.9] - 2026-05-01

### Added

- **task-executor / -frontend: Fix Mode** (agents) — New optional `requiredFixes` and `incompleteImplementations` input parameters trigger Fix Mode. In Fix Mode the executor drives work from fix items instead of task file checkboxes, skips the `task_already_completed` gate, extends the allowed file list with each item's `file_path` (path) or `location` (parsed as `file[:line]`, file part only), and leaves task checkboxes unchanged. Outcomes recorded in `changeSummary`. Exit Gate validates Fresh Mode checkbox completion AND Fix Mode item coverage
- **task-executor / -frontend: File Scope Constraint** (agents) — Allowed file list built explicitly from Target Files entries plus the task file, the referenced work plan, `Provides:` deliverable paths, and (in Fix Mode) fix item file paths. Modifications outside this set escalate as `out_of_scope_file` with `details.file_path` / `allowed_list` / `modification_reason`
- **task-executor / -frontend: Investigation Notes persistence** (agents) — Step 2 appends observations from each Investigation Target to the task file's `## Investigation Notes` section before implementation. Exit Gate references the recorded notes as the consistency check baseline
- **task-executor / -frontend: Phase Entry Gate / Step Completion Gates separation** (agents) — Phase Entry Gate now covers only true preconditions (skills loaded, task_file resolution input). Mid-flow conditions (task file content readable, uncompleted checkboxes, Target Files extracted, Investigation Targets read) move to Step 1 / Step 2 Completion Gates. New Exit Gate runs immediately before final JSON output
- **task-executor / -frontend: granular `escalation_type` enum** (agents) — `task_file_not_found`, `task_already_completed`, `target_files_missing`, and `out_of_scope_file` added alongside existing types. Each carries a typed details payload via the common envelope and per-type contract table in Structured Response Specification
- **security-reviewer: `suspected_risk` category and confidence-aware status routing** (agents) — Findings whose exploitability is uncertain or partially mitigated downgrade from `confirmed_risk` to `suspected_risk` (with `confidence` and rationale) instead of being discarded. High-confidence `suspected_risk` on primary input boundaries (auth, input boundaries, data persistence) routes the response to `blocked` for human investigation. `requiredFixes` remains code-level only
- **security-reviewer: structured `requiredFixes` items** (agents) — Each entry now carries `{location, issue, fix}` with `location` parseable as `file[:line]` so downstream Fix Mode can extend its allowed file list correctly
- **quality-fixer / -frontend: `filesModified` primary scope** (agents) — New optional input parameter passes the implementation step's write set as the primary scope for stub-detection. Falls back to `git diff HEAD` when absent. Prevents cross-task false positives when multiple commits accumulate in the working tree
- **technical-designer / -frontend: Gate 0 / 1 / 2 / 3 ordering** (agents) — Mandatory Process Before Design Doc Creation reorganized into four serial gates (Inputs and Standards / Existing State Analysis / Design Decisions / Impact Documentation). Each subsection annotated with its gate number; subsection order matches gate order
- **subagents-orchestration-guide: scale-aware Small Scale flow** (skills) — Small Scale (1-2 files) flow now declares that work-planner emits a single task-template-format file directly under `docs/plans/tasks/` and that path is what task-executor receives as `task_file`. Document Requirement table Small row carries the same contract
- **work-planner: `scale` input parameter and Output Mode by Scale table** (agents) — `scale: small | medium | large` controls output: `small` produces a single task-template-format file under `docs/plans/tasks/` (no separate plan + decomposition); `medium` / `large` produce a plan-template-format work plan under `docs/plans/`. Step 7 branches accordingly
- **All JSON-returning agents: Output Protocol section** (agents) — Single-sentence directive that the final message is exactly one JSON object matching the schema below (begins with `{`, ends with `}`, no code fence) and that progress text appears only in earlier messages
- **Self-Validation [BLOCKING — before output] sections** (agents) — Replaces former `## Output Self-Check` blocks across JSON-returning agents. Includes return-to-step recovery rule when any item is unsatisfied
- **subagents-orchestration-guide: explicit subagent prompt construction rules** (skills) — Two new rules: subagents see only the Agent tool prompt and files they read (so paths, prior JSON, parameters, scope constraints must be injected explicitly); every `[placeholder]` in the call examples must be replaced with concrete values before invoking the Agent tool
- **task-template: `## Investigation Notes` section** (skills) — New section between Investigation Targets and Implementation Steps. Implementation observations are appended here before implementation begins

### Changed

- **Recipes: Fix Mode wiring across the orchestration cycle** (commands) — `needs_revision` and `stub_detected` re-runs now route through executor Fix Mode with the same `task_file` and `requiredFixes[]` / `incompleteImplementations[]` array. quality-fixer invocations always pass the upstream step's `filesModified` array (with `git diff HEAD` fallback when omitted). Applied to build / front-build / implement / review / front-review / add-integration-tests
- **Recipes: consolidated fix task file pattern for cross-task verifier outputs** (commands) — Post-implementation Fix cycle and security-reviewer needs_revision route now create a consolidated fix task file (`docs/plans/tasks/post-impl-fixes-YYYYMMDD.md` / `security-fixes-YYYYMMDD.md`) whose Target Files cover every file referenced by all verifier outputs (parsed as `file[:line]`, file part only). Verifier outputs normalized into a unified `requiredFixes[]` before invoking task-executor: `security-reviewer.requiredFixes[]` passes through; `code-verifier.discrepancies[]` converts to `{location, issue, fix}` with planned-target fallback when `codeLocation` is `null`
- **task-executor / -frontend: progress checkbox update conditional on file existence** (agents) — Task file is always updated; work plan and overall design are updated only when the corresponding files exist. At small scale only the task file exists, so the other two are skipped without escalation
- **technical-designer / -frontend: Fact Disposition prose to 4-row table** (agents) — Disposition selection criteria (preserve / transform / remove / out-of-scope) reorganized into a table with columns for "when to use", "rationale must state", and "review-time mismatch flag". All four categories preserved
- **technical-designer / -frontend: Implementation Approach Decision and AC guidelines tables** (agents) — Strategy selection (Vertical / Horizontal / Hybrid) and Verification Strategy by `design_type` rendered as tables. Acceptance Criteria Include / Exclude lists rendered as a 7-row table
- **quality-fixer / -frontend: Output Format compression** (agents) — Four full per-status JSON examples replaced by a common envelope plus per-status field table plus one minimal example. Mermaid Fix Determination Flow removed (duplicated Fix Execution Policy). Debugging Hints and Correct Fix Patterns consolidated into a single Anti-patterns table
- **task-executor / -frontend: Escalation Response common trunk** (agents) — Six full JSON examples replaced by a common envelope plus per-type contract table plus one minimal example
- **All agents: Task Registration wording** (agents) — "first 'Confirm skill constraints', final 'Verify skill fidelity'" replaced with "first task 'Map preloaded skills to applicable concrete rules' and final task 'Verify the mapped rules before final JSON' (or 'before producing the final output' for document-producing agents)"
- **Recipes: Scope Boundary for Subagents replaces MANDATORY suffix** (commands) — Old "[SYSTEM CONSTRAINT] within X skill scope" suffix replaced with a positive scope-boundary block (operate within task scope and referenced files; use loaded skills; escalate when out of scope). Inline per command, no centralization
- **subagents-orchestration-guide: Subagent I/O table updates** (skills) — task-executor row carries the full `escalation_type` enum and Fix Mode signal description; quality-fixer row documents `filesModified`; integration-test-reviewer / security-reviewer rows describe Fix Mode routing (security-reviewer routes through a consolidated fix task file)
- **task-decomposer: English canonical headings in generated tasks** (agents) — Task Structuring step explicitly instructs use of task-template's English headings (`## Target Files`, `## Investigation Targets`, `## Implementation Steps (TDD: Red-Green-Refactor)`, `## Quality Assurance Mechanisms`, `## Operation Verification Methods`, `## Completion Criteria`) with a note that headings are not translated, so executor extraction stays consistent across language environments
- **task-template: machine-read identifiers preserved as English** (skills) — Section headings and `Metadata:` keys (`Dependencies:`, `Provides:`, `Size:`, `Deliverable:`) kept as English so executor parsing remains language-independent. Body prose remains natural Japanese
- **Japanese routing markers in agent frontmatter** (agents) — "Use when / Use PROACTIVELY / MUST BE USED PROACTIVELY" rendered as "使用するシーン: / 積極的に使用するシーン: / 必ず積極的に使用するシーン:" in JA agents; keyword pairs that aid routing preserved
- **Japanese terminology in commands and skills** (commands, skills) — Standardized JA renderings: `step N` → ステップN; `cross-layer` → レイヤー横断; `Layer-Aware Agent Routing` → レイヤー別エージェントルーティング; `INVOKE` → 呼び出す; `consolidated fix task file` → 統合修正タスクファイル; `stub-detection` → 未完成実装検出
- **Six largest agent files compressed** (agents) — task-executor / -frontend, quality-fixer / -frontend, technical-designer / -frontend reduced in length. All decision criteria, `escalation_type` enum, Fix Mode contract, Gate ordering, and JSON schemas preserved

### Fixed

- **subagents-orchestration-guide: acceptance-test-generator I/O row restored to full contract** (skills) — Row carries `budgetUsage`, `integration: path|null` (was `string`), `e2eAbsenceReason` enum values (`no_multi_step_journey | below_threshold_user_confirmed`), and the "verify files exist" instruction
- **task-executor / -frontend: typo** (agents) — テスト嚗空化 → テスト空洞化 in Step 2 Quality Standard Violation Check
- **Japanese content cleanup** (agents, commands, skills) — Legacy "JSON format is mandatory" boilerplate, "Output Self-Check" sections, "Final response is the JSON output" checklist items, and prior Task Registration wording removed (superseded by the Output Protocol / Self-Validation [BLOCKING] structure also added this release). Spacing around inline contract terms (`ルーティング先のexecutor`, `executorをFix Mode`, `task-template を用いて 統合`) tightened

## [1.20.8] - 2026-04-17

### Added

- **codebase-analyzer: Fact Disposition targets in focusAreas** (agents) — Step 4 enumerates existing facts within change scope. Schema expanded with `fact_id` (format: `<primary-file-path>:<symbol>`), `evidence` (single-form reference string), `factsToAddress` (designer checklist), and `relatedFiles` fields. Cross-layer canonical anchor rule: shared types/schemas/APIs referenced from multiple layers anchor `fact_id` to the canonical source file so per-layer analysis runs produce matching identifiers for the same concept. Priority ordering (branching outcomes > external contracts > domain invariants) with cardinality target 5-15 and explicit overflow handling
- **technical-designer: Fact Disposition Table section** (agents) — Required when Codebase Analysis input is provided. Six-column table (Fact ID / Focus Area / Disposition / Rationale / Evidence / Related Files) with one row per `focusArea`. Dispositions: `preserve` / `transform` / `remove` / `out-of-scope` with specific selection criteria and rationale content guidance per value. Applied to both technical-designer and technical-designer-frontend
- **document-reviewer: Fact Disposition coverage and semantic alignment checks** (agents) — New `codebase_analysis` input parameter. Gate 0 verifies Fact Disposition Table section presence. Gate 1 verifies row-level coverage of every `focusArea`, verbatim carry-through of `fact_id` / `evidence` / `relatedFiles`, and rationale-disposition semantic alignment using whole-phrase judgment with valid/invalid example patterns per disposition
- **design-sync: Disposition conflict detection** (agents) — New extraction target for Fact Disposition Table rows as `(fact_id, disposition)` pairs. Critical conflict type detects same `fact_id` across documents carrying different `disposition` values. Detection scope explicitly documented: same-layer cross-DD conflicts and cross-layer conflicts sharing a common anchor file
- **code-reviewer: Step 4-1 disposition implementation verification** (agents) — Post-implementation verification per disposition row. `remove` rows: cited symbol absent from production code path. `transform` rows: observable behavior matches rationale. `preserve` rows: observable behavior unchanged from pre-change state. `out-of-scope` rows: cited files not modified in the implementation diff. Mismatches produce `dd_violation` findings with specific rationale
- **Cross-Layer Orchestration: serial backend-first flow with symmetric review gates** (skills) — Sequence updated to Backend design → verify → review → Frontend design → verify → review → design-sync. Both document-reviewer invocations carry `[Stop on critical issues]` to block structural defect propagation to the next layer. Backend verification output passed to the frontend designer as `prior_layer_verification`
- **technical-designer-frontend: formal cross-layer inputs** (agents) — Required Information section adds Reviewed Prior-Layer Design Doc, Prior-Layer Review Findings, and Prior-Layer Verification as optional cross-layer-only inputs with explicit usage guidance
- **Cross-Layer Assumptions mechanism** (agents, skills) — Designers record prior-layer claims the design must depend on when those claims remain unverified. Format: `- [claim]: [justification]; verify at [target]`. document-reviewer validates presence (when prior-layer dependencies exist) and verification-target presence per entry. design-template section added
- **Design Doc template: Fact Disposition Table** (skills) — Six-column template added between Code Inspection Evidence and Design sections. L1/L2/L3 inline definition ("verification granularity tiers") added for self-documenting terminology

### Changed

- **Rationale-disposition alignment: semantic judgment over substring matching** (agents) — document-reviewer evaluates rationale as whole phrases against disposition semantics with valid/invalid example patterns per disposition. Eliminates false-positive risk where valid preserve phrasing (e.g., "no change", "unchanged") would have triggered on substring matches. Writer-side guidance in technical-designer and design-template updated symmetrically across all four dispositions
- **Agent-to-agent and skill-to-skill decoupling** (agents, skills) — Direct agent name references replaced with artifact names, passive voice, or parameter names across 52 agent files. Dead skill pointers (references to skills not loaded in the reading context) removed or neutralized across skill files. In-context references that aid precision are preserved (e.g., `task-analyzer` routing table)
- **Scope clarifiers for delegated work** (agents) — Cross-document consistency checks in technical-designer update mode explicitly marked "out of scope for this agent" to remove ambiguity about delegation

### Removed

- **Redundant CLAUDE.md context statement from all subagents** (agents) — Removed "Operates in an independent context without CLAUDE.md principles, executing autonomously until task completion." from 25 EN + 25 JA agent files. Subagents invoked via the Agent tool receive only their own system prompt, environment details, and frontmatter-declared skills — the parent's CLAUDE.md / project memory does not load. The removed statement restated the platform default and added no guidance. `rule-advisor` retains the description-level `(CLAUDE.md required process)` note since it references the caller's obligation, not its own context.

## [1.20.7] - 2026-04-12

### Added

- **codebase-analyzer: Quality assurance mechanism discovery** (agents) — New Step 4 item identifies linters, CI checks, schema validators, and domain-specific constraints (naming conventions, length limits, format requirements) covering affected files. New `qualityAssurance` output section with `mechanisms[]` and `domainConstraints[]`
- **technical-designer: QA mechanism identification in Standards Gate** (agents) — New step evaluates discovered mechanisms as `adopted` (enforced during implementation) or `noted` (observed, not adopted with reason). Recorded in Design Doc "Quality Assurance Mechanisms" section
- **work-planner: QA mechanism extraction and propagation** (agents) — Extracts adopted mechanisms from Design Doc and includes them in work plan header for downstream task reference
- **task-decomposer: File-coverage-based mechanism propagation** (agents) — Deterministic rule matches mechanisms to tasks by file path overlap (exact match or directory prefix). Project-wide mechanisms included in every task
- **quality-fixer: Task file input and mechanism-aware detection** (agents) — New `task_file` optional input parameter. Supplementary detection reads task file QA mechanisms, splits by type: `executable_check` added to command list, `passive_constraint` verified via Grep/file inspection after quality phases. New `taskFileMechanisms` output field. Applied to both quality-fixer and quality-fixer-frontend
- **task-executor: Reference Representativeness check** (agents) — Per-adoption verification with concrete thresholds (≥3 files across different directories = representative). New `dependency_version_uncertain` escalation type when repository-wide verification is insufficient
- **coding-standards: Reference Representativeness section** (skills) — IF-THEN criteria for verifying patterns, APIs, and dependencies before adoption. Failure mode documented. Pattern 5 extended with representativeness check reference
- **technical-spec: Quality Assurance Mechanism Awareness** (skills) — New section before Quality Check Requirements for identifying domain-specific quality mechanisms before executing standard phases
- **Documentation templates: QA Mechanisms sections** (skills) — Design template, plan template, and task template extended with Quality Assurance Mechanisms sections. Mechanism type (`executable_check` / `passive_constraint`) explicitly distinguished
- **Orchestration: task_file passing and updated response specs** (commands/skills) — build, front-build, implement commands always pass task file path to quality-fixer. Orchestration guide updated with `qualityAssurance` in codebase-analyzer handoff, `dependency_version_uncertain` escalation type, and `task_file` input documentation

## [1.20.6] - 2026-04-10

### Added

- **quality-fixer: Incomplete implementation detection gate** (agents) — New blocking Step 1 reviews uncommitted diffs for stub/placeholder code (TODO markers, hardcoded returns, empty bodies) before any quality checks run. Returns `stub_detected` status with structured response; orchestrator routes back to task-executor for completion. Applied to both quality-fixer and quality-fixer-frontend
- **quality-fixer: stub_detected branch handling** (commands/skills) — All consuming commands (build, front-build, implement, add-integration-tests) and orchestration guide updated with `stub_detected` routing in the 4-step task cycle
- **design-sync: Match Basis Rules with confidence levels** (agents) — Replaced "Same Concept Criteria" with structured match rules. High confidence (exact_string, explicit_alias) produces confirmed conflicts; medium confidence (same_endpoint_role, same_integration_role, same_ac_slot) produces candidate conflicts with required structural evidence. Output split into CONFIRMED_CONFLICTS and CANDIDATE_CONFLICTS sections
- **code-verifier: Literal identifier referential integrity** (agents) — New evidence rule verifies that concrete identifiers in documents (paths, endpoints, type names, config keys) have corresponding codebase definitions. Single authoritative definition sufficient for high confidence (exception to 2-source rule)
- **technical-designer: Dependency Inventory for update mode** (agents) — Required step before document modification: extract literal identifiers from update scope, verify against codebase and Accepted ADRs, output structured inventory with conflict flags. Applied to both technical-designer and technical-designer-frontend
- **investigator: Execution path mapping and node-by-node fault check** (agents) — Replaced hypothesis model with failure point model. New Step 3 traces execution paths per symptom (pathMap); new Step 4 checks each node for faults with explicit criteria and checkStatus (supported/weakened/blocked/not_reached). Multiple failure points preserved across layers
- **verifier: Path coverage check and independent failure point evaluation** (agents) — Replaced ACH (alternative hypothesis generation + single-winner selection) with coverage-based verification. New Step 4 checks pathMap completeness; Step 6 evaluates each failure point independently with failurePointRelationships. Coverage assessment (sufficient/partial/insufficient) replaces confidence (high/medium/low)
- **solver: Coverage-based recommendation strategy** (agents) — Accepts confirmedFailurePoints and coverageAssessment instead of causes and confidence. Failure points with blocked/not_reached status routed to residualRisks. Bash tool added
- **diagnose: Coverage gate before solver** (commands) — New Step 4 blocks solver invocation until coverageAssessment=sufficient. Insufficient/partial loops back to investigator (max 2 iterations) before offering user choice to proceed
- **acceptance-test-generator: Reserved E2E slot for user-facing journeys** (agents) — Multi-step user journey definition added with 3 conditions and user-facing vs service-internal classification. Budget enforcement reserves 1 E2E slot for user-facing journeys regardless of ROI threshold
- **integration-e2e-testing: Multi-Step User Journey definition** (skills) — System-type-specific boundary definitions (Web/Mobile/CLI/API), classification scope for reserved slot vs normal ROI path vs E2E Gap Check
- **work-planner: E2E Gap Check** (agents) — Warns when no E2E skeletons provided and Design Doc contains user-facing multi-step journey. Skipped when e2eAbsenceReason is provided from upstream
- **documentation-criteria: UI Spec in skill description** (skills) — Added UI Spec to skill description trigger for improved routing precision

### Changed

- **acceptance-test-generator: ROI calculation fix** (agents) — Removed cost division from ROI formula (was mathematically broken — E2E could never reach threshold). Raw score (0-120) now used for same-type ranking. Push-down analysis preserves E2E candidates that are part of multi-step journeys
- **acceptance-test-generator: Nullable E2E contract** (agents/commands/skills) — generatedFiles.e2e is now nullable with e2eAbsenceReason. Contract propagated through plan, front-plan, implement, and orchestration guide. 3 Generation Report patterns (e2e emitted / e2e null / both null)
- **design-sync: sync_status contract alignment** (skills) — Orchestration guide updated from synced/conflicts_found to NO_CONFLICTS/CONFLICTS_FOUND matching design-sync actual output
- **quality-fixer: blocked condition logic** (agents) — Fixed AND/OR logic inversion in Japanese version. All 3 conditions must be simultaneously met (multiple valid fixes AND business judgment required AND all confirmation methods exhausted)
- **quality-fixer: Task-scoped stub detection** (agents) — git diff HEAD scoped to task-relevant files when orchestrator provides file list, preventing false positives from unrelated changes in multi-change branches
- **PRD template: Sequential AC IDs** (skills) — AC format changed from flat `AC:` to sequential IDs (AC-001, AC-002, ...) for downstream traceability. Template shows 1-requirement-multiple-AC pattern
- **UI Spec template: Semantic design tokens** (skills) — Flat token table replaced with semantic sub-sections (Color Roles, Typography Hierarchy, Spacing Scale, Elevation, Border Radius). Responsive Behavior table replaces flat breakpoint list. State x Display Matrix expanded with concrete component references

## [1.20.5] - 2026-04-06

### Added

- **work-planner: Design-to-Plan Traceability** (agents) — New Step 5 scans all DD sections and extracts technical requirements into five categories (impl-target, connection-switching, contract-change, verification, prerequisite). Each item is mapped to a covering task in a Traceability table. Items without a covering task are marked as `gap` with mandatory justification; the plan remains in draft status until all gaps are user-confirmed
- **plan-template: Design-to-Plan Traceability section** (skills) — Traceability table template with sample rows for both `covered` and `gap` entries, category value definitions, and gap status definitions
- **design-template: Interface Change Matrix** (skills) — New section after Change Impact Map documenting existing-to-new interface mappings with conversion requirements and compatibility methods
- **design-template: Verification Method column** (skills) — Integration Points List expanded with Verification Method column to explicitly capture how each switching point is verified
- **orchestration-guide: Gap handling for work-planner handoff** (skills) — Orchestrator must present gap entries to user, keep plan in draft until confirmed, and block downstream agents (task-decomposer, etc.) until all gaps are resolved. Unjustified gaps are errors returned to work-planner

### Changed

- **work-planner: Output Policy gap exception** (agents) — Added explicit exception to the immediate-output policy: plans containing `gap` entries are output as draft and require user confirmation before finalizing
- **work-planner: Category table simplified** (agents) — Removed Task Requirement column (redundant with Traceability table's Category column). Category values now use short codes (impl-target, etc.) matching the Traceability table directly
- **orchestration-guide: technical-designer → work-planner handoff deduplicated** (skills) — Replaced inline category descriptions with reference to work-planner Step 5, establishing work-planner as single source of truth for category definitions

## [1.20.4] - 2026-04-05

### Added

- **codebase-analyzer: Deep call chain tracing** (agents) — Replaced shallow public-interface-only extraction with full-depth analysis. All visibility levels (public, private, internal) are now extracted with recursive call chain tracing within modules. External dependencies are traced to public interface only. Chains exceeding 10 unique functions record the remainder in `limitations`
- **codebase-analyzer: Data transformation pipeline detection** (agents) — New `dataTransformationPipelines` output field traces step-by-step input→output mapping for requirement-relevant entry points, including external resource lookups (master tables, config, constants) that modify output values
- **codebase-analyzer: `visibility` field in output schema** (agents) — `existingElements` schema now includes `visibility` (public/private/internal) and `method` as a category option, matching the expanded extraction requirements
- **technical-designer: Output comparison requirement** (agents) — Designs that replace or modify existing behavior must define a concrete output comparison method (identical input, expected output fields, diff method). When codebase analysis provides `dataTransformationPipelines`, each pipeline step must be covered
- **technical-designer: Early verification exception clause** (agents) — Default early verification point for replacements/modifications is output comparison. Exception: when primary risk is not behavioral equivalence (e.g., schema compatibility, integration contract), specify alternative target and document why output comparison is deferred
- **document-reviewer: Output comparison check** (agents) — Missing output comparison for changes that replace or modify existing behavior → `critical` issue. Uncovered `dataTransformationPipelines` steps → `important` issue
- **design-template: Output Comparison section** (skills) — New section under Verification Strategy for behavioral equivalence verification: comparison input, expected output fields, diff method, and transformation pipeline coverage
- **orchestration-guide: Pipeline bridge** (skills) — codebase-analyzer → technical-designer bridge now passes `dataTransformationPipelines` to inform Verification Strategy in addition to Existing Codebase Analysis

### Changed

- **technical-designer: Full method inventory** (agents) — Removed "about 5 important ones if over 10" limit. Now requires listing every public method with full signatures to prevent investigation shortcuts that lead to incomplete design documents

## [1.20.3] - 2026-04-04

### Added

- **code-reviewer: Identifier Verification** — Extract identifier specifications (resource names, endpoint paths, config keys, schema names) from Design Doc and verify exact string match against implementation. Added `identifierMatchRate` and `identifierVerification[]` to output schema
- **code-reviewer: Evidence-Based Confidence** — Multi-source evidence collection (primary: implementation, secondary: tests, tertiary: config/types) with high/medium/low confidence per AC. Added `evidence_source` field to track tool provenance per determination
- **code-reviewer: Finding Classification** — Quality findings categorized as `dd_violation`/`maintainability`/`reliability`/`coverage_gap` with category-specific rationale requirements. Output Self-Check ensures every finding cites file:line and tool name
- **Post-Implementation Verification** (commands, skills) — `build` and `front-build` now run code-verifier and security-reviewer in parallel after all tasks complete. Pass/fail criteria defined in orchestration guide with max 2 fix cycles before escalation
- **front-design: Workflow Overview** — ASCII flow diagram showing the full design pipeline with stop points
- **front-design: Completion Criteria** — Explicit checklist of required steps before design phase is complete
- **front-design: design-sync step** — Added Step 4 for cross-document consistency verification before final approval
- **ADR template: Architecture Impact section** — Documents how the decision affects existing components, dependencies, and constraints
- **ADR template: Rejected status** — Added to status options alongside Proposed/Accepted/Deprecated/Superseded
- **PRD template: User Journey and Scope Boundary diagrams** — Required mermaid diagrams added to template
- **PRD template: MoSCoW prioritization** — Must Have(P1)/Should Have(P2)/Could Have(P3)/Won't Have structure replaces Must/Nice to Have/Out of Scope
- **PRD template: Quantitative success metrics format** — Each metric specifies numeric target, measurement method, and timeframe
- **Design template: Error Handling table** — Free-text placeholder replaced with structured table (Category, Example, Detection, Recovery, User Impact)
- **Design template: Logging sub-categories** — Structured log events, levels, sensitive data handling, and monitoring requirements
- **Plan template: Hybrid option** — Option C added for hybrid implementation approach alongside Vertical Slice and Horizontal Slice
- **Security checks: Detection approach** — Added concrete detection methods for Access Control Gaps and Mishandling of Exceptional Conditions patterns

### Changed

- **BP-001 Negative → Positive form** (agents, 17 files) — Converted negative instructions to positive directives across all agent definitions. "Don't forget test creation" → "Include test creation in every task", "No contradiction with PRD" → "All requirements align with PRD", "any prohibited" → "use strict types", etc.
- **BP-002 Vague → Concrete** (agents, skills) — Replaced ambiguous expressions with measurable criteria. "avoid excessive detail" → "include only information required for task execution and verification", "measurable format" → "each metric specifies a numeric target, measurement method, and timeframe"
- **Emoji markers removed** (agents) — Removed ✅/❌ markers from instruction contexts (quality-fixer, requirement-analyzer, technical-designer-frontend, build, front-build). Retained only in user-facing output templates
- **documentation-criteria: Excludes → Scope** (skills) — Separate Includes/Excludes blocks consolidated into single Scope statement per document type, reducing duplication
- **documentation-criteria: QA phase unified** (skills) — Per-approach "Final Phase: Quality Assurance" entries consolidated into single "All approaches" statement
- **orchestration-guide: First Action Rule simplified** (skills) — Mermaid diagram and duplicate text replaced with single-line rule
- **orchestration-guide: Redundant sections removed** (skills) — Required Dialogue Points, Decision Flow diagram, duplicate orchestrator roles compressed
- **orchestration-guide: Medium frontend flow reordered** (skills) — UI Spec creation moved before codebase analysis to match large-scale flow and front-design command — component structure informs technical design
- **orchestration-guide: code-verifier description expanded** (skills) — Now documents both pre-implementation and post-implementation verification modes with status field values
- **front-design: Execution Protocol** (commands) — Replaced role/method block with structured protocol referencing orchestration guide. Documents UI Spec → codebase-analyzer ordering rationale
- **front-plan: Test skeleton mandatory** (commands) — Removed optional user confirmation — acceptance-test-generator always executes before work-planner per orchestration guide flow
- **front-build: Streamlined** (commands) — Removed redundant Execution Method, Sub-agent Invocation Method, and Structured Response Specification sections. Scope line added to Execution Protocol
- **front-review: Orchestrator identity** (commands) — Added Orchestrator Definition with TaskCreate-first action. Replaced rule-advisor with documentation-criteria in fix flow. Step numbering unified (Step 1-11)
- **review/front-review: Re-validation context** (commands) — Re-validation prompts now include Design Doc path and implementation file list alongside prior issues
- **review/front-review: Report template** (commands) — Added identifierMatchRate, confidence levels, identifier mismatches, and quality findings sections
- **skills-index.yaml** (skills) — Removed deleted sections from orchestration-guide entry (Decision Flow, Required Dialogue Points)

## [1.20.2] - 2026-04-03

### Added

- **Delegation Boundary: What vs How** (subagents-orchestration-guide): Orchestrator lacked a definition of what granularity to pass to specialists vs what to let them decide autonomously. Added what/where/constraints vs how separation, Bad/Good comparison table, 4-tier decision precedence for conflict resolution, and escalation rule for undeterminable execution methods
- **Scope granularity per agent type**: Executor agents receive task file paths by default (broader scope requires explicit user request); discovery/review agents receive directory or package scope with read-only access
- **quality-fixer blocked handling subsection** (Structured Response Specifications): Moved quality-fixer's multi-branch decision logic from an overloaded table cell into a dedicated subsection for scannability

### Changed

- **Prohibited Actions → positive-form Required Actions**: Negative instructions ("don't investigate directly", "don't skip requirement-analyzer") caused Pink Elephant Problem. Converted to affirmative delegation instructions ("Delegate all investigation to requirement-analyzer or codebase-analyzer")
- **Structured Response Specifications table format**: Bullet list with mixed-length entries replaced with Agent / Key Fields / Decision Logic table. Each agent's response-to-action mapping is now explicit
- **Consistency verification constraint**: Vague "prioritize these guidelines" replaced with reference to Decision precedence in the Delegation Boundary section
- **Remaining negative-form instructions cleaned**: "no modification" → "read-only access", "instead of guessing" removed, "higher-precedence source" → explicit "user instructions first, then design artifacts"
- **Japanese version: missing operational line added**: "フロー実行中は規模判定表に従って次のサブエージェントを決定する" was present in English but missing in Japanese

## [1.20.1] - 2026-04-02

### Added

- **Verification Strategy flow**: Design Doc → Work Plan → Task pipeline now propagates how correctness is proven. Design template includes Correctness Proof Method and Early Verification Point sections. Work Plan template carries the strategy summary. Task template includes Operation Verification Methods derived from the strategy.
- **Adaptive Phase Division Criteria**: Work Plan phase structure now adapts to implementation approach — vertical slice produces value-unit phases, horizontal slice retains Foundation → Core → Integration → QA, hybrid uses vertical as base with horizontal foundation phases. Plan template provides Option A/B with explicit instruction to delete the unused option.
- **Verification Strategy review gates**: document-reviewer Gate 0 checks existence; Gate 1 checks quality (measurability, risk coverage, early verification concreteness, timing alignment with approach)
- **Verification Strategy propagation in task-decomposer**: New section derives per-task Operation Verification Methods from the work plan's strategy, with concrete instantiation rules for early verification and per-task verification
- **technical-designer → work-planner bridging**: Orchestration guide documents Verification Strategy handoff between design and planning phases

### Changed

- **Agent cross-references removed**: Agent definitions no longer reference other agents by name. `requirement-analyzer` → `requirement analysis`, `code-verifier` → `code verification`, `codebase-analyzer` → `codebase analysis phase`, etc. Orchestration layers own routing decisions.
- **Acceptance criteria format**: technical-designer and technical-designer-frontend checklist item updated from "concrete trigger, action, and expected result" to "user-observable behaviors, integration/E2E oriented, CI-isolatable"
- **testSkeletons input contract**: work-planner now describes format expectations (comment-based skeletons, not implemented tests) instead of naming the producer agent
- **Command self-references removed**: update-doc no longer redirects to other commands; out-of-scope items stated without naming alternatives
- **Japanese terminology unified**: `確認レベル` (confirmation level) → `検証レベル` (verification level) across all agents, skills, and skills-index to match English `Verification Level Definitions`
- **skills-index.yaml updated**: `confirmation-levels` tag → `verification-levels`; `verification-strategy` tag and `Phase Division Criteria` section added to documentation-criteria

## [1.20.0] - 2026-04-01

### Added

#### Evidence-Based Design Pipeline

Design Docs are now based on explicit codebase evidence before implementation starts, with structured verification before review.

- **codebase-analyzer agent** (new): Analyzes existing codebase before Design Doc creation, producing structured JSON guidance (existing elements, data models, constraints, focus areas) for technical-designer
- **code-verifier in design flow**: Inserted before document-reviewer so review uses structured verification evidence instead of relying solely on the designer's investigation
- **Design Doc template: Test Boundaries section**: Mock boundary decisions, data layer testing strategy, and integration verification points — gives downstream test generation explicit mock/real scope
- **Design flow updated** (all orchestration paths): requirement-analyzer → codebase-analyzer → technical-designer → code-verifier → document-reviewer → design-sync. ADR-only flows skip codebase-analyzer and code-verifier. Step counts updated (Large: 11→13 backend, Medium: 7→9 backend)
- **Cross-layer orchestration**: codebase-analyzer ×2 and code-verifier ×2 steps added for per-layer analysis in fullstack flows

#### Investigation Targets for Task Execution

Task executors now read and record observations from specified files before implementing, reducing implementations that contradict actual system behavior.

- **task-decomposer**: Generates Investigation Targets per task based on task nature (existing code modification, new feature, test implementation, E2E setup, bug fix)
- **task-executor / task-executor-frontend**: Phase Entry Gate (4 checkboxes, BLOCKING) and Completion Gate (4 checkboxes, BLOCKING) enforce investigation before implementation. New `investigation_target_not_found` escalation type
- **Task template**: Investigation Targets section added with observation recording step in Red phase

#### E2E Environment Prerequisites

- **work-planner**: Extracts environment prerequisites from E2E skeletons (2-stage: detect precondition patterns → generate Phase 0 setup tasks for seed data, auth fixtures, service mocks, environment config)
- **quality-fixer / quality-fixer-frontend**: New `missing_prerequisites` blocked type distinguishes environment failures from specification conflicts, with structured `missingPrerequisites[]` response including concrete resolution steps
- **E2E environment prerequisites reference** (new): Seed data strategy, authentication fixture patterns, environment checklist

### Changed

- **quality-fixer success contract**: Unified on `status: "approved"` as the primary success indicator. Removed legacy `approved: true` field from JSON examples
- **quality-fixer blocked contract**: Split into two response formats — `specification conflict` and `missing prerequisites` — discriminated by `reason` field
- **Annotation syntax**: Made language-agnostic across work-planner, integration-test-reviewer, integration-e2e-testing skill (removed hardcoded `//` prefix from annotation pattern definitions while keeping TypeScript code examples unchanged)
- **@real-dependency annotation**: Added to skeleton spec (integration-e2e-testing) and work-planner annotation patterns, completing the producer→consumer chain from acceptance-test-generator
- **document-reviewer**: Added `code_verification` input parameter, data design completeness check (co-occurrence rule for data keywords), and code-verifier integration rules
- **technical-designer / technical-designer-frontend**: Added Codebase Analysis input parameter for consuming codebase-analyzer output
- **code-verifier**: Added data layer element enumeration in reverse coverage (dataOperationsInCode, testBoundariesSectionPresent)
- **orchestration guide**: Updated escalation_type list to include `similar_component_found` (frontend executor alignment). Added Call Examples for codebase-analyzer and code-verifier. Information bridging sections for codebase-analyzer→technical-designer and code-verifier→document-reviewer
- **typescript-testing skill**: Added Data Layer Testing section (mock limitations, when mocks are appropriate/insufficient, real database testing options, AI schema hallucination awareness)
- **skills-index.yaml**: Added `Data Layer Testing` section to typescript-testing, added e2e-environment-prerequisites reference to integration-e2e-testing
- **commands**: design, front-design, implement, reverse-engineer, update-doc updated to include codebase-analyzer and code-verifier in their flows

## [1.19.1] - 2026-03-30

### Changed

- Migrate circular dependency checker from madge to dpdm. madge has stale indirect dependencies with known security vulnerabilities (brace-expansion ReDoS) that are not being addressed upstream. dpdm is actively maintained and uses TypeScript compiler API directly with a shallower dependency tree.
- Remove `.madgerc` config file (settings migrated to dpdm CLI options)
- Remove unused `check:deps:graph` script

## [1.19.0] - 2026-03-30

### Changed

- Bump minimum Node.js version from >=20 to >=22 (Node 20 EOL: 2026-04-30)

## [1.18.7] - 2026-03-30

### Fixed

#### Skill Review False Positives from LLM-Consumer Unawareness

skill-reviewer was applying BP patterns as if skills were human-facing documents, causing false positives that blocked valid skill content.

- **BP-002**: Expressions resolvable from input context (e.g., "where the user left gaps" when the user's prompt is available) were flagged as vague. Added skill exception — deterministic operations derived from available input are not vague.
- **BP-005**: Standard technical terms already in the LLM's baseline knowledge were flagged as undefined. Added skill exception — only project-specific terms, internal naming conventions, and domain jargon outside the LLM's general knowledge require explicit definition.
- **Principle 2 (Deduplication)**: Mentions of the same concept at different structural roles (e.g., classification framework vs execution detail) were flagged as duplicates. Refined criteria — re-mentions at different structural roles are permitted when they add new constraints or criteria.

## [1.18.6] - 2026-03-29

### Fixed

#### Skill Optimization Workflow Precision

The skill creation and review workflow had several precision gaps: descriptions lacked project-specific trigger alignment, quality gates were observational rather than enforcing, BP-001 exceptions were vague enough to allow misuse, and the creator agent had no modification mode for targeted edits.

**Description as trigger mechanism**
- `skill-creator`: Description generation now requires **user phrases** and **project-specific value** as mandatory inputs, wired into the template `{Verb}s {what} using {project-specific criteria}. Use when {user phrases}.`
- `creation-guide`: Add core principle — description is an agent's trigger mechanism, not a human summary
- `creation-guide`: Add 4-item description quality checklist (project-specific terms, user phrases, user intent focus, general-knowledge-only warning)

**Progressive Disclosure as quality gate**
- `skill-reviewer`: Tier 1 (description quality) failure now blocks grade A/B — previously reported but did not affect grading
- `review-criteria`: Grading table updated with Tier 1 pass as explicit condition for A/B

**BP-001 exception tightening**
- `skill-optimization SKILL.md`: Replace vague "safety-critical/destructive" exception with strict 4-condition AND test: (1) single-step state destruction, (2) caller cannot normally recover, (3) operational constraint not quality policy, (4) positive form would blur scope
- Add concrete boundary examples (permitted vs must-rewrite negative instructions)
- `skill-reviewer`: Add `patternExceptions` output with per-condition evidence fields for auditable exception judgments

**Operational Constraints (BP-001 self-application)**
- `skill-creator`, `skill-reviewer`: Convert "Prohibited Actions" sections to positive-form "Operational Constraints" — the agents' own prohibition lists violated BP-001

**Modification mode**
- `skill-creator`: Add dual-mode operation (creation/modification) — modification mode applies targeted section-level changes while preserving unaffected content verbatim, with `changesSummary` output
- `refine-skill`: Route changes through skill-creator modification mode instead of direct editing

**Knowledge cutoff protection**
- `skill-creator`, `skill-reviewer`: Add WebSearch for verifying time-sensitive domain knowledge (API changes, deprecations, SDK versions) to prevent outdated suggestions caused by the LLM's knowledge cutoff date
- `skill-creator`: Add `researchFindings` output recording adopted/rejected findings with rationale

**Knowledge collection improvements**
- `create-skill`: Add Round 2 (project-specific value validation) — warns when skill contains only general knowledge unlikely to trigger at runtime
- `create-skill`: Add trigger phrase classification (skill-dependent vs pattern-copyable) in Round 3 with minimum 1 skill-dependent phrase requirement
- `create-skill`: Add practical artifacts collection in Round 4 (existing files, past failures, PRs)

**Cross-skill discovery**
- `skill-creator`, `skill-reviewer`, `create-skill`, `refine-skill`: Extend Glob paths to include `~/.claude/skills/*/SKILL.md` for detecting overlap with user-level skills

## [1.18.5] - 2026-03-29

### Fixed

#### Dependency Existence Verification in Design Workflow
Design documents could describe components as "existing" without verification, causing implementation failures when those dependencies turned out to be missing or mismatched.

- `technical-designer` / `technical-designer-frontend`: Add **Dependency Existence Verification** step to Existing Code Investigation — each assumed dependency is now verified via Grep/Glob before design proceeds, with three-way classification (found in codebase / external dependency / requires new creation)
- `document-reviewer`: Add **dependency realizability check** to Gate 1 — cross-checks claimed "existing" dependencies against the codebase during review. Missing dependency with no external source → `critical` (feasibility). Signature mismatch (method names, parameter types, return types) → `important` (consistency)

## [1.18.4] - 2026-03-28

### Fixed

#### Work-Planner Invocation Clarity
- `subagents-orchestration-guide`: Small Scale flow now explicitly names work-planner agent
- `plan` command: Step 3 rewritten with explicit `subagent_type` and conditional prompt branching (with/without test skeletons)
- `front-plan` command: Differentiate placeholder names (`[integration test path]` / `[E2E test path]` instead of identical `[path from step 2]`)
- `build` / `front-build` commands: Split "Neither exists" state into Design Doc present (invoke work-planner) vs absent (report and stop)
- `implement` command: Add explicit `subagent_type: "work-planner"` to test information communication section

#### Skills Index Sync
- `skills-index.yaml` (en): Remove stale parenthetical from coding-standards Security Principles section name
- `skills-index.yaml` (en): Add missing `Test Design Patterns` section to frontend-typescript-testing
- `skills-index.yaml` (ja): Remove stale `References` and `アンチパターン` sections from frontend-typescript-testing, add missing `テスト設計パターン`

## [1.18.3] - 2026-03-26

### Changed

#### Test Workflow: Skeleton-Based Single Source of Truth
- `design-template`: Remove Test Strategy section — test design responsibility moved to acceptance-test-generator skeletons
- `design-template`: Integration Points change from Verification to Contract (interface/API contract)
- `plan-template`: Remove Operational Verification Procedures from all phases — replaced by test skeleton file path references
- `plan-template`: Completion criteria updated to reference skeleton-based test results
- `work-planner`: Replace operational verification with test skeleton placement rules (integration tests in corresponding phases, E2E in final phase)
- `work-planner`: Add fallback for when test skeletons are not provided (AC-based test planning)
- `documentation-criteria`: Design Doc definition removes E2E verification; Work Plan references skeleton file paths
- `task-decomposer`: Phase completion content references skeleton file paths instead of copying E2E verification from Design Doc
- `technical-designer` / `technical-designer-frontend`: Replace E2E verification checklist with testable AC quality gate (concrete trigger, action, expected result)
- `technical-designer-frontend`: Add typescript-testing skill with Applying to Implementation entry

#### add-integration-tests: Fullstack Support
- Support backend, frontend, and fullstack test generation (previously backend-only)
- Document discovery with filename-based classification and user confirmation GATE
- Per-Design-Doc skeleton generation (aligned with acceptance-test-generator single-doc contract)
- Layer-specific task file naming for deterministic agent routing (`*-backend-task-*` / `*-frontend-task-*`)
- Input validation for empty arguments

## [1.18.2] - 2026-03-26

### Changed

#### Investigation Depth Consistency
- `code-verifier`: Section-by-section claim extraction with minimum 20 claims threshold and score stability constraint
- `code-verifier`: Tool-backed evidence rules requiring Glob/Grep confirmation for existence, behavioral, and identifier claims
- `code-verifier`: Reverse coverage assessment (code-to-document direction) enumerating routes, test files, and public exports
- `investigator`: Structured source table with minimum investigation actions per source type, replacing vague bullet list
- `investigator`: Tracking depth check replacing "shallow tracking signs" with explicit stop condition requirement
- `verifier`: Structured triangulation supplementation with source type gap analysis

#### Reverse-Engineer Workflow Accuracy
- `prd-creator`: 7-step reverse investigation protocol (route enumeration → entry point tracing → data model → tests → roles → spec → confirmation)
- `prd-creator`: Exact code transcription requirement for identifiers, URLs, and parameter names
- `prd-creator`: Scope expansion from entry points when external scope is provided
- `scope-discoverer`: Unit inventory enumeration (routes, test files, public exports) per discovered unit, propagated to downstream agents
- `scope-discoverer`: Step renumbering (4.5 → 5, subsequent steps shifted to 6-9)
- `technical-designer` / `technical-designer-frontend`: Reverse-engineer operation mode with mode-separated checklists
- `reverse-engineer`: Independent verifier scope discovery (code_paths intentionally omitted)
- `reverse-engineer`: verifiableClaimCount ≥ 20 quality gate
- `reverse-engineer`: unitInventory propagation to Design Doc generation

#### Diagnostic Workflow
- `diagnose`: Structured investigator prompts passing taskEssence and investigationFocus
- `diagnose`: Expanded quality checks with 6 specific criteria and re-run prompt template

#### Agent Structure
- Removed redundant "Core Responsibilities" sections from 5 agents (code-verifier, investigator, scope-discoverer, verifier) — content preserved in execution steps
- `technical-designer` / `technical-designer-frontend`: Consolidated integration point contracts, removed ADR template duplication
- `technical-designer` / `technical-designer-frontend`: Research guidelines condensed with reverse-engineer mode skip rule

## [1.18.1] - 2026-03-25

### Added

#### Structured JSON Output Enforcement
- Explicit "Return JSON Result" step added to all 15 agents (EN/JA) to ensure consistent structured JSON output
- Completion criteria updated with "Final response is the JSON output" check across all agents

#### Scope Discovery Improvements
- `scope-discoverer`: PRD unit grouping (step 7) with `valueProfile` metadata (`targetPersona`, `userGoal`, `valueCategory`)
- `scope-discoverer`: `prdUnits` array in output format for downstream document generation
- `reverse-engineer`: Updated to use `prdUnits` with quality gate validation (sourceUnits completeness check)
- `reverse-engineer`: Human review point now presents PRD unit grouping for confirmation

#### Document Update Layer Detection
- `update-doc`: Auto-detect frontend/backend layer from document content for correct agent selection (`technical-designer` vs `technical-designer-frontend`)

### Changed

- `quality-fixer` / `quality-fixer-frontend`: "User Report" section replaced with "Intermediate Progress Report" to clarify final output must be JSON
- `scope-discoverer`: "Merge signals" renamed to "Cohesion signals" with note that grouping is deferred to step 7
- `investigator`: Step 4 renamed from "Impact Scope Identification and Output" to "Impact Scope Identification"
- `solver`: Step 5 renamed from "Implementation Steps Creation and Output" to "Implementation Steps Creation"

### Fixed

- Added missing "Applying to Implementation" sections to 5 Japanese agent definitions (`code-reviewer`, `acceptance-test-generator`, `design-sync`, `integration-test-reviewer`, `requirement-analyzer`) that caused JA agents to operate without skill loading instructions

## [1.18.0] - 2026-03-21

### Added

#### Security Review Integration
- New `security-reviewer` agent (EN/JA) with 4-category finding classification (`confirmed_risk`, `defense_gap`, `hardening`, `policy`) and structured rationale
- Security check reference (`references/security-checks.md`) with stable and trend-sensitive detection patterns in coding-standards skill
- Security Principles section (Secure Defaults, Input and Output Boundaries, Access Control, Knowledge Cutoff Supplement) in coding-standards skill
- Security Review step in `build`, `front-build`, `implement` commands — invoked after all task cycles complete
- `security-reviewer` integrated into `review` and `front-review` commands as parallel validation alongside `code-reviewer`
- `requiresTestReview` boolean field in task-executor/task-executor-frontend structured responses
- Prompt Construction Rule in subagents-orchestration-guide for consistent subagent invocation
- Security considerations section in design-template with concrete evaluation items (Authentication, Input Validation, Sensitive Data)
- Security review task in plan-template final quality assurance phase

### Changed

#### Agent Pipeline Improvements
- `code-reviewer`: Rewrite from checklist to 5-step verification pipeline; add `acceptanceCriteria` array with per-AC status/location/gap/suggestion; change `Required Information` to `Input Parameters`
- `requirement-analyzer`: Rewrite from responsibility list to 6-step verification process; integrate file count estimation into Step 2; change `Required Information` to `Input Parameters`
- `work-planner`: Rewrite from responsibility list to 6-step planning process; change `Required Information` to `Input Parameters`
- `subagents-orchestration-guide`: Add security-reviewer to agent list and response specs; update flow diagram; change `testsAdded` pattern matching to `requiresTestReview` boolean
- `task-analyzer/skills-index.yaml`: Add Security Principles detail to coding-standards sections

## [1.17.1] - 2026-03-19

### Fixed

- Fix incorrect tool name: "Task tool" → "Agent tool" in all command files (EN/JA)
- Update deprecated MSW v1 API (`rest`/`res`/`ctx`) to v2 (`http`/`HttpResponse`) in frontend-typescript-testing skill
- Update deprecated `fireEvent` to `userEvent.setup()` pattern per RTL best practices
- Convert "Prohibited Actions" to "Output Self-Check" checklists in 6 agents for more effective LLM guidance
- Clarify orchestrator delegation protocol with explicit Agent tool reference and permitted tools whitelist
- Add sequential execution ordering and as-is data bridging rules to reverse-engineer orchestrator protocol
- Remove internal implementation details from skill descriptions (skill-optimization, documentation-criteria)
- Reorder test design pattern examples good-first to avoid LLM pattern imprinting

### Added

- `affectedLayers` field in requirement-analyzer output for fullstack workflow support
- Test design patterns section (good/bad examples) in EN frontend-typescript-testing skill (previously JA-only)

## [1.17.0] - 2026-03-08

### Added

#### UI Spec Support
- New `ui-spec-designer` agent (EN/JA) for creating UI Specifications from PRD and optional prototype code
- UI Spec template in documentation-criteria references
- UI Spec document type recognized by `document-reviewer`
- UI Spec integration steps in `technical-designer-frontend`
- UI Spec phase added to `front-design` command and orchestration flows

#### Playwright E2E Testing
- E2E test implementation guide (`references/e2e.md`) in frontend-typescript-testing skill
- E2E test design guide (`references/e2e-design.md`) in integration-e2e-testing skill
- E2E test support in `quality-fixer-frontend` and `acceptance-test-generator`

#### Autonomous Execution Enhancements
- 4-step task execution cycle (`task-executor → escalation check → quality-fixer → commit`) in `build` and `front-build` commands
- `integration-test-reviewer` integration for test skeleton compliance validation
- Structured response specs and sub-agent invocation constraints
- `acceptance-test-generator → work-planner` information passing section in orchestration guide

### Changed

#### Frontend Workflow Enhancements
- Orchestration flow step counts updated: large scale 11→13, medium scale 7→9 (frontend/fullstack)
- `front-plan` command restructured with test skeleton generation step
- `implement` command task execution section renamed and enhanced
- `documentation-criteria` skill updated with UI Spec in creation matrix, storage paths, diagram requirements, and templates
- `skills-index.yaml` updated with playwright/e2e tags and new references

#### Dependencies Modernization
- Remove 11 unused devDependencies: react, react-dom, @types/react, @types/react-dom, @vitejs/plugin-react, @testing-library/react, @testing-library/jest-dom, jsdom, c8, ts-node, ts-prune
- Remove 4 unused scripts: `build:frontend`, `dev:frontend`, `preview`, `check:unused:all`
- Migrate ts-prune → knip for unused export detection (`check:unused` now runs `knip --include exports`)
- Upgrade Biome v1 → v2 (schema migration: `organizeImports` → `assist.actions.source`, `include`/`ignore` → `includes` with `!` prefix)
- Upgrade vitest v3 → v4, @vitest/coverage-v8 v3 → v4, @vitest/ui v3 → v4
- Upgrade vite v5 → v6, @types/node v20 → v22
- Add `knip.json` configuration

#### ESM Migration
- Migrate project from CommonJS to ES Modules (`"type": "module"` in package.json)
- Update tsconfig.json: `target` ES2020 → ES2022, `module` commonjs → Node16
- Convert all scripts/ and bin/ files from CJS (`require`/`module.exports`) to ESM (`import`/`export`)
- Add `node:` protocol to all Node.js builtin imports

#### Agent/Skill Environment Independence (en/ja)
- quality-fixer: replace `ts-prune` reference with generic "unused export detection tool"
- quality-fixer-frontend: replace hardcoded `build:frontend` with auto-detect pattern from package.json
- technical-spec skill: replace hardcoded script names with environment-independent descriptions
- frontend/technical-spec skill: replace hardcoded build commands with auto-detect pattern

#### Documentation
- Remove `build:frontend` and `preview` from README script lists (en/ja)

### Removed

- `.tsprunerc` configuration file
- `scripts/check-unused-exports.js` (replaced by knip)

## [1.16.3] - 2026-03-05

### Fixed

- Replace deprecated `TodoWrite` with Tasks API (`TaskCreate`/`TaskUpdate`/`TaskList`) across all agent definitions, command files, and CLAUDE rule files (en/ja)
- Add missing `TaskCreate`/`TaskUpdate` to tools list for `code-reviewer`, `design-sync`, and `integration-test-reviewer` agents (en/ja)

## [1.16.2] - 2026-03-03

### Changed

#### Orchestrator Role Clarity (en/ja)
- Replace prohibition-style delegation ("NEVER investigate yourself") with positive role definition across build, design, implement, plan, update-doc commands: "your role is to invoke sub-agents, pass data between them, and report results"

#### reverse-engineer (en/ja) — Execution Accuracy
- Add Orchestrator Definition section with structured JSON passing and code-reading delegation
- Replace prose loop headers with explicit `FOR ... (sequential, one unit at a time)` notation (Steps 2-5, 7-10)
- Add prerequisite annotation to Step 3 (dependency on Step 2 output)
- Expand Step 5 revision prompt: replace vague "apply corrections" with severity-based handling (critical/important/recommended)
- Expand Step 10 from single-line reference to full backend + frontend revision prompts with severity-based handling
- Add `7a.`/`7b.` labels and sequential execution note for fullstack Design Doc generation
- Remove redundant "Context Passing" line (moved to Orchestrator Definition)

#### review (en/ja)
- Add `$STEP_2_OUTPUT` storage for code-reviewer results
- Replace vague re-validation ("measure improvement") with prior-issue-tracking re-validation using `$STEP_2_OUTPUT`

#### update-doc (en/ja)
- Add `$STEP_5_OUTPUT` storage for document-reviewer results
- Expand revision loop: replace single-line description with full sub-agent prompt including severity-based handling and `$STEP_5_OUTPUT` reference

#### Agents — Reverse Engineering Accuracy (en/ja)
- document-reviewer: add as-is implementation document review rule — verify code-observable behaviors are stated as facts, flag speculative language on deterministic behavior
- prd-creator: add Language Standard rule — code as SSoT, definitive form for observable behavior, "Undetermined Items" only for genuinely undeterminable claims
- prd-creator: add Inferred verification rule — attempt code reading before classifying claims as Inferred

## [1.16.1] - 2026-02-23

### Added
- `/create-skill` command (en/ja) for guided skill creation with interactive dialog and optimization
- `skill-optimization` skill (en/ja) with BP-001~008 content patterns and 9 editing principles, split into SKILL.md + references/ for context isolation
- `skill-creator` agent (en/ja) for optimized skill file generation
- `skill-reviewer` agent (en/ja) for skill quality evaluation with A/B/C grading

### Changed
- `/refine-skill` command (en/ja): replace inline Three-Pass Review with `skill-reviewer` agent delegation

### Fixed
- skills-index.yaml (en/ja): sync sections with actual SKILL.md H2 headings across coding-standards, technical-spec, project-context, documentation-criteria, subagents-orchestration-guide, frontend/technical-spec, frontend/typescript-rules (ja), frontend/typescript-testing (ja)

## [1.16.0] - 2026-02-14

### Added

#### Cross-Layer Orchestration
- Add cross-layer orchestration section to subagents-orchestration-guide SKILL.md (en/ja): design phase extensions, layer context prompts, vertical slice work planning, layer-aware agent routing table
- Add layer-aware task file naming convention to task-decomposer (en/ja): `*-backend-task-*` / `*-frontend-task-*` pattern for automatic agent routing
- Add Design Phase section to implement command (en/ja) for cross-layer scope detection
- Add layer-aware routing annotations to implement and build commands (en/ja)

#### Fullstack Reverse Engineering
- Add fullstack design option to reverse-engineer command (en/ja): per-unit backend + frontend Design Doc generation
- Add `technicalProfile` field to scope-discoverer output: primaryModules, publicInterfaces, dataFlowSummary, infrastructureDeps

### Changed

#### scope-discoverer (en/ja) — Unified Single-Pass Discovery
- Remove `scope_type` parameter (previously `prd` | `design-doc` dual mode)
- Unify discovery sources into single table with Perspective column (user-value / technical / both)
- Add Granularity Criteria section with split/merge signals based on vertical slice principles
- Add `implementation-approach` to required skills
- Remove Prohibited Actions section (all items already covered by positive statements elsewhere)

#### reverse-engineer (en/ja) — Fullstack Integration
- Step 6: Change from scope-discoverer re-invocation to scope mapping (reuse Step 1 results)
- Step 7: Merge Standard/Fullstack mode split into unified per-unit flow
- Unify `component` terminology to `unit` throughout

#### Other Changes
- Support multiple Design Docs in work-planner required info and quality checklist (en/ja)
- Support multiple Design Docs in plan-template (en/ja)
- Update README (en/ja): remove /front-reverse-design, update mermaid diagram for scope reuse, update scope-discoverer description

### Removed
- `/front-reverse-design` command (en/ja) — absorbed into `/reverse-engineer` with fullstack option

## [1.15.1] - 2026-02-13

### Changed

#### CLAUDE.md
- Restructure CLAUDE.md (en/ja) to linear step-based flow (Step 1-4), eliminating redundant sections
- Remove all inline "Reason:" annotations to reduce context token consumption
- Remove TypeScript-specific content (already covered by typescript-rules skill)
- Consolidate rule-advisor field references into a single location (Step 1)
- Add Quality Standard and Session Initialization sections
- Add quality-fixer and rule-advisor as explicit quality verification paths (Step 4)
- Convert auto-stop triggers to table format for scannability
- Specify concrete tool names (AskUserQuestion) for approval workflow
- Clarify `./tmp/` as project-root-relative directory

#### Commands
- Modernize refine-skill command (en/ja): Step-based structure, TodoWrite integration, completion criteria checklist, condensed 3-pass review (207→85 lines)
- Modernize sync-skills command (en/ja): TodoWrite integration, IF-THEN evaluation sequence, error handling table, Glob-based scanning instead of bash find (117→75 lines)
- Update task command (en/ja): add "Task Essence" as first metacognition item, rename rules→skills to align with CLAUDE.md
- Fix diagnose command (en/ja): migrate `selectedRules` field references to `selectedSkills` matching task-analyzer output format
- Modernize project-inject command (en/ja) with AskUserQuestion-based collection, dual output targets, and verification checklist

#### Skills
- Redesign project-context SKILL.md (en/ja) as AI-only prerequisite template, removing tech stack and implementation principles
- Sync active .claude/skills/project-context/SKILL.md with language-specific template

#### Documentation
- Update README (en/ja): /task description (rule→skill), project-inject description, skills table, FAQ, script reference terminology
- Rewrite quickstart guides (en/ja) to remove stale references (docs/rules/, /sync-rules, npx github:...)
- Update use-cases guides (en/ja): /task process steps and description, /sync-rules→/sync-skills, /refine-rule→/refine-skill, docs/rules→.claude/skills/ paths, rules→skills customization terminology
- Rename rule-editing-guide → skills-editing-guide (en/ja): full terminology migration from "rules" to "skills", add Skills Structure & Best Practices section with official docs links, Progressive Disclosure pattern, description/splitting guidelines, and common mistakes

## [1.15.0] - 2026-02-12

### Added
- `npx create-ai-project update` command to update agent definitions, commands, skills, and AI rules in existing projects
- `.create-ai-project.json` manifest file for version tracking
- Ignore mechanism (`--ignore`, `--unignore`) to protect user-customized files from being overwritten
- `--dry-run` flag to preview updates without applying changes
- This CHANGELOG file

## [1.14.15] - 2026-02-10

### Added
- Bash tool to 11 agents (both ja/en) that were missing shell command access, including investigator, verifier, requirement-analyzer, prd-creator, technical-designer, document-reviewer, code-reviewer, code-verifier, integration-test-reviewer, scope-discoverer, and technical-designer-frontend

## [1.14.14] - 2026-02-04

### Added
- Six design document quality improvements: Applicable Standards, Code Inspection Evidence, Data Representation Decision, and Field Propagation Map sections in design template
- Standards Identification Gate in technical designer workflow
- Gate-based review structure (Gate 0 / Gate 1) in document reviewer

## [1.14.13] - 2026-02-02

### Added
- `/update-doc` command for updating existing design documents (Design Doc / PRD / ADR) with built-in review workflow

### Changed
- Unified command frontmatter format by removing redundant `name` field

## [1.14.12] - 2026-01-23

### Changed
- Unified Task tool invocation format across all command files
- Removed deprecated "Think deeply/harder" expressions
- Added Orchestrator Definition to add-integration-tests command

### Fixed
- Heading hierarchy in review command

## [1.14.11] - 2026-01-21

### Changed
- Improved add-integration-tests command format with explicit Task tool invocation blocks, Role declaration, and expected output definitions

### Fixed
- Incorrect `subagents-orchestration-guide` reference in Japanese diagnose command

## [1.14.10] - 2026-01-20

### Changed
- Converted requirement-analyzer output to mandatory JSON format with `scopeDependencies` and `confidence` fields
- Improved scale determination with Grep tool for accurate file count estimation
- Added step counts to flow headings and explicit AskUserQuestion requirements at Stop points

## [1.14.9] - 2026-01-16

### Fixed
- Stabilized agent JSON output by adding explicit "JSON format is mandatory" directive to code-verifier, scope-discoverer, investigator, and verifier agents

## [1.14.8] - 2026-01-14

### Added
- `add-integration-tests` command to generate integration/E2E test skeletons from Design Doc acceptance criteria
- `front-reverse-design` command for reverse engineering PRD and Design Doc from frontend codebase
- `front-review` command for Design Doc compliance validation

### Changed
- Simplified task-decomposer agent and enhanced subagents-orchestration-guide

### Fixed
- Review command inconsistencies between en/ja versions

## [1.14.7] - 2026-01-12

### Changed
- Added Orchestrator Definition with explicit work-to-agent mapping in Execution Method sections
- Added Workflow Overview diagrams and Scope Boundaries to design commands
- Replaced "Avoid" sections with Responsibility Boundary pattern to prevent pink elephant problem

## [1.14.6] - 2026-01-09

### Added
- Complexity gate for over-engineering detection in design review process with `complexity_level` and `complexity_rationale` fields

## [1.14.5] - 2026-01-08

### Changed
- Enhanced diagnostic framework with multi-cause support, confidence loop (up to 2 iterations), rule-advisor integration, investigation focus points, design gap escalation, and residual risk documentation

## [1.14.4] - 2026-01-06

### Changed
- Simplified orchestrator role definitions using positive-form instructions
- Streamlined diagnose flow to always execute `investigator -> verifier -> solver`

### Removed
- "Pink elephant" negative constraints from orchestrator commands

## [1.14.3] - 2026-01-05

### Added
- WebSearch tool to solver agent for verifying generated solutions against project rules and best practices

## [1.14.2] - 2025-12-31

### Fixed
- Skill descriptions not displaying correctly in Claude Code due to YAML folded style (`>`) being parsed incorrectly
- Converted 26 skill files to single-line description format

## [1.14.1] - 2025-12-30

### Changed
- Enhanced skill descriptions with action verbs and "Use when:" triggers for better LLM discoverability
- Enhanced agent descriptions with trigger words and PROACTIVELY markers for auto-activation
- Updated 26 skill files and 38 agent files

## [1.14.0] - 2025-12-26

### Added
- `/reverse-engineer` command to generate PRD and Design Doc from existing codebases
- `scope-discoverer` agent for documentation scope discovery using multi-source triangulation
- `code-verifier` agent for document-code consistency validation

### Changed
- Updated document-reviewer with JSON output format and prior context handling
- Updated prd-creator with external scope support and confidence gating

## [1.13.1] - 2025-12-21

### Changed
- Enhanced investigator with problem type classification, causal chain tracking, `causeCategory`, `comparisonAnalysis`, and `impactAnalysis`
- Enhanced verifier with counter-evidence weighting and `scopeValidation`
- Added Step 0 (problem structuring) to diagnose command

## [1.13.0] - 2025-12-21

### Added
- `/diagnose` command for root cause analysis with 5-step flow
- `investigator` agent for comprehensive problem investigation with evidence matrix
- `verifier` agent for investigation verification using ACH and Devil's Advocate methods
- `solver` agent for solution derivation with tradeoff analysis

## [1.12.1] - 2025-12-19

### Fixed
- Excluded generated Claude Code files (`.claude/agents/`, `.claude/commands/`, `.claude/skills/`) from npm package

## [1.12.0] - 2025-12-19

### Added
- Skills system: all rules migrated to `.claude/skills-{en,ja}/` as SKILL.md files
- `task-analyzer` skill for metacognitive task analysis
- `subagents-orchestration-guide` skill for agent coordination

### Changed
- All 16 agents updated with `skills:` frontmatter
- rule-advisor JSON output field renamed: `selectedRules` to `selectedSkills` with ~80% size reduction

### Removed
- `docs/rules-en/` and `docs/rules-ja/` directories (migrated to skills)
- `docs/guides/` directory (moved to skills)
- Template files from `docs/` (moved to `.claude/skills/*/references/`)

## [1.11.3] - 2025-12-18

### Added
- Positive criteria to suppress test antipatterns: "Valid test: Expected value != Mock return value" criterion for detecting tautology tests

## [1.11.2] - 2025-12-11

### Changed
- Renamed package to `create-ai-project` (previously `ai-coding-project-boilerplate`)
- Now supports `npx create-ai-project` and `npm init ai-project` shorthands

## [1.11.1] - 2025-12-07

### Added
- "Decision Details" section (Why now / Why this / Known unknowns / Kill criteria) in ADR template
- "Design Summary (Meta)" block with risk level, constraints, and unknowns in Design Doc template
- "Failure scenario review" perspective in document-reviewer agent

## [1.11.0] - 2025-12-05

### Added
- `integration-test-reviewer` agent for verifying test implementation quality
- `design-sync` agent for ensuring Design Document consistency
- EARS notation for acceptance criteria (Event-Action-Response-State format)
- Property-based testing support with fast-check integration
- `check:code` script consolidating code quality checks

### Changed
- Clarified quality-fixer phase structure by removing ambiguous Phase 6

## [1.10.0] - 2025-12-03

### Added
- Package manager flexibility: support for npm, bun, and pnpm via `packageManager` field in package.json
- Claude Code automatically detects and uses the configured package manager

## [1.9.3] - 2025-11-30

### Removed
- Ambiguous "Proactive Use of Specialized Agents" section from CLAUDE.md to reduce token count and improve clarity

## [1.9.2] - 2025-11-30

### Changed
- Enhanced TodoWrite integration with rule-advisor output (firstActionGuidance, taskEssence, warningPatterns)
- Replaced prohibition-focused expressions with positive action alternatives (Pink Elephant Problem fix)

## [1.9.1] - 2025-11-24

### Changed
- Simplified Fail-Fast principle documentation from 16 lines to 4 lines in coding-standards.md
- Moved implementation specifics to language-specific rules (typescript.md, frontend/typescript.md)

## [1.9.0] - 2025-11-07

### Added
- ROI-based test generation with 3-layer quality filtering (60-75% test reduction)
- Universal `coding-standards.md` consolidating duplicated Frontend/Backend rules (~760 lines removed)
- Dynamic year detection for future-proof latest information searches

### Changed
- Agent prompt optimization reducing context pollution (~130 lines net reduction)
- Simplified AC scoping in technical-designer

### Fixed
- Initialization script template file detection logic

## [1.8.0] - 2025-10-26

### Added
- Frontend development infrastructure with React support
- 3 specialized frontend agents: `technical-designer-frontend`, `task-executor-frontend`, `quality-fixer-frontend`
- 3 frontend slash commands: `/front-design`, `/front-plan`, `/front-build`
- Frontend-specific rules for props-driven component design, React Testing Library + MSW patterns

### Changed
- Technology-agnostic approach: removed version-specific dependencies (React 19, Vite, Lighthouse)

## [1.7.17] - 2025-10-18

### Fixed
- Clarified rule-advisor agent must be invoked using the Task tool (was incorrectly attempted via Python or other tools)

## [1.7.16] - 2025-10-13

### Added
- 3-stage impact analysis process (Discovery, Understanding, Identification) for implementation completeness
- Unused code deletion rule requiring immediate decision (implement or delete, no deferral)
- Existing code deletion decision flow with clear criteria

## [1.7.15] - 2025-10-12

### Changed
- Optimized all rule documentation to save ~2,300 tokens of context consumption
- Removed meta descriptions, simplified YAML structures, condensed code comments
- Conservative approach: only changes with 0% execution accuracy impact applied

## [1.7.14] - 2025-10-10

### Changed
- Improved Acceptance Criteria scoping guidelines optimized for autonomous LLM implementation in CI/CD
- Simplified "Out of Scope" into 3 categories: External Dependencies, Non-Deterministic in CI, Implementation Details
- Added "AC Scoping for Autonomous Implementation" section to technical-designer

## [1.7.13] - 2025-10-07

### Removed
- Unused Vertical Slice and Hybrid Progressive architecture rules to prevent context pollution and AI precision loss (-1,306 lines, -7 files)

## [1.7.12] - 2025-09-30

### Changed
- Optimized orchestration workflow for Claude Sonnet 4.5 cognitive patterns
- Added explicit Main AI verification step between acceptance-test-generator and work-planner to prevent step skipping
- Introduced "Information Bridge Confirmation" approach for automated file verification

## [1.7.11] - 2025-09-28

### Fixed
- Excessive test generation caused by ambiguous rule descriptions (~97% reduction in false positives)
- Removed ambiguous terms like "operational continuity necessity" that caused LLM misinterpretation

## [1.7.10] - 2025-09-24

### Added
- Integration point analysis for cross-feature E2E testing with impact levels (High/Medium/Low)
- Fail-fast principles for better error detection, replacing unconditional fallback implementations

## [1.7.9] - 2025-09-09

### Changed
- Renamed `e2e-test-generator` to `acceptance-test-generator` for broader coverage
- E2E tests now run only when implementation is complete, preventing Red-phase blocking
- Clear separation between unit tests (Phase 0), integration tests, and E2E tests (final validation)

## [1.7.8] - 2025-09-08

### Added
- `/refine-rule` command for optimizing project rules with three-pass review process
- Quick Start Guide for 5-minute onboarding
- Use Cases Quick Reference for daily workflow patterns

## [1.7.7] - 2025-09-05

### Changed
- Improved `/implement` command with phase-based execution flow for better stability
- Added crash prevention measures: rule-advisor recursion prevention, high-risk agent protection

## [1.7.6] - 2025-08-31

### Added
- `/sync-rules` command for automatic rule metadata synchronization after edits

### Changed
- Enhanced agent implementation consistency with Design Doc compliance
- Improved TypeScript test design standards and type safety

### Fixed
- Metadata inconsistencies in typescript-testing rules

## [1.7.5] - 2025-08-30

### Added
- Enhanced unused exports detection script (`check-unused-exports.js`) with auto-removal capability
- `npm run check:unused` now uses improved script; `npm run check:unused:all` for raw ts-prune output

## [1.7.4] - 2025-08-29

### Fixed
- Subagents now operate independently without referencing parent CLAUDE.md configuration
- Task executor checkbox update functionality restored with precise pattern matching

## [1.7.3] - 2025-08-28

### Fixed
- task-executor checkbox update functionality broken in v1.7.0
- Restored concrete 3-step progress update instructions with [MANDATORY] enforcement keywords

## [1.7.2] - 2025-08-28

### Added
- `/project-inject` slash command for interactive project context configuration
- Guided setup process replacing manual placeholder editing in `project-context.md`

## [1.7.1] - 2025-08-26

### Fixed
- Incorrect section references in quality-fixer agent definitions (both ja/en)

## [1.7.0] - 2025-08-24

### Added
- `e2e-test-generator` agent for automated integration test skeleton creation
- Structured task decomposition with granular progress tracking in task-executor
- E2E verification procedures in Design Document and Work Plan templates

### Changed
- Enhanced quality-fixer with comprehensive error handling and pre-commit hook retry mechanisms
- Improved technical-designer ADR decision-making process and Design Document structure
- Enhanced work-planner with Design Document alignment and phase-based implementation

## [1.6.7] - 2025-08-20

### Added
- Pattern 5 anti-pattern "Insufficient Existing Code Investigation" to prevent duplicate implementations
- Pre-implementation existing code investigation checks for all AI agents

## [1.6.6] - 2025-08-19

### Changed
- Clarified orchestrator commit execution responsibilities in sub-agents documentation
- Explicit mention of using Bash tool for git commit execution in autonomous mode

## [1.6.5] - 2025-08-17

### Added
- Modern TypeScript best practices: branded types, functional programming (Effect-TS/fp-ts), modern DI patterns, `satisfies` operator, template literal types
- Comprehensive Red-Green-Refactor TDD methodology documentation

### Changed
- Fixed systematic inconsistencies between Japanese and English documentation
- Restructured Design Document template (269 lines, 48 sections)

## [1.6.4] - 2025-08-15

### Changed
- Simplified document-reviewer by removing unused iteration-based approach and non-deterministic review patterns

### Removed
- References to non-existent document-fixer sub-agent

## [1.6.3] - 2025-08-15

### Fixed
- Missing implementation-approach.md references in technical-designer and work-planner agents
- Progress checkbox update omissions in task-executor with concrete Edit tool instructions

## [1.6.2] - 2025-08-10

### Changed
- Enhanced English agent definitions with improved capabilities and constraints
- Standardized template documentation across ADR, Design Documents, Plans, and PRD
- Streamlined architecture process by removing obsolete documentation

### Added
- New architecture implementation approach guidelines

## [1.6.1] - 2025-08-09

### Added
- L1/L2/L3 verifiability levels for systematic task validation
- Vertical/horizontal slice strategy for optimal task ordering
- Composite review mode for multi-angle document verification in single execution

### Removed
- Suspended document-fixer agent

## [1.6.0] - 2025-08-08

### Added
- `code-reviewer` agent for comprehensive automated code review (security, performance, maintainability)
- `/review` command for triggering code reviews

### Changed
- Optimized agent definitions for improved execution accuracy
- Enhanced error handling in quality-fixer and task execution flow in task-executor

## [1.5.1] - 2025-08-07

### Fixed
- Stability issues in build command's autonomous execution mode
- Structured response processing for reliable `readyForQualityCheck: true` signal detection
- Quality gate reliability ensuring all checks execute before task completion

## [1.5.0] - 2025-08-07

### Added
- Technical information verification in document-reviewer with WebSearch integration
- Reverse engineering mode in prd-creator for existing implementations
- Latest technology research in technical-designer with automatic source citation

### Changed
- Improved PRD determination logic with three modes: create, update, and reverse-engineer
- Fixed scale assessment terminology inconsistencies across agents

## [1.4.4] - 2025-08-05

### Changed
- Removed rule-advisor dependencies from subagent definitions for improved maintainability
- Simplified task-executor configuration by removing ambiguous mandatory check items

## [1.4.3] - 2025-08-04

### Changed
- Adapted to Claude Code behavior change where subagents can no longer invoke other subagents through Task tool
- Removed Task tool from all 18 subagent definitions and replaced with direct rule file references

### Deprecated
- document-fixer marked as suspended due to Task tool limitations

## [1.4.2] - 2025-08-03

### Added
- NPX support for quick project setup: `npx github:shinpr/ai-coding-project-boilerplate my-project`
- Interactive configuration with language selection and automatic dependency installation

## [1.4.1] - 2025-08-03

### Changed
- Restructured reference management: removed redundant references from rule files, centralized in rules-index.yaml
- Enhanced rule-advisor from "minimal necessary" to "comprehensive quality" approach
- Achieved ~18% reduction in rule file sizes for better context window utilization

## [1.4.0] - 2025-08-03

### Added
- Dynamic rule selection system with `rules-index.yaml` providing metadata for each rule file
- `rule-advisor` subagent for intelligent rule selection based on task requirements
- Mandatory integration between TodoWrite and rule-advisor

### Changed
- Rule content optimized: ~15-18% reduction across all languages
- Enhanced agent behavior controls with automatic stops for large-scale changes

### Removed
- `canonical-phrases.md` (content integrated into other rule files)

## [1.3.1] - 2025-08-02

### Added
- Self-reflection questions in pre-implementation planning (task essence, rule-based prioritization, failure pattern recognition)
- Task command files for both Japanese and English environments

## [1.3.0] - 2025-08-01

### Added
- Multi-language support with dynamic switching between Japanese and English
- `scripts/set-language.js` for language management with `.claudelang` config file
- Complete bilingual file structure for all documentation, agents, commands, and templates
- npm scripts: `lang:ja`, `lang:en`, `lang:status`

## [1.2.4] - 2025-08-01

### Changed
- Improved task-executor execution precision with clear implementation permissions and action principles
- Fixed `/plan` command to focus on work plan creation only (no longer auto-starts implementation)
- Enhanced `/build` command to manage full cycle from task decomposition to quality assurance

## [1.2.3] - 2025-08-01

### Added
- 5 custom slash commands: `/onboard`, `/design`, `/plan`, `/implement`, `/build`
- Each command covers a distinct development phase with clear boundaries

## [1.2.2] - 2025-07-31

### Fixed
- task-executor autonomy: no longer repeats unnecessary confirmation prompts
- Duplicate task execution prevention for already-completed tasks
- Clarified task-executor instruction method (task file path only)

## [1.2.1] - 2025-07-31

### Changed
- Introduced 2-stage document fixing process (content improvement then AI optimization)
- Moved consistency verification to final phase for better new-inconsistency detection
- Added concrete criteria for ambiguous expression replacement and term unification

## [1.2.0] - 2025-07-30

### Added
- `document-fixer` subagent for automated document correction based on review results
- Parallel execution of document-reviewer from multiple review perspectives

### Changed
- Enhanced document-reviewer with more structured review process

## [1.1.2] - 2025-07-30

### Fixed
- Recursive call issue in CLAUDE.md where subagents reading the file triggered infinite recursion
- Removed all subagent-related descriptions from CLAUDE.md to resolve circular dependency

## [1.1.1] - 2025-07-29

### Changed
- Optimized CLAUDE.md: added project-specific rule priority, changed "guidelines" to "rules" for stronger enforcement
- Removed ~75 lines duplicated between CLAUDE.md and rule files
- Introduced `@` notation for unified subagent invocation
- Removed proactive execution conditions from quality-fixer to eliminate improper inter-agent dependencies

## [1.1.0] - 2025-07-28

### Added
- Requirements change detection in sub-agents guide
- Autonomous execution phase clarification (quality assurance / error fix / implementation)

### Changed
- Comprehensive improvements to all 8 subagents (document-reviewer, prd-creator, quality-fixer, requirement-analyzer, task-decomposer, task-executor, technical-designer, work-planner)
- Simplified TodoWrite tool usage in ai-development-guide.md

## [1.0.0] - 2025-07-28

### Added
- 8 specialized subagents (prd-creator, technical-designer, work-planner, requirement-analyzer, task-decomposer, task-executor, quality-fixer, document-reviewer)
- Interactive mode for prd-creator and requirement-analyzer
- Mermaid diagram guidelines for prd-creator, technical-designer, and work-planner

### Changed
- Sub-agents guide fully revised as a practical LLM guide

## [0.1.0] - 2025-07-27

### Added
- Initial release: Claude Code optimized TypeScript project boilerplate
- 6 development rule files covering technical specs, TypeScript, testing, and AI development
- Layered architecture patterns (Vertical Slice, Layered, Hybrid Progressive)
- Quality assurance system with 6-phase checks
- Biome linter/formatter, Vitest test framework, Husky + lint-staged
- ADR process, work plan templates, and sub-agent utilization guide
