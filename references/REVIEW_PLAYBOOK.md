# Beacon Review Playbook

The review track runs in parallel with clarification and planning.

It must:

- use a senior reviewer to synthesize the final go / no-go verdict
- let an architecture reviewer audit feasibility, hidden coupling, and scope boundaries
- let a backend auditor audit compatibility, runtime, dependency, and recovery risks
- let a security threat modeler map attacker-first abuse cases and trust boundaries
- let a security auditor verify authentication, authorization, session handling, and abuse resistance
- write a risk register with blocker / warning / note callouts
- update the review docs before asking for approval
- use the backend question bank whenever the backend path touches counters, caching, idempotency, concurrency, migrations, recovery, or observability
- use the security question bank whenever a flow touches login, session, identity, secrets, redirects, rate limits, or hostile client behavior

The review track should block approval if it finds a blocker that the user has not explicitly accepted.

## Revision Loop

- If architecture review finds a blocker or an unresolved scope ambiguity, return the change to the proposal / design / tasks owner, revise the affected markdown, and re-enter clarification mode before approval.
- If backend audit finds a blocker or an unresolved contract / runtime ambiguity, return the change to the backend proposal owner, revise the contract, persistence, idempotency, or recovery notes, and re-enter clarification mode before approval.
- If security review finds a blocker or an unresolved trust-boundary ambiguity, return the change to the security / backend / frontend owner as needed, revise the relevant markdown, and re-enter clarification mode before approval.
- The senior reviewer synthesizes the specialist results, but does not erase them or bypass a blocker.
