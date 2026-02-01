# User Flows: Applications

> Workflows for Tracking & Management

---

## 1. Master Flow: Checking Application Status

**Objective**: User wants to know "Did I get the job?".

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Kanban
    participant ATS_API
    
    User->>Kanban: Open "My Applications"
    Kanban->>ATS_API: GET /my-applications
    ATS_API-->>Kanban: Return 5 Apps
    
    Kanban->>User: Render Board (Grouped by Status)
    
    User->>Kanban: Click "Google - Senior Dev"
    Kanban->>User: Open Sidebar Sidebar
    
    User->>Kanban: View "Timeline"
    Kanban->>ATS_API: GET /applications/1/timeline
    ATS_API-->>Kanban: Events [Applied, Recruiter Viewed]
    
    Kanban->>User: Show "Viewed 2 hours ago"
```

---

## 2. Secondary Flow: Withdrawing an Application

**Objective**: "I accepted another offer".

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Sidebar
    participant API
    
    User->>Sidebar: Click "Withdraw Application"
    Sidebar->>User: Prompt "Why?"
    User->>Sidebar: Select "Accepted another offer"
    User->>Sidebar: Click "Confirm"
    
    Sidebar->>API: POST /withdraw {reason: 'OFFER_ACCEPTED'}
    API-->>Sidebar: Success
    
    Sidebar->>User: Update Status -> "Withdrawn" (Gray)
    Sidebar->>User: Toast "Good luck!"
```

---

## 3. Tertiary Flow: Reviewing Submission

**Objective**: "What resume did I send?".

### 3.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Sidebar
    participant S3
    
    User->>Sidebar: Click "View Submitted Resume"
    Sidebar->>S3: GET /applications/1/resume.pdf
    S3-->>Sidebar: PDF Blob
    Sidebar->>User: Open PDF Viewer Modal
```

---

## 4. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Withdraw Archived | Click Withdraw | Error "Already closed" |
| **TC-02** | Status Sync | Recruiter rejects | Status becomes "Rejected" instantly |

---

## 5. UI Interaction Map (Click-Flow)

> "Press Button -> Go There" Reference

| Screen Area | UI Element | Interaction | System Action | Destination / State |
| :--- | :--- | :--- | :--- | :--- |
| **Kanban** | `App Card` Title | Click | Fetch Activity | `Drawer: Details` |
| **Drawer** | `Timeline` Tab | Click | Load Logs | `Tab: Timeline` |
| **Drawer** | `Job Description` | Click | Fetch Snapshot | `Modal: Job Spec` |
| **Drawer** | `Withdraw` Btn | Click | Open Confirmation | `Alert: Confirm` |
| **Filter Bar** | `Status` Badge | Click | Toggle Visibility | `Board: Update Cols` |
| **Empty State** | `Browse Jobs` Btn | Click | Redirect | `Page: /jobs` |

