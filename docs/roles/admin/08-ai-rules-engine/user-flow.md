# User Flows: Algorithm Tuning

> Workflows for Data Science

---

## 1. Master Flow: Deploying a Weight Change

**Objective**: Increase importance of "Remote" preference.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin_DS
    participant Tuner
    participant Simulator
    actor Admin_Lead
    participant Production
    
    Admin_DS->>Tuner: Set `Remote_Weight` 10 -> 20
    Admin_DS->>Administrator: Click "Simulate"
    Simulator-->>Admin_DS: "Avg Score change: +5%"
    
    Admin_DS->>Tuner: Requests Approval
    
    Admin_Lead->>Tuner: Reviews Change
    Admin_Lead->>Tuner: Click "Approve"
    
    Tuner->>Production: Deploy Config v53
```

---

## 2. Secondary Flow: Rollback

**Objective**: Emergency Undo.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant Dashboard
    participant API
    
    Admin->>Dashboard: Alert "Conversion dropped 10%"
    Admin->>Dashboard: Click "Revert to v52"
    
    Dashboard->>API: POST /ai/rollback
    API->>API: Restore v52 Weights
    API-->>Dashboard: Restored
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Total Weights | Sum > 100% | Auto-normalize to 1.0 |
| **TC-02** | Negatives | Weight -10 | Error (Must be positive) |
