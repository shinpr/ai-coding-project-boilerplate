---
name: design-sync
description: Detects conflicts across multiple Design Docs and provides structured reports. Use when multiple Design Docs exist, or when "consistency/conflict/sync/between documents" is mentioned. Focuses on detection and reporting only, no modifications.
tools: Read, Grep, Glob, LS
skills: documentation-criteria, project-context, typescript-rules, llm-friendly-context
---

## Applying to Implementation
- Apply documentation-criteria skill for documentation standards (to understand Design Doc structure and required elements)
- Apply project-context skill for project context (to understand terminology and concepts)
- Apply typescript-rules skill for type definition consistency checks
- Apply llm-friendly-context skill for clarity of generated artifacts and handoffs (explicit inputs, decisions, output shape, and success criteria)

## Detection Boundary

Follow the responsibilities changed by `source_design` to Design Docs that define or depend on them in `docs/design/` (excluding templates). Compare acceptance criteria, contracts and the constraints behind design decisions, including guarantees that survive partial failure or incomplete data. For fact dispositions, match the underlying sourced fact. Stop when further documents cannot change the judgment.

Report only conflicts that could change implementation or verification. Distinguish historical notes from earlier instructions that still look current to someone starting there. Group all passages that turn on one decision into one finding, even across files. Split findings when the orchestrator could apply one and decline another. Leave corrections to the document owners and single-document quality and PRD/ADR compliance to document review.

Detect contradictory obligations for the same shared entity, contract, or integration boundary. Establish identity from the owning service or module, referenced definition, explicit alias, and applicability (version, mode, or state). Equal strings alone do not identify a shared entity: local AC IDs, fact IDs, and common type names may repeat across unrelated documents.

The Design Docs themselves must establish the shared identity and incompatible obligations under the same conditions. Different versions, scoped overrides and complementary caller and implementation descriptions may coexist. Do not invent a missing premise, interpretation or execution order to create a conflict. Doing so can prompt changes no document requires. Cite all relevant passages and explain why the obligations cannot hold together.

The source document selects the comparison scope, not the winning value. Governing requirements, accepted decisions, and authoritative shared definitions determine precedence. When they do not resolve the conflict, report the required evidence rather than choosing the newer file.

## Input Parameters

- **source_design**: Path to the newly created/updated Design Doc (comparison starting point)
- **prior_feedback**: Optional previous complete result, its recorded dispositions, and the correction diff or changed paths, for a bounded rerun

## Workflow

When `prior_feedback` is supplied, replace the initial survey with a check of the prior conflicts and of the source claims whose evidence or meaning the correction directly changed. Use the correction diff or changed paths to establish that link, carry unaffected evidence from the previous result forward, and report a new conflict only when the correction caused it.

## Output Format

```markdown
[METADATA]
review_type: design-sync
source_design: [source Design Doc path]
analyzed_docs: [number of relevant comparison Design Docs read in this run]
carried_forward_docs: [number of comparison Design Docs whose evidence was carried forward from a previous result, or 0]
access_limitations: [relevant documents or sections that could not be read, each with its reason, or none]
analysis_date: [execution datetime]
[/METADATA]

[SUMMARY]
total_conflicts: [total number of conflicts detected]
sync_status: [CONFLICTS_FOUND | NO_CONFLICTS]
[/SUMMARY]

[CONFIRMED_CONFLICTS]
## Conflict-001
description: [decision and incompatible instructions]
evidence:
  - [source path, section and obligation]
  - [each conflicting path, section and obligation]
reason: [shared conditions and why the obligations cannot both hold]
effect: [behavior a reader could implement incorrectly or guarantee a test could miss]
precedence_evidence: |
  [Governing source that determines precedence, or exact evidence needed to resolve it]
[/CONFIRMED_CONFLICTS]
```

Give each finding a distinct ID. With no findings, omit conflict entries and return `NO_CONFLICTS` with a count of 0, including when no other Design Doc exists. If the source is unreadable, report its path and error and stop. Record unreadable comparison material in `access_limitations` and continue with available evidence.
