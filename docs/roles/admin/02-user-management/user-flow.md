# User Flows: User Management

> Workflows for Support

---

## 1. Master Flow: Impersonating a User

**Objective**: Debug "I can't save my profile" ticket.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant Dashboard
    participant Auth_Service
    participant Client_App
    
    Admin->>Dashboard: Search "bob@gmail.com"
    Admin->>Dashboard: Click "Impersonate"
    
    Dashboard->>Auth_Service: POST /admin/impersonate/user_123
    Auth_Service-->>Dashboard: Return Ephemeral JWT
    
    Dashboard->>Client_App: Open New Tab (/?token=JWT)
    Client_App->>Admin: Render Job Seeker Dashboard (as Bob)
    
    Note over Client_App: Admin sees exactly what Bob sees.
```

---

## 2. Secondary Flow: Banning a Spammer

**Objective**: Clean up.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant UI
    participant API
    participant Email
    
    Admin->>UI: Click "Ban"
    Admin->>UI: Select Reason "Phishing"
    Admin->>UI: Confirm
    
    UI->>API: POST /ban {notify: true}
    API->>DB: Set status = SUSPENDED
    API->>Email: Send "Account Suspended" Notice
    UI->>Admin: Toast "User Banned"
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Ban Admin | Try to ban another Admin | Error "Permission Denied" |
| **TC-02** | Search | "Bob" | Return "Bob Jones", "Bobby Smith" |
