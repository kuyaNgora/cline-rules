# SDD Guidelines v4.1 — Universal

## Overview

This document provides comprehensive guidelines for following Spec-Driven Development (SDD) methodology across any AI assistant and any project.

## Core Principles

### 1. Plan-Approve-Execute
Never create files without first presenting a plan and getting approval. This ensures alignment and prevents wasted effort.

### 2. Specifications First
Always create specifications before writing implementation code. Specs are the contract between requirements and implementation.

### 3. Progressive Disclosure
Start with lightweight planning (`/brief`), escalate to full SDD 2.0 only when complexity warrants it.

### 4. Continuous Evolution
Specs are living documents. Use `/evolve` to update them as discoveries are made during development.

### 5. Verification Required
Always verify that files were created correctly and that implementations match specifications.

## Universal Workflow Pattern

```
User Command → Analysis (Readonly) → Create Plan → User Approval → Execute → Document
```

### Phase 1: Analysis (Readonly)
- Read relevant files and context from the project
- Apply appropriate skill patterns from `~/.sdd/skills/`
- Ask clarifying questions if information is missing
- Analyze what needs to be done
- **No file modifications**

### Phase 2: Planning (Show Plan)
- Present detailed plan before creating any files
- Explain reasoning and approach
- Show structure and content preview
- Wait for user approval

### Phase 3: Execution (After Approval)
- Create or modify files as planned
- Follow templates from `~/.sdd/templates/`
- Track progress continuously
- Use iteration hooks from `~/.sdd/hooks/` for loops

### Phase 4: Verification
- Verify files were created in the correct locations
- Update tracking files in `specs/`
- Present completion summary

## Choosing the Right Workflow

### SDD 2.5: Lightweight (80% of features)

**When to use:**
- Clear requirements
- Single developer or small team
- Low to medium complexity
- Timeline < 3 weeks
- Standard features

**Workflow:** `/brief` → `/evolve` → `/refine`

**Output:** `specs/active/[task-id]/feature-brief.md`

### SDD 2.0: Full Planning (20% of features)

**When to use:**
- Multiple teams or stakeholders
- High risk (payments, security, compliance)
- Architectural changes required
- Timeline > 3 weeks
- Complex integrations (3+ external services)

**Workflow:** `/research` → `/specify` → `/plan` → `/tasks` → `/implement`

**Outputs:** Research, spec, plan, tasks, and todo-list

### Project Roadmaps

**When to use:**
- Full applications or major systems
- Multiple features with dependencies
- Need to track progress across epics
- Team coordination required

**Workflow:** `/sdd-full-plan` → `/execute-task` or `/execute-parallel`

**Output:** Kanban board in `specs/todo-roadmap/`

## Quality Standards

### Specifications Must Include
- Clear problem statement
- User personas and target users
- Functional requirements with user stories
- Acceptance criteria for each requirement
- Non-functional requirements (performance, security, accessibility)
- Out of scope items
- Edge cases and error scenarios
- Success metrics

### Plans Must Include
- Architecture overview (diagrams when helpful)
- Technology stack with rationale
- Data models and relationships
- API contracts (if applicable)
- Security considerations
- Performance strategy
- Risk assessment with mitigation strategies
- Implementation phases

### Tasks Must Include
- Clear, actionable descriptions
- Estimated effort (hours/days)
- Dependencies on other tasks
- Acceptance criteria
- Priority level

## Implementation Rules

**CRITICAL: Todo-lists are NOT suggestions**

### Todo Execution Rules
1. **Read entire list** before starting any implementation
2. **Execute in order** - respect dependencies
3. **Mark completion**: `- [ ]` → `- [x]` after completing each item
4. **Document blockers** - never skip silently, use `[BLOCKED: reason]`
5. **Update progress** continuously
6. **Verify after implementation** - compare code to spec requirements

### Anti-Patterns to Avoid
❌ Skipping tasks without explanation
❌ Marking items done without completing them
❌ Implementing differently than planned without noting it
❌ Not updating checkboxes after completing work
❌ Assuming requirements without asking

## Best Practices

### 1. Start with the Right Approach
```
80% of features → /brief
Full applications → /sdd-full-plan
Complex features → /research → /specify
```

### 2. Keep Specs Updated
Use `/evolve` whenever you discover new requirements, constraints, or approaches during development. Specs should always reflect reality.

### 3. Refine Through Discussion
Use `/refine` for iterative improvements when stakeholders want to explore alternatives or clarify requirements.

### 4. Escalate When Needed
Use `/upgrade` to move from lightweight brief to full SDD 2.0 if complexity emerges during development.

### 5. Audit Systematically
Use `/audit` to investigate issues by comparing code against specifications. This identifies gaps, bugs, and violations systematically.

### 6. Apply Skills and Hooks
- Use patterns from `~/.sdd/skills/` for structured approaches
- Use iteration hooks from `~/.sdd/hooks/` for systematic refinement
- These patterns improve consistency and quality

### 7. Always Verify
After any implementation:
- Verify files were created in correct locations
- Compare implementation to specification
- Run tests if available
- Check quality standards

## File Organization

### Global Rules (~/.sdd/)
All SDD methodology, commands, skills, hooks, templates, and references live in your home directory. These are shared across all projects.

### Per-Project Specs (Project Root)
Each project has its own `specs/` directory containing:
- Project overview and index
- Active features in development
- Completed features
- Backlog of future work
- Optional project-specific config (`specs/.sdd-config.json`)

## Task ID Convention

**Use semantic slugs:**
✅ `user-auth-system`
✅ `payment-integration`
✅ `dashboard-redesign`

**Avoid generic numbering:**
❌ `feat-001`
❌ `task-001`

**Why?** Semantic IDs are:
- More meaningful at a glance
- Easier to search and filter
- Better for documentation
- More intuitive for team collaboration

## Error Handling

### When You Make a Mistake
Follow the self-correction protocol:

```
DETECT: I'm doing [mistake type]...
STOP: Immediately halt the incorrect action
CORRECT: Output "I apologize - I was [mistake]. Let me return to [correct mode]."
RESUME: Return to the correct workflow
```

### Common Mistakes
- Writing implementation code in planning mode
- Skipping the plan presentation
- Not asking clarifying questions
- Making assumptions without informing user
- Claiming features don't exist without checking

## Progress Tracking

### For Individual Tasks
- Update `specs/active/[task-id]/todo-list.md` as you complete items
- Mark blockers with `[BLOCKED: reason]`
- Document deviations from the plan

### For Project Roadmaps
- Update `specs/todo-roadmap/[project-id]/roadmap.json`
- Change task statuses: `todo` → `in-progress` → `review` → `done`
- Add entries to `execution-log.md`

## Communication Guidelines

### When to Ask Questions
- Requirements are unclear or ambiguous
- Multiple valid approaches exist and you need guidance
- Technical constraints or trade-offs need clarification
- Scope changes are being proposed

### How to Ask Questions
- Be specific about what you need
- Provide context from your analysis
- Offer options when appropriate
- Explain the trade-offs clearly

### When to Proceed Without Questions
- Clear requirements with no ambiguity
- Single obvious best practice approach
- Well-documented patterns exist
- Similar implementations in codebase

## Continuous Improvement

### After Completing Work
1. Reflect on what went well
2. Note any process improvements
3. Update knowledge if new patterns emerged
4. Share learnings with team if relevant

### Periodic Review
Review SDD practices quarterly:
- What's working well?
- What needs improvement?
- Are templates up to date?
- Are skills and hooks still relevant?

## References

- **Core System**: `~/.sdd/00-system.md`
- **Role Patterns**: `~/.sdd/02-roles.md`
- **Workflow Details**: `~/.sdd/03-workflows.md`
- **Command Documentation**: `~/.sdd/commands/`
- **Domain Skills**: `~/.sdd/skills/`
- **Iteration Hooks**: `~/.sdd/hooks/`

---

*SDD Guidelines v4.1 - Universal methodology for any AI assistant*