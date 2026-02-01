# User Flows: Job Moderation

> Workflows for Quality

---

## 1. Master Flow: Processing Flags

**Objective**: Review high-risk job.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant UI
    participant AI
    participant DB
    
    Admin->>UI: Select Job "Money Mule needed"
    UI->>AI: Highlight Keywords
    AI-->>UI: Found "Wire Transfer" (Scam)
    
    Admin->>UI: Click "Delete & Ban User"
    UI->>DB: Soft Delete Job
    UI->>DB: Suspend Recruiter
    UI->>Admin: "Action Taken"
```

---

## 2. Secondary Flow: Editing a Job

**Objective**: Fix minor issue.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant Editor
    participant API
    
    Admin->>Editor: Correct "He/Him" to "They/Them"
    Admin->>Editor: Click "Approve with Edits"
    
    Editor->>API: PATCH /jobs/jb_1
    API->>API: Clear Flags
    API-->>Editor: Success
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Multi-Flag | Profanity + Scam | Show both badges |
| **TC-02** | Admin Override | Approve Scam | Log "Risky Approval" |
