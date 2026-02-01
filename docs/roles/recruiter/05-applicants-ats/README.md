# Applicants Module (ATS)

> The Candidate Management System

---

## 1. Executive Summary

The **Applicants Module** is the heart of the recruitment process. It is a Kanban-style board where recruiters move candidates through stages (Screen -> Interview -> Offer).
**Core Value**: "Speed". Dragging a card triggers automated actions (Email triggers, Calendar invites).

**Scalability**: Must support pipelines with 5,000+ candidates without rendering lag (Virtualization required).

---

## 2. Strategic Objectives

### 2.1. Automation (Workflows)
- **Feature**: "Auto-Advance".
- **Logic**: If Candidate Score > 90, move to "Qualified".
- **Benefit**: Reduces manual triage time by 60%.

### 2.2. Collaboration
- **Feature**: "@Mentions" in notes.
- **Logic**: "@HiringManager checks this out" sends Slack + Email notification.

---

## 3. Component Architecture

### 3.1. Zone A: The Pipeline Board
**Component**: `KanbanBoard`
- **Lib**: `react-beautiful-dnd`.
- **Columns**: Unmapped (New), Screen, Interview, Offer, Hired, Rejected.

### 3.2. Zone B: Candidate Profile (Drawer)
**Component**: `CandidateDrawer`
- **Tabs**: Resume (PDF Viewer), Scorecard, Emails, Activity Log.

---

## 4. Data Dictionary

### 4.1. Entity: `Application`

| Field | Type | Description |
|-------|------|-------------|
| `app_id` | UUID | PK. |
| `candidate_id` | UUID | FK. |
| `job_id` | UUID | FK. |
| `current_stage`| String | "Phone Screen". |
| `score` | Int | AI Ranking (0-100). |
| `tags` | Array | `['referral', 'diversity']`. |

### 4.2. Entity: `WorkflowRule`

| Field | Type | Description |
|-------|------|-------------|
| `trigger` | Enum | `STAGE_CHANGE`. |
| `condition` | JSON | `{from: 'New', to: 'Rejected'}`. |
| `action` | Enum | `SEND_EMAIL`. |
| `template_id` | UUID | "Rejection Template". |

---

## 5. API Specification

### 5.1. PATCH /api/ats/move
Drag and drop action.

**Request**: `{"card_id": "app_1", "destination_stage": "INTERVIEW", "rank": 0}`

**Side Effects**:
- Updates `last_activity`.
- Fires `WorkflowEngine`.

### 5.2. POST /api/ats/score
Add manual scorecard.

---

## 6. Frontend State

```typescript
type BoardState = {
  columns: Record<string, string[]>; // colId -> [appIds]
  cards: Record<string, Application>;
  isDragging: boolean;
}
```

---

## 7. Business Logic (Resume Parsing)

**Confidence Scoring**:
- We extract "Skills" and "Experience" from PDF.
- We match against Job Description.
- `Match Score = (Keywords_Shared / Top_Keywords) * 100`.

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `move_card` | `from`, `to` | Pipeline velocity. |
| `reject_candidate`| `reason` | Quality of source. |

---

## 9. Accessibility

- **Drag and Drop**: Must support Keyboard.
  - `Space` to lift.
  - `Arrow Keys` to move.
  - `Space` to drop.
- **Live Regions**: "Moved Jane Doe to Offer" announced.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `stage.new` | "New" | "Nuevo" |
| `stage.offer` | "Offer" | "Oferta" |
