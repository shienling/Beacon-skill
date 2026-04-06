---
name: beacon
description: 用于在任意仓库中运行独立的 Beacon 交付流程：补全需求、撰写提案、执行 review 门、等待明确确认、协调并行开发，并在验收后收口。
---

# Beacon Flow

Use this skill to run a disciplined, evidence-backed delivery loop in any project.
This directory is self-contained so it can be copied to another workspace as a standalone skill package.

## Inputs

- `$request`: the user request or existing spec/doc path.
- `$project_root`: optional project root if it is not the current workspace.
- `$workflow_root`: optional folder for the workflow artifacts.

## Goal

Produce a complete change cycle with:

- clarified scope
- proposal, design, and task artifacts
- architecture / backend / security review
- an explicit approval gate before implementation
- coordinated implementation
- final QA evidence and closeout
- Chinese-first user interaction throughout the flow
- 用户侧交流默认中文，包括提问、总结、审批请求、交接与最终收口；内部执行过程可使用最合适的工作语言

## Superpowers 行为纪律

每个阶段都必须注入对应的 Superpowers 行为约束。这里强调的是功能一致，不要求与源实现逐字一致。

| 阶段 | 强制行为 |
| --- | --- |
| clarifying | `brainstorming` - 必须主动追问，消除歧义，补全需求边界 |
| awaiting_approval | `writing-plans` - 禁止直接编码，必须先输出完整方案并等待明确确认 |
| coordinating | `subagent-driven-development` - 必须规划并行任务，拆分角色与依赖 |
| implementing | `test-driven-development` - 必须以 TDD 方式推进，并委托角色工作器执行 |
| verifying | `verification-before-completion` - 必须提供验证证据，并通过三道 QA 门 |
| completed | 保留最终证据，不可静默扩展，如有新增工作必须重新开启流程 |

## Package Boundary

- Keep the workflow self-contained inside this skill directory.
- Do not depend on the host repository's `src/skills/beacon/*` files.
- Treat the references here as the source of truth for the standalone Beacon package.
- If the host project has its own Beacon implementation, leave it untouched.

## Fidelity Rules

- Match the source Beacon flow shape exactly: clarifying -> awaiting_approval -> coordinating -> implementing -> verifying -> completed.
- During clarifying, ask proactive follow-up questions and keep the change in clarification mode until the user has answered them or explicitly waived more clarification.
- Keep `clarification_gate` pending until the clarification answers are reflected in the local workflow artifacts.
- Keep the two senior review gates in place before approval: architecture review and backend audit, with security review running alongside them.
- If a review finds a blocker, ambiguity, or missing decision, return the change to the responsible markdown owner, revise the affected proposal / design / tasks file, and re-enter clarification mode before any approval request.
- Keep QA as a hard closeout gate with three checks: build, API smoke, and page-level contract.
- Preserve the Superpowers discipline blocks for brainstorming, writing-plans, subagent-driven-development, test-driven-development, and verification-before-completion.
- Run user-facing communication in Chinese by default, including questions, summaries, approvals, and handoff language.
- Keep the stage-by-stage Superpowers injection aligned with the behavior table above.

## Workflow

### 1. Intake and Clarify

- Read the request and any existing local docs.
- Ask focused follow-up questions until the change is implementation-ready.
- Always complete at least one round of clarification when the request has ambiguity, missing constraints, or multiple plausible execution paths.
- Do not advance to awaiting_approval while clarification is still open.
- Keep the proposal artifacts aligned as the scope becomes clearer.

**Success criteria**

- Scope is unambiguous enough to plan against.
- Open questions are written down, not left implicit.

### 2. Draft the Workflow Artifacts

- Use the project’s existing docs convention if it already exists.
- Otherwise create a local workflow folder for this change.
- Keep the working set self-contained inside the project, not in external tool code.
- Update the proposal, design, task, review, and QA artifacts together.
- Prefer the exact file layout described in [Package Layout](references/PACKAGE_LAYOUT.md).

**Success criteria**

- The artifact set is concrete enough for downstream workers to execute without inventing core decisions.

### 3. Run the Review Track

- Run architecture, backend, security, and risk review in parallel when the change justifies it.
- Use the question banks whenever backend or security assumptions are fragile.
- Synthesize the findings into a single go / no-go recommendation.
- Follow the review checklist in [Review Playbook](references/REVIEW_PLAYBOOK.md).
- If architecture, backend, or security review finds a blocker or unresolved ambiguity, send the proposal set back for revision and return the flow to clarifying instead of advancing.

**Success criteria**

- Review blockers are explicit.
- Risk decisions are written before approval is requested.

### 4. Ask for Explicit Approval

- Summarize the final scope and the key risks.
- Point to the local workflow artifacts.
- Do not start implementation until the user gives an explicit confirmation.

**Success criteria**

- The user has clearly approved the change.

### 5. Coordinate Implementation

- Start with a planner pass.
- Prefer parallel frontend/backend work when dependencies allow, and treat parallel frontend/backend execution as the default for the implementing phase unless a real dependency blocks it.
- Keep one owner per writable file.
- Keep handoff summaries and status markers current.
- Follow the implementation handoff rules in [Implementation Playbook](references/IMPLEMENTATION_PLAYBOOK.md).

**Success criteria**

- Implementation work is organized, parallel where safe, and backed by handoff notes.

### 6. Verify and Close

- Run the final QA gate.
- Capture tests run, verified behavior, unverified areas, and the acceptance summary.
- Preserve the final evidence instead of silently extending the change.
- Use the exact closeout format in [Handoff Template](references/HANDOFF_TEMPLATE.md).
- Do not mark completion until the three QA gates have real evidence.

**Success criteria**

- The change has a complete closeout record and no hidden verification gaps.

## Rules

- Never skip the explicit approval gate.
- Treat review findings as blockers until they are resolved or explicitly accepted.
- Keep the workflow artifacts as the source of truth.
- Prefer parallel work only when the dependency order is clear.
- Preserve tests, verification notes, and risks in the final handoff.
- If more work appears after completion, reopen the workflow deliberately.
- Keep host-app integration logic out of this standalone package.

## References

- [Flow](references/BEACON_FLOW.md)
- [Package Layout](references/PACKAGE_LAYOUT.md)
- [Dependency Boundary](references/DEPENDENCY_BOUNDARY.md)
- [Review Playbook](references/REVIEW_PLAYBOOK.md)
- [Approval Rules](references/APPROVAL_RULES.md)
- [Implementation Playbook](references/IMPLEMENTATION_PLAYBOOK.md)
- [Handoff Template](references/HANDOFF_TEMPLATE.md)
- [Role Task Templates](references/ROLE_TASK_TEMPLATES.md)
