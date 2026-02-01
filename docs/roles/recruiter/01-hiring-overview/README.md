# Recruiter Hiring Overview Module

> The Command Center for Talent Acquisition

---

## 1. Executive Summary

The **Hiring Overview** is the dashboard for recruiters and hiring managers. It aggregates signals from the ATS (Applicant Tracking System), Scheduling Service, and Messaging Service to provide a unified view of the hiring pipeline.

**Role**: "The Control Tower".
**Primary Metric**: Time-to-Hire (TTH) and Pipeline Velocity.
**SLA**: Dashboard load time < 1.5s (due to heavy aggregation queries).

---

## 2. Strategic Objectives

### 2.1. Immediate Actionability
- **Goal**: Recruiters should zero in on bottlenecks.
- **Implementation**: "Stalled Candidates" widget (Candidates in 'Screening' > 7 days).

### 2.2. Diversity & Inclusion (DEI)
- **Goal**: Monitor funnel diversity in real-time.
- **Implementation**: Anonymized aggregated stats on pool demographics (Gender/Ethnicity, if disclosed) compared to market baselines.

---

## 3. Component Architecture

### 3.1. Zone A: Pipeline Health (Funnel)
**Component**: `PipelineFunnelWidget`
- **Visualization**: D3 Sankey Diagram or Bar Chart.
- **Stages**: Sourced -> Applied -> Screen -> Interview -> Offer -> Hired.

### 3.2. Zone B: Urgent Actions
**Component**: `ActionInbox`
- **Items**:
  - "3 Candidates waiting for feedback."
  - "Interview starting in 15 mins."
  - "Offer letter expiring tomorrow."

### 3.3. Zone C: Calendar Preview
**Component**: `InterviewSchedule`
- **Source**: Two-way sync with Google Calendar / Outlook.
- **Interactions**: "Join Video Call" button appears 5 mins before start.

---

## 4. Data Dictionary

### 4.1. Entity: `RecruiterDashboardStats`

| Field | Type | Description |
|-------|------|-------------|
| `recruiter_id` | UUID | PK. |
| `active_jobs` | Int | Open requisitions. |
| `total_candidates`| Int | Active pool size. |
| `offers_out` | Int | Pending offers. |
| `avg_days_in_stage`| Map | `{'screen': 2.4, 'interview': 5.1}`. |

### 4.2. Entity: `CalendarEvent`

| Field | Type | Description |
|-------|------|-------------|
| `event_id` | String | External ID (GCal). |
| `candidate_id` | UUID | FK. |
| `job_id` | UUID | FK. |
| `start_time` | ISO8601 | Start. |
| `meeting_link` | URL | Zoom/Teams/Meet. |
| `interview_kit_id`| UUID | Link to scorecard. |

---

## 5. API Specification

### 5.1. GET /api/recruiter/dashboard
Fetches aggregated stats.

**Response**:
```json
{
  "pipeline": {
    "applied": 45,
    "screen": 12,
    "interview": 5,
    "offer": 1
  },
  "actions": [
    {
      "type": "CANDIDATE_FEEDBACK",
      "candidate_name": "Jane Doe",
      "urgency": "HIGH"
    }
  ]
}
```

---

## 6. Frontend State (Redux)

```typescript
type RecruiterHomeState = {
  stats: DashboardStats;
  calendar: CalendarEvent[];
  timeRange: '7d' | '30d' | '90d';
  isLoading: boolean;
}
```

---

## 7. Business Logic (Prioritization)

**Algorithm**: "Action Scoring"
- **Interview Feedback**: Score 100 (Blocker).
- **New Applicant**: Score 50.
- **Stale Candidate**: Score 10 * Days Stalled.
- **Result**: The widget sorts items by `Score DESC`.

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `view_dashboard` | `role` | Usage frequency. |
| `click_action` | `type` | Workflow efficiency. |
| `export_report` | `format` | Reporting needs. |

---

## 9. Accessibility

- **Charts**: Must provide `summary` and data table alternatives.
- **Color Contrast**: "Urgent" (Red) must also have an icon (Exclamation) for colorblind users.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `dashboard.active_jobs` | "Active Jobs" | "Empleos Activos" |
| `dashboard.interview` | "Upcoming Interview" | "Entrevista Próxima" |
