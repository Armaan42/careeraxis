# User Flows: Company Profile

> Workflows for Branding

---

## 1. Master Flow: Onboarding & Verification

**Objective**: Establish trust.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Recruiter
    participant UI
    participant DNS_Resolver
    participant DB
    
    Recruiter->>UI: Enter Website "acme.com"
    UI->>Recruiter: Challenge "Add TXT record: career-verif-99"
    
    Recruiter->>DNS_Registar: Add TXT Record
    
    Recruiter->>UI: Click "Verify Now"
    UI->>DNS_Resolver: Query TXT acme.com
    DNS_Resolver-->>UI: Found "career-verif-99"
    
    UI->>DB: Set verified = true
    UI->>Recruiter: Show Success "Verified Badge Unlocked"
```

---

## 2. Secondary Flow: Adding Team Members

**Objective**: Social Proof.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Recruiter
    participant UI
    participant LinkedIn_API
    
    Recruiter->>UI: Paste LinkedIn URL
    UI->>LinkedIn_API: Scrape OGP Tags (Title, Image)
    LinkedIn_API-->>UI: Return Meta
    
    UI->>Recruiter: Preview Card (Jane Doe, CTO)
    Recruiter->>UI: Add Quote "Best place to work!"
    Recruiter->>UI: Save
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Suspicious Domain | `google-support.com` | Flag for Manual Review |
| **TC-02** | Logo Aspect | 1000x200px (Wide) | Cropper UI enforces 1:1 |
