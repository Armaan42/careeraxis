# User Flows: Notifications

> Workflows for Alerts

---

## 1. Master Flow: Receiving a Push Notification

**Objective**: Re-engage user.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant MobileOS
    participant App
    participant API
    
    API->>MobileOS: Send Push Payload (FCM)
    MobileOS->>User: Display Banner "New Interview Request"
    
    User->>MobileOS: Tap Notification
    MobileOS->>App: Launch App (Deep Link)
    App->>App: Parse /messages/thread-123
    App->>User: Open Chat Screen
    
    App->>API: POST /analytics/open_push
```

---

## 2. Secondary Flow: Unsubscribing

**Objective**: Reduce noise.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant EmailClient
    participant UnsubService
    participant DB
    
    User->>EmailClient: Click "Unsubscribe" in Footer
    EmailClient->>UnsubService: GET /marketing/unsubscribe?user=123
    UnsubService->>DB: Update Preferences (marketing_email = false)
    UnsubService-->>User: Show "You have been unsubscribed" Page
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Empty Payload | Push with no body | Suppress notification |
| **TC-02** | Deep Link | `/404` | Redirect to Home |

---

## 4. UI Interaction Map (Click-Flow)

> "Press Button -> Go There" Reference

| Screen Area | UI Element | Interaction | System Action | Destination / State |
| :--- | :--- | :--- | :--- | :--- |
| **Navbar** | `Bell` Icon | Click | Open Dropdown | `Dropdown: Notification List` |
| **Dropdown** | `Mark All Read` | Click | Clear Badges | `Badge: Count = 0` |
| **Dropdown** | `List Item` | Click | Navigate | `Page: Target URL` |
| **Settings** | `Email Toggle` | Click | Update Prefs | `Toast: Saved` |
| **Email** | `Unsubscribe` Link | Click | Open Browser | `Web: Confirm Unsub` |

