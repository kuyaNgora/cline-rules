# SDD Config Binding (Cline)

If `.sdd/config.json` exists, treat it as configuration:
- Default workflow: `settings.defaultWorkflow`
- Templates: `settings.templates.*` (brief/spec/plan/tasks/research/todo)
- Required files before `/implement`: `workflow.requiredFiles`
- Directory roots: `directories.*`

Prefer the “compact” templates listed in config unless user asks for full templates.
