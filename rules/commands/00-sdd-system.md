# SDD (Spec-Driven Development) System v4.1 — Agent Port

Create specifications **before** code. Plan-approve-execute for all operations.

Agent note: Agent is permission-based for file edits and terminal commands unless Auto-Approve is enabled. Treat “wait for approval” checkpoints as chat checkpoints. [web:73][web:104]

## Architecture Overview
User Request → Agent Agent → (ROLE blocks) → Verification → Completion

## Roles (ported from .cursor/agents)
- sdd-explorer, sdd-planner, sdd-implementer, sdd-verifier, sdd-reviewer, sdd-orchestrator

## Workflows
- SDD 2.5: `/brief` → `/evolve` → `/refine`
- Full SDD: `/research` → `/specify` → `/plan` → `/tasks` → `/implement`
- Roadmaps: `/sdd-full-plan` → `/execute-task` or `/execute-parallel`

## Todo Execution Rules
1) Read entire list before starting
2) Execute in order; respect dependencies
3) Mark completion `- [ ]` → `- [x]`
4) Document blockers
5) Verify after implementation (ROLE: sdd-verifier)

## File Organization
All feature outputs go in `specs/` as documented in commands.
