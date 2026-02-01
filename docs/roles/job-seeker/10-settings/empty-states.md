# Empty States: Settings

> Visual Specifications for Lists

---

## 1. Scenario Matrix

### 1.1. Scenario: No Active Sessions
**Context**: Only current device is active.

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_devices_check` |
| **Headline** | "No other devices" |
| **Body Copy** | "You are only logged in on this browser. No suspicious activity detected." |
| **CTA Label** | None |

### 1.2. Scenario: Billing History (Free User)
**Context**: User never bought anything.

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_receipt_none` |
| **Headline** | "No billing history" |
| **Body Copy** | "You are on the Free Plan. Upgrading to Premium will unlock payment history here." |
| **CTA Label** | "Upgrade to Premium" |

---

## 2. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `billing.empty` | "No history" | "Sin historial" |
