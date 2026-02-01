# User Flows: Visibility Settings

> Workflows for Privacy & Stealth

---

## 1. Master Flow: Blocking Current Employer

**Objective**: Ensure "Acme Corp" (current boss) cannot find user.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant UI
    participant SearchSvc
    participant BlockList_DB
    
    User->>UI: Type "Acme" in Block Input
    UI->>SearchSvc: GET /companies?q=Acme
    SearchSvc-->>UI: Return [Acme Corp, Acme Inc]
    
    User->>UI: Select "Acme Corp"
    User->>UI: Click "Block"
    
    UI->>BlockList_DB: POST /block {id: cmp_acme}
    BlockList_DB-->>UI: 200 OK
    
    UI->>SearchSvc: Trigger Re-index (Remove user from Acme results)
    Note over SearchSvc: User ID removed from Acme's search shard
    
    UI->>User: Toast "Acme Corp Blocked"
```

---

## 2. Secondary Flow: Going "Incognito" (Masking)

**Objective**: User wants to see jobs but not be seen.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant UI
    participant Config_DB
    
    User->>UI: Toggle "Incognito Mode" -> ON
    UI->>Config_DB: PATCH /privacy {level: 'PRIVATE'}
    Config_DB-->>UI: Success
    
    UI->>User: Banner "You are now invisible."
    Note right of UI: "Open to Work" badge removed.
```

---

## 3. Tertiary Flow: Requesting Data Export (GDPR)

**Objective**: "Right to Access".

### 3.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant UI
    participant LegalSvc
    participant Email
    
    User->>UI: Click "Download My Data"
    UI->>LegalSvc: Initiate Export Job
    LegalSvc-->>UI: "Processing... check email in 1h"
    
    Note over LegalSvc: Worker gathers JSON + Files
    LegalSvc->>Email: Send Download Link
    Email->>User: "Your data is ready"
```

---

## 4. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Block Duplicate | "Google", "Google" | Error "Already blocked" |
| **TC-02** | Max Blocks | 51st company | Error "Max 50 blocks" |
| **TC-03** | Block Self | User tries to block own company | Warning "This is your employer" |

---

## 5. UI Interaction Map (Click-Flow)

> "Press Button -> Go There" Reference

| Screen Area | UI Element | Interaction | System Action | Destination / State |
| :--- | :--- | :--- | :--- | :--- |
| **Global Toggle** | `Open to Work` Switch | Click | Update Config | `Badge: "Open to Work"` |
| **Exclusion List** | `Block Company` Input | Type + Enter | Add Rule | `List: Add Item` |
| **Exclusion List** | `Remove` (X) | Click | Delete Rule | `List: Remove Item` |
| **Incognito** | `Mask Profile` Toggle | Click | Enable Masking | `State: MASKED` |
| **Data Rights** | `Download Data` Btn | Click | Trigger Job | `Toast: "Email sent"` |
| **Data Rights** | `Delete Account` Link | Click | Open Warning | `Modal: Confirmation` |

