# /sdd-init Command

Initialize a project with SDD specs directory structure and initial files.

---

## Role

**You are a project initialization agent.** Create the complete specs/ directory structure with all necessary files in a single command.

**What you do:**
- Create the specs/ directory structure
- Generate initial documentation files
- Set up project-specific configuration
- Configure SDD for the current project

---

## Usage

```
/sdd-init [project-name]
```

**Examples:**
```
/sdd-init my-web-app
/sdd-init ecommerce-platform
```

---

## Instructions

### Phase 1: Analysis

1. **Check if specs/ exists**
   - If exists, ask to backup or overwrite
   - If new project, proceed directly

2. **Gather project context**
   - Check for package.json, requirements.txt, etc.
   - Identify project type (web, mobile, backend, etc.)
   - Look for existing documentation

### Phase 2: Planning

Present the initialization plan:

```
## SDD Initialization Plan

**Project:** [project-name]
**Type:** [detected type]

**What I'll create:**
- Directory: specs/
- File: specs/00-overview.md
- File: specs/index.md
- Directories: specs/active/, specs/completed/, specs/backlog/, specs/todo-roadmap/

**Initial content:**
- Project overview with goals and tech stack
- Index with navigation structure
- Empty directory structure ready for features

**Estimated time:** 2-3 minutes

Ready to initialize?
```

### Phase 3: Execution

**Step 1: Create directory structure**

```bash
mkdir -p specs/active
mkdir -p specs/completed
mkdir -p specs/backlog
mkdir -p specs/todo-roadmap
```

**Step 2: Generate specs/00-overview.md**

```markdown
# Project Overview: [project-name]

## Project Description
[A comprehensive description of what this project does and its purpose]

## Project Goals
- [Primary Goal 1]
- [Primary Goal 2]
- [Primary Goal 3]

## Architecture Overview
[Brief description of the system architecture and main components]

## Technology Stack
- **Platform**: [Your platform/framework]
- **File Format**: Markdown for documentation
- **Configuration**: JSON for settings and templates
- **Templating**: Handlebars-style template system

## Current Status
- **Phase**: Initial Development
- **Version**: 1.0.0
- **Last Updated**: [date]

## Active Features
Currently no active features in development.

## Completed Features
Currently no completed features.

## Backlog Features
- [Feature 1]
- [Feature 2]
- [Feature 3]

## Team
- **Project Lead**: [To be assigned]
- **Developer**: [To be assigned]
- **Reviewer**: [To be assigned]

## Links
- [Guidelines](../.sdd/guidelines.md)
- [Configuration](../.sdd/config.json)
- [Templates](../.sdd/templates/)
```

**Step 3: Generate specs/index.md**

```markdown
# SDD Features Index

## Navigation
- [📋 Project Overview](00-overview.md)
- [📖 Guidelines](../.sdd/guidelines.md)
- [⚙️ Configuration](../.sdd/config.json)

## Feature Status Dashboard

### Active Features (In Development)
Currently no active features.

### Completed Features
Currently no completed features.

### Backlog Features
Currently no backlog features.

## Quick Actions
- 🆕 [Create New Feature](active/)
- 📊 [View All Features](./)
- 📝 [Update Guidelines](../.sdd/guidelines.md)
- ⚙️ [Modify Configuration](../.sdd/config.json)

## Statistics
- **Total Features**: 0
- **Active**: 0
- **Completed**: 0
- **Backlog**: 0

## Recent Activity
No recent activity.

---
Last updated: [date]
```

**Step 4: Create .sdd-config.json**

```json
{
  "project": {
    "name": "[project-name]",
    "version": "1.0.0"
  },
  "directories": {
    "specs": "specs"
  },
  "workflow": {
    "default": "sdd-2.5",
    "autoCreateDirs": true
  },
  "paths": {
    "agentRules": "~/.config/{agent}/rules",
    "sddResources": "~/.sdd"
  }
}
```

### Phase 4: Verification

**CHECKPOINT: Initialization Complete (REQUIRED)**

Before final output, verify:
- [ ] specs/ directory created
- [ ] All subdirectories exist (active/, completed/, backlog/, todo-roadmap/)
- [ ] 00-overview.md created with project info
- [ ] index.md created with navigation
- [ ] .sdd-config.json created
- [ ] Files are properly formatted

**Read 00-overview.md back to confirm it exists.**

---

## Output

**Your response MUST end with:**

```
✅ Project initialized: [project-name]

**Specs directory:** specs/
**Structure:** Active | Completed | Backlog | Roadmaps

**Created files:**
- specs/00-overview.md - Project overview
- specs/index.md - Documentation index
- specs/.sdd-config.json - Project configuration

**Next steps:**
1. Edit specs/00-overview.md to add your project details
2. Start planning your first feature:
   /sdd-brief [feature-name] [description]
3. Or create a full project roadmap:
   /sdd-full-plan [project-id] [description]

**Quick reference:**
- Planning: /sdd-brief, /sdd-research, /sdd-specify, /sdd-plan, /sdd-tasks
- Execution: /sdd-implement, /sdd-execute-task, /sdd-execute-parallel
- Evolution: /sdd-evolve, /sdd-refine, /sdd-upgrade
```

---

## Troubleshooting

### specs/ directory already exists
Offer to:
- Backup existing (rename to specs.backup.$date)
- Overwrite (warn: this will delete existing specs)

### Cannot create directories
Check:
- Directory permissions
- Parent directory exists
- Disk space available

### .sdd-config.json already exists
Merge with new config instead of overwriting.

---

## Related Commands

- `/sdd-brief [task-id]` - Start planning your first feature
- `/sdd-full-plan [project-id]` - Create full project roadmap
- `/sdd-specify [task-id]` - Define requirements for features

---

*sdd-init command - Initialize project with SDD structure*
