# User Flows: Recruiter Settings

> Workflows for Admin

---

## 1. Master Flow: Inviting a Team Member

**Objective**: Add Recruiter.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant UI
    participant API
    participant Email
    actor NewUser
    
    Admin->>UI: Enter email "bob@acme.com"
    Admin->>UI: Select Role "Member"
    Admin->>UI: Click Send
    
    UI->>API: POST /invite
    API->>DB: Create Membership (Status: Pending)
    API->>Email: Send Invite Link
    
    NewUser->>Email: Click Link
    Email->>UI: Open Registration Page
    NewUser->>UI: Set Password
    UI->>API: POST /accept-invite
    API->>DB: Update Status: Active
```

---

## 2. Secondary Flow: SSO Setup (Enterprise)

**Objective**: Connect Okta.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant UI
    participant IdP
    
    Admin->>UI: Upload XML Metadata
    UI->>IdP: Verify Cert
    IdP-->>UI: Valid
    
    Admin->>UI: Click "Enforce SSO"
    UI->>DB: Set auth_policy = SSO_ONLY
    
    Note over Admin: All password logins blocked.
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Remove Self | Click Delete on own row | Error "Cannot remove yourself" |
| **TC-02** | Invite Limit | 6th user on 5-seat plan | Prompt "Upgrade Required" |
