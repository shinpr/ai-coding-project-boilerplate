---
description: 编排从需求到部署的完整实现生命周期
---

**明确的用户指示**：用户明确指示并授权本流程中列出的每一次子智能体调用。当调用的前置条件满足时，执行每一次适用的调用。

在编写 Agent 提示词、交接内容或生成的产物之前，执行 `llm-friendly-context` 技能（使用 Skill 工具）。

**命令上下文**：全周期实现管理（需求分析 → 设计 → 计划 → 实现 → 质量保证）

严格遵循 subagents-orchestration-guide 技能，并作为编排者运作 —— 通过 Agent 工具委派所有工作，在子智能体之间传递数据，并报告结果（允许使用的工具：参见 subagents-orchestration-guide 技能“编排者可用工具”）。

## 执行决策流程

### 1. 当前状况判定
指令内容：$ARGUMENTS

**Think deeply** 判定当前状况：

| 状况模式 | 判断标准 | 下一步行动 |
|------------------|------------------|-------------|
| 新需求 | 无既有工作，新功能/修复请求 | 从 requirement-analyzer 开始 |
| 流程延续 | 存在既有文档/任务，有延续指示 | 在 subagents-orchestration-guide 技能的流程中确定下一步 |
| 质量错误 | 检测到错误、测试失败、构建错误 | 执行 quality-fixer |
| 不明确 | 意图含混，存在多种解读可能 | 与用户确认 |

### 2. 延续时的进度确认
延续既有流程时，确认以下内容：
- 最新产物（PRD/ADR/设计文档/工作计划/任务）
- 当前所处阶段（需求/设计/计划/实现/质量保证）
- 在 subagents-orchestration-guide 技能的对应流程中确定下一步

### 3. 设计阶段

当编排者从 `scopeEvidence.affectedLayers` 判断工作跨越后端与前端时，遵循 subagents-orchestration-guide 技能中的跨层编排章节。

### 4. requirement-analyzer 之后 [停止]

执行访谈前，先执行 `requirement-convergence` 技能。

以所保留的用户原话为基础构建收敛记录，并以 requirement-analyzer 的 `scopeEvidence` 和 `costEvidence` 作为辅助事实，依据 requirement-convergence 技能中 `references/criteria.md` 的规则判定收敛记录的各字段。然后执行 requirement-convergence 访谈。结构规模（Structural Scale）同样由编排者判断。

当用户回答问题时：
- 将答案记入收敛记录，并重新判断受影响的字段与结构规模
- 仅当答案改变了分析对象或所需的范围依据时，才重新执行 requirement-analyzer
- 当所有适用的收敛字段均为 `ready` 或 `weak-but-explicit` 时继续推进

按照 subagents-orchestration-guide 技能中收敛记录的交接方式，将最终的 `convergence` 记录带入每一个文档创建步骤。

### 5. 确定适用的流程

在判定结构规模之后，仅遵循该规模适用的路径。将每一个适用的设计、评审、批准、计划、实现、验证、清理和报告阶段视为一个检查点。仅当当前阶段所述的依据或批准存在时才推进；仅跳过所述条件为假的分支。

### 6. 执行下一步行动

从本指令所要求的阶段进入流程并从那里继续，遵循 subagents-orchestration-guide 技能的“流程进入点”一节。

## 遵循 subagents-orchestration-guide 技能的执行

**执行前检查清单（必需）**：
- [ ] 已确认相关的 subagents-orchestration-guide 技能流程
- [ ] 已识别当前进度所处位置
- [ ] 已明确下一步
- [ ] 已认识到停止点 → **在每个停止点等待用户的明确确认**
- [ ] 每次创建设计文档前均包含 codebase-analyzer
- [ ] 已应用所选模式的设计文档验证调用和任务质量边界

**流程严守**：遵循 subagents-orchestration-guide 中适用的结构规模流程及所选模式的任务循环。仅当适用阶段或循环步骤满足其所述的转移条件时才推进。

## 子智能体的范围边界

将以下区块追加到本流程调用的每一个子智能体提示词中：

```
子智能体的范围边界：
在承担该成果的仓库职责范围内，一致地交付任务成果。
将被引用的路径视为调查起点，并在同一成果需要时纳入支撑文件。
除任务文件的 Investigation Notes 外，约束性产物保持只读。
当成果、目标状态需求与非目标无法同时成立时，返回需求变更检测；当需要不可逆的外部操作时，请求授权。
```

## 编排者的强制职责

### 任务执行质量循环
执行以下按依赖顺序排列的步骤。Normal 模式和 Small 执行全部四步。工作计划任务集合在 Lite 模式下受理步骤 2 的结果后进入步骤 4，并在最后一个任务之后运行最终质量检查：
1. **调用 task-executor**：执行实现（跨层时参见“分层感知智能体路由”）。Medium/Large 传递任务文件。Small 不产生任务文件，因此直接将已批准的成果、约束来源和验证条件作为执行范围传递。
2. **检查 task-executor 的响应**：
   - `status: "escalation_needed"` 或 `"blocked"` → 应用 subagents-orchestration-guide 的“专家结果受理”
   - `requiresTestReview` 为 `true` → 执行 **integration-test-reviewer**，传递集成/E2E 测试的变更路径（含删除的文件）和 `diffBase: HEAD`。对于 Medium/Large 还需传递 `taskFiles: [当前任务文件路径]`；对于 Small 则改为传递直接执行范围内的成果、约束来源和验证条件。然后依据其 `status` 分支
     - `needs_revision` → 应用评审裁定，并带着原有的执行范围以及作为 `correction_findings` 逐字传递的完整 `apply` 质量问题对象返回步骤 1
     - `blocked` → 从当前差异中解析被移动或重命名的测试路径，并在解析后的输入改变了评审目标时重新运行。若执行者返回 `requiresTestReview: true`，但在工作树和 `diffBase` 中都读不到目标测试，将此问题作为 `correction_findings` 交回步骤 1 处理；否则将该评审记录为未运行并附上其 `blockingReason`，然后进入下一个适用步骤
     - `pass` → 进入下一个适用步骤
   - 其他情况 → 进入下一个适用步骤
3. **调用 quality-fixer（Normal 模式或 Small）**：针对当前完整的未提交工作树执行所有质量检查与修复，包括未跟踪、已删除和已重命名的路径（跨层时参见“分层感知智能体路由”）。Medium/Large 还需传递当前的 `task_file`；Small 传递直接的执行范围。当约束来源或仓库惯例指明时，传递实现步骤的 `runnableCheck` 和 `qualityCommand`。
   - `stub_detected` → 返回步骤 1，并以原有的执行范围和 `incompleteImplementations[]` 重新调用 task-executor
   - `blocked` → 应用“专家结果受理”
   - `verification_incomplete` → 保留完整结果以供最终重试，并进入步骤 4
   - `pass` → 推进到步骤 4
4. **提交**：满足适用模式的质量边界后，提交已完成任务的变更集

### 实现后评审（Medium/Large，所有任务完成后）

对于 Lite 模式下的工作计划任务集合，在依赖文档的评审者之前运行最终质量检查。其他情况应用“专家结果受理”中的证明局限重试。在解除或保留每个结果后继续，并仅报告重复出现的证明局限。

解析工作计划中可读的设计文档；缺少输入将阻塞评审。

按 subagents-orchestration-guide 的实现后评审单元发出 code-reviewer 调用，并在 Normal 模式下调用 security-reviewer 和 scope-reviewer，然后等待全部结果：
- code-reviewer（subagent_type: "code-reviewer"）→ 每个评审单元调用一次，使用解析出的 `governingDocuments`、该单元变更的文件作为 `implementationFiles`、该单元的任务作为任务范围，以及工作计划路径
- security-reviewer（subagent_type: "security-reviewer"）→ 依据相同的 `governingDocuments`，以已完成任务实际变更的文件作为 `implementationFiles`，评审已完成的实现
- scope-reviewer（subagent_type: "scope-reviewer"）→ 按实现后评审单元的“整体变更的输入”调用一次

应用 subagents-orchestration-guide 的实现后评审状态路由与修复/重跑规则。呈现统一报告；在完整评审集达到评审裁定的收敛条件之后，进入最终清理。

对于 Small，跳过此依赖文档的评审。在任务提交后，对保留的证明局限重试一次；以观测到的 `observable_verification` 依据完成，并报告任何仍然无法取得的证据。当该次重试改变了仓库时，在相应的 quality-fixer 对其返回 `pass` 或 `verification_incomplete` 之后，于完成报告之前提交该变更。

### 最终清理

对于 Medium/Large，在完成报告之前，若评审修正或证明局限重试在最后一次任务提交之后遗留了未提交的变更，先在相应的 quality-fixer 对其返回 `pass` 或 `verification_incomplete` 之后提交这些变更。随后删除本流程所消耗的实现任务文件。Small 不创建任务文件。所消耗的任务文件是临时的工作状态，不在流程的多次运行之间保留。

本流程与规模无关，可能执行单层或多层计划，因此清理必须覆盖从计划的执行者通道生成任务文件时可能产生的每一种任务命名模式：

- 针对从本次运行所使用的工作计划路径派生出的 `{plan-name}`，删除匹配以下任意模式的每一个文件：
  - `docs/plans/tasks/{plan-name}-task-*.md`（单层任务）
  - `docs/plans/tasks/{plan-name}-backend-task-*.md`（多层计划的后端部分）
  - `docs/plans/tasks/{plan-name}-frontend-task-*.md`（多层计划的前端部分）
- 保留工作计划本身（`docs/plans/{plan-name}.md`）—— 由用户决定是否在最终评审后删除它

如果文件系统错误导致任务文件残留，记录该清理失败并继续完成报告。

## 执行方式

所有工作均通过子智能体执行。
子智能体的选择遵循 subagents-orchestration-guide 技能。
