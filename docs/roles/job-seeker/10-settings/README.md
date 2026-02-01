# Settings Module

> The Control Room

---

## 1. Executive Summary

The **Settings Module** manages Account Security, Billing (if Premium), and Preferences.
**Security First**: Sensitive actions (Password Change, MFA) require re-authentication.

**GDPR**: This module hosts the "Delete Account" and "Export Data" buttons required by law.

---

## 2. Strategic Objectives

### 2.1. Account Recovery
- **Goal**: Minimize support tickets for "Forgot Password".
- **Implementation**: SMS + Email recovery options.

### 2.2. Session Management
- **Feature**: "Log out of all devices".
- **Use Case**: User lost their phone.

---

## 3. Component Architecture

### 3.1. Zone A: Security Tab
**Component**: `SecuritySettings`
- **Fields**: Password, MFA Toggle, Active Sessions List.

### 3.2. Zone B: Notifications Tab
**Component**: `NotificationPreferences`
- **Switches**: Email Marketing, Job Alerts, Push.

---

## 4. Data Dictionary

### 4.1. Entity: `UserAccount`

| Field | Type | Description |
|-------|------|-------------|
| `account_id` | UUID | PK. |
| `email` | String | Unique. |
| `password_hash` | String | Bcrypt. |
| `mfa_enabled` | Bool | Auth flag. |
| `created_at` | Date | Timestamp. |

---

## 5. API Specification

### 5.1. POST /api/account/password
Change password.

**Request**: `{"old": "...", "new": "..."}`

### 5.2. DELETE /api/account
Delete perma.

**Request**: `{"confirmation": "DELETE"}`

---

## 6. Frontend State

```typescript
type SettingsState = {
  activeTab: 'general' | 'security' | 'billing';
  formStatus: 'idle' | 'saving' | 'success'; 
}
```

---

## 7. Business Logic (Soft Delete)

**Rule: 30 Day Grace Period**
- When user clicks "Delete", we set `deleted_at = NOW() + 30 Days`.
- User can restore account within window.
- After 30 days, Cron job hard deletes.

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `enable_mfa` | `method` | Security adoption. |
| `delete_account`| `reason` | Churn analysis. |

---

## 9. Accessibility

- **Destructive Actions**: "Delete Account" button must be Red and trigger a distinctive `role="alertdialog"` modal.
- **Form Labels**: All inputs clearly labeled.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `settings.delete` | "Delete Account" | "Eliminar Cuenta" |
| `settings.save` | "Save Changes" | "Guardar Cambios" |

---

## 11. Cross-Module Dependency Matrix

> System Backbone Analysis

### 11.1. OUTBOUND Connections (Settings → Other Modules)

#### 1. TO NOTIFICATIONS (Preferences)
**Why**: Toggling "Email me daily" must immediately stop the email worker.
- **Data Flow**: `update_preferences(user_id, {email: false})`.
- **Latency**: < 1s.

#### 2. TO AUTH SERVICE (Security)
**Why**: Password changes must invalidate all other active sessions (Token Revocation).
- **Data Flow**: `revoke_refresh_tokens(user_id)`.

### 11.2. INBOUND Connections (Other Modules → Settings)

#### 1. FROM BILLING (Stripe)
**Why**: If payment fails, the "Billing" tab must show a red badge.
- **Data Flow**: `payment_failed_webhook`.
- **UI**: "Update Payment Method" alert.

### 11.3. Critical Path Analysis

| Dependency | Criticality | Failure Impact | Fallback Strategy |
| :--- | :--- | :--- | :--- |
| **Auth Service** | **P0 (Blocker)** | Cannot save changes. | Prevent edits (Read-Only). |
| **Stripe** | **P2 (Med)** | Cannot view invoices. | "Billing currently unavailable". |

