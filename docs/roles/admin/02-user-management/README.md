# User Management Module

> The Identity Directory

---

## 1. Executive Summary

The **User Management Module** provides "God Mode" actions on user accounts.
** Capabilities**: Impersonation (Log in as User), Ban/Suspend, Password Reset.
**Privacy**: PII (Emails, Phones) are masked by default unless "Reveal" is clicked (Audit Logged).

---

## 2. Strategic Objectives

### 2.1. Support Ops
- **Goal**: Fast resolution.
- **Feature**: "Impersonate". Support agents can see exactly what the user sees to debug issues.

### 2.2. Safety
- **Goal**: Remove bad actors.
- **Feature**: "Shadow Ban". User can post, but no one sees it.

---

## 3. Component Architecture

### 3.1. Zone A: User Search
**Component**: `UserDirectory`
- **Filters**: Role, Status, Reg Date.
- **Search**: Fuzzy match on Name/Email.

### 3.2. Zone B: User Profile (Admin View)
**Component**: `AdminUserProfile`
- **Tabs**: Activity, Sessions, Billing, JSON dump.

---

## 4. Data Dictionary

### 4.1. Entity: `User` (Augmented)

| Field | Type | Description |
|-------|------|-------------|
| `uid` | UUID | PK. |
| `risk_score` | Float | AI Fraud Score (0-1). |
| `ban_history` | Array | `[{date: ..., reason: ...}]`. |
| `notes` | Text | Internal Admin notes. |

---

## 5. API Specification

### 5.1. POST /api/admin/users/{id}/impersonate
Get short-lived token.

**Response**: `{"token": "JWT...", "expires_in": 300}`

### 5.2. POST /api/admin/users/{id}/ban
Suspend account.

**Request**: `{"reason": "SPAM_BOT", "duration": "FOREVER"}`

---

## 6. Frontend State

```typescript
type AdminUserState = {
  currentView: User | null;
  isImpersonating: boolean;
}
```

---

## 7. Business Logic (Impersonation)

**Rule: Audit Trail**
- When Admin X impersonates User Y:
- Log `IMPERSONATE_START` event.
- User Y receives "Security Alert: Support accessed your account".
- Token scope is limited (Cannot delete account).

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `ban_user` | `reason` | Trust & Safety. |
| `export_users` | `count` | Data governance. |

---

## 9. Accessibility

- **Tables**: Row Actions (Ban/Edit) must be keyboard accessible.
- **Modals**: Focus management critical for "Confirm Ban" dialogs.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `admin.ban` | "Ban User" | "Banear Usuario" |
| `admin.impersonate`| "Login as" | "Acceder como" |
