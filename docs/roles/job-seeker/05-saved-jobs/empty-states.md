# Empty States: Saved Jobs

> Visual Specifications for Shortlists

---

## 1. Scenario Matrix

### 1.1. Scenario: No Saved Jobs
**Context**: New User.

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_folder_empty` |
| **Headline** | "No saved jobs yet" |
| **Body Copy** | "Jobs you save will appear here. It's a great way to compare opportunities before applying." |
| **CTA Label** | "Search Jobs" |
| **CTA Action** | Redirect `/jobs/search` |

### 1.2. Scenario: All Saved Jobs Closed
**Context**: User returned after 3 months. All saves expired.

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_clock_expired` |
| **Headline** | "Your shortlist expired" |
| **Body Copy** | "All the jobs you saved have been closed by recruiters. Time to find new ones!" |
| **CTA Label** | "Find New Jobs" |

---

## 2. Accessibility

- **Navigation**: Empty state should contain a link back to "Search". Focus must move there.
- **Reading Order**: Headline -> Body -> Button.

---

## 3. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `saved.empty.title` | "No saved jobs" | "Sin trabajos guardados" |
| `saved.expired.title` | "Shortlist expired" | "Lista expirada" |
