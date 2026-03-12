# SDD (Spec-Driven Development) System v4.1 — Universal

Create specifications **before** code. Plan-approve-execute for all operations.

## Architecture Overview

User Request → AI Agent → (Apply SDD Patterns) → Verification → Completion

## Core Principles

1. **Plan-approve-execute** - Show plans before creating files
2. **Save outputs to `specs/`** - All specs go in the specs directory
3. **Verify file operations** - Confirm files were created
4. **Ask when uncertain** - Don't guess, clarify
5. **Delegate appropriately** - Break down complex tasks

## Universal Workflow Patterns

### SDD 2.5: Lightweight (80% of features)
`/brief` → `/evolve` → `/refine`

Use for: Standard features, clear requirements, < 3 weeks

### SDD 2.0: Full Planning (20% of features)
`/research` → `/specify` → `/plan` → `/tasks` → `/implement`

Use for: Complex features, high-risk, multi-team, > 3 weeks

### Project Roadmaps
`/sdd-full-plan` → `/execute-task` or `/execute-parallel`

Use for: Full applications, major systems

## Role Patterns (Universal)

These are conceptual approaches, not implementations. Apply these patterns systematically:

| Pattern | Purpose | When to Use |
|---------|---------|-------------|
| Explorer Pattern | Codebase discovery | Before research, pattern investigation |
| Planner Pattern | Architecture design | Creating plans, task breakdowns |
| Implementer Pattern | Code generation | Executing todos, long implementations |
| Verifier Pattern | Validation | After implementation, quality checks |
| Reviewer Pattern | Code review | Security/performance review |
| Orchestrator Pattern | Coordination | Parallel execution, task dependencies |

## File Organization

### Three-Tier Architecture

**Tier 1: Agent Rules (~/.claude/rules/)**
Core methodology and commands read by AI assistant

**Tier 2: SDD Resources (~/.sdd/)**
Skills, hooks, templates, references used by commands

**Tier 3: Project Specs (Project Root)**
Per-project specifications that stay with your code

### Per-Project Specs (Project Root)
```
any-project/
├── specs/                    # All specifications for this project
│   ├── 00-overview.md       # Project-wide specifications
│   ├── index.md             # Navigation and status
│   ├── active/              # Features in development
│   │   └── [task-id]/
│   │       ├── feature-brief.md    # SDD 2.5 brief
│   │       ├── research.md         # SDD 2.0 research
│   │       ├── spec.md             # SDD 2.0 specification
│   │       ├── plan.md             # SDD 2.0 technical plan
│   │       ├── tasks.md            # SDD 2.0 task breakdown
│   │       ├── todo-list.md        # Implementation checklist
│   │       └── progress.md         # Development tracking
│   ├── todo-roadmap/        # Project roadmaps
│   │   ├── roadmap.json        # Kanban board data
│   │   ├── roadmap.md          # Human-readable view
│   │   ├── tasks/              # Individual task files
│   │   └── execution-log.md    # Execution tracking
│   ├── completed/           # Delivered features
│   └── backlog/             # Future features
└── .sdd-config.json         # Project-specific overrides (optional)
```

**Note:** Since `specs/` is already in your project directory, roadmaps go directly in `specs/todo-roadmap/` without an additional project-id subfolder.

## Todo Execution Rules

1. **Read entire list** before starting
2. **Execute in order** - respect dependencies
3. **Mark completion**: `- [ ]` → `- [x]`
4. **Document blockers** - never skip silently
5. **Update progress** continuously
6. **Verify** after implementation

## Configuration

### Global Configuration (~/.sdd/config.json)
- Default settings for all projects
- Path definitions for templates, skills, hooks
- Can be overridden per-project

### Project Configuration (specs/.sdd-config.json)
- Project-specific overrides
- Optional - if not present, use global defaults
- Can customize specs directory, workflow defaults, etc.

## Universal Workflow Pattern

```
User Command → Analysis (Readonly) → Create Plan → User Approval → Execute → Document
```

### Four Phases

**Phase 1: Analysis (Readonly)**
- Read relevant files and context
- Apply appropriate skill patterns
- Ask clarifying questions if needed
- No file modifications

**Phase 2: Planning (Show Plan)**
- Present detailed plan
- Explain reasoning and approach
- Show structure and content preview
- Wait for user approval

**Phase 3: Execution (After Approval)**
- Create or modify files as planned
- Follow templates and guidelines
- Track progress continuously
- Use iteration hooks for loops

**Phase 4: Verification**
- Verify files were created
- Update tracking files
- Present completion summary

## Task ID Convention

- **Use semantic slugs**: `user-auth-system`, `payment-integration`, `dashboard-redesign`
- **Avoid generic numbering**: `feat-001`, `task-001` (unless project requires it)
- **Focus on meaningful, searchable identifiers**

## Available Commands

### Setup Commands
- `/sdd-init` - **Initialize project** with specs/ structure (ONE COMMAND!)

### Planning Commands
- `/brief [task-id] [description]` - Quick 30-min planning
- `/research [task-id] [topic]` - Investigate patterns
- `/specify [task-id] [description]` - Define requirements
- `/plan [task-id]` - Create technical plan
- `/tasks [task-id]` - Break down into tasks

### Execution Commands
- `/implement [task-id]` - Execute planned implementation
- `/execute-task [task-id]` - Execute roadmap task
- `/execute-parallel` - Execute tasks in parallel

### Evolution Commands
- `/evolve [task-id] [change]` - Update specs with discoveries
- `/refine [task-id]` - Interactive refinement
- `/upgrade [task-id] [reason]` - Escalate to full SDD

### Special Commands
- `/sdd-full-plan [description]` - Create A-Z roadmap
- `/generate-prd [project-name] [description]` - Generate PRD
- `/generate-rules` - Generate coding rules
- `/audit [task-id] [issue]` - Spec-driven audit

## Domain Knowledge Patterns (Skills)

These provide structured approaches for different phases:

| Pattern | Use Case |
|---------|----------|
| Research Patterns | When technical approach is unclear |
| Planning Patterns | When spec exists and you need a plan |
| Implementation Patterns | When plan is ready for execution |
| Audit Checklist | When reviewing code against specs |
| Evolve Process | When updating specs during development |

## Iteration Patterns (Hooks)

Use these patterns for systematic refinement:

| Pattern | Purpose |
|---------|---------|
| Test Iteration | Run tests until pass |
| UI Refinement | Iterate until matches design |
| Linter Fix | Fix errors until clean |

## Best Practices

1. **Choose the right starting point:**
   - `/brief` - For 80% of features
   - `/sdd-full-plan` - For full applications
   - `/research` + `/specify` - For complex features

2. **Keep specs updated with `/evolve`**

3. **Use `/refine` for iterative improvements**

4. **Upgrade when complexity emerges with `/upgrade`**

5. **Use `/audit` to investigate issues systematically**

6. **Apply skills and hooks** for structured approaches

7. **Always verify** after implementation

---

*SDD Universal v4.1 - Works with any AI assistant*
