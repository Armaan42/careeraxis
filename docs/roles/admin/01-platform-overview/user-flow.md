# User Flows: Platform Overview

> Workflows for Ops

---

## 1. Master Flow: Morning Health Check

**Objective**: Ensure system stability.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant Dashboard
    participant Monitor_Service
    participant AWS_CloudWatch
    
    Admin->>Dashboard: Load Page
    Dashboard->>Monitor_Service: GET /health
    Monitor_Service->>AWS_CloudWatch: Query Metrics (CPU, Memory)
    Monitor_Service-->>Dashboard: {cpu: 45%, db: 12%}
    
    Dashboard->>Admin: Show Green Status Indicators
```

---

## 2. Secondary Flow: Activating Maintenance Mode

**Objective**: Deploy Hotfix.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant ControlPanel
    participant LoadBalancer
    
    Admin->>ControlPanel: Click "Maintenance Mode"
    ControlPanel->>Admin: Confirm "Are you sure?"
    Admin->>ControlPanel: Confirm
    
    ControlPanel->>LoadBalancer: Update Rewrite Rule (503)
    LoadBalancer-->>ControlPanel: Success
    
    ControlPanel->>Admin: Show "System Locked" Banner
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Stripe Lag | API slow | Show cached revenue |
| **TC-02** | DDoS | 1M Requests | Rate Limiter alert triggers |
