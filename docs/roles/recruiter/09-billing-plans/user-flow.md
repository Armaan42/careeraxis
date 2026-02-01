# User Flows: Billing

> Workflows for Finance

---

## 1. Master Flow: Upgrading Plan

**Objective**: Get more features.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant UI
    participant API
    participant Stripe
    
    Admin->>UI: Click "Upgrade to Pro"
    UI->>API: POST /checkout-session
    API->>Stripe: Create Session
    Stripe-->>UI: Redirect URL
    
    UI->>Stripe: User Enters Card Details
    Stripe->>API: Webhook: checkout.completed
    
    API->>DB: Update Subscription (Status: Active)
    API->>Email: Send Receipt
    
    Stripe->>UI: Redirect /billing/success
    UI->>Admin: "You are now on Pro!"
```

---

## 2. Secondary Flow: Adding a Seat

**Objective**: New recruiter joined.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin
    participant Settings
    participant Stripe
    
    Admin->>Settings: Set Seats: 5 -> 6
    Admin->>Settings: Confirm Prorated Charge ($50)
    
    Settings->>Stripe: Update SubscriptionItem
    Stripe-->>Settings: Success
    
    Settings->>Admin: "Seat Added. Invite your team member."
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Card Declined | Insufficient Funds | Show Error "Detailed Reason" |
| **TC-02** | Downgrade | Pro -> Free | Warning "Features will be lost" |
