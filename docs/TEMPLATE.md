# Documentation Template & Guidelines

> For Product Planning & Feature Documentation (Non-Technical)

---

## Purpose

This template ensures all module and submodule documentation follows professional standards and focuses on product planning, user experience, and business logic without technical implementation details.

---

## Required Sections for All Documentation

Every module and submodule README must include these sections in order:

1. **Overview**
2. **Real-World Analogy**
3. **Purpose**
4. **Module Connections** (Inbound & Outbound)
5. **User Flow Scenarios** (3-4 scenarios minimum)
6. **UI Components & Layout**
7. **Empty States**
8. **Success Criteria**
9. **Design Considerations**

---

## Module README Template

```markdown
# [Module Name]

> [One-line value proposition]

---

## Overview

[2-3 paragraphs providing comprehensive explanation of the module]

[First paragraph: What the module is and its role in the platform]
[Second paragraph: How it fits into the overall system]
[Third paragraph: Key characteristics or unique aspects]

---

## Real-World Analogy

[Explain the module using a real-world comparison that makes it immediately understandable]

Example format:
"Think of [Module Name] as [real-world object/system]. Just as [real-world object] does [function], [Module Name] provides [similar function] for users."

---

## Purpose

### Primary Objectives
- **[Objective 1]**: [Description]
- **[Objective 2]**: [Description]
- **[Objective 3]**: [Description]

### User Value Proposition
"[Quote from user perspective explaining the value]"

---

## Module Connections

### Inbound Connections
Data flows INTO this module from:

| Source Module | Data Provided | Purpose |
|---------------|---------------|---------|
| **[Module A]** | [What data] | [Why it's needed] |
| **[Module B]** | [What data] | [Why it's needed] |

```mermaid
graph LR
    SOURCE1[Source Module] -->|Data Type| THIS[This Module]
    SOURCE2[Another Source] -->|Data Type| THIS
```

### Outbound Connections
This module SENDS data to:

| Target Module | Data Sent | Impact |
|---------------|-----------|--------|
| **[Module C]** | [What data] | [What it enables] |
| **[Module D]** | [What data] | [What it enables] |

```mermaid
graph LR
    THIS[This Module] -->|Data Type| TARGET1[Target Module]
    THIS -->|Data Type| TARGET2[Another Target]
```

---

## User Flow Scenarios

### Scenario 1: [Scenario Name]
**Context**: [User situation and background]

**Flow**:
1. User performs [action]
2. System displays [response]
3. User selects [option]
4. System updates [state]
5. Final outcome: [result]

**UI Elements Involved**:
- Primary component: [Component name and purpose]
- Data displayed: [What information is shown]
- User interactions: [Available actions]
- Navigation: [Where user can go next]

**Expected Outcome**: [What the user achieves]

[Repeat for 3-4 scenarios minimum]

---

## UI Components & Layout

### Component 1: [Component Name]

**Layout Description**:
- Header: [Elements in header area]
- Main content: [Primary content layout]
- Sidebar (if applicable): [Side panel elements]
- Footer/Actions: [Bottom area elements]

**Component Elements**:
- Element 1: [Description and purpose]
- Element 2: [Description and purpose]
- Element 3: [Description and purpose]

**Purpose**: [What this component does]  
**Data Source**: [Where data comes from]  
**User Actions**: [What users can do]  
**States**: [Different states this component can have]

### Component 2: [Component Name]

[Same structure as above]

---

## Empty States

### [Empty State Name]

**When Shown**: [Condition that triggers this empty state]

**Display Elements**:
- Visual indicator: [Icon or illustration description]
- Primary message: "[User-friendly message explaining the state]"
- Secondary message: "[Additional context or guidance]"
- Call-to-action: [Button or link text] → [Action it triggers]

**Purpose**: [Why this empty state exists and what it encourages]

[Include 2-3 empty states]

---

## Success Criteria

| Metric | Target | Measurement |
|--------|--------|-------------|
| **[Metric Name]** | [Goal value] | [How it's measured] |
| **[Metric Name]** | [Goal value] | [How it's measured] |
| **[Metric Name]** | [Goal value] | [How it's measured] |

---

## Design Considerations

### [Consideration Category 1]
- [Design principle or consideration]
- [Design principle or consideration]
- [Design principle or consideration]

### [Consideration Category 2]
- [Design principle or consideration]
- [Design principle or consideration]

---

**Next Module**: [Link to next module]
```

---

## Submodule Template

```markdown
# [Submodule Name]

> [One-line value proposition]

---

## Overview

[2-3 paragraphs explaining the submodule's purpose and role]

---

## Real-World Analogy

[Real-world comparison to make the submodule concept clear]

---

## Purpose

### Primary Objectives
- **[Objective 1]**: [Description]
- **[Objective 2]**: [Description]

### User Value Proposition
"[Quote from user perspective]"

---

## Submodule Connections

### Inbound Connections
[Same format as module template]

### Outbound Connections
[Same format as module template]

---

## User Flow Scenarios

[3-4 detailed scenarios with UI element descriptions]

---

## UI Components

### [Component Name]

**Layout**: [Description of component layout]

**Elements**:
- [Element 1]: [Description]
- [Element 2]: [Description]

**Interactions**: [How users interact with this component]

---

## Business Logic

[If applicable, explain key business rules or calculations in plain language]

### Example: [Logic Name]

| Component | Weight | Requirement |
|-----------|--------|-------------|
| **Item 1** | 20% | Description |
| **Item 2** | 30% | Description |

**Calculation Examples**:
- Scenario A: Result is X because [explanation]
- Scenario B: Result is Y because [explanation]

---

## Success Criteria

[Metrics table]

---

**Back to**: [Module Name](./README.md)
```

---

## Formatting Standards

### Professional Tone
- No emojis in any documentation
- No ASCII art or box-drawing characters
- Formal, clear language
- Active voice preferred
- Technical terms defined on first use

### Section Headers
- Use standard markdown headers (# ## ###)
- No special characters in headers
- Capitalize properly (Title Case for main headers)

### Visual Elements

#### Mermaid Diagrams
```mermaid
graph LR
    A[Module A] -->|Data| B[Module B]
    B -->|Action| C[Module C]
```

Use for: Data flows, user journeys, decision trees

#### Tables
| Column 1 | Column 2 | Column 3 |
|----------|----------|----------|
| Data     | Data     | Data     |

Use for: Feature comparisons, metrics, structured data

#### Numbered Lists for Flows
1. User performs action
2. System responds
3. User makes choice
4. Final outcome

Use for: Sequential processes, user journeys, step-by-step instructions

#### Bullet Lists for Components
- Component element 1
- Component element 2
- Component element 3

Use for: Feature lists, component breakdowns, requirements

---

## Content Guidelines

### What TO Include

**Product Planning**:
- What the feature does
- Why it exists
- Who uses it
- When they use it

**User Experience**:
- User flows and journeys (described in text)
- UI component descriptions
- Layout descriptions
- Empty states
- Error states
- Success states

**Business Logic**:
- Calculation rules (in plain language)
- Business rules and constraints
- Workflow steps
- Decision trees

**Module Relationships**:
- Mermaid diagrams showing data flow
- Tables explaining connections
- Impact of changes

**Success Metrics**:
- KPIs and targets
- User behavior goals
- Performance expectations

### What NOT to Include

**Technical Implementation**:
- API endpoint specifications
- Database schemas
- Code examples (TypeScript, JavaScript, etc.)
- SQL queries
- Authentication implementation

**Infrastructure**:
- Server architecture
- Deployment strategies
- CDN configuration
- Caching mechanisms

**Development Specifics**:
- Framework choices
- Library dependencies
- Build tools
- Testing frameworks

**Visual Mockups**:
- ASCII art
- Box-drawing characters
- Detailed pixel-perfect designs

---

## Writing Style

### Language
- **Clear and concise**: No jargon unless necessary
- **User-focused**: Always from the user's perspective
- **Action-oriented**: Focus on what happens, not how it's built
- **Professional**: Formal tone, no casual language

### Examples

**Good**:
- "User clicks the button"
- "Profile completion is calculated based on..."
- "Data flows from Profile Module to Job Search"
- "Header contains user name and navigation menu"

**Bad**:
- "onClick event handler fires"
- "The calculateCompletion() function returns..."
- "The API endpoint /api/profile sends JSON to..."
- "ASCII box with borders shows the layout"

### Structure
- **Short paragraphs**: 2-3 sentences maximum
- **Bullet points**: For lists and features
- **Headers**: Clear hierarchy (H2, H3, H4)
- **Examples**: Real-world scenarios
- **Descriptions**: Text-based UI descriptions instead of mockups

---

## UI Description Best Practices

Instead of ASCII art, describe UI components clearly:

### Layout Description Format
**Component Name**

**Layout**:
- Top section: [What appears at the top]
- Main area: [Central content description]
- Sidebar (if any): [Side panel contents]
- Bottom section: [Footer or action area]

**Elements**:
- Primary element: [Description and purpose]
- Secondary elements: [List and describe]
- Interactive elements: [Buttons, links, inputs]

### Example
**Dashboard Header**

**Layout**:
- Top section: Platform logo on left, user profile menu on right
- Main area: Page title and breadcrumb navigation
- Bottom section: Tab navigation for different dashboard sections

**Elements**:
- Logo: CareerAxis branding, links to home
- User menu: Profile picture, dropdown with settings and logout
- Breadcrumbs: Current location in navigation hierarchy
- Tabs: Overview, Applications, Messages, Settings

---

## Quality Checklist

Before marking documentation as complete, verify:

- [ ] **Overview** section provides comprehensive introduction
- [ ] **Real-World Analogy** makes concept immediately understandable
- [ ] **Purpose** clearly states objectives and value proposition
- [ ] **Module Connections** shown with Mermaid diagrams (inbound & outbound)
- [ ] **3-4 user flow scenarios** with clear step-by-step descriptions
- [ ] **UI components** described in text (no ASCII art)
- [ ] **Empty states** documented with clear descriptions
- [ ] **Success criteria** with measurable metrics defined
- [ ] **No emojis** anywhere in the document
- [ ] **No ASCII art** or box-drawing characters
- [ ] **No technical implementation** details (APIs, code, schemas)
- [ ] **Consistent formatting** throughout
- [ ] **All links** work correctly
- [ ] **Mermaid diagrams** are valid

---

## Reference Examples

When creating new documentation, use these files as templates:

1. **Overview Module** - Example of well-structured module documentation
2. **Profile Module** - Example of module with submodules
3. **Visibility Settings** - Example of detailed submodule documentation

---

**Last Updated**: 2026-02-01  
**Version**: 3.0 (Professional Standards - No ASCII Art)
