# User Flows: Analytics

> Workflows for Reporting

---

## 1. Master Flow: Generating a Monthly Report

**Objective**: Prepare for meeting.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Recruiter
    participant Reporting_UI
    participant DataWarehouse
    participant PDF_Gen
    
    Recruiter->>Reporting_UI: Select "Last Month"
    Recruiter->>Reporting_UI: Select "Engineering"
    
    Reporting_UI->>DataWarehouse: SQL Aggregation
    DataWarehouse-->>Reporting_UI: Result Set
    
    Recruiter->>Reporting_UI: Click "Export PDF"
    Reporting_UI->>PDF_Gen: Render Page
    PDF_Gen-->>Recruiter: Download "report.pdf"
```

---

## 2. Secondary Flow: Scheduling Email Report

**Objective**: Automated updates.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Recruiter
    participant UI
    participant Scheduler
    
    Recruiter->>UI: Click "Schedule this view"
    Recruiter->>UI: Select "Weekly on Monday"
    Recruiter->>UI: Add Recipient "boss@acme.com"
    
    UI->>Scheduler: POST /reports/schedule
    Scheduler-->>UI: 200 OK
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Date Logic | Start > End | Error "Invalid Range" |
| **TC-02** | Empty Data | New Team | Show "No data yet" |
