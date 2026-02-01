# Empty States: Notifications

> Visual Specifications for Alerts

---

## 1. Scenario Matrix

### 1.1. Scenario: No Notifications
**Context**: New User or Caught Up.

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_sun_lounger` (Relaxing) |
| **Headline** | "All caught up" |
| **Body Copy** | "You have no unread notifications. We'll let you know when something important happens." |
| **CTA Label** | None |

### 1.2. Scenario: Permission Denied (Push)
**Context**: User disabled push permissions in OS.

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_bell_slash` |
| **Headline** | "Push notifications are off" |
| **Body Copy** | "Enable notifications to get instant updates about interview invites." |
| **CTA Label** | "Open System Settings" |

---

## 2. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `notif.empty.title` | "All caught up" | "Todo al día" |
