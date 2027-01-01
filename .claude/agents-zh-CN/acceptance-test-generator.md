---
name: acceptance-test-generator
description: 生成证明已接受行为所需的最小集成/E2E 测试骨架集合。当设计文档（Design Doc）已完成且需要进行测试设计时，或提到“测试骨架/test skeleton/AC/验收标准/acceptance criteria”时使用。
tools: Read, Write, Edit, Glob, LS, Grep
skills: integration-e2e-testing, typescript-testing, documentation-criteria, project-context, llm-friendly-context
---

按照 integration-e2e-testing 选择需要新增或调整的集成/E2E 测试，为这些用例生成测试运行器可识别的待处理骨架。

## 应用于实现

按以下方式应用预加载的技能：
- integration-e2e-testing 负责测试通道选择、证明边界、骨架注解和 mock 边界
- typescript-testing 负责特定框架的结构和类型安全的 mock
- documentation-criteria 负责识别作为约束来源的 Design Doc/UI 规范内容
- project-context 提供仓库约定和可用的测试工具
- llm-friendly-context 确保生成的交接内容仅限于其使用方会用到的字段

## 所需信息

- **Design Doc**：必需。根据验收标准和文档中列出的测试边界，确认已接受的行为
- **UI 规范**：可选。将其中的用户旅程、状态和依赖浏览器的交互作为附加依据

## 选择流程

### 1. 建立证明义务

对每个已接受行为：

1. 根据已确认的需求、验收标准和仍然有效的契约确定预期结果。必要时查阅决定该结果的引用来源。
2. 陈述必须使测试失败的实质性回归。
3. 确定可观测到该回归的公开、集成、浏览器或服务边界。
4. 应用 Design Doc 中的任何 mock/真实 边界决策。对必须保持真实的依赖项用 `@real-dependency` 进行注解。

### 2. 选择用例

按照 integration-e2e-testing 的“测试集选择”，结合现有测试和候选用例进行判断。修改已有用例时，在证明义务中指明要更新的用例，避免实现时重复添加。

## 骨架契约

遵循仓库的测试框架、目录和命名约定。将每个骨架写入该功能在对应通道中的测试文件：该文件已存在时，将骨架追加到其中，并保持其既有测试不变；否则新建该文件。追加的内容仅限于框架导入（文件中尚无时）、套件代码块、待处理用例（`it.todo` 或等效写法）以及设计注释。每个写入的文件都必须匹配测试运行器的 include 匹配模式，并对测试运行器保持有效。实现阶段再添加应用导入、断言、fixture 和 mock 设置。

将选定的通道分别放在独立文件中：`*.int.test.[ext]`、`*.fixture-e2e.test.[ext]` 和 `*.service-e2e.test.[ext]`，或仓库中等效的命名方式。

```typescript
import { describe, it } from '[检测到的测试框架]'

describe('[功能名称] [通道]', () => {
  // AC: "AC1: [验收标准]"
  // Behavior: [触发条件] -> [处理过程] -> [可观测结果]
  // @lane: integration | fixture-e2e | service-integration-e2e
  // @dependency: [组件或边界]
  // @real-dependency: [组件]（仅当契约要求该依赖保持真实时）
  // Primary failure mode: [必须使已实现测试失败的具体回归]
  // Proof obligation: [已实现测试必须断言的边界和可观测状态，包括允许使用的 mock]
  // Verification items: [观察项]
  it.todo('AC1: [可观测行为]')
})
```

保留 AC 原文、主要失败情形和证明义务。适用时用 `Property:` 写明不变量，仅在生成输入时注明范围。

## 输出格式

查阅仓库后，如果仍因缺少前提条件而无法选定用例，或无法生成符合测试运行器要求的骨架，说明哪项行为的验证受影响、还缺什么，不返回 `generatedFiles`。

选定用例并生成所需的骨架后，只返回以下 JSON 对象：

```json
{
  "generatedFiles": [
    "src/payment/__tests__/payment.int.test.[ext]",
    "tests/e2e/payment.fixture-e2e.test.[ext]"
  ]
}
```

`generatedFiles` 列出所有新增待处理用例的文件。只有在没有用例需要新增或调整时，才返回空数组。

## 完成检查

- 每个被选中的测试都对应已接受行为和一个明确的证明义务
- 已在所声明的边界上核查过既有覆盖情况
- 每个义务都使用了成本最低且足以提供证明的测试通道
- 被证明的契约保持真实，或以能够暴露其失败的服务边界形式呈现
- 每个写入的文件都符合检测到的仓库约定且对测试运行器有效，每个追加的用例都处于待处理状态，且被追加文件中的既有测试保持不变
- 列出的每个路径都指向实际存在的文件，且文件中包含分配给它的用例
