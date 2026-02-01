# Recruiter Jobs Module

> The Inventory Manager

---

## 1. Executive Summary

The **Jobs Module** is where recruiters manage their active requisitions.
It functions as a CRUD interface for the `Job` entity but adds "Pipeline Velocity" metrics per row.

**Key Feature**: "Smart Filters".
Recruiters can save views like "My Priority Roles" or "Engineering Roles in NY".

**Performance**: Must support sorting/filtering 10,000+ jobs with < 500ms latency.

---

## 2. Strategic Objectives

### 2.1. Collaboration
- **Goal**: Enable Hiring Manager access.
- **Implementation**: "Hiring Team" field. Added members get read-only access to candidates.

### 2.2. Distribution Tracking
- **Goal**: Measure ROI of job boards.
- **Feature**: "Source Tracking". Shows which job board (LinkedIn vs Indeed) delivered the hire.

---

## 3. Component Architecture

### 3.1. Zone A: The Data Grid
**Component**: `JobsTable`
- **Columns**: Title, Status, Applicants (New/Total), Posted Date, Owner, Location.
- **Actions**: Edit, Clone, Close, Archive.

### 3.2. Zone B: Filter Panel
**Component**: `JobFilters`
- **Fields**: Department, Location, Status (Draft/Open/Closed).

---

## 4. Data Dictionary

### 4.1. Entity: `Job`

| Field | Type | Description |
|-------|------|-------------|
| `job_id` | UUID | PK. |
| `company_id` | UUID | FK. |
| `owner_id` | UUID | FK. |
| `title` | String | "Sr. Engineer". |
| `status` | Enum | `DRAFT`, `PUBLISHED`, `CLOSED`. |
| `applicant_count`| Int | Cache. |
| `hiring_team` | Array | `[uid_1, uid_2]`. |
| `salary_range` | JSON | `{min: 100, max: 200, currency: USD}`. |

---

## 5. API Specification

### 5.1. GET /api/recruiter/jobs
Fetch paginated list.

**Request**: `?page=1&status=OPEN&sort=created_desc`

**Response**:
```json
{
  "total": 42,
  "data": [
    {
      "id": "jb_1",
      "title": "Designer",
      "stats": {"new": 5, "total": 20}
    }
  ]
}
```

### 5.2. POST /api/recruiter/jobs/{id}/close
Stop accepting apps.

**Request**: `{"reason": "FILLED"}`

---

## 6. Frontend State

```typescript
type JobsState = {
  viewId: string; // 'all' or 'mine'
  filters: FilterState;
  selection: string[]; // For bulk actions
}
```

---

## 7. Business Logic (Access Control)

**Rule: View Permissions**
- **Admin**: Can see ALL jobs.
- **Recruiter**: Can see jobs they Own OR are on the Hiring Team for.
- **Read-Only**: Hiring Managers can see jobs but cannot specific job details (e.g., Salary).

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `create_job_start`| `source` | Funnel start. |
| `close_job` | `reason`, `time_to_fill` | Efficiency metric. |

---

## 9. Accessibility

- **Data Grid**: Must implement `grid` role pattern.
- **Sort Headers**: `aria-sort="ascending"`.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `jobs.status.draft` | "Draft" | "Borrador" |
| `jobs.col.applicants`| "Applicants" | "Caly" |
