# User Flows: Safety Ops

> Workflows for Adjudication

---

## 1. Master Flow: Resolving a Harassment Report

**Objective**: Protect the user.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant Console
    participant Chat_DB
    
    Admin->>Console: Open Case #911 "Inappropriate Messages"
    Admin->>Console: Click "View Chat Logs"
    
    Console->>Chat_DB: Query /history (include_deleted=true)
    Chat_DB-->>Console: Returns logs
    
    Admin->>Console: Reads: "Send me money or else..." (Scam)
    
    Admin->>Console: Verdict: "Guilty"
    Admin->>Console: Action: "Device Ban"
    
    Console->>Admin: Case Closed. Reporter notified.
```

---

## 2. Secondary Flow: Handling Appeals

**Objective**: Correct mistakes.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor BannedUser
    participant SupportForm
    participant Admin
    
    BannedUser->>SupportForm: "I was hacked! It wasn't me."
    SupportForm->>Admin: New Appeal Ticket
    
    Admin->>Admin: Checks Login IP History
    Admin->>Admin: Sees Login from Lagos (User lives in Ohio)
    
    Admin->>SupportForm: "Appeal Granted. Reset Password."
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Retaliation | Abuser reports Victim | Moderator sees "Cross-Report" flag |
| **TC-02** | Privacy | PII in chat | Auto-mask credit card numbers |
