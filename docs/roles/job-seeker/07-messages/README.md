# Messages Module

> The Communication Hub

---

## 1. Executive Summary

The **Messages Module** is a real-time chat system connecting Candidates and Recruiters.
**Security**: It is a "Double-Blind" relay initially. We protect Email/Phone until the user explicitly shares them.

**Key Feature**: "Smart Replies". AI-generated buttons ("Yes, I'm interested", "What is the salary?") to speed up responses.

---

## 2. Strategic Objectives

### 2.1. Responsiveness
- **Goal**: Reduce Time-to-Reply.
- **Metric**: 80% of messages replied to within 24h.
- **Implementation**: Push Notifications and Email Digests.

### 2.2. Safety (Anti-Harassment)
- **Goal**: Prevent abuse.
- **Implementation**: "Report User" flows and Regex filters for offensive language.

---

## 3. Component Architecture

### 3.1. Zone A: Conversation List
**Component**: `ThreadList`
- **Sort**: Most Recent.
- **Badges**: Unread Count.

### 3.2. Zone B: Chat Window
**Component**: `MessageStream`
- **Features**:
  - Typing Indicators.
  - Read Receipts.
  - File Attachments (PDF only).

---

## 4. Data Dictionary

### 4.1. Entity: `Thread`

| Field | Type | Description |
|-------|------|-------------|
| `thread_id` | UUID | PK. |
| `participants` | Array | `[uid_1, uid_2]`. |
| `last_message` | Text | Snippet. |
| `context_job_id` | UUID | "Regarding Job X". |

### 4.2. Entity: `Message`

| Field | Type | Description |
|-------|------|-------------|
| `message_id` | UUID | PK. |
| `thread_id` | UUID | FK. |
| `sender_id` | UUID | FK. |
| `body` | Text | Content. |
| `read_at` | Date | Receipt. |

---

## 5. API Specification

### 5.1. GET /api/messages/threads
Sync inbox.

### 5.2. POST /api/messages/{id}/send
Send text.

**Request**: `{"body": "Hello"}`

---

## 6. Frontend State

Requiress **WebSocket Connection** (`Socket.io`) for real-time updates.

```typescript
type ChatState = {
  activeThreadId: string;
  threads: Thread[];
  messages: Record<string, Message[]>;
  socketStatus: 'connected' | 'disconnected';
}
```

---

## 7. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `send_message` | `length` | Activity. |
| `open_thread` | `source` (push/email) | Attribution. |

---

## 8. Accessibility

- **Live Regions**: Incoming messages must be announced `aria-live="polite"`.
- **Keyboard**: Enter sends message. Shift+Enter adds newline.

---

## 9. Error Handling

### 9.1. Send Failure
- Optimistic UI shows message immediately with "Pending" clock icon.
- If Socket fails, icon turns Red "Retry".
- User can click to Retry.

---

## 10. Cross-Module Dependency Matrix

> System Backbone Analysis

### 10.1. OUTBOUND Connections (Messages → Other Modules)

#### 1. TO NOTIFICATIONS
**Why**: Offline users need to know they have a message.
- **Data Flow**: `new_message_event`.
- **Logic**: `IF user.is_offline THEN send_push_notification`.

#### 2. TO ADMIN (Trust & Safety)
**Why**: Moderation of harassment.
- **Data Flow**: `report_payload`.
- **Trigger**: User clicks "Report Recruiter".

### 10.2. INBOUND Connections (Other Modules → Messages)

#### 1. FROM APPLICATIONS
**Why**: Applying sometimes starts a chat.
- **Data Flow**: `initial_context (job_id)`.

#### 2. FROM TALENT SEARCH (Recruiter)
**Why**: Recruiters headhunt candidates.
- **Data Flow**: `inmail_request`.
- **Constraint**: Recruiter must pay 1 Credit to start thread.

### 10.3. Critical Path Analysis

| Dependency | Criticality | Failure Impact | Fallback Strategy |
| :--- | :--- | :--- | :--- |
| **Socket Service** | **P0 (Blocker)** | No chat possible. | Read-Only History (REST API). |
| **S3 (Attachments)**| **P2 (Med)** | Cannot send files. | Disable attachment icon. |

