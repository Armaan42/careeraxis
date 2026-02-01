# Notifications Module

> The Engagement Engine

---

## 1. Executive Summary

The **Notifications Module** is the central nervous system of the platform. It handles the delivery of time-sensitive information across multiple channels (Push, Email, SMS, In-App).

**Core Philosophy**: "Signal, not Noise."
**Anti-Pattern**: Generic "New Jobs" spam.
**Solution**: Granular preference controls and intelligent batching.

---

## 2. Strategic Objectives

### 2.1. Deliverability
- **Goal**: Ensure "Hired" emails land in Primary Inbox, not Spam.
- **Implementation**: DKIM/SPF signing via SendGrid.

### 2.2. Latency
- **Goal**: Chat messages must trigger a Push Notification in < 2 seconds.
- **Architecture**: Queue-based (RabbitMQ/SQS) with "Priority Lanes".

---

## 3. Component Architecture

### 3.1. Zone A: The Bell (In-App)
**Component**: `NotificationCenter`
- **Badge**: Real-time count.
- **Dropdown**: List of last 20 items.
- **Action**: "Mark All Read".

### 3.2. Zone B: Preference Center
**Component**: `NotificationSettings`
- **Matrix**: Channel (Email/Push) x Category (Jobs/Messages/System).

---

## 4. Data Dictionary

### 4.1. Entity: `NotificationEvent`

| Field | Type | Description |
|-------|------|-------------|
| `event_id` | UUID | PK. |
| `user_id` | UUID | Recipient. |
| `type` | Enum | `interview_invite`, `job_alert`. |
| `channel` | Enum | `IN_APP`, `EMAIL`. |
| `status` | Enum | `QUEUED`, `SENT`, `FAILED`. |
| `payload` | JSON | `{jobId: 123}`. |
| `created_at`| Date | Timestamp. |

---

## 5. API Specification

### 5.1. GET /api/notifications/feed
Fetch inbox.

**Response**:
```json
[
  {
    "id": "nt_1",
    "title": "Interview Request",
    "body": "Google wants to meet you.",
    "is_read": false,
    "deep_link": "/messages/thread-5"
  }
]
```

### 5.2. PATCH /api/notifications/read-all
Clear badge.

---

## 6. Frontend State

Requiress **WebSocket Subscription**.

```typescript
type NotificationState = {
  unreadCount: number;
  items: NotificationItem[];
  isOpen: boolean;
}
```

---

## 7. Business Logic (Batching)

**Rule: Job Alerts**
- Do not send 1 email per job.
- **Batch**: Aggregate matches every 24h into "Daily Digest".
- **Trigger**: Cron Job at 8:00 AM user local time.

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `click_notification` | `type` | CTR optimization. |
| `unsubscribe` | `category` | Churn signal. |

---

## 9. Accessibility

- **Badge**: `aria-label="3 Unread Notifications"`.
- **Keyboard**: `Esc` closes the dropdown.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `notif.mark_read` | "Mark all as read" | "Marcar todo como leído" |

---

## 11. Cross-Module Dependency Matrix

> System Backbone Analysis

### 11.1. OUTBOUND Connections (Notifications → Other Modules)

#### 1. TO MESSAGES
**Why**: Deep Links often lead to chat threads.
- **Data Flow**: `navigate_to_thread(thread_id)`.

#### 2. TO ANALYTICS
**Why**: Measuring "Open Rate" of push notifications.
- **Data Flow**: `track("push_opened", {campaign_id})`.

### 11.2. INBOUND Connections (Other Modules → Notifications)

#### 1. FROM APPLICATIONS
**Why**: "You didn't get the job" or "You have an offer".
- **Data Flow**: `status_change_event`.
- **Priority**: High (Immediate Push).

#### 2. FROM SAVED JOBS
**Why**: "A saved job is expiring soon".
- **Data Flow**: `job_expiry_event`.
- **Priority**: Medium (Daily Digest).

#### 3. FROM MARKETING (Admin)
**Why**: "New Feature Announcement".
- **Data Flow**: `system_broadcast`.

### 11.3. Critical Path Analysis

| Dependency | Criticality | Failure Impact | Fallback Strategy |
| :--- | :--- | :--- | :--- |
| **Push Gateway (FCM)** | **P1 (High)** | Real-time alerts fail. | Fallback to Email. |
| **Email Service (SendGrid)** | **P1 (High)** | Digests fail. | Retry logic (Exponential Backoff). |

