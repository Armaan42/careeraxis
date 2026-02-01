# User Flows: Job Search

> Workflows for Discovery & Evaluation

---

## 1. Master Flow: The "Power Search"

**Objective**: Experienced user filters down to a specific niche.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant SearchAPI
    participant ElasticSearch

    User->>Frontend: Type "Python"
    Frontend->>Frontend: Debounce (300ms)
    Frontend->>SearchAPI: GET /suggest?q=Python
    SearchAPI-->>Frontend: Return ["Python Developer", "Python QA"]
    
    User->>Frontend: Select "Python Developer"
    User->>Frontend: Click "Remote Only" Filter
    User->>Frontend: Slide Salary to "$150k+"
    
    Frontend->>SearchAPI: GET /search?q=Python+Dev&remote=true&sal_min=150000
    SearchAPI->>ElasticSearch: DSL Query
    ElasticSearch-->>SearchAPI: Hits + Aggregations
    SearchAPI-->>Frontend: JSON Response
    
    Frontend->>User: Render 12 Job Cards
    User->>Frontend: Click Job #1
    Frontend->>User: Show Detail Pane (Split View)
```

---

## 2. Secondary Flow: Creating a Job Alert

**Objective**: Save a search configuration to receive emails.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant UI
    participant AlertSvc
    participant DB

    User->>UI: Configure Filters (Location: NY, Title: PM)
    User->>UI: Click "Turn on Email Alerts"
    
    UI->>AlertSvc: POST /alerts
    Note right of UI: Payload: { query: 'PM', filters: {loc: 'NY'} }
    
    AlertSvc->>DB: Save Alert Rule
    DB-->>AlertSvc: ID: alert_99
    AlertSvc-->>UI: Success
    
    UI->>User: Show Toast "You will be emailed daily."
```

---

## 3. Tertiary Flow: Geo-Location Search

**Objective**: "Jobs near me".

### 3.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant UI
    participant Browser
    participant API

    User->>UI: Click "Use my Location"
    UI->>Browser: navigator.geolocation.getCurrentPosition()
    Browser-->>User: Permission Prompt "Allow?"
    User->>Browser: Allow
    Browser-->>UI: Lat: 37.77, Lon: -122.41
    
    UI->>API: GET /search?lat=37.77&lon=-122.41&radius=10mi
    API-->>UI: Return Local Jobs
```

---

## 4. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Empty Search | "" + Enter | Show "All Jobs" (Browse Mode) |
| **TC-02** | XSS Injection | `<script>alert(1)</script>` | Sanitize & Search Literal |
| **TC-03** | Max Filters | Select all 20 filters | Query String handles length |

---

## 5. UI Interaction Map (Click-Flow)

> "Press Button -> Go There" Reference

| Screen Area | UI Element | Interaction | System Action | Destination / State |
| :--- | :--- | :--- | :--- | :--- |
| **Omnibar** | `Search` Input | Type + Enter | Trigger Search | `URL: ?q=query` |
| **Filters** | `Remote` Checkbox | Click | Refine Query | `List: Update` |
| **Filters** | `Salary` Slider | Drag | Refine Query | `List: Update` |
| **Job Card** | `Title` Link | Click | Open Detail | `Page: /jobs/{id}` |
| **Job Card** | `Save` Icon | Click | Optimistic UI | `Icon: Filled` |
| **Detail Pane** | `Instant Apply` | Click | Check Profile | `Modal: Apply` |
| **No Results** | `Clear All` Btn | Click | Reset Filters | `State: Default` |

