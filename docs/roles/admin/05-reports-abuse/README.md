# Reports & Abuse Module

> The Safety Center

---

## 1. Executive Summary

The **Reports & Abuse Module** handles user-generated complaints.
**Priority**: Severe reports (e.g. "Harassment") trigger PagerDuty alerts to the on-call Safety Team.
**Evidence**: The system snapshots context (Chat Logs, Job Descriptions) at the time of reporting to prevent deletion by the bad actor.

---

## 2. Strategic Objectives

### 2.1. Victim Protection
- **Goal**: Minimize trauma.
- **Tactic**: "Block & Report" flow. Victim never sees the abuser again.

### 2.2. Due Process
- **Goal**: Fair adjudication.
- **Practice**: Accused users have a "Right to Appeal" via a separate form.

---

## 3. Component Architecture

### 3.1. Zone A: The Review Ticket
**Component**: `CaseFile`
- **Data**: Reporter, Accused, Category (Spam/Harassment), Evidence Package.

### 3.2. Zone B: Chat Forensic Tool
**Component**: `ChatReplay`
- **Feature**: View conversation history with deleted messages restored (Admin Only).

---

## 4. Data Dictionary

### 4.1. Entity: `AbuseReport`

| Field | Type | Description |
|-------|------|-------------|
| `report_id` | UUID | PK. |
| `reporter_uid` | UUID | FK. |
| `accused_uid` | UUID | FK. |
| `category` | Enum | `HARASSMENT`, `SCAM`. |
| `evidence_snapshot`| JSON | `{chat_history: [...]}`. |
| `status` | Enum | `OPEN`, `RESOLVED`. |

---

## 5. API Specification

### 5.1. POST /api/admin/reports/{id}/resolve
Close case.

**Request**: `{"verdict": "GUILTY", "action": "PERMANENT_BAN"}`

---

## 6. Frontend State

```typescript
type SafetyState = {
  queue: Report[];
  viewingCase: CaseFile | null;
}
```

---

## 7. Business Logic (SLA)

**Rule: Triage Time**
- "Harassment" reports MUST be viewed within 2 hours.
- If `created_at` > 2 hours AND `status == OPEN`:
- Escalate to `safety-leads@careeraxis.com`.

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `submit_report` | `category` | Prevalence tracking. |
| `ban_duration` | `days` | Severity distribution. |

---

## 9. Accessibility

- **Sensitive Content**: Evidence images are blurred by default ("Click to Reveal") to protect the moderator.
- **Trauma Informed**: Language is neutral ("Reporter" vs "Victim").

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `report.harassment`| "Harassment/Bullying" | "Acoso" |
