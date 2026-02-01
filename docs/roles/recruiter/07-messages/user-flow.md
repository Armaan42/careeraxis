# User Flows: Recruiter Messaging

> Workflows for Communication

---

## 1. Master Flow: Sending a Bulk Update

**Objective**: Inform 50 candidates the role is closed.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Recruiter
    participant ATS
    participant Mailer
    participant DB
    
    Recruiter->>ATS: Filter Stage="Screen"
    Recruiter->>ATS: Select All (50)
    Recruiter->>ATS: Click "Bulk Message"
    
    ATS->>Recruiter: Open Composer
    Recruiter->>ATS: Select "Role Filled" Template
    Recruiter->>ATS: Preview (User 1: "Dear Bob...")
    
    Recruiter->>ATS: Click Send
    ATS->>Mailer: Enqueue 50 Jobs
    Mailer-->>ATS: 200 OK
    
    ATS->>DB: Log Activity "Sent Bulk Rejection"
```

---

## 2. Secondary Flow: Creating a Template

**Objective**: Save time.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Recruiter
    participant Settings
    participant API
    
    Recruiter->>Settings: Click "New Template"
    Recruiter->>Settings: Type Body "Hi {{name}}..."
    Recruiter->>Settings: Click "Save for Team"
    
    Settings->>API: POST /templates {scope: 'TEAM'}
    API-->>Settings: Success
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Missing Var | Template uses `{{phone}}` but user has none | Fallback or Error Warning |
| **TC-02** | Unsub Link | Marketing Email | Must append `Unsubscribe` footer |
