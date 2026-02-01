# Job Moderation Module

> The Content Firewall

---

## 1. Executive Summary

The **Job Moderation Module** ensures all listings meet quality and legal standards.
**Scope**: Reviewing "Flagged" jobs (User Reports + AI Flags).
**Non-Negotiables**: No discriminatory language ("Young energetic team" -> Ageism). No pay-to-work schemes.

---

## 2. Strategic Objectives

### 2.1. Compliance
- **Goal**: Adhere to EEOC and Local Labor Laws.
- **Tactic**: Regex filters for banned keywords (`recent graduate only`, `native english speaker`).

### 2.2. Quality
- **Goal**: Remove low-effort spam.
- **Tactic**: Flag descriptions < 50 words.

---

## 3. Component Architecture

### 3.1. Zone A: The Queue
**Component**: `ModerationFeed`
- **Items**: Jobs flagged by AI Confidence < 80%.

### 3.2. Zone B: Diff Viewer
**Component**: `ContentDiff`
- **Visual**: Highlights offending words in Red. Suggested replacements in Green.

---

## 4. Data Dictionary

### 4.1. Entity: `FlaggedJob`

| Field | Type | Description |
|-------|------|-------------|
| `job_id` | UUID | PK. |
| `reasons` | Array | `['PROFANITY', 'SALARY_MISSING']`. |
| `reporter_id` | UUID | If user reported. |
| `ai_confidence`| Float | 0.9 = Definitely Spam. |

---

## 5. API Specification

### 5.1. POST /api/admin/moderation/action
Decide.

**Request**: `{"action": "TAKE_DOWN", "job_id": "jb_1"}`

---

## 6. Frontend State

```typescript
type ModState = {
  queue: FlaggedJob[];
  stats: {approved: number, banned: number};
}
```

---

## 7. Business Logic (Keyword Filters)

**Restricted Words**:
- `ninja`, `rockstar` -> Warning (Gender coding).
- `slave`, `master` -> Critical Error (Sensitivity).
- `whatsapp` -> Critical Error (Scam vector).

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `mod_action` | `type` | Tuning the AI. |
| `false_positive` | `keyword` | Improving filters. |

---

## 9. Accessibility

- **Highlights**: Color-coded text must also have `aria-label="offensive term"`.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `mod.queue` | "Moderation Queue" | "Cola de Moderación" |
