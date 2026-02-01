# User Flows: CMS Management

> Workflows for Editors

---

## 1. Master Flow: Updating Terms of Service

**Objective**: Legal Requirement.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Legal_Counsel
    participant CMS
    participant Auth_Service
    participant DB
    
    Legal_Counsel->>CMS: Edit "Terms of Service"
    Legal_Counsel->>CMS: Set "Major Version" (Requires Re-Consent)
    Legal_Counsel->>CMS: Publish
    
    CMS->>DB: Save New Version (v2.0)
    CMS->>Auth_Service: Invalidate All Sessions (Soft)
    
    Note over Auth_Service: Next Login -> Prompt "Accept v2.0"
```

---

## 2. Secondary Flow: Creating a Help Article

**Objective**: Answer "How to reset password".

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Writer
    participant Editor
    participant Algolia
    
    Writer->>Editor: Write content...
    Writer->>Editor: Add Tags "Password", "Login"
    Writer->>Editor: Publish
    
    Editor->>Algolia: Index Content
    Algolia-->>Editor: Synced
    
    Writer->>Editor: "Available in Search"
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Broken Link | Internal link to 404 | Warning on Save |
| **TC-02** | Rich Text | Paste from Word | Strip formatting |
