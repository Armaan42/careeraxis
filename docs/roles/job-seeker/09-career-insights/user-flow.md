# User Flows: Career Insights

> Workflows for Data Consumption

---

## 1. Master Flow: Salary Benchmarking

**Objective**: User checks if they are underpaid.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Calculator
    participant DataScience_API
    
    User->>Calculator: Select "Product Manager"
    User->>Calculator: Select "New York"
    User->>Calculator: Click "Calculate"
    
    Calculator->>DataScience_API: GET /salary/benchmark
    DataScience_API-->>Calculator: Return Distribution
    
    Calculator->>User: Render Bell Curve
    User->>Calculator: Input "My Salary: $90k"
    Calculator->>User: Show Marker at 15th Percentile
    Calculator->>User: Suggest "You are underpaid."
```

---

## 2. Secondary Flow: Profile Analytics

**Objective**: Diagnostics.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Dashboard
    participant Analytics_DB
    
    User->>Dashboard: View "Weekly Stats"
    Dashboard->>Analytics_DB: Aggregate Views (Last 7 Days)
    Analytics_DB-->>Dashboard: [Mon: 5, Tue: 12...]
    
    Dashboard->>User: Render Line Chart
    User->>Dashboard: Hover on Tue
    Dashboard->>User: Tooltip "12 Views"
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Low Data | Role "Cobol" in "Alaska" | Show "Insufficient Data" Warning |
| **TC-02** | Currency | Switch to EUR | Auto-convert FX rate |

---

## 4. UI Interaction Map (Click-Flow)

> "Press Button -> Go There" Reference

| Screen Area | UI Element | Interaction | System Action | Destination / State |
| :--- | :--- | :--- | :--- | :--- |
| **Salary Calc** | `Calculate` Btn | Click | Fetch Distribution | `Chart: Bell Curve` |
| **Salary Calc** | `Add My Salary` | Type + Enter | Add Data Point | `Chart: New Marker` |
| **Funnel Chart**| `Bar Segment` | Hover | Show Tooltip | `Overlay: Detail` |
| **Empty State** | `Improve Profile` | Click | Redirect | `Page: /profile/edit` |
| **Premium Lck** | `Unlock` Button | Click | Open Payment | `Modal: Checkout` |

