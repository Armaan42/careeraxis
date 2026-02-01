# Empty States: Hiring Overview

> Visual Specifications for Dashboard

---

## 1. Scenario Matrix

### 1.1. Scenario: New Recruiter (Zero Data)
**Context**: Account created, no jobs posted.

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_desk_clean` |
| **Headline** | "Welcome to your command center" |
| **Body Copy** | "This dashboard tracks your hiring pipeline. To get started, post your first job opening." |
| **CTA Label** | "Create Job Post" |
| **CTA Action** | Redirect `/jobs/create` |

### 1.2. Scenario: No Interviews Today
**Context**: Calendar widget is empty.

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_coffee_break` |
| **Headline** | "No interviews today" |
| **Body Copy** | "Enjoy the focus time! You can use this block to review applicants or source new talent." |
| **CTA Label** | "Review Applicants" |

---

## 2. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `dash.empty.title` | "Welcome" | "Bienvenido" |
| `dash.no_interviews`| "No interviews" | "Sin entrevistas" |
