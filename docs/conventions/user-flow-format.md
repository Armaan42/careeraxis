# User Flow Format Standard

> Structure for user-flow.md files

---

## 1. Scenario Structure
Each scenario must follow this template:

```markdown
### Scenario N: [Descriptive Title]
**Context**: [Pre-condition or user situation]

**Flow**:
1. [Step 1]
2. [Step 2]
3. [Step 3] -> [System Response]

**Key Decision Point**:
- If [Condition A] -> [Outcome A]
- If [Condition B] -> [Outcome B]
```

## 2. Guidelines
- **Granularity**: Focus on high-level user actions, not every click
- **Happy Path**: specific regular flow first
- **Edge Cases**: Document separately or as branches
