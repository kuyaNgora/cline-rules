# Technical Plan: [Feature Name]

**Task ID:** [task-id]
**Status:** Ready for Implementation
**Based on:** spec.md / feature-brief.md

## 1. System Architecture

[Overview with diagram or description]

### Architecture Decisions
| Decision | Choice | Rationale |
|----------|--------|-----------|
| [Decision] | [Choice] | [Why] |
| [Decision] | [Choice] | [Why] |

## 2. Technology Stack

| Layer | Technology | Version | Rationale |
|-------|-----------|---------|-----------|
| [Layer] | [Tech] | [Version] | [Why] |

### Dependencies
```json
{
  "dependencies": {
    "package": "version"
  }
}
```

## 3. Component Design

### Component: [Name]
- **Purpose:** [What it does]
- **Responsibilities:** [Key responsibilities]
- **Interfaces:** [Public API]
- **Dependencies:** [What it needs]

## 4. Data Model

```typescript
// [EntityName]
interface [EntityName] {
  id: string;
  [field]: [type];
}
```

### Relationships
- [Entity A] → [Entity B]: [Relationship type]

## 5. API Contracts

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| [GET/POST/PUT/DELETE] | [/path] | [Description] |

### Request/Response Examples
```typescript
// GET /api/resource
interface Response {
  id: string;
  [field]: [type];
}
```

## 6. Security Considerations
- **Authentication:** [How users authenticate]
- **Authorization:** [How access is controlled]
- **Data Protection:** [How data is secured]
- **Validation:** [Input validation approach]

## 7. Performance Strategy
- **Optimization Targets:** [Performance goals]
- **Caching:** [Caching approach]
- **Scaling:** [How it scales]

## 8. Implementation Phases

### Phase 1: [Phase Name]
- [ ] [Task 1]
- [ ] [Task 2]

### Phase 2: [Phase Name]
- [ ] [Task 1]
- [ ] [Task 2]

## 9. Risk Assessment

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| [Risk] | [High/Med/Low] | [High/Med/Low] | [How to prevent] |

## 10. Open Questions
- [ ] [Unresolved item]

*Technical plan created with SDD 4.0*
