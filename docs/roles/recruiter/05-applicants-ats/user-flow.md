# User Flows: ATS

> Workflows for Pipeline

---

## 1. Master Flow: Moving Candidate to Interview

**Objective**: Schedule a call.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Recruiter
    participant Board
    participant WorkflowEngine
    participant EmailSvc
    
    Recruiter->>Board: Drag "Jane Doe" to "Interview"
    Board->>WorkflowEngine: Event: STAGE_CHANGE (New -> Interview)
    
    WorkflowEngine->>WorkflowEngine: Check Rules
    WorkflowEngine-->>EmailSvc: Trigger "Calendar Invite"
    
    EmailSvc->>Jane: Send Email (Calendly Link)
    Board->>Recruiter: Toast "Email Sent"
```

---

## 2. Secondary Flow: Bulk Rejection

**Objective**: Clean up.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Recruiter
    participant List
    participant API
    
    Recruiter->>List: Filter "Score < 50"
    Recruiter->>List: Select All (20)
    Recruiter->>List: Click "Reject"
    
    List->>Recruiter: Prompt "Send Rejection Email?"
    Recruiter->>List: Yes (Template: Gentle Let Down)
    
    List->>API: POST /ats/bulk-reject
    API-->>List: Success
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Concurrent Move | User A and B move same card | Last write wins (Optimistic Lock) |
| **TC-02** | Email Bounce | Bad Email | Show "Delivery Failed" Badge |
