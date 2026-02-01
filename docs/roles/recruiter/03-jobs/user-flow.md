# User Flows: Jobs Management

> Workflows for Inventory

---

## 1. Master Flow: Cloning a Job

**Objective**: Re-post a role without re-typing.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Recruiter
    participant Grid
    participant API
    
    Recruiter->>Grid: Select "Sales Rep (Expired)"
    Recruiter->>Grid: Click "Duplicate"
    
    Grid->>API: POST /jobs/jb_99/clone
    API-->>Grid: Return New ID (jb_100)
    
    Grid->>Recruiter: Redirect /jobs/jb_100/edit
    Recruiter->>Grid: Update Title to "Sales Rep II"
    Recruiter->>Grid: Click "Publish"
```

---

## 2. Secondary Flow: Bulk Closing

**Objective**: Clean up old roles.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Recruiter
    participant Grid
    participant API
    
    Recruiter->>Grid: Select 3 Rows
    Recruiter->>Grid: Click "Close"
    
    Grid->>Recruiter: Prompt "Reason?"
    Recruiter->>Grid: Select "Filled internally"
    
    Grid->>API: POST /jobs/bulk-close
    API-->>Grid: Success
    Grid->>Recruiter: Status updates to 'Filled'
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Archive Active | Try to Archive Open Job | Error "Must Close first" |
| **TC-02** | Metrics | Applicant applies | "New" count increments |
