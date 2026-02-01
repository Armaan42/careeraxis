# Recruiter Messages Module

> The Outreach Center

---

## 1. Executive Summary

The **Messages Module** for Recruiters differs significantly from candidates.
**Key Difference**: Scale. Recruiters send messages in *bulk* (Drip Campaigns).
**Automation**: Triggers (e.g., "Send 'Scheduling Link' when moved to Interview").

**Integration**: Syncs with Outlook/Gmail. Replies from candidates in email should appear here.

---

## 2. Strategic Objectives

### 2.1. Template Management
- **Goal**: Standardization.
- **Feature**: Shared Team Templates.
- **Variables**: `{{firstName}}`, `{{jobTitle}}`, `{{companyName}}`.

### 2.2. Response Rate Tracking
- **Goal**: Optimize outreach.
- **Metric**: "Open Rate" and "Reply Rate" per template.

---

## 3. Component Architecture

### 3.1. Zone A: The Inbox
**Component**: `RecruiterInbox`
- **Tabs**: Primary, Candidates (Active Application), Leads (Cold Outreach).
- **Filter**: "Has Pending Reply".

### 3.2. Zone B: Composer
**Component**: `MessageEditor`
- **Features**: Snippets, Schedule Send, Attach File.

---

## 4. Data Dictionary

### 4.1. Entity: `EmailTemplate`

| Field | Type | Description |
|-------|------|-------------|
| `template_id` | UUID | PK. |
| `owner_id` | UUID | "Shared" or Private. |
| `name` | String | "Reject - Soft". |
| `subject` | String | "Update on your app". |
| `body` | Text | HTML content. |
| `stats` | JSON | `{sent: 100, open: 45}`. |

### 4.2. Entity: `Campaign` (Drip)

| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | PK. |
| `steps` | Array | `[{delay: 2d, template: A}, {delay: 5d, template: B}]`. |
| `stop_condition`| Enum | `ON_REPLY`. |

---

## 5. API Specification

### 5.1. POST /api/recruiter/messages/bulk
Send to multiple.

**Request**:
```json
{
  "recipient_ids": ["user_1", "user_2"],
  "template_id": "tpl_99",
  "variables": {"job": "React Dev"}
}
```

### 5.2. POST /api/recruiter/gmail/sync
Trigger Oauth fetch.

---

## 6. Frontend State

```typescript
type InboxState = {
  threads: Thread[];
  selectedId: string | null;
  templates: Template[];
  isSyncing: boolean;
}
```

---

## 7. Business Logic (Drip)

**Rule: Stop on Reply**
- If a candidate replies to Step 1 of a sequence, Step 2/3 must be CANCELLED automatically.
- Failure to do this looks spammy and robotic.

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `use_template` | `id` | Quality control. |
| `schedule_send`| `delay` | Power user metric. |

---

## 9. Accessibility

- **Composer**: Rich text editor must be navigable via Keyboard.
- **Aria**: "Message Sent" toast must be assertive.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `msg.create_tpl` | "Create Template" | "Crear Plantilla" |
