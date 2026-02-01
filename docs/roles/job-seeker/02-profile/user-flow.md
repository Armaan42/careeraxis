# User Flows: Job Seeker Profile

> Journeys for Identity Management

---

## 1. Global Pre-Conditions

**User Persona**: "Candidate" (Authenticated)
**Service Dependencies**: `ProfileSvc`, `ParserSvc`, `TaxonomySvc`
**UI Context**: `/profile`

---

## 2. Master Flow: The "Resume-First" Onboarding

**Objective**: User wants to skip manual data entry by using a PDF.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Browser
    participant API_Gateway
    participant S3_Bucket
    participant Parser_Worker
    participant Database

    User->>Browser: Drag & Drop "CV.pdf"
    Browser->>Browser: Validate MIME (app/pdf)
    Browser->>Browser: Validate Size (<5MB)
    
    Browser->>API_Gateway: POST /profile/upload-resume
    API_Gateway->>S3_Bucket: PutObject(SignedURL)
    S3_Bucket-->>API_Gateway: Return FileURI
    
    API_Gateway->>Parser_Worker: Submit Job (FileURI)
    Browser->>Browser: Show "Analyzing..." Animation
    
    Parser_Worker->>Parser_Worker: Extract Text (OCR)
    Parser_Worker->>Parser_Worker: Entity Recognition (NER)
    Parser_Worker-->>API_Gateway: Return JSON Structure
    
    API_Gateway-->>Browser: Return Pre-filled Data
    
    Browser->>User: Open "Review Data" Modal
    User->>Browser: Correct "Java" -> "JavaScript"
    User->>Browser: Click "Import to Profile"
    
    Browser->>API_Gateway: POST /profile/sync
    API_Gateway->>Database: Upsert Entities
    Database-->>API_Gateway: Success
    API_Gateway-->>Browser: 200 OK
    
    Browser->>User: Show "Profile Updated" Toast
```

### 2.2. Error Paths

**Scenario 1: File Too Large**
1. User drops 20MB file.
2. Browser (Client-side) checks `file.size`.
3. Action: Display Error "File limit is 5MB. Please compress."
4. Prevent Request.

**Scenario 2: Password Protected PDF**
1. Parser Worker attempts to open file.
2. Exception: `PDFPasswordException`.
3. API returns 422 `PASSWORD_PROTECTED`.
4. UI: "This PDF is locked. Please unlock it and upload again."

---

## 3. Secondary Flow: Adding a Verification Badge

**Objective**: User wants to prove they worked at Google.

### 3.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant UI
    participant VerifySvc
    participant AdminQueue

    User->>UI: Click on "Experience: Google"
    User->>UI: Click button "Verify Employment"
    UI->>User: Prompt "Upload W2 or Experience Letter"
    
    User->>UI: Upload "Letter.jpg"
    UI->>VerifySvc: POST /verification/request
    VerifySvc->>AdminQueue: Create Ticket #99
    VerifySvc-->>UI: Status "PENDING_REVIEW"
    
    UI->>User: Show "Clock Icon" on Badge
    
    Note over AdminQueue: 24 Hours Later...
    AdminQueue->>VerifySvc: Admin Approves
    VerifySvc->>Database: Set exp.verified = true
    VerifySvc->>Notification: Send Email
    
    User->>UI: View Profile
    UI->>User: Show "Green Checkmark" Badge
```

---

## 4. Tertiary Flow: Editing Skills (Taxonomy)

**Objective**: User types "React" and selects the correct canonical tag.

### 4.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Autosuggest
    participant API
    
    User->>Autosuggest: Type "Rea"
    Autosuggest->>API: GET /taxonomy/skills?q=Rea
    API-->>Autosuggest: Return ["React", "React Native", "ReasonML"]
    
    Autosuggest->>User: Show Dropdown List
    User->>Autosuggest: Click "React"
    Autosuggest->>User: Add Tag [React]
    
    User->>Autosuggest: Type "AngularJS"
    Autosuggest->>User: Add Tag [AngularJS]
    
    User->>Autosuggest: Click "Save"
    Autosuggest->>API: PUT /profile/skills {ids: [sk_1, sk_2]}
```

---

## 5. Flow Matrix: Interaction Costs

| Action | Clicks | Time | Complexity | Value |
|--------|--------|------|------------|-------|
| **Manual Entry (Exp)** | 12 | 120s | Low | High |
| **Parsing (CV)** | 1 | 15s | High | V. High |
| **Verify Badge** | 3 | 24h | Medium | Medium |
| **Edit Skill** | 2 | 5s | Low | High (Search) |

---

## 6. Test Cases (QA)

| ID | Scenario | Input | Expected Output |
|----|----------|-------|-----------------|
| **TC-01** | Parsing PNG | `image.png` | Reject (MIME Type Error) |
| **TC-02** | Parsing Word | `doc.docx` | Accept & Parse |
| **TC-03** | End Date < Start | 2020 - 2019 | Field Validation Error |
| **TC-04** | Future Start | 2050-01-01 | Accept (Planned Job) |
| **TC-05** | Empty Desc | "" | Accept (Optional) |
| **TC-06** | Description > 5k | 6000 chars | Truncate or Error |

---

## 7. UI Interaction Map (Click-Flow)

> "Press Button -> Go There" Reference

| Screen Area | UI Element | Interaction | System Action | Destination / State |
| :--- | :--- | :--- | :--- | :--- |
| **Header** | `Edit Avatar` Icon | Click | Open Picker | `Modal: Image Crop` |
| **Resume Card** | `Upload` Area | Drag & Drop | Trigger Parser | `State: Parsing` |
| **Experience** | `Edit` (Pencil) | Click | Load Form | `Modal: Edit Job` |
| **Experience** | `Verify` Button | Click | Request Admin | `Badge: Clock (Pending)` |
| **Skills** | `Tag Input` | Type | Call Taxonomy | `Dropdown: Suggestions` |
| **Education** | `Add New` Btn | Click | Open Form | `Modal: Add Education` |
| **Projects** | `Delete` (Trash) | Click | Optimistic Del | `Toast: Deleted` |
| **Fab (Mobile)**| `Save` Button | Tap | Commit Changes| `Toast: Saved` |

