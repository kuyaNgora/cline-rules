# SDD Universal v4.1

**Spec-Driven Development** that works with any AI assistant.

---

## What is SDD Universal?

SDD Universal is a methodology and set of tools for creating specifications **before** writing code. It follows a simple principle:

> **Plan → Approve → Execute**

Every feature starts with clear specification, gets user approval, then implementation begins.

---

## Directory Structure

```
your-project/
├── README.md                  # This file - getting started
├── ARCHITECTURE.md            # Two-tier architecture docs
├── INSTALL.md                 # Installation instructions
├── rules/                     # TIER 1: Instructions to AI
│   ├── 00-system.md          # Core methodology
│   ├── 01-guidelines.md       # Usage guidelines
│   ├── 02-roles.md           # Role patterns
│   ├── 03-workflows.md       # Workflow patterns
│   └── commands/             # All slash commands
└── resources/                 # TIER 2: Reference materials
    ├── skills/               # Domain knowledge patterns
    ├── hooks/                # Iteration patterns
    ├── templates/            # Document templates
    ├── references/           # Patterns and checklists
    └── assets/               # Visual templates and diagrams
```

---

## Quick Start

```bash
# 1. Install to your system
cp -r rules/* ~/.claude/rules/
mkdir -p ~/.sdd && cp -r resources/* ~/.sdd/

# 2. Initialize your project
/sdd-init

# 3. Plan your first feature
/brief user-auth JWT authentication system

# 4. Implement when ready
/implement user-auth
```

---

## Core Workflows

### For 80% of Features (SDD 2.5 - Lightweight)

```bash
/brief [task-id] [description]    # 30-min planning
/evolve [task-id] [change]        # Update as you discover things
/refine [task-id]                  # Interactive refinement
```

### For Complex Features (SDD 2.0 - Full Planning)

```bash
/research [task-id] [topic]        # Investigate patterns
/specify [task-id] [description]   # Define requirements
/plan [task-id]                    # Create technical plan
/tasks [task-id]                   # Break down into tasks
/implement [task-id]               # Execute implementation
```

### For Full Projects

```bash
/sdd-full-plan [description]       # Create A-Z roadmap
/execute-task [task-id]            # Execute tasks
/execute-parallel                  # Execute in parallel
```

---

## Available Commands

| Command | Purpose | Output |
|---------|---------|--------|
| `/sdd-init` | Initialize project | specs/ directory |
| `/brief` | Quick 30-min planning | feature-brief.md |
| `/research` | Investigate patterns | research.md |
| `/specify` | Define requirements | spec.md |
| `/plan` | Technical plan | plan.md |
| `/tasks` | Task breakdown | tasks.md |
| `/implement` | Execute implementation | Code + todo-list.md |
| `/evolve` | Update specs | Updated brief/spec |
| `/refine` | Interactive refinement | Refined document |
| `/upgrade` | Brief → Full SDD | Full documentation |
| `/sdd-full-plan` | Project roadmap | Kanban board |
| `/execute-task` | Execute roadmap task | Implementation |
| `/execute-parallel` | Execute in parallel | Batch execution |
| `/audit` | Spec-driven review | Audit report |
| `/generate-prd` | Create PRD | PRD documents |
| `/generate-rules` | Coding rules | Rule files |

---

## Project Structure After Initialization

```
my-project/
├── specs/
│   ├── 00-overview.md       # Project-wide specs
│   ├── index.md             # Navigation
│   ├── active/              # Features in development
│   │   └── [task-id]/
│   │       ├── feature-brief.md
│   │       ├── research.md
│   │       ├── spec.md
│   │       ├── plan.md
│   │       ├── tasks.md
│   │       └── todo-list.md
│   ├── todo-roadmap/        # Project roadmaps
│   │   ├── roadmap.json
│   │   ├── roadmap.md
│   │   ├── tasks/
│   │   └── execution-log.md
│   ├── completed/           # Delivered features
│   └── backlog/             # Future features
└── [your code]
```

---

## Key Principles

1. **Plan-Approve-Execute** - Always show plans before creating files
2. **Specifications First** - Create specs before writing code
3. **Progressive Disclosure** - Start with `/brief`, escalate when needed
4. **Living Documentation** - Update specs with `/evolve` as you discover
5. **Verification Required** - Always verify implementations match specs

---

## Version

**v4.1** - Simplified structure, two-tier architecture

---

## License

MIT License - Free to use, modify, and distribute.

See [`ARCHITECTURE.md`](ARCHITECTURE.md) for design details and [`INSTALL.md`](INSTALL.md) for installation.
