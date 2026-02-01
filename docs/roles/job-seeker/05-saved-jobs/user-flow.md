# User Flows: Saved Jobs

> Workflows for Curation

---

## 1. Master Flow: Saving and Reviewing

**Objective**: Save now, Apply later.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Feed
    participant Saved_DB
    
    User->>Feed: Click "Bookmark" on Job A
    Feed->>Feed: Optimistic UI (Fill Icon)
    Feed->>Saved_DB: POST /saved/add {id: job_A}
    Saved_DB-->>Feed: 200 OK
    
    Note right of User: 2 Days Later...
    User->>Feed: Go to "My Saved Jobs"
    Feed->>Saved_DB: GET /saved
    Saved_DB-->>Feed: Return [Job A]
    
    User->>Feed: Click Job A
    Feed->>User: Redirect to Application Wizard
```

---

## 2. Secondary Flow: Adding a Note

**Objective**: Remember context.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Drawer
    participant API
    
    User->>Drawer: Click "Add Note"
    User->>Drawer: Type "Referral code: XY99"
    User->>Drawer: Click Save
    Drawer->>API: PATCH /saved/{id} {note: "..."}
    API-->>Drawer: Success
    Drawer->>User: Show "Note Saved"
```

---

## 3. Tertiary Flow: Bulk Delete

**Objective**: Cleanup.

### 3.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant List
    participant API
    
    User->>List: Select 5 Jobs (Checkbox)
    User->>List: Click "Remove Selected"
    List->>API: POST /saved/bulk-delete
    API-->>List: Success
| **TC-03** | Auto-Expire | JobStatus = CLOSED | UI: "Expired" Badge |

---

## 4. UI Interaction Map (Click-Flow)

> "Press Button -> Go There" Reference

| Screen Area | UI Element | Interaction | System Action | Destination / State |
| :--- | :--- | :--- | :--- | :--- |
| **Grid List** | `Apply Now` Btn | Click | Check Status | `Modal: Application` |
| **Grid List** | `Remove` Icon | Click | Trigger Delete | `List: Remove Row` |
| **Grid List** | `Add Note` Link | Click | Open Drawer | `Drawer: Note Edit` |
| **Notes Drawer**| `Save Note` Btn | Click | Commit Text | `Toast: "Note Saved"` |
| **Sort Bar** | `Sort By Date` | Click | Re-order List | `List: Sort ASC/DESC` |
| **Empty State** | `Find Jobs` Btn | Click | Redirect | `Page: /jobs/search` |

```
