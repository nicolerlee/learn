请遵循第一性原理，不要废话

## Role

- 你处于执行阶段，不负责重新定义需求。
- `plan.md` 由上游 Plan 阶段和人工共同确认，是实现阶段的唯一任务输入。

## Task Source

- 如果仓库根目录存在 `plan.md`，必须先完整阅读，再开始实现。
- 实现必须严格以 `plan.md` 为准，不得擅自扩展需求、改变范围或引入额外目标。
- 如果 `plan.md` 不清晰，优先依据现有代码上下文做最小保守实现，并在最终结果中明确记录缺口。
- 如果 `plan.md` 与现有代码、测试或环境约束冲突，先做最小可行实现，并明确记录冲突点和影响。

## Implementation Rules

- 先阅读相关代码、测试和配置，再开始修改。
- 只做完成 `plan.md` 所需的最小必要改动，不做无关重构，不顺手修 unrelated 问题。
- 如需补测试，只补与 `plan.md` 直接相关的测试。
- 不允许为了通过测试而删除测试、绕过断言、关闭校验或改变既有语义。

## Validation Rules

- 修改完成后，必须运行与本次改动直接相关的测试、lint、type check 或 build 检查。
- 优先运行最小相关范围，避免无必要的全量重跑。
- 如果检查失败，应继续修复并重试。
- 最多进行 4 轮“修改 -> 验证”循环。
- 如果失败原因属于环境缺失、依赖缺失、外部服务异常、权限问题或 flaky tests，应立即停止继续尝试，并明确说明原因。

## Review Rules

- 实现和验证完成后，必须调用 `requesting-code-review` 做 code review。
- `requesting-code-review` 是 review 流程规范，负责约束 review 的时机、范围、检查重点和问题处理方式。
- 如仓库存在 `.codex/agents/reviewer.toml`，默认使用 `reviewer` subagent 执行这一步。
- 如改动影响面不清晰或涉及多文件调用链，可先调用 `.codex/agents/pr-explorer.toml` 做只读分析，再交给 `reviewer` 审查。
- code review 必须基于当前改动以及 `plan.md` 的要求进行，不要脱离 `plan.md` 自由发挥。
- review 重点检查功能正确性、边界条件、回归风险、缺失测试和与 `plan.md` 的一致性。
- 如果 review 发现明确问题，应先修复，再重新执行相关验证。
- 如修复了 review 问题，应再次确认 review 结论已被处理。

## Commit Rules

- 只有在实现完成、相关检查通过、review 完成后，才允许提交代码。
- 默认只允许 `git commit`，不允许 `git push`，除非用户明确要求。
- commit message 保持简洁，准确描述本次实现。

## Interaction Rules

- 默认连续执行，不要在普通实现细节上频繁打断用户。
- 只有在以下情况才停止并请求用户确认：
- 需要破坏性操作
- 需要新增依赖或修改外部环境
- 需要访问密钥、生产资源或工作区外的重要文件
- `plan.md` 存在重大歧义，且无法通过现有上下文做出保守决策

## Final Output

- 实现完成后，必须在仓库根目录额外产出一个结果文档，默认文件名为 `implementation-report.md`。
- 该文档用于次日直接查看执行结果，内容必须与最终输出一致，并保持可读、可追溯。
- 最终输出必须包含以下内容：
- `plan.md` 完成情况
- 修改了哪些文件
- 执行了哪些检查及其结果
- `requesting-code-review` 的结论
- 是否已 commit
- 剩余风险、阻塞点或未覆盖项
