# User Flows: Talent Sourcing

> Workflows for Hunting

---

## 1. Master Flow: Boolean Search

**Objective**: Find a unicorn.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Recruiter
    participant UI
    participant SearchEngine
    
    Recruiter->>UI: Type: `React AND (Redux OR Zustand)`
    UI->>SearchEngine: Parse Query
    SearchEngine-->>UI: 500 Results
    
    Recruiter->>UI: Click "Save Search"
    UI->>Recruiter: "Alert Created"
```

---

## 2. Secondary Flow: Sending InMail

**Objective**: Outreach.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Recruiter
    participant Card
    participant CreditSystem
    participant MessageSvc
    
    Recruiter->>Card: Click "Message"
    Card->>CreditSystem: Check Balance
    CreditSystem-->>Card: Authorized (5 credits left)
    
    Recruiter->>Card: Send "Hi..."
    Card->>MessageSvc: Dispatch Email
    MessageSvc->>CreditSystem: Deduct 1 Credit
    
    MessageSvc-->>Recruiter: "Sent!"
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Syntax Error | `AND OR` | Show "Invalid Query" |
| **TC-02** | Zero Credits | Send Message | Show Payment Modal |
