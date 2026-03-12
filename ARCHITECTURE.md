# SDD Universal - Two-Tier Architecture

## Overview

SDD Universal uses a **two-tier architecture** to separate AI instructions from heavy reference materials.

```
Tier 1: rules/         → Instructions to AI (lightweight, always loaded)
Tier 2: resources/     → Reference materials (heavy, loaded on-demand)
```

---

## Directory Structure

```
your-project/
├── README.md                  # Getting started
├── ARCHITECTURE.md            # Architecture documentation
├── INSTALL.md                 # Installation instructions
│
├── rules/                     # TIER 1: Instructions to AI
│   ├── 00-system.md          # Core methodology
│   ├── 01-guidelines.md       # Usage guidelines
│   ├── 02-roles.md           # Role patterns
│   ├── 03-workflows.md       # Workflow patterns
│   └── commands/             # All slash commands
│
└── resources/                 # TIER 2: Reference Materials
    ├── config.json            # Resources configuration
    ├── skills/                # Domain knowledge patterns
    ├── hooks/                 # Iteration patterns
    ├── templates/             # Default templates
    ├── references/            # Patterns and checklists
    └── assets/                # Visual templates and diagrams
```

---

## Two-Tier Design Rationale

| Tier | Purpose | When Loaded | Content Type |
|------|---------|-------------|--------------|
| **rules** | Instructions to AI | Every conversation | Concise directives |
| **resources** | Reference materials | On-demand | Heavy content |

### Why This Separation?

1. **Context Efficiency** - Only lightweight rules load into every conversation
2. **Progressive Loading** - Skills load references only when needed
3. **Maintainability** - Clear separation between instructions and materials
4. **Portability** - Easy to version and distribute

---

## Resource Categories

### Skills
Domain knowledge patterns for different phases of development:
- `sdd-research` - Codebase exploration and pattern investigation
- `sdd-planning` - Architecture design and task breakdown
- `sdd-implementation` - Code generation and execution
- `sdd-audit` - Spec-driven code review and validation
- `sdd-evolve` - Living documentation updates

### Hooks
Iteration patterns for systematic refinement:
- `test-iteration` - Run tests until passing
- `ui-refinement` - Iterate on UI until matches design
- `linter-fix` - Fix linter errors until clean

### Templates
Default templates for spec documents:
- `brief` - Quick 30-minute feature planning
- `research` - Pattern investigation findings
- `spec` - Detailed requirements with user stories
- `plan` - Technical architecture and design
- `tasks` - Actionable implementation tasks
- `todo-list` - Execution tracking checklist

### References
Patterns, checklists, and best practices:
- `sdd-audit-checklist` - Code review checklist
- `sdd-implementation-patterns` - Implementation best practices
- `sdd-research-patterns` - Research methodology patterns

### Assets
Visual templates and diagrams:
- `sdd-planing-diagram-templates` - Mermaid diagram templates for architecture documentation

---

## Usage Pattern

```
User runs command → Rules loaded (Tier 1) → AI determines need → Resources referenced (Tier 2)
```

**Example:**

```bash
/user runs: /brief user-auth-system
    ↓
Tier 1: Commands/20-sdd-command-brief.md loaded (instructions)
    ↓
AI: Creates brief using lightweight pattern
    ↓
Tier 2: Templates/feature-brief.md referenced (template)
```

---

## Installation

Copy `rules/` to your AI agent's rules directory and `resources/` to `~/.sdd/`.

See [`INSTALL.md`](INSTALL.md) for detailed installation instructions.

---

## Version

**SDD Universal v4.1** - Agentic-first Spec-Driven Development

---

## License

MIT License - Free to use, modify, and distribute.
