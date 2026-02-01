# User Flows: Verification

> Workflows for Trust

---

## 1. Master Flow: Manual Review (Tier 1)

**Objective**: Validate a Suspicious Business.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant Console
    participant Ext_API
    participant Email
    
    Admin->>Console: Open Request #102 ("Crypt0 Jobs")
    
    Admin->>Console: Click "Check WHOIS"
    Console->>Ext_API: Query Domain Age
    Ext_API-->>Console: 2 Days Old (High Risk)
    
    Admin->>Console: Click "Reject"
    Admin->>Console: Select Reason "Business not verifiable"
    
    Console->>Email: Send Rejection Notice
    Console->>Admin: Archive Request
```

---

## 2. Secondary Flow: Escalating to Trust & Safety (Tier 2)

**Objective**: Legal Review.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant Console
    participant Slack
    
    Admin->>Console: Flag Request "Potential Money Laundering"
    Console->>Slack: Alert #trust-safety
    
    Note over Admin: Request Locked for Tier 1.
    
    actor SeniorAdmin
    SeniorAdmin->>Console: Unlock Request
    SeniorAdmin->>Console: Ban User Globally
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | OCR Fail | Blurry Image | Show "Re-upload Request" |
| **TC-02** | Expired Doc | Tax Cert from 2010 | Prompt "Need newer doc" |
