# User Flows: Log Analysis

> Workflows for Debugging

---

## 1. Master Flow: Investigating an API Error

**Objective**: Find root cause of 500.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant LogViewer
    participant Elastic
    
    Admin->>LogViewer: Filter `status:500`
    LogViewer->>Elastic: Query
    Elastic-->>LogViewer: Found 50 hits
    
    Admin->>LogViewer: Click Trace ID `abc-123`
    LogViewer->>Admin: Show Waterfall
    
    Note over Admin: "DB Connection Timeout" in Service B.
```

---

## 2. Secondary Flow: Data Export Request

**Objective**: Legal discovery.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Compliance_Officer
    participant UI
    participant JobQueue
    
    Compliance_Officer->>UI: Select "All logs for User 999"
    Compliance_Officer->>UI: Click "Export to ZIP"
    
    UI->>JobQueue: Enqueue Large Task
    JobQueue->>JobQueue: Process (1 hour)
    JobQueue->>Email: Send "Download Ready" link
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Injection | SQL in User Agent | Sanitize input before display |
| **TC-02** | Large Result | 1M rows | Paginate or Stream |
