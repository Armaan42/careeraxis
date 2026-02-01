# User Flows: Hiring Overview

> Journeys for the Recruiter Dashboard

---

## 1. Primary Flow: The "Morning Routine"

**Context**: 
Recruiter starts their day.

```mermaid
sequenceDiagram
    actor Recruiter
    participant Dash as Dashboard
    participant API
    
    Recruiter->>Dash: Log In
    Dash->>API: GET /recruiter/summary
    API-->>Dash: Return {applicants: 15, interviews_today: 2}
    Dash->>Recruiter: Show "15 New Applicants" Card
    Dash->>Recruiter: Show "2 Interviews Scheduled" Calendar Widget
    Recruiter->>Dash: Click "15 New Applicants"
    Dash->>Recruiter: Redirect to ATS Inbox
```

---

## 2. Secondary Flow: Quick Verification Check

**Context**:
Recruiter checks if their company documents were approved.

```mermaid
sequenceDiagram
    actor Recruiter
    participant Dash
    
    Recruiter->>Dash: View "Company Status" Widget
    alt Verified
        Dash->>Recruiter: Show Green Checkmark
    else Pending
        Dash->>Recruiter: Show Yellow "Under Review"
    else Rejected
        Dash->>Recruiter: Show Red Alert "Action Required"
    end
```
