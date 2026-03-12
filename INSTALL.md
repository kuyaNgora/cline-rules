# SDD Universal - Installation Guide

## Quick Start

### Option 1: Copy Files (Simplest)

```bash
# For Claude Desktop
cp -r rules/* ~/.claude/rules/
mkdir -p ~/.sdd
cp -r resources/* ~/.sdd/

# For Cursor / VSCode
cp -r rules/* ~/.config/cursor/rules/
mkdir -p ~/.sdd
cp -r resources/* ~/.sdd/
```

### Option 2: Symlinks (For Updates)

```bash
# Navigate to your project or home directory
cd /path/to/your/project

# Create symlinks for easy updates
ln -s $(pwd)/rules/* ~/.claude/rules/
ln -s $(pwd)/resources/* ~/.sdd/
```

### Option 3: Use In-Project

Keep `rules/` and `resources/` in your project root and configure your AI agent to read from them.

---

## Verify Installation

Run any SDD command to verify:

```bash
/brief test-feature A test feature
```

If the command works, installation is successful.

---

## Agent-Specific Paths

| Agent | Rules Path | Resources Path |
|-------|-----------|----------------|
| Claude Desktop | `~/.claude/rules/` | `~/.sdd/` |
| Cursor | `~/.config/cursor/rules/` | `~/.sdd/` |
| VSCode + Cline | `~/.claude/rules/` | `~/.sdd/` |
| OpenCode | `~/.config/opencode/rules/` | `~/.sdd/` |

---

## First Steps After Installation

1. Initialize your project with SDD:
   ```bash
   /sdd-init
   ```

2. Create your first feature brief:
   ```bash
   /rief user-auth User authentication system
   ```

3. Or create a full project roadmap:
   ```bash
   /sdd-full-plan Complete application roadmap
   ```

---

## What Gets Installed

### Rules (27 files)
- Core system documentation (4 files)
- Command definitions (23 files)

### Resources (33 files)
- Skills: Domain knowledge patterns (5 files)
- Hooks: Iteration patterns (2 files)
- Templates: Document templates (6 files)
- References: Patterns and checklists (3 files)
- Assets: Diagram templates (1 file)
- Config: Configuration file

---

## Troubleshooting

### Commands not recognized
- Verify files are in the correct directory
- Check file permissions
- Restart your AI agent/editor

### Resources not found
- Ensure `~/.sdd/` directory exists
- Verify resources were copied correctly
- Check paths in command files

---

## Updates

To update SDD Universal:

```bash
# Pull latest changes (if using git)
git pull

# If using symlinks, updates are automatic
# If using copies, re-run the copy commands
```

---

## Version

**SDD Universal v4.1** - Spec-Driven Development for any AI assistant

See [`README.md`](README.md) for overview and [`ARCHITECTURE.md`](ARCHITECTURE.md) for design details.
