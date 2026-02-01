# User Flows: Finance Ops

> Workflows for Money

---

## 1. Master Flow: Issuing a Partial Refund

**Objective**: Compensate for downtime.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant UI
    participant Stripe_API
    
    Admin->>UI: Select Transaction ($100)
    Admin->>UI: Click Refund
    Admin->>UI: Select "Partial" -> Enter $20
    
    UI->>Stripe_API: POST /refunds {charge: '...', amount: 2000}
    Stripe_API-->>UI: Success (Ref #123)
    
    UI->>Admin: "Refunded $20. Receipt sent."
```

---

## 2. Secondary Flow: Fighting a Chargeback

**Objective**: Recover funds.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant Dispute_Dashboard
    participant Evidence_Gen
    
    Admin->>Dispute_Dashboard: View "Chargeback: Fraudulent"
    Admin->>Dispute_Dashboard: Click "Compile Evidence"
    
    Evidence_Gen->>Database: Fetch Login Logs + Activity
    Evidence_Gen->>Admin: Generate PDF "Service Usage Proof"
    
    Admin->>Dispute_Dashboard: Upload PDF
    Admin->>Dispute_Dashboard: Submit to Bank via Stripe
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Refund > Charge | Refund $101 on $100 | Error "Amount exceeds charge" |
| **TC-02** | Frozen Act | Refund to closed card | Stripe handles (Acquirer Ref) |
