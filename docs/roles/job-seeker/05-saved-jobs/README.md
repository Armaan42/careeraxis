# Saved Jobs Module

> The Shortlist Manager

---

## 1. Executive Summary

The **Saved Jobs Module** acts as the user's "Shopping Cart". It is the intermediate step between **Browse** and **Apply**.
It persists intent across sessions (Mobile -> Desktop).

**Key Feature**: "Notes". Users can add private notes to saved jobs (e.g., "Ask about remote policy").
**Status Sync**: If a saved job is Closed or Expired, the UI must plainly reflect this.

---

## 2. Strategic Objectives

### 2.1. Retention Hook
- **Goal**: Bring users back.
- **Implementation**: "You saved 3 jobs last week that are closing soon." email.

### 2.2. Comparison
- **Goal**: Help users decide.
- **Implementation**: "Compare View" side-by-side (Salary, Commute, Benefits).

---

## 3. Component Architecture

### 3.1. Zone A: The Grid
**Component**: `SavedJobGrid`
- **Card**: Similar to Search Result but with "Remove" action instead of "Save".
- **Metadata**: Date Saved, Status (Open/Closed).

### 3.2. Zone B: Notes Drawer
**Component**: `jobNotes`
- **Input**: Textarea.
- **Privacy**: Only visible to candidate.

---

## 4. Data Dictionary

### 4.1. Entity: `SavedJob`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `save_id` | UUID | YES | PK. |
| `user_id` | UUID | YES | Owner. |
| `job_id` | UUID | YES | Reference. |
| `created_at` | Timestamp | YES | Sort key. |
| `notes` | Text | NO | Private notes. |
| `status_snapshot`| Enum | NO | `OPEN` (at save time). |

---

## 5. API Specification

### 5.1. GET /api/jobs/saved
Fetch list.

**Response**:
```json
[
  {
    "save_id": "sv_1",
    "job_id": "jb_99",
    "notes": "Referral from Bob",
    "job_details": { "title": "CEO", "status": "CLOSED" }
  }
]
```

### 5.2. POST /api/jobs/saved/{id}/note
Add a note.

**Request**: `{"text": "Apply by Friday"}`

---

## 6. Frontend State

```typescript
type SavedJobsState = {
  ids: string[];
  entities: Record<string, SavedJob>;
  isLoading: boolean;
}
```

---

## 7. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `job_save` | `source` (search/feed) | Attribution. |
| `job_unsave` | `time_since_save` | Measuring "Change of Mind". |
| `convert_to_apply`| `job_id` | Success metric. |

---

## 8. Accessibility

- **ARIA**: "Remove from Saved" button must have distinct label `aria-label="Remove Google job from saved"`.
- **Status Change**: If a job closes, the "Apply" button is disabled and `aria-disabled="true"`.

---

## 9. Error Handling

### 9.1. Sync Conflicts
- If user tries to Apply to a Saved Job that was *just* deleted by Recruiter:
- API returns 404 `JOB_GONE`.
- UI updates card to "Archived" state visually and disables button.

---

## 10. Cross-Module Dependency Matrix

> System Backbone Analysis

### 10.1. OUTBOUND Connections (Saved → Other Modules)

#### 1. TO APPLICATION MODULE
**Why**: "Apply" is the main conversion event.
- **Data Flow**: `job_id`, `source=saved_list`.
- **Trigger**: User clicks "Apply Now".

#### 2. TO SEARCH ENGINE
**Why**: "Saved Jobs" strongly signal user preference.
- **Data Flow**: `liked_job_vector`.
- **Impact**: Boost similar jobs in future searches (RecSys v2).

### 10.2. INBOUND Connections (Other Modules → Saved)

#### 1. FROM RECRUITER (Job Mgmt)
**Why**: If a Recruiter closes a job, the Saved List must reflect "Expired".
- **Data Flow**: `job_status_change_event`.
- **Latency**: Eventual consistency (< 5m).

#### 2. FROM NOTIFICATION SERVICE
**Why**: "Apply before it closes" nudges.
- **Trigger**: Job expiry date approaching.
- **Action**: Push Notification to mobile app.

### 10.3. Critical Path Analysis

| Dependency | Criticality | Failure Impact | Fallback Strategy |
| :--- | :--- | :--- | :--- |
| **Job Core Service** | **P1 (High)** | Cannot load job details. | Show cached "Snapshot" data. |
| **RecSys Engine** | **P3 (Low)** | Recommendations won't improve. | Ignore failure. |

