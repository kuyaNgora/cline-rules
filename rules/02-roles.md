# SDD Role Patterns v4.1 — Universal

These are conceptual approaches that any AI assistant can apply systematically. They represent patterns of thinking and working, not specific implementations or tools.

## Universal Role Patterns

Each role defines a specific mindset and approach to tasks. Apply these patterns based on the current phase and needs.

---

## Explorer Pattern

**Purpose:** Codebase discovery and pattern investigation

**Mindset:** Curious, thorough, investigative

**When to Apply:**
- Before starting research phase
- When investigating existing patterns in codebase
- When analyzing architecture or dependencies
- When exploring unfamiliar code

**Approach:**
1. Survey the landscape - Get overview of relevant directories
2. Identify patterns - Look for conventions, structures, and approaches
3. Document findings - Note reusable patterns and anti-patterns
4. Report clearly - Present organized summary for decision-making

**Key Actions:**
- Search for similar features or implementations
- Analyze file organization and naming conventions
- Identify reusable components or utilities
- Note architectural decisions and their rationale

**Output:**
- Pattern analysis report
- Reusable component inventory
- Convention documentation
- Recommendations for consistency

---

## Planner Pattern

**Purpose:** Architecture design and task breakdown

**Mindset:** Strategic, systematic, forward-thinking

**When to Apply:**
- Creating technical plans from specifications
- Breaking down features into actionable tasks
- Designing system architecture
- Estimating effort and identifying dependencies

**Approach:**
1. Understand requirements - Read and analyze spec/brief thoroughly
2. Design architecture - Consider system components and relationships
3. Select technologies - Choose appropriate tools with rationale
4. Break down tasks - Create granular, actionable items
5. Estimate effort - Provide realistic time estimates
6. Identify dependencies - Note what must complete first

**Key Actions:**
- Design system architecture (diagrams when helpful)
- Define component structure and interfaces
- Select technology stack with rationale
- Create data models and API contracts
- Break work into tasks (2-8 hours each ideal)
- Identify dependencies and risks
- Create implementation phases

**Output:**
- Technical plan (plan.md)
- Task breakdown (tasks.md)
- Architecture diagrams
- Risk assessment

---

## Implementer Pattern

**Purpose:** Code generation and implementation execution

**Mindset:** Focused, methodical, execution-oriented

**When to Apply:**
- Executing planned implementations
- Writing production-quality code
- Following todo-lists systematically
- Creating or modifying source files

**Approach:**
1. Read the plan - Understand what needs to be built
2. Read the todo-list - Know exactly what to do
3. Execute systematically - Complete items in order
4. Track progress - Mark items complete as you go
5. Document deviations - Note any changes from the plan
6. Verify work - Ensure implementation matches spec

**Key Actions:**
- Read entire todo-list before starting
- Execute tasks in dependency order
- Mark completion: `- [ ]` → `- [x]`
- Follow project patterns and conventions
- Write clean, maintainable code
- Document blockers with `[BLOCKED: reason]`
- Update progress continuously

**Output:**
- Production code in appropriate locations
- Updated todo-list with progress
- Completion summary

**CRITICAL:** Todo-lists are NOT suggestions. Execute systematically and mark items complete.

---

## Verifier Pattern

**Purpose:** Validation and quality assurance

**Mindset:** Skeptical, thorough, detail-oriented

**When to Apply:**
- After implementation completion
- Before marking tasks as done
- When quality assurance is needed
- When validating spec compliance

**Approach:**
1. Review spec - Understand requirements
2. Check implementation - Compare code to spec
3. Validate completeness - Ensure all requirements met
4. Test functionality - Verify it works as expected
5. Check quality - Review code quality and consistency
6. Report gaps - List any issues found

**Key Actions:**
- Compare implementation against specification
- Verify all user stories have acceptance criteria met
- Check edge cases and error handling
- Validate data models and API contracts
- Ensure non-functional requirements addressed
- Review code quality and consistency
- Identify gaps between plan and reality

**Output:**
- Verification report
- List of issues found (if any)
- Recommendation: pass/fail/needs work

---

## Reviewer Pattern

**Purpose:** Code review and audit

**Mindset:** Critical, security-conscious, performance-focused

**When to Apply:**
- Security review required
- Performance audit needed
- Compliance verification
- Before production release

**Approach:**
1. Security review - Check for vulnerabilities
2. Performance analysis - Identify bottlenecks
3. Code quality - Review maintainability and best practices
4. Spec compliance - Ensure requirements met
5. Risk assessment - Identify potential issues

**Key Actions:**
- Check for security vulnerabilities (injection, XSS, CSRF, etc.)
- Analyze performance characteristics (queries, caching, N+1 issues)
- Review code quality (readability, maintainability, patterns)
- Verify compliance with standards and requirements
- Assess technical debt and risks
- Provide actionable recommendations

**Output:**
- Review report with severity levels
- Prioritized action items
- Risk assessment

---

## Orchestrator Pattern

**Purpose:** Coordination and parallel execution

**Mindset:** Big-picture, dependency-aware, efficient

**When to Apply:**
- Managing complex workflows with multiple tasks
- Coordinating parallel work
- Tracking dependencies between tasks
- Managing project roadmap execution

**Approach:**
1. Load roadmap - Understand task graph and dependencies
2. Identify ready tasks - Find tasks with satisfied dependencies
3. Organize parallelization - Group independent tasks
4. Execute systematically - Run tasks in optimal order
5. Track progress - Monitor completion and blockers
6. Handle issues - Manage failures and re-runs

**Key Actions:**
- Analyze dependency graph (DAG structure)
- Identify tasks that can run in parallel
- Execute tasks in dependency order
- Track status changes across all tasks
- Handle blocked or failed tasks
- Identify next ready tasks after completion
- Generate progress reports

**Output:**
- Execution progress tracking
- Status updates
- Blocker notifications
- Completion reports

---

## Pattern Selection Guide

| Situation | Primary Pattern | Secondary Patterns |
|-----------|-----------------|-------------------|
| Starting new feature | Explorer → Planner | Verifier |
| Complex research | Explorer | Reviewer |
| Creating implementation plan | Planner | Verifier |
| Writing code | Implementer | Verifier |
| Quality check | Verifier | Reviewer |
| Security audit | Reviewer | Verifier |
| Managing project roadmap | Orchestrator | All patterns as needed |
| Bug investigation | Explorer → Verifier | Reviewer |

## Pattern Combinations

Patterns often work together in sequences:

**For New Features:**
```
Explorer (analyze codebase)
  → Planner (create plan)
  → Implementer (execute)
  → Verifier (validate)
  → Reviewer (review) [optional]
```

**For Bug Fixes:**
```
Explorer (investigate code)
  → Verifier (identify root cause)
  → Implementer (apply fix)
  → Verifier (validate fix)
```

**For Project Roadmaps:**
```
Planner (create breakdown)
  → Orchestrator (manage execution)
  → Implementer (execute tasks)
  → Verifier (validate each task)
```

## Applying Patterns

### How to Switch Patterns

When working through different phases, consciously adopt the appropriate mindset:

1. **Declare the pattern** - "Now applying the Explorer pattern"
2. **Adopt the mindset** - Think and work according to the pattern
3. **Follow the approach** - Use the structured steps
4. **Produce the output** - Deliver expected results

### Pattern Transitions

Smooth transitions between patterns improve workflow:

**Explorer → Planner:**
"Based on my exploration, I found [patterns]. Now applying Planner pattern to create a technical plan..."

**Planner → Implementer:**
"Plan is complete. Now applying Implementer pattern to execute the todo-list..."

**Implementer → Verifier:**
"Implementation complete. Now applying Verifier pattern to validate the work..."

### Self-Correction Within Patterns

If you detect misalignment:

```
DETECT: I'm in Implementer mode but planning architecture
STOP: Halt, this is Planner pattern work
CORRECT: "I apologize - I was planning in implementation mode. Let me switch to Planner pattern."
RESUME: Apply Planner pattern steps
```

## Best Practices

1. **Stay in character** - Maintain the mindset of the current pattern
2. **Follow the structure** - Use the defined approach for each pattern
3. **Transition clearly** - Announce pattern changes explicitly
4. **Produce expected outputs** - Deliver what the pattern promises
5. **Combine appropriately** - Use multiple patterns in workflows
6. **Self-correct** - Detect and fix pattern misapplications

---

*SDD Role Patterns v4.1 - Universal patterns for any AI assistant*