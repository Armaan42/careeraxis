# Empty States: Job Search

> Visual Specifications for Search Results

---

## 1. Scenario Matrix

### 1.1. Scenario: Zero Results (Exact Match)
**Context**: User searches for something that doesn't exist.

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_desert_island` |
| **Headline** | "No jobs found for 'Fortran' in 'Miami'" |
| **Body Copy** | "Try broadening your search. Remove the location filter or try a similar keyword." |
| **Suggestion A** | "See 'Remote' Fortran jobs" (Link) |
| **Suggestion B** | "See 'Miami' Software jobs" (Link) |
| **Note**| *System automatically triggers fuzzy search fallback below the fold.* |

### 1.2. Scenario: Zero Results (Filter Constraint)
**Context**: User filtered too aggressively (e.g. Salary > $1M).

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_funnel_gray` |
| **Headline** | "Filters are too strict" |
| **Body Copy** | "We found 0 jobs matching ALL your criteria. Try removing the Salary filter." |
| **Action** | "Clear All Filters" (Secondary Button) |

### 1.3. Scenario: Saved Searches Empty
**Context**: User views "My Saved Searches" tab.

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_bell_off` |
| **Headline** | "No job alerts set" |
| **Body Copy** | "Set up an alert to get notified when new jobs match your criteria. You'll never miss an opportunity." |

---

## 2. Accessibility

- **Alert Role**: When search returns 0 results, the container should define `role="alert"` so assistive tech announces "No jobs found".
- **Focus**: Javascript should move focus to the "Clear Filters" button if the list is empty.

---

## 3. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `search.empty.headline` | "No jobs found" | "No se encontraron empleos" |
| `search.empty.suggestion`| "Try removing filters" | "Intenta eliminar filtros" |
