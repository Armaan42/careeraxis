# Applications Module

> The Applicant Tracking System (ATS) Mirror

---

## 1. Executive Summary

The **Applications Module** is the Job Seeker's view into the Recruiter's ATS.
Unlike "Saved Jobs" (Personal Interest), "Applications" represents **Legal Intent**.

**Core Capability**: "Universal Status Definitions".
Recruiters have custom pipeline stages ("Phone Screen", "Tech Test"). We map all of them to 5 canonical Job Seeker statuses: `APPLIED`, `INTERVIEWING`, `OFFER`, `REJECTED`, `WITHDRAWN`.

---

## 2. Strategic Objectives

### 2.1. Funnel Transparency
- **Goal**: Reduce "Ghosting" anxiety.
- **Metric**: 90% of rejections must be communicated within 14 days.
- **Implementation**: Automated "Stale Application" notifications ("It's been 30 days, we're assuming this is closed").

### 2.2. Interview Prep
- **Goal**: Increase conversion from Interview -> Offer.
- **Feature**: "Interview Kit" tab on the application card (Who are you meeting? What is the role?).

---

## 3. Component Architecture

### 3.1. Zone A: Kanban Board (Desktop)
**Component**: `ApplicationBoard`
- **Columns**: Applied, Interviewing, Offer.
- **Card**: Draggable? No. (Status is read-only).

### 3.2. Zone B: Detail Drawer
**Component**: `ApplicationDetail`
- **Timeline**: Vertical list of events ("Recruiter viewed application").
- **Docs**: Resume snapshot used for *this specific application*.

---

## 4. Data Dictionary

### 4.1. Entity: `Application`

| Field | Type | Description |
|-------|------|-------------|
| `app_id` | UUID | PK. |
| `job_id` | UUID | FK. |
| `status` | Enum | Canonical status. |
| `stage_name` | Text | "Recruiter Screen" (Custom). |
| `applied_at` | Date | Timestamp. |
| `last_activity` | Date | Sort key. |
| `resume_snapshot_url`| URL | Frozen S3 link. |

### 4.2. Entity: `TimelineEvent`

| Field | Type | Description |
|-------|------|-------------|
| `event_id` | UUID | PK. |
| `type` | Enum | `VIEWED`, `STAGE_CHANGE`, `MESSAGE`. |
| `metadata` | JSON | `{old: 'New', new: 'Screening'}`. |

---

## 5. API Specification

### 5.1. GET /api/applications/mine
Fetch all active apps.

**Response**:
```json
{
  "active": [
    {
      "id": "app_1",
      "company": "Google",
      "status": "INTERVIEWING",
      "stage": "Onsite Loop"
    }
  ],
  "archived": []
}
```

### 5.2. POST /api/applications/{id}/withdraw
Cancel an application.

**Request**: `{"reason_code": "ACCEPTED_OTHER"}`

---

## 6. Frontend State

```typescript
type ApplicationState = {
  viewMode: 'list' | 'board';
  filters: { status: Status[] };
  entities: Record<string, Application>;
}
```

---

## 7. Business Logic (State Mapping)

| Recruiter Stage (Custom) | Job Seeker Status (Canonical) |
|--------------------------|-------------------------------|
| `New Applicant` | `APPLIED` |
| `Qualified` | `APPLIED` |
| `Phone Screen` | `INTERVIEWING` |
| `Take Home Test` | `INTERVIEWING` |
| `Onsite` | `INTERVIEWING` |
| `Verbal Offer` | `OFFER` |
| `Hired` | `OFFER` (Until start date) |
| `Rejected` | `REJECTED` |

---

## 8. Accessibility

- **Kanban**: Columns must use `role="region"` and `aria-labelledby`.
- **Status Change**: Alert user via Toast when status changes.

---

## 9. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `view_application` | `time_on_page` | Engagement. |
| `withdraw_app` | `reason` | Market intelligence. |

---

## 10. Cross-Module Dependency Matrix

> System Backbone Analysis

### 10.1. OUTBOUND Connections (Apps → Other Modules)

#### 1. TO MESSAGES MODULE
**Why**: "Schedule Interview" often triggers a chat thread.
- **Data Flow**: `start_conversation(recruiter_id, "Re: Job Application")`.
- **Trigger**: Status changes to INTERVIEWING.

#### 2. TO SEARCH ENGINE
**Why**: Applied jobs should be visually distinct in search results.
- **Data Flow**: `job_id_list`.
- **Impact**: "Applied" badge overlay on Job Cards.

#### 3. TO EMAIL NOTIFICATION SERVICE
**Why**: Status changes (e.g., Offer) are critical events.
- **Data Flow**: `template_id="STATUS_UPDATE_V1"`.
- **Urgency**: Immediate.

### 10.2. INBOUND Connections (Other Modules → Apps)

#### 1. FROM RECRUITER (ATS)
**Why**: The Recruiter moves the candidate card; we mirror it.
- **Data Flow**: `status_change_event`.
- **Latency**: < 1000ms (Websockets).

#### 2. FROM PROFILE
**Why**: Applications freeze a snapshot of the profile *at time of applying*.
- **Data Flow**: `profile_json_dump`.

### 10.3. Critical Path Analysis

| Dependency | Criticality | Failure Impact | Fallback Strategy |
| :--- | :--- | :--- | :--- |
| **ATS Database** | **P0 (Blocker)** | Dashboard is blank. | Show "Offline Mode" (Cached Data). |
| **Websocket Svc**| **P2 (Med)** | No real-time updates. | Fallback to Polling (30s). |

