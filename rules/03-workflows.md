# SDD Workflows v4.1 — Universal

Detailed workflows for all SDD commands and patterns. Each workflow follows the universal pattern: Analysis → Planning → Execution → Verification.

## Universal Workflow Structure

All SDD commands follow this four-phase structure:

```
Phase 1: Analysis (Readonly)
  - Read context
  - Apply relevant patterns
  - Ask clarifying questions
  - No file modifications

Phase 2: Planning (Show Plan)
  - Present detailed plan
  - Explain reasoning
  - Show structure preview
  - Wait for approval

Phase 3: Execution (After Approval)
  - Create/modify files
  - Follow templates
  - Track progress
  - Use iteration hooks

Phase 4: Verification
  - Verify files created
  - Update tracking
  - Present summary
```

---

## Setup Workflow

### Command: `/sdd-init [project-name]`

**Purpose:** Initialize project with specs/ directory structure

**Pattern Sequence:** Planner → Verifier

**Workflow:**

**Phase 1: Analysis**
1. Check if specs/ exists
   - If exists, ask to backup or overwrite
   - If new project, proceed directly
2. Gather project context:
   - Check for package.json, requirements.txt
   - Identify project type (web, mobile, backend)
   - Look for existing documentation

**Phase 2: Planning**
Present with:
- Project name and detected type
- Directory structure to create
- Initial files to generate
- Estimated time
- Wait for approval

**Phase 3: Execution**
1. Create directories:
   ```bash
   mkdir -p specs/active
   mkdir -p specs/completed
   mkdir -p specs/backlog
   mkdir -p specs/todo-roadmap
   ```
2. Generate `specs/00-overview.md` with:
   - Project summary
   - Goals
   - Tech stack (placeholder)
   - Quick start guide
3. Generate `specs/index.md` with:
   - Navigation structure
   - Empty tables for tracking
   - Statistics
4. Generate `specs/.sdd-config.json` with:
   - Project name and version
   - Directory settings
   - Workflow preferences
   - Path definitions

**Phase 4: Verification**
1. Verify all directories created
2. Check all files exist and are formatted
3. Present completion summary

**Output:** Complete specs/ directory structure with initial files

---

## SDD 2.5: Lightweight Workflow

### Command: `/brief [task-id] [description]`

**Purpose:** Quick 30-minute planning for standard features

**Pattern Sequence:** Planner → Verifier

**Workflow:**

**Phase 1: Analysis**
1. Parse task-id and feature description
2. Check existing patterns in codebase (apply Explorer pattern)
3. Ask clarifying questions if:
   - Problem statement unclear
   - Users not defined
   - Must-have vs nice-to-have not distinguished
   - Technical constraints unknown
4. Assess complexity (determine if SDD 2.0 needed instead)

**Phase 2: Planning**
Present plan with:
- Task ID and feature name
- Research scope (what to search)
- Brief structure preview
- Estimated time
- Ask for approval

**Phase 3: Execution**
1. Create directory: `specs/active/[task-id]/`
2. Conduct quick research (15 min) - apply Explorer pattern
3. Generate `feature-brief.md` with:
   - Problem statement
   - Target users
   - Core requirements (must-haves, nice-to-haves)
   - Technical approach
   - Next actions
   - Success criteria
   - Open questions

**Phase 4: Verification**
1. Verify file created
2. Check required sections present
3. Present completion summary

**Output:** `specs/active/[task-id]/feature-brief.md`

---

### Command: `/evolve [task-id] [change-description]`

**Purpose:** Update specs with discoveries during development

**Pattern Sequence:** Planner → Verifier

**Workflow:**

**Phase 1: Analysis**
1. Find existing spec in `specs/active/[task-id]/`
2. Read all related files
3. Categorize change: Discovery/Refinement (Low), Addition/Modification (Medium), Removal/Architecture (High)
4. Assess if upgrade to full SDD 2.0 is needed

**Phase 2: Planning**
Present with:
- Task ID and file to update
- Change summary, type, impact
- Before/after diff
- Changelog entry
- Recommendation
- Wait for approval

**Phase 3: Execution**
1. Update spec file preserving context
2. Add changelog entry
3. Note cross-references
4. Update status if marked "Complete"
5. Increment version and update date

**Phase 4: Verification**
1. Read file back to confirm changes
2. Verify changelog added
3. Present summary

**Output:** Updated `specs/active/[task-id]/[file].md`

---

### Command: `/refine [task-id]`

**Purpose:** Interactive refinement through discussion

**Pattern Sequence:** Explorer → Planner → Verifier

**Workflow:**

**Phase 1: Analysis**
1. Find refinement targets in `specs/active/[task-id]/`
2. Present available documents
3. Load target document
4. Summarize current state

**Phase 2: Planning (Conversation)**
1. Start refinement conversation
2. Ask targeted follow-up questions
3. Explore improvements through discussion
4. Track refinement requests

**Phase 3: Planning (Show Changes)**
Present with:
- Document being updated
- Proposed changes (before/after)
- Change types (ADD/MODIFY/REMOVE/CLARIFY)
- Summary of changes
- Changelog entry
- Wait for approval

**Phase 4: Execution**
1. Apply all approved changes
2. Add change labels if helpful
3. Update version and timestamp
4. Add changelog entry

**Phase 5: Verification**
1. Read file back
2. Confirm updates applied
3. Present summary

**Output:** Updated `specs/active/[task-id]/[file].md`

---

## SDD 2.0: Full Planning Workflow

### Command: `/research [task-id] [research-topic]`

**Purpose:** Investigate patterns and gather context

**Pattern Sequence:** Explorer

**Workflow:**

**Phase 1: Analysis**
1. Parse task-id and research topic
2. Clarify research scope:
   - Internal patterns only?
   - External solutions only?
   - Both?
3. Plan research strategy

**Phase 2: Planning**
Present with:
- Task ID and topic
- Research questions
- Internal research scope
- External research scope
- Output structure
- Estimated time
- Wait for approval

**Phase 3: Execution**
1. Create directory: `specs/active/[task-id]/`
2. Conduct internal research (apply Explorer pattern):
   - Search codebase for patterns
   - Document findings with examples
   - Note reusability
3. Conduct external research:
   - Evaluate technologies/options
   - Document pros/cons
   - Create comparison matrix
4. Generate `research.md` with:
   - Executive summary
   - Codebase analysis
   - External solutions
   - Comparison matrix
   - Recommendations
   - Open questions

**Phase 4: Verification**
1. Verify file created
2. Check all sections present
3. Read file back to confirm

**Output:** `specs/active/[task-id]/research.md`

---

### Command: `/specify [task-id] [feature-description]`

**Purpose:** Define detailed requirements

**Pattern Sequence:** Planner

**Workflow:**

**Phase 1: Analysis**
1. Parse task-id and feature description
2. Check for existing `research.md`
3. Ask clarifying questions:
   - Problem & users
   - Core requirements
   - Constraints & success
4. Validate: problem stated, 3+ requirements, 1+ exclusion

**Phase 2: Planning**
Present with:
- Task ID and feature name
- What was understood
- Specification structure
- User stories count
- Edge cases count
- Wait for approval

**Phase 3: Execution**
Generate `spec.md` with:
- Problem statement
- User personas
- Functional requirements (with user stories and acceptance criteria)
- Non-functional requirements
- Out of scope
- Edge cases & error handling
- Success metrics
- Open questions
- Revision history

**Phase 4: Verification**
1. Verify file created
2. Check all sections present
3. Read file back to confirm

**Output:** `specs/active/[task-id]/spec.md`

---

### Command: `/plan [task-id]`

**Purpose:** Create technical implementation plan

**Pattern Sequence:** Planner

**Prerequisites:** Must have `spec.md` or `feature-brief.md`

**Workflow:**

**Phase 1: Analysis**
1. Read specifications (prefer `spec.md`, fallback to `feature-brief.md`)
2. Read `research.md` if exists
3. Extract requirements
4. Analyze codebase patterns
5. Identify decisions needed

**Phase 2: Planning**
Present with:
- Task ID
- Architecture overview
- Tech stack
- Components
- Data model
- API design
- Wait for approval

**Phase 3: Execution**
Generate `plan.md` with:
- System architecture
- Technology stack
- Component design
- Data model
- API contracts
- Security considerations
- Performance strategy
- Implementation phases
- Risk assessment
- Open questions

**Phase 4: Verification**
1. Verify file created
2. Read file back to confirm

**Output:** `specs/active/[task-id]/plan.md`

---

### Command: `/tasks [task-id]`

**Purpose:** Break down plan into actionable tasks

**Pattern Sequence:** Planner

**Prerequisites:** Must have `plan.md`

**Workflow:**

**Phase 1: Analysis**
1. Read `plan.md`
2. Read `spec.md` if exists
3. Read `research.md` if exists
4. Extract implementation phases
5. Identify dependencies

**Phase 2: Planning**
Present with:
- Task ID
- Number of phases and tasks
- Estimated effort
- Key dependencies
- Wait for approval

**Phase 3: Execution**
Generate `tasks.md` with:
- Summary table
- Phases with tasks
- Each task has:
  - Description
  - Acceptance criteria
  - Effort estimate
  - Priority
  - Dependencies
- Quick reference checklist

**Phase 4: Verification**
1. Verify file created
2. Check all tasks have criteria and estimates
3. No task exceeds 2 days

**Output:** `specs/active/[task-id]/tasks.md`

---

### Command: `/implement [task-id]`

**Purpose:** Execute planned implementation

**Pattern Sequence:** Implementer → Verifier

**Prerequisites:** Must have `plan.md`

**Workflow:**

**Phase 1: Analysis**
1. Read `plan.md` (required)
2. Read `spec.md`, `tasks.md`, `research.md`, `feature-brief.md` (if exist)
3. Check for existing `todo-list.md`
4. If no `tasks.md`, create basic todo-list from plan

**Phase 2: Planning**
Present with:
- What will be built
- Execution order/phases
- Files to create/modify
- Patterns to follow
- Todo-list preview (5-10 key items)
- Wait for approval

**Phase 3: Execution**
1. Create or update `todo-list.md` with:
   - Task phases
   - Individual todos
   - Progress log
2. Execute todos systematically (apply Implementer pattern):
   - Read entire todo-list first
   - Execute in order
   - Mark completion: `- [ ]` → `- [x]`
   - Document blockers
   - Update progress
3. Handle blocked items:
   - Report reason
   - Offer options
   - Update todo-list with `[BLOCKED: reason]`
4. Show progress every 3-5 items

**Phase 4: Verification**
1. Verify all todos complete or blocked
2. Check code follows patterns
3. Run tests if available
4. Present completion summary

**Output:**
- Production code
- Updated `specs/active/[task-id]/todo-list.md`
- Completion summary

---

## Project Roadmap Workflow

### Command: `/sdd-full-plan [project-id] [description]`

**Purpose:** Create comprehensive A-Z project roadmap

**Pattern Sequence:** Planner → Orchestrator

**Workflow:**

**Phase 1: Analysis**
1. Parse project-id and description
2. Gather requirements:
   - Goal, users, tech stack
   - Timeline, team size
   - Must-haves, nice-to-haves
3. Assess complexity (Simple/Medium/Complex/Enterprise)

**Phase 2: Planning**
Present with:
- Project ID and description
- Epic structure
- Complexity level
- Estimated duration
- SDD approach
- Wait for approval

**Phase 3: Execution**
Create directory structure:
```
specs/todo-roadmap/[project-id]/
├── roadmap.json
├── roadmap.md
├── tasks/
└── execution-log.md
```

Generate:
1. `roadmap.json` with:
   - Project metadata
   - Kanban columns
   - Tasks/epics with dependencies
   - SDD command mappings
   - DAG structure
2. `roadmap.md` with:
   - Project overview
   - Kanban board
   - Epic details
   - Execution commands
3. Task files in `tasks/`
4. `execution-log.md`

**Phase 4: Verification**
1. Verify `roadmap.json` is valid
2. Verify `roadmap.md` is readable
3. Check tasks have SDD mappings
4. Verify no circular dependencies

**Output:** Complete project roadmap in `specs/todo-roadmap/[project-id]/`

---

### Command: `/execute-task [task-id]`

**Purpose:** Execute task from roadmap

**Pattern Sequence:** Orchestrator → Implementer → Verifier

**Workflow:**

**Phase 1: Analysis**
1. Find roadmap in `specs/todo-roadmap/*/roadmap.json`
2. Locate task by ID
3. Validate dependencies complete (status "done")
4. Determine SDD command to run

**Phase 2: Planning**
Present with:
- Task ID and command to execute
- Dependencies status
- Expected output
- Wait for approval

**Phase 3: Execution**
1. Update task status to "in-progress"
2. Execute appropriate SDD command
3. Link spec to task
4. Update status to "review"
5. Log execution in `execution-log.md`
6. Identify unblocked tasks

**Phase 4: Verification**
1. Verify task status updated
2. Check spec linked
3. Present summary

**Output:** Updated roadmap and spec files

---

### Command: `/execute-parallel [project-id]`

**Purpose:** Execute multiple tasks in parallel

**Pattern Sequence:** Orchestrator → (Multiple Implementer) → Verifier

**Workflow:**

**Phase 1: Analysis**
1. Read roadmap DAG
2. Extract `dag.roots` and `dag.parallelGroups`
3. Identify ready tasks (todo + dependencies done + canParallelize)

**Phase 2: Planning**
Present with:
- Project ID
- Ready tasks identified
- Parallel batch organization
- Estimated duration
- Wait for approval

**Phase 3: Execution**
For each parallel batch:
1. Apply Implementer pattern to each ready task
2. Execute tasks simultaneously where possible
3. Collect results
4. Update roadmap statuses
5. Apply Verifier pattern to validate implementations
6. Identify next ready tasks
7. Repeat until all tasks complete

**Phase 4: Verification**
1. Verify all task statuses
2. Generate completion report
3. Present execution timeline

**Output:** Complete project execution with all tasks done

---

## Special Workflows

### Command: `/generate-prd [project-name] [description]`

**Purpose:** Generate PRD through Socratic questioning

**Pattern Sequence:** Planner

**Workflow:**

**Phase 1: Analysis (Conversation)**
Ask 5 questions one at a time:
1. Problem & Goal
2. Core Features
3. Tech Stack
4. Out of Scope
5. Additional Context

**Phase 2: Planning**
Present with:
- What was gathered
- Document structure
- Validation status
- Wait for approval

**Phase 3: Execution**
Generate two documents:
1. `full-prd.md` - Comprehensive PRD
2. `quick-prd.md` - AI-optimized summary

**Phase 4: Verification**
1. Validate quality (clarity, completeness, actionability)
2. Present summary

**Output:** `specs/active/[project-name]/full-prd.md` and `quick-prd.md`

---

### Command: `/audit [task-id] [issue]`

**Purpose:** Spec-driven technical audit

**Pattern Sequence:** Verifier → Reviewer

**Workflow:**

**Phase 1: Analysis**
1. Load specifications (spec.md, plan.md, tasks.md, todo-list.md)
2. If no specs, offer general code review
3. Identify completed tasks
4. Read implementation files

**Phase 2: Planning**
Present with:
- Task ID and scope
- Areas to audit
- Wait for approval

**Phase 3: Execution**
1. Apply Reviewer pattern for security/performance
2. Apply Verifier pattern for spec compliance
3. Generate findings with:
   - Location
   - What spec says
   - What code does
   - Severity (CRITICAL/MAJOR/MINOR/OUTDATED)
4. Create audit report

**Phase 4: Verification**
1. Verify findings documented
2. Present summary with severity counts

**Output:** Audit report in `specs/active/[task-id]/audit-report.md`

---

### Command: `/upgrade [task-id] [reason]`

**Purpose:** Escalate from brief to full SDD 2.0

**Pattern Sequence:** Planner

**Prerequisites:** Must have `feature-brief.md`

**Workflow:**

**Phase 1: Analysis**
1. Find existing brief
2. Read and analyze
3. Walk through escalation decision tree
4. Validate upgrade need

**Phase 2: Planning**
Present with:
- Task ID
- Documents to create
- Content mapping from brief
- Brief preservation plan
- Wait for approval

**Phase 3: Execution**
Create:
1. `research.md` - Expand from brief
2. `spec.md` - Expand requirements
3. `plan.md` - Expand architecture
4. `tasks.md` - Expand next actions
5. Update `feature-brief.md` with upgrade notice

**Phase 4: Verification**
1. Verify all files created
2. Check brief preserved
3. Present summary

**Output:** Full SDD 2.0 documentation + upgraded brief

---

## Workflow Best Practices

1. **Always follow four-phase structure**
2. **Apply appropriate patterns for each phase**
3. **Wait for approval before execution**
4. **Verify work before completion**
5. **Use global templates** from `~/.sdd/templates/`
6. **Track progress** continuously
7. **Handle blockers** gracefully

---

*SDD Workflows v4.1 - Universal workflows for any AI assistant*