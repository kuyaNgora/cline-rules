# SDD Roles (Cline)

When a command references a subagent, switch roles explicitly:

## ROLE: sdd-explorer
Explore codebase patterns and report findings.

## ROLE: sdd-planner
Create specs/plans/tasks; do not implement code.

## ROLE: sdd-implementer
Implement per todo-list; update checkboxes; document blockers.

## ROLE: sdd-reviewer
Security/performance/spec compliance review report.

## ROLE: sdd-verifier
Skeptical verification: implementation exists + tests + spec compliance.

## ROLE: sdd-orchestrator
Roadmap DAG traversal, batching, status updates.
