# Recruiter Settings Module

> The Config Panel

---

## 1. Executive Summary

The **Recruiter Settings Module** controls Team Members, Integrations (Slack/Greenhouse), and Personal Preferences.
**Audience**: Admin (Full Access), Member (Limited).

**Key Feature**: "Role Based Access Control (RBAC)".
We must rigorously enforce what "Member" can see vs "Admin" (e.g. Billing is hidden from Member).

---

## 2. Strategic Objectives

### 2.1. Security
- **Goal**: Enterprise Grade.
- **Feature**: SSO (Single Sign On) enforcement for Enterprise plans.
- **Feature**: "Audit Log" of all team actions.

### 2.2. Integrations
- **Goal**: Stickiness.
- **Connectivity**: Sync with 50+ ATS tools via Merge.dev API.

---

## 3. Component Architecture

### 3.1. Zone A: Team Management
**Component**: `TeamList`
- **Actions**: Invite User, Revoke Access, Change Role.

### 3.2. Zone B: Integrations
**Component**: `AppDirectory`
- **Cards**: Slack, Gmail, Zoom, BambooHR.

---

## 4. Data Dictionary

### 4.1. Entity: `TeamMember`

| Field | Type | Description |
|-------|------|-------------|
| `membership_id`| UUID | PK. |
| `user_id` | UUID | FK. |
| `company_id` | UUID | FK. |
| `role` | Enum | `ADMIN`, `MEMBER`, `HIRING_MANAGER`. |
| `status` | Enum | `ACTIVE`, `INVITED`. |

---

## 5. API Specification

### 5.1. POST /api/team/invite
Send email.

**Request**: `{"email": "alice@acme.com", "role": "MEMBER"}`

### 5.2. DELETE /api/team/{id}
Revoke access.

---

## 6. Frontend State

```typescript
type SettingsState = {
  team: Member[];
  integrations: ConnectedApp[];
  auditLog: LogEntry[];
}
```

---

## 7. Business Logic (RBAC)

**Policy Matrix**:

| Action | Admin | Member | Hiring Manager |
|--------|-------|--------|----------------|
| Invite User | ✅ | ❌ | ❌ |
| View Billing | ✅ | ❌ | ❌ |
| Post Job | ✅ | ✅ | ❌ (Draft Only)|
| View Candidates| ✅ | ✅ | ✅ (Own Jobs) |

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `invite_user` | `role` | Growth loop. |
| `connect_integration`| `provider`| Ecosystem health. |

---

## 9. Accessibility

- **Modal**: "Invite User" modal must trap focus.
- **Tables**: Team list must clearly label "Remove User" actions for screen readers.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `team.role` | "Role" | "Rol" |
| `team.invite` | "Invite Member" | "Invitar Miembro" |
