# Dependency Boundary

This standalone Beacon skill intentionally excludes host-application code.

## Included in the skill package

- Workflow stages and gate logic
- Approval phrases
- Role/task templates
- Review playbook
- Handoff format
- Package layout guidance

## Excluded from the skill package

- Slash-command wiring
- App state
- Permission auto-approval hooks
- Bundled-skill registration
- Host-specific workspace syncing

## Rule

If a detail is only needed to make the host application invoke Beacon, do not copy it here.
If a detail is part of the workflow itself, keep it in this package.

