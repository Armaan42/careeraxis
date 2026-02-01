# Empty States: Talent Search

> Visual Specifications for Queries

---

## 1. Scenario Matrix

### 1.1. Scenario: Start Screen
**Context**: User hasn't typed anything.

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_telescope_night` |
| **Headline** | "Find your next hire" |
| **Body Copy** | "Search across 30 million profiles using keywords, job titles, or companies." |
| **Suggestion** | "Try searching for 'Project Manager' in 'Chicago'" |

### 1.2. Scenario: Zero Results (Keywords)
**Context**: "Director of Happiness AND Cobol".

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_desert` |
| **Headline** | "We couldn't find anyone" |
| **Body Copy** | "Try loosening your Boolean logic or removing the location filter." |
| **Action** | "Remove 'Cobol'" |

---

## 2. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `search.empty.start` | "Start searching" | "Empieza a buscar" |
