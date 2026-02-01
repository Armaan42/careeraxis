# User Flows: Messages

> Workflows for Connection

---

## 1. Master Flow: Responding to an Invite

**Objective**: Scheduler an interview.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Inbox
    participant Socket
    participant Recruiter
    
    Recruiter->>Socket: Emit "new_message"
    Socket->>Inbox: Receive Payload
    Inbox->>User: Badge Increments (1)
    
    User->>Inbox: Click Thread
    Inbox->>User: Load history
    
    User->>Inbox: Type "Tuesday works."
    User->>Inbox: Click Send
    
    Inbox->>Socket: Emit "send_message"
    Socket->>Recruiter: Forward Message
    Socket-->>Inbox: Ack (Sent)
    Inbox->>User: Show Checkmark
```

---

## 2. Secondary Flow: Blocking a User

**Objective**: Stop harassment.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant ChatSettings
    participant API
    
    User->>ChatSettings: Click "Report & Block"
    User->>ChatSettings: Select "Harassment"
    
    ChatSettings->>API: POST /moderation/report
    API-->>ChatSettings: Success
    
    ChatSettings->>User: Thread becomes Read-Only
    ChatSettings->>User: Message "User blocked"
```

---

## 3. Tertiary Flow: Attachment Upload

**Objective**: Send Portfolio.

### 3.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant UI
    participant S3
    participant Socket
    
    User->>UI: Select "Portfolio.pdf"
    UI->>S3: Upload
    S3-->>UI: URL
    
    UI->>Socket: Send Message {attachment: URL}
```

---

## 4. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Max Length | 5000 chars | Warning "Too long" |
| **TC-02** | XSS | `<script>` | Escaped text |

---

## 5. UI Interaction Map (Click-Flow)

> "Press Button -> Go There" Reference

| Screen Area | UI Element | Interaction | System Action | Destination / State |
| :--- | :--- | :--- | :--- | :--- |
| **Inbox** | `Conversation` Row | Click | Load Thread | `View: Chat Window` |
| **Chat** | `Send` Button | Click | Emit Socket | `List: Append Msg` |
| **Chat** | `Attachment` Icon | Click | Open Picker | `File: Upload` |
| **Header** | `Three Dots` Menu | Click | Show Options | `Dropdown: Block/Report` |
| **Empty State**| `Go to Search` Btn | Click | Redirect | `Page: /jobs` |

