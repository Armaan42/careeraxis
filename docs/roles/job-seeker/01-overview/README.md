# Job Seeker Overview Module

> The Command Center for Candidate Activity

---

## 1. Executive Summary

The **Overview Module** (Dashboard) is the high-traffic landing page for authenticated Job Seekers. It serves as the primary orientation point, aggregating critical signals from various subsystems (Applications, Messages, Recommendations) into a unified view.

**Role**: "The Cockpit" - It provides situational awareness and shortcuts to high-value actions.
**Primary Metric**: Time-to-Action (TTA). The user should navigate to their next relevant task (e.g., replying to a message) in <3 seconds.
**Performance SLA**: < 200ms First Contentful Paint (FCP).

---

## 2. Strategic Objectives

### 2.1. Core Experience Goals
1.  **Immediacy**: The user must instantly know "What do I need to do right now?".
    - *Implementation*: Status Badges and "Action Required" cards take visual precedence.
2.  **Motivation**: Job hunting is depressing. The dashboard must provide positive reinforcement.
    - *Implementation*: "Streak Counters" and "Daily Progress" widgets.
3.  **Discovery**: Passive candidates should be tempted by "Low Friction" opportunities.
    - *Implementation*: "One-Click Apply" recommendations in the feed.

### 2.2. Failure Scenarios (Anti-Patterns)
1.  **The "Empty Room"**: A new user sees a blank screen.
    - *Mitigation*: Aggressive "Onboarding Wizard" injection (See Phase 2.1).
2.  **Information Overload**: Too many notifications paralyze the user.
    - *Mitigation*: Algorithmic prioritization of the "Smart Feed".

---

## 3. Component Architecture & Hierarchy

The Dashboard is composed of 3 primary zones in a responsive grid layout.

### 3.1. Zone A: The Hero (Top Left)
**Component**: `ApplicationStatsCard`
- **Purpose**: High-level funnel visualization.
- **Data Source**: `GET /api/applications/summary`
- **Refresh Rate**: On Mount + Websocket Update.

| Field | Type | format | Description | Visual Treatment |
|-------|------|--------|-------------|------------------|
| `total_active` | `int` | `number` | Count of non-archived apps. | **Big Number** (48px) |
| `interviewing` | `int` | `number` | Count in 'Screening' or 'Interview'. | Green highlight |
| `offers` | `int` | `number` | Count in 'Offer' stage. | Gold/Confetti |
| `rejected` | `int` | `number` | Count in 'Rejected' last 7 days. | Muted gray |

### 3.2. Zone B: The Action Center (Top Right)
**Component**: `ActionItemsWidget`
- **Purpose**: To clear the "To Do" list.
- **Logic**: Items are sorted by `priority_score` (desc).

| Priority | Trigger | UI State | Action |
|----------|---------|----------|--------|
| **Critical (100)** | Offer Received | Gold Card | "View Offer" |
| **High (80)** | Interview Request | Green Badge | "Pick Time" |
| **Medium (60)** | Unread Message | Red Dot | "Reply" |
| **Low (20)** | Profile Incomplete | Progress Bar | "Finish Profile" |

### 3.3. Zone C: The Smart Feed (Bottom)
**Component**: `ActivityFeed`
- **Purpose**: Infinite scroll of relevant content.
- **Content Mix**:
    - 40% New Jobs (Algorithm match > 80%).
    - 30% System Alerts ("Your password expires soon").
    - 20% Educational ("How to ace python interviews").
    - 10% Community ("300 people applied to similar roles today").

---

## 4. Data Dictionary (Database Layer)

The Dashboard consumes data from multiple microservices. Below is the strict schema definition for the aggregated View Model.

### 4.1. Table: `user_dashboard_cache`
*This is a Redis-backed read model for rapid loading.*

| Column Name | Data Type | Nullable | Default | Description |
|-------------|-----------|----------|---------|-------------|
| `user_id` | UUID | NO | PK | Foreign Key to Users. |
| `last_login` | TIMESTAMP | NO | NOW() | Last active session time. |
| `streak_days` | INT | NO | 0 | Consecutive days logged in. |
| `profile_score` | INT | NO | 0 | 0-100 calculated completeness. |
| `cached_feed_json` | JSONB | YES | NULL | Pre-computed feed items. |
| `unread_msg_count` | INT | NO | 0 | Cached count from Chat Service. |
| `active_app_count` | INT | NO | 0 | Cached count from ATS Service. |

### 4.2. Enum: `feed_item_type`
The types of cards that can appear in the main feed.

| Value | Description | Render Component |
|-------|-------------|------------------|
| `JOB_RECOMMENDATION` | A matched job post. | `<JobCardCompact />` |
| `ARTICLE` | Blog post or guide. | `<ArticleCard />` |
| `SYSTEM_ALERT` | Maintenance or Security. | `<AlertBanner />` |
| `APPLICATION_UPDATE` | "You moved to Interview". | `<StatusUpdateCard />` |

---

## 5. API Specification (OpenAPI 3.0)

### 5.1. GET /api/dashboard/overview
Fetches the initial state for the dashboard.

**Request**:
- Headers: `Authorization: Bearer <token>`
- Params: `None`

**Response (200 OK)**:
```json
{
  "meta": {
    "server_time": "2023-10-25T12:00:00Z",
    "request_id": "req_12345"
  },
  "data": {
    "user_context": {
      "first_name": "Alice",
      "profile_completion": 85,
      "is_verified": true
    },
    "stats": {
      "active_applications": 5,
      "profile_views_7d": 12,
      "search_appearances_7d": 45
    },
    "action_items": [
      {
        "id": "act_001",
        "type": "INTERVIEW_REQUEST",
        "title": "Interview with Google",
        "priority": 90,
        "deep_link": "/applications/123/schedule"
      }
    ]
  }
}
```

**Error Responses**:
- `401 Unauthorized`: Token expired. Redirect to Login.
- `429 Too Many Requests`: Rate limit per IP (60req/min).
- `500 Internal Server Error`: Downstream service failure.

### 5.2. POST /api/dashboard/widgets/reorder
Allows the user to customize their dashboard layout.

**Request Body**:
```json
{
  "layout_config": [
    "widget_stats",
    "widget_feed",
    "widget_calendar"
  ]
}
```

---

## 6. Frontend Implementation Specs

### 6.1. Component Props Interface (TypeScript)

```typescript
// Core Dashboard Layout
interface DashboardProps {
  user: UserContext;
  config: LayoutConfig;
  initialData?: DashboardData; // SSR Hydration
}

// The Stats Card
interface AppStatsCardProps {
  isLoading: boolean;
  data: {
    applied: number;
    interviewing: number;
    offers: number;
  };
  onRefresh: () => Promise<void>;
  className?: string;
}

// The Feed Item
interface FeedItemProps {
  item: FeedItem; // Polymorphic type
  trackImpression: (id: string) => void;
  onDismiss: (id: string) => void;
}
```

### 6.2. State Management (Redux/Zustand)
- **Slice**: `dashboardSlice`
- **Selectors**:
  - `selectUnreadCount`: Returns sum of messages + notifications.
  - `selectFeedItems`: Returns array sorted by timestamp.
- **Actions**:
  - `FETCH_DASHBOARD_START`: Set loading = true.
  - `FETCH_DASHBOARD_SUCCESS`: Merge data, loading = false.
  - `DISMISS_ITEM`: Optimistic update to remove item from list.

---

## 7. Accessibility (A11y) Guidelines

Compliance Level: **WCAG 2.1 AA**

### 7.1. Semantic Structure
- Main content wrapped in `<main id="dashboard-content">`.
- Widgets wrapped in `<section>` with `aria-labelledby` headings.
- Feed is a `<ul>` list with `<li>` articles.

### 7.2. Keyboard Navigation
- **Tab Order**:
  1.  Skip to Content Link.
  2.  Global Search Bar.
  3.  "Hero" Stats Card (Focusable interactive elements only).
  4.  Action Items (High Priority first).
  5.  Feed Items.
- **Shortcuts**:
  - `j` / `k`: Move selection up/down in the feed.
  - `Enter`: Open selected item.
  - `/`: Focus search.

### 7.3. Aria Attributes
- **Progress Bars**: Must use `role="progressbar"`, `aria-valuenow="45"`, `aria-valuemin="0"`.
- **Icons**: Status icons (e.g., Red Dot) must have `aria-label="Unread Message"`. They cannot be purely decorative if they convey meaning.
- **Live Regions**: The Notification Toaster must be `role="status"` or `aria-live="polite"`.

---

## 8. Telemetry & Analytics Events

We track every interaction to optimize the "Time to Action".

### 8.1. Page View Events
| Event Name | Trigger | Properties |
|------------|---------|------------|
| `view_dashboard` | Page Load | `load_time_ms`, `user_status` (new/returning). |
| `view_widget` | Viewport Entry | `widget_id`, `position_index`. |

### 8.2. Interaction Events
| Event Name | Trigger | Properties |
|------------|---------|------------|
| `click_action_item` | User clicks To-Do | `item_type`, `priority_score`. |
| `refresh_feed` | User pulls to refresh | `feed_length_before`, `feed_length_after`. |
| `dismiss_feed_item`| User clicks 'X' | `item_id`, `reason` (not_relevant). |

### 8.3. Performance Metrics (Core Vitals)
- **LCP (Largest Contentful Paint)**: Should be the "Stats Card" or "Hero Banner". Target < 1.2s.
- **CLS (Cumulative Layout Shift)**: Widgets must define fixed heights to prevent jumping. Target < 0.1.

---

## 9. Error Handling & Recovery Policies

### 9.1. Partial Failures (Microfrontends)
If the **ATS Service** is down, the "Application Stats" widget will fail, but the rest of the dashboard must remain usable.

- **Strategy**: "Graceful Degradation".
- **UI State**: The widget displays a "Data Unavailable" skeleton with a manual "Retry" button.
- **Warning**: A global toast "Some systems are experiencing delays" is shown *once*.

### 9.2. API Timeouts
- **Threshold**: 5000ms.
- **Fallback**: Serve cached data from `localStorage` (if < 1 hour old) with a "Offline / Stale Data" badge.

### 9.3. Empty States (Null Guards)
See `empty-states.md` for visual specs, but programmatically:
- If `feed.length === 0`, fetch "Generic Onboarding Content" from CMS instead of showing blank space.

---

## 10. Security & Permissions

### 10.1. Access Control (RBAC)
- **Role Required**: `JOB_SEEKER`.
- **Context Checks**:
    - If `user.is_banned`: Redirect to `/banned-appeal`.
    - If `user.email_verified === false`: Show persistent "Resend Verification" banner.

### 10.2. Data Sanitization
- All user-generated content in the feed (e.g., "Recruiter Name") is sanitized via `DOMPurify` before rendering to prevent XSS.
- JWT Tokens are stored in `HttpOnly` cookies, not LocalStorage.

---

## 11. Internationalization (i18n)

### 11.1. Date Formatting
- Dates usually displayed as "Relative Time" (e.g., "2 hours ago").
- Implementation: `date-fns/formatDistanceToNow`.
- Locale awareness: Support 12/24h formats based on browser settings.

### 11.2. Translation Keys
| Key | En-US | Es-ES |
|-----|-------|-------|
| `dashboard.welcome` | "Welcome back, {name}" | "Bienvenido de nuevo, {name}" |
| `stats.active` | "Active Applications" | "Solicitudes Activas" |
| `action.complete_profile` | "Complete your profile" | "Completa tu perfil" |

---

## 12. Future Scope & Scalability

### 12.1. Planned Features (v2.0)
- **Drag-and-Drop Widgets**: Allowing users to fully rearrange the grid.
- **Dark Mode Toggle**: System preference sync.
- **Recruiter Chat Widget**: Embedded chat window directly on the dashboard.

### 12.2. Scaling Limits
- **Feed**: Currently paginated at 20 items. Will need virtualization (React Window) if average feed depth exceeds 100 items.
- **Notifications**: Websocket connections scale linearly with DAU. At 1M concurrent users, execute sharding strategy for the Notification Service.

---

## 13. Testing Strategy

### 13.1. Unit Tests (Jest)
- `render(<AppStatsCard />)`: Verify it renders "0" when data is null.
- `utils/formatNumber`: Verify "1,200" formatting.

### 13.2. Integration Tests (Cypress)
- **Scenario**: "User Logs in and clicks 'Check Status'".
- **Check**: URL changes to `/applications`.
- **Check**: API `POST /analytics/click` is fired.

### 13.3. Visual Regression (Storybook)
- Ensure "Loading Skeleton" matches the Figma design pixel-perfectly.
- Verify "Mobile Breakpoint" (320px) stacks widgets vertically.

---

## 14. Cross-Module Dependency Matrix

> System Backbone Analysis

### 14.1. OUTBOUND Connections (Overview → Other Modules)

#### 1. TO AUTHENTICATION MODULE (Identity)
**Why**: The Dashboard is the first protected route. It relies entirely on valid session state.
- **Data Flow**:
    - `Bearer Token` (Authorization Header)
    - `Refresh Token` (HttpOnly Cookie)
    - `User Roles` (`['JOB_SEEKER']`)
- **Trigger Event**: Page Load / Route Access.
- **Business Logic**:
    ```text
    IF token.is_valid() AND role == 'JOB_SEEKER':
       Render Dashboard
    ELSE IF token.is_expired():
       Call /refresh-token
    ELSE:
       Redirect /login?redirect_to=/dashboard
    ```

#### 2. TO PROFILE MODULE (Data Completeness)
**Why**: The "Profile Completion" widget drives user behavior to fill gaps.
- **Data Flow**:
    - `completion_percentage` (0-100)
    - `missing_fields` (`['resume', 'experience']`)
    - `avatar_url` (Visual Identity)
- **Trigger Event**:
    - Component Mount (Fetch)
    - User updates profile (Invalidate Cache)
- **Impact**:
    - If `score < 100`: Show "Gamified Progress Bar".
    - If `score < 40`: Block access to "One-Click Apply".

#### 3. TO APPLICATIONS MODULE (ATS)
**Why**: This is the primary value loop. Candidates log in to check "Did I get the job?".
- **Data Flow**:
    - `active_applications_count`
    - `latest_status_change` (e.g., "Screening" → "Offer")
    - `interview_schedules` (Upcoming dates)
- **Trigger Event**:
    - Recruiter updates status in Recruiter Dashboard.
    - User submits new application.
- **Logic**:
    - **Offer Priority**: If `status == 'OFFER'`, override all other widgets to show "Offer Card" at top.

#### 4. TO RECOMMENDATION ENGINE (AI)
**Why**: The "Smart Feed" needs to know what the user *likes* to show relevant jobs.
- **Data Flow**:
    - `search_history` (Last queries)
    - `viewed_jobs` (Clickstream data)
    - `skills_vector` (From Profile)
- **Trigger Event**:
    - Scroll (Infinite Load)
    - Pull-to-Refresh
- **Impact**:
    - Cold Start: If no history, show "Trending Jobs" in user's location.
    - Warm Start: Show "Jobs similar to the one you applied to yesterday".

---

### 14.2. INBOUND Connections (Other Modules → Overview)

#### 1. FROM NOTIFICATION SERVICE
**Why**: Real-time alerts must invade the dashboard to grab attention.
- **Data Received**:
    - `payload`: `{ type: 'MESSAGE', sender: 'Recruiter', body: '...' }`
    - `priority`: `HIGH`
- **Impact**:
    - Triggers "Toast" popup (Top Right).
    - Increments "Unread Badge" on navbar.

#### 2. FROM ANALYTICS SERVICE
**Why**: The "Views on your Profile" widget mocks LinkedIn's dopamine loop.
- **Data Received**:
    - `view_count_7d`: "12 Recruiters viewed you"
    - `search_appearance_count`
- **Impact**:
    - Visual Graph (Sparkline) in "Stats Widget".

---

### 14.3. Critical Path Analysis (Failure Modes)

| Dependency | Criticality | Failure Impact | Fallback Strategy |
| :--- | :--- | :--- | :--- |
| **Auth Service** | **P0 (Blocker)** | User cannot log in. | Redirect to Login. |
| **ATS Service** | **P1 (High)** | Stats are zero. "Empty Room" effect. | Show "Offline" badge on Stats Card. |
| **Recommendation AI** | **P2 (Medium)** | Feed is empty. | Show "Generic Top Jobs" (Static List). |
| **Analytics Service** | **P3 (Low)** | "Who viewed me" is blank. | Hide the widget entirely. |

