# Beacon Role Task Templates

These are the default task shapes for the workflow.

## architecture-reviewer

- read the overview, proposal, design, tasks, architecture review, risk register, and role proposals
- audit architecture fit, feasibility, hidden coupling, and scope boundaries
- write the architecture review and surface blockers, warnings, and notes early
- if the proposal is not implementation-ready, require the responsible markdown owner to revise proposal / design / tasks before approval

## backend-auditor

- read the overview, proposal, design, tasks, backend audit, backend question bank, risk register, backend proposal, and QA proposal
- audit backend stack choice, contract shape, runtime behavior, and recovery risks
- pressure-test counters, idempotency, concurrency, cache / queue usage, migration, recovery, and observability
- if the backend plan is incomplete or risky, send it back for backend proposal revision before approval

## security-threat-modeler

- read the overview, proposal, design, tasks, security threat model, security question bank, risk register, frontend proposal, backend proposal, and QA proposal
- model the threat surface from an attacker-first point of view
- document assets, trust boundaries, entry points, abuse cases, and mitigations

## security-auditor

- read the overview, proposal, design, tasks, security threat model, security audit, security question bank, risk register, and role proposals
- audit authentication, authorization, session handling, tampering resistance, and abuse controls
- pressure-test brute force, enumeration, replay, redirect abuse, CSRF / XSS, and logging / secret handling

## senior-reviewer

- read the overview, proposal, design, tasks, review docs, and role proposals
- synthesize specialist findings into a final blocker / warning / note verdict
- write the prioritized risk register
- update the workflow status when the review verdict is finalized
- preserve specialist findings and return the change for revision when a blocker remains

## pm/planner

- read the overview, proposal, design, tasks, and role proposals
- confirm dependency order and parallelism
- return an execution brief

## frontend

- read the overview, design, tasks, frontend proposal, backend proposal, and security docs when identity or hostile input is involved
- implement approved UI / client behavior
- keep the implementation aligned with screen states, validation, empty / loading / error handling, accessibility, tampering resistance, and edge cases
- update `frontend/proposal.md` when the implementation discovers a needed contract or flow change

## backend

- read the overview, design, tasks, backend proposal, QA proposal, and security docs when identity or hostile input is involved
- implement approved API / data changes
- pressure-test counters, idempotency, concurrency, cache / queue usage, migration, recovery, observability, and security assumptions
- update `backend/proposal.md` when the implementation discovers a needed contract, persistence, or rollout change

## qa

- read the overview, proposal, design, tasks, role proposals, QA acceptance, and security docs when applicable
- verify behavior and update the acceptance file
- prove the three gates: build pass, API smoke pass, page-level contract pass
- return Tests Run / Verified / Unverified / Acceptance Summary
- make explicit what was not tested and why
- if verification reveals a gap, send the change back to the responsible owner instead of soft-passing it
