# Job Posting Module

> The Wizard

---

## 1. Executive Summary

The **Job Posting Wizard** is a multi-step form designed to extract high-quality structured data from Recruiters.
**Format**: 4 Steps (Basics -> Description -> Screening -> Review).
**AI Assist**: "Magic Rewrite" uses LLMs to expand "Need Java dev" into a full JD.

---

## 2. Strategic Objectives

### 2.1. Pay Transparency
- **Goal**: Compliance with NY/CA/CO laws.
- **Implementation**: Salary Range is MANDATORY for US jobs. Warn if Range Span > 2x (e.g. $50k-$200k).

### 2.2. Diversity Decoding
- **Goal**: Neutal language.
- **Feature**: "Bias Checker" highlights words like "Ninja" or "Rockstar" that discourage female applicants.

---

## 3. Component Architecture

### 3.1. Zone A: The Editor (Rich Text)
**Component**: `JobDescriptionEditor`
- **Lib**: TipTap or Quill.
- **Features**: Heading levels, Bullet lists, bold/italic.

### 3.2. Zone B: Screening Questions
**Component**: `ScreeningBuilder`
- **Types**: Yes/No, Numeric, Open Text.
- **Feature**: "Knockout Questions" (Auto-reject if answer is wrong).

---

## 4. Data Dictionary

### 4.1. Entity: `JobDraft` (Redis)

| Field | Type | Description |
|-------|------|-------------|
| `draft_id` | UUID | PK. |
| `step_completed`| Int | 1-4. |
| `content` | JSON | Partial Job Object. |

### 4.2. Entity: `ScreeningQuestion`

| Field | Type | Description |
|-------|------|-------------|
| `q_id` | UUID | PK. |
| `text` | String | "Do you have a visa?". |
| `type` | Enum | `BOOLEAN`. |
| `correct_answer`| Any | `true`. |
| `is_knockout` | Bool | If true, auto-reject fail. |

---

## 5. API Specification

### 5.1. POST /api/jobs/draft
Save progress.

### 5.2. POST /api/jobs/publish
Go live.

**Validation**:
- Title length > 5.
- Description length > 100.
- Salary present.

---

## 6. Frontend State

```typescript
type WizardState = {
  step: number;
  data: Partial<Job>;
  errors: Record<string, string>;
  isSaving: boolean;
}
```

---

## 7. Business Logic (Knockout)

**Rule: Auto-Rejection**
- If User answers "No" to "Are you authorized to work in US?" AND `is_knockout=true`:
- Application Status -> `AUTO_REJECTED`.
- Recruiter never sees it in "New" list (Moved to Archived).

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `wizard_abandon` | `step` | friction point. |
| `use_ai_writer` | `prompt_length` | Feature adoption. |

---

## 9. Accessibility

- **Wizard Stepper**: `<nav aria-label="Progress">`. Steps are `<li aria-current="step">`.
- **Validation**: Error messages must inject `aria-invalid="true"`.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `post.step.basics` | "Job Basics" | "Detalles Básicos" |
| `post.salary.warn` | "Range too wide" | "Rango muy amplio" |
