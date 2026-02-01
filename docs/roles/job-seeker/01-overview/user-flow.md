# User Flows: Job Seeker Overview

> Comprehensive Interaction Scenarios & Edge Cases

---

## 1. Global Pre-Conditions & Context

**User Persona**: "Active Job Seeker"
**Device**: Mobile (iOS Safari) or Desktop (Chrome)
**Network**: 4G LTE (Latency ~100ms)
**Auth State**: Valid JWT in HttpOnly Cookie

**State Machine Definition**:
The Dashboard View can be in one of 5 major states:
1.  `INITIAL_LOAD` (Skeleton UI)
2.  `PARTIAL_DATA` (Some widgets loaded, others fetching)
3.  `READY` (Interactive)
4.  `STALE` (Background tab for > 1 hour)
5.  `ERROR_CRITICAL` (API Gateway 500)

---

## 2. Master Flow: The "Daily Check-in" Sequence

**Objective**: The user wants to see if they have any updates (Interview invites or messages) within 5 seconds of login.

### 2.1. Sequence Diagram (Happy Path)

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Browser
    participant CDN
    participant API_Gateway
    participant AuthService
    participant DashboardSvc
    participant ATS_Svc
    participant Chat_Svc
    
    User->>Browser: Navigate to /dashboard
    Browser->>CDN: GET /assets/main.js
    CDN-->>Browser: Return Bundle (Cached 304)
    Browser->>AuthService: Check Session
    AuthService-->>Browser: Valid Token
    
    rect rgb(240, 240, 240)
        note right of Browser: Parallel Data Fetching
        Browser->>API_Gateway: GET /dashboard/layout
        Browser->>API_Gateway: GET /ats/stats
        Browser->>API_Gateway: GET /chat/unread
    end
    
    API_Gateway->>DashboardSvc: Resolve Layout
    DashboardSvc-->>API_Gateway: Return Config
    
    API_Gateway->>ATS_Svc: Aggregate Applications
    ATS_Svc-->>API_Gateway: Return {active: 5, offers: 1}
    
    API_Gateway->>Chat_Svc: Count Unread
    Chat_Svc-->>API_Gateway: Return {count: 2}
    
    API_Gateway-->>Browser: 200 OK (Aggregated or Streamed)
    
    Browser->>Browser: Hydrate React Components
    Browser->>User: Render "Gold Offer Card" (Priority 1)
    
    User->>Browser: Click "View Offer"
    Browser->>User: Navigate to /applications/offer/123
```

### 2.2. Step-by-Step Logic Analysis

**Step 1: Navigation**
- **Trigger**: User opens bookmark or types URL.
- **System**: Checks restricted route guard.
- **Latency Budget**: < 50ms (Client-side routing).

**Step 2: Skeleton Render**
- **Visual**: Gray pulsing blocks for "Stats", "Feed", "Calendar".
- **Purpose**: Reduce perceived wait time (LCP optimization).
- **Accessibility**: `aria-busy="true"`.

**Step 3: Data Aggregation**
- **Logic**: Use `Promise.allSettled()` to fetch widgets.
- **Resilience**: If `Chat_Svc` fails, the Dashboard *must* still load the `ATS` stats. We do not block the page for one failed microservice.

**Step 4: Priority Sorting**
- **Algorithm**:
    - Offer Received (+1000 pts)
    - Interview Request (+500 pts)
    - Message from Recruiter (+200 pts)
    - Message from Bot (+50 pts)
- **Outcome**: The "Gold Offer Card" is placed at position (0,0) in the grid.

---

## 3. Secondary Flow: The "New User" Onboarding

**Objective**: A user with 0 applications needs to be guided to their first action (Resume Upload).

### 3.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor NewUser
    participant UI
    participant OnboardingEngine
    
    NewUser->>UI: First Login
    UI->>OnboardingEngine: GET /user/status
    OnboardingEngine-->>UI: {apps: 0, profile: 15, is_new: true}
    
    UI->>UI: Activate "Zero State" Mode
    UI->>NewUser: Show "Welcome Modal"
    NewUser->>UI: Click "Get Started"
    
    UI->>UI: Highlight "Resume Builder" Widget
    Note over UI: Pulse Animation (CSS Keyframes)
    
    NewUser->>UI: Click "Upload Resume"
    UI->>NewUser: Open File Picker
    
    NewUser->>UI: Select "resume.pdf"
    UI->>UI: Show "Parsing..." Progress Bar
```

### 3.2. User Psychology & Copy Strategy
- **Headline**: "Let's get you hired, [Name]."
- **Subtext**: "Step 1: Upload your resume to unlock job matches."
- **Visual**: Use illustration of a "Rocket Ship" or "Open Door". Avoid "Empty Box" icons which imply failure.

---

## 4. Tertiary Flow: Handling Network Failure (Offline Mode)

**Objective**: User loses signal in the subway but tries to check the dashboard.

### 4.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant PWA_Worker
    participant Cache_Storage
    participant UI
    
    User->>UI: Open App (No Signal)
    UI->>PWA_Worker: Fetch /api/dashboard
    PWA_Worker->>PWA_Worker: Detect Offline
    
    PWA_Worker->>Cache_Storage: Query Last Successful Response
    alt Cache Exists
        Cache_Storage-->>PWA_Worker: Return JSON (Age: 2 hrs)
        PWA_Worker-->>UI: Return Data + Header "X-From-Cache"
        UI->>User: Render Dashboard (Gray Scale)
        UI->>User: Show Toast "You are offline. Showing cached data."
    else Cache Empty
        PWA_Worker-->>UI: Error "No Connection"
        UI->>User: Show "Dinosaur" Game / Retry Button
    end
```

### 4.2. State Preservation
- **Input Fields**: If user was typing a search when offline, store input in `sessionStorage` to restore it when back online.
- **Optimistic UI**: If user clicks "Save Job" while offline, update the UI icon immediately, queue the POST request in `Redux-Offline`/`TanStack Query`, and sync when online.

---

## 5. Edge Case: The "Banned User" Login

**Objective**: A user who was banned for spam tries to access the dashboard.

### 5.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Spammer
    participant UI
    participant Middleware
    participant Ban_DB
    
    Spammer->>UI: Login
    UI->>Middleware: Intercept Route Change
    Middleware->>Ban_DB: Check Status
    Ban_DB-->>Middleware: Status = BANNED_PERMANENT
    
    Middleware->>UI: Redirect to /security/appeal
    UI->>Spammer: Show "Account Suspended" Page
    Note over UI: Dashboard is inaccessible
```

### 5.2. Safety Protocols
- **Token Revocation**: The JWT must be blacklisted immediately so they cannot use API tools to bypass the UI.
- **Silence**: Do not show *why* (e.g., "Reported by User X") to to prevent retaliation. Just generic "Violation of Terms".

---

## 6. Flow Matrix: Interaction Costs

| Action Flow | Clicks (Min) | Time (Avg) | Technical Complexity | Business Value |
|-------------|--------------|------------|----------------------|----------------|
| **Daily Check-in** | 1 | 3s | Medium (Aggregator) | High (Retention) |
| **View Offer** | 2 | 5s | High (Security) | Critical (Revenue) |
| **Upload Resume** | 4 | 45s | Very High (Parsing) | High (Activation) |
| **Dismiss Card** | 1 | 0.5s | Low (Client) | Low (Preferences) |
| **Pull to Refresh** | 1 (Gesture)| 1s | Medium (API Load) | Low |

---

## 7. Error State Flowcharts

### 7.1. API 500 Error Flow
1. **Event**: `GET /api/dashboard` fails with 500.
2. **Retry Logic**:
   - Attempt 1: Immediate.
   - Attempt 2: Wait 1s (Exponential Backoff).
   - Attempt 3: Wait 3s.
3. **Failure**:
   - Log error to Sentry/DataDog (`error_id`).
   - UI: Replace "Feed" with `<ErrorStateCard />`.
   - Text: "Our servers are hiccuping. We've notified the engineers."
   - Action: "Try Again" button.

### 7.2. Session Expiry Flow
1. **Event**: User clicks "Apply", API returns 401.
2. **Handler**: `AxiosInterceptor` catches 401.
3. **Recovery**:
   - Call `POST /auth/refresh-token`.
   - If success: Re-try original request.
   - If fail: Redirect to `/login?redirect_to=/dashboard`.

---

## 8. Latency Budget Analysis

We allocate strict time budgets for each specific flow to ensure "Snappiness".

| Flow Segment | Budget (Max) | Optimization Strategy |
|--------------|--------------|-----------------------|
| **Route Change** | 100ms | Code Splitting (Lazy Load). |
| **API Response** | 300ms | Redis Caching (User Dashboard). |
| **Asset Load** | 500ms | WebP Images, CDN Edge Cache. |
| **Interactive** | 800ms | Concurrent React Rendering. |

---

## 9. Accessibility Experience (AX) Flow

**Keyboard User Journey**:
1. User presses `Tab`.
2. Focus lands on "Skip to Main Content".
3. User presses `Enter`.
4. Focus jumps past Sidebar to "Application Stats Card".
5. User presses `Tab`. Focus lands on "View Offer" button.
6. User presses `Space`. Offer loads.

**Screen Reader (NVDA) Output**:
- "Heading Level 1: Dashboard"
- "Region: Application Statistics. 5 Active Applications. 1 Offer."
- "Button: View Offer from Acme Corp."

---

## 10. UI Interaction Map (Click-Flow)

> "Press Button -> Go There" Reference

| Screen Area | UI Element | Interaction | System Action | Destination / State |
| :--- | :--- | :--- | :--- | :--- |
| **Global Header** | `Logo` | Click | Reset View | `/dashboard` (Home) |
| **Global Header** | `Messages` Icon | Click | Fetch Unread | `/messages` |
| **Global Header** | `Profile` Avatar | Hover | Dropdown Open | `Overlay: Menu` |
| **Hero Section** | `Complete Profile` Btn | Click | Check Auth | `/profile/onboarding` |
| **Search Widget** | `Find Jobs` Btn | Click | Submit Query | `/jobs/search?q=...` |
| **App Tracker** | `View All` Link | Click | Load List | `/applications` |
| **App Tracker** | `Application Card` | Click | Load Details | `/applications/{id}` |
| **Recommended** | `Save` (Heart Icon) | Click | Optimistic UI | `State: Saved` |
| **Recommended** | `Not Interested` (X) | Click | Remove Item | `State: Hidden` |
| **Footer** | `Help Center` Link | Click | New Tab | `/help` |

