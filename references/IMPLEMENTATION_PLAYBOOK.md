# Beacon 实现阶段手册

当流程进入实现阶段时：

1. 阅读 overview、proposal、design、tasks、review 文档、角色提案和 QA 记录。
2. 产出一个简洁的执行计划。
3. 使用 Task 工具或项目对应机制分派角色工作。
4. 在 implementing 阶段默认让前端和后端并行推进，只有真实依赖阻塞时才串行。
5. 等实现完成到可验证状态后再拉入 QA。
6. 在最终交接前更新 QA acceptance 文件。
7. 保持 workflow 状态与当前阶段一致。

最小执行形态：

- senior-reviewer: synthesize specialist findings, finalize the risk register, and set the review gate
- architecture-reviewer: audit architecture fit, feasibility, scope boundaries, and hidden coupling
- backend-auditor: audit backend stack, contracts, runtime behavior, and question-bank pressure tests
- security-threat-modeler: map attacker-first abuse cases, trust boundaries, and threat scenarios
- security-auditor: audit authentication, authorization, session handling, tampering resistance, and abuse controls
- pm/planner: confirm task order, dependency edges, and what done means
- frontend: implement UI and client-side contract integration
- backend: implement API / data changes and validation logic
- qa: verify implemented behavior, run tests, and record verified / unverified areas

执行规则：

- 一个可写文件在同一时间只能有一个 owner
- 默认不要把前端和后端串行，除非真实依赖阻塞并行
- 在验证完成且收口记录完整前，不得宣布完成
- 当 reviewer 或 QA 发现 blocker 时，重新打开受影响的 markdown，让责任 owner 修订
