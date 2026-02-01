# Job Seeker Profile Module

> The Canonical Identity Record

---

## 1. Executive Summary

The **Profile Module** is the single source of truth for a candidate's professional identity. It is not just a form; it is a **parser**, a **standardizer**, and a **marketing page**.

**Core Philosophy**: "Resume First, Profile Second". Users should not manually type data. They upload a PDF, we parse it, and they verify the output.
**Differentiation**: Unlike competitors who have "Static text fields", our profile entities are **Structured Data Objects** (e.g., "Skill: React" is ID `sk_8821`, linked to "JavaScript").

---

## 2. Strategic Objectives

### 2.1. Completion Velocity
- **Metric**: Time from "Sign Up" to "Profile 80% Complete".
- **Target**: < 60 seconds (via Parser).
- **Anti-Pattern**: Requiring manual entry of "High School Education" stops 40% of users.

### 2.2. Standardization (Taxonomy)
- **Goal**: Map messy user input ("React.js", "ReactJS", "R3act") to a single ID.
- **Why**: Search algorithms cannot match candidates if data remains raw string literals.

### 2.3. Verification (Trust)
- **Goal**: Add "Verified" badges to credentials (e.g., "Ex-Google").
- **Implementation**: Work Email Verification (`@google.com`) or Document Upload.

---

## 3. Component Architecture

### 3.1. Zone A: The Header (Identity)
**Component**: `ProfileHeader`
- **Avatar**: 120x120px circular crop.
- **Name**: Main H1.
- **Headline**: "Senior Product Designer at Airbnb" (Editable).
- **Badges**: [Verified], [Open to Work].

### 3.2. Zone B: The Resume Manager
**Component**: `ResumeUploader`
- **State**: `Idle` | `Uploading` | `Parsing` | `Review`.
- **Logic**: Drag-and-drop triggers `POST /parser`.
- **Output**: Pre-fills Zone C, D, E.

### 3.3. Zone C: Experience Timeline
**Component**: `ExperienceList`
- **Visual**: Vertical timeline (Left border).
- **Sort**: Reverse Chronological (Start Date DESC).
- **Gaps**: System highlights employment gaps > 6 months.

---

## 4. Data Dictionary (Schema Definition)

This is the strict definition of the Profile Object stored in MongoDB/Postgres.

### 4.1. Entity: `Experience`
*A block of employment history.*

| Field | Type | Required | Validation | Description |
|-------|------|----------|------------|-------------|
| `id` | UUID | YES | PK | Unique ID. |
| `company_name` | String | YES | `min:2` | Display name. |
| `company_id` | UUID | NO | DB Link | Linked structured company. |
| `title` | String | YES | `min:3` | Job title. |
| `role_id` | UUID | NO | Taxonomy | Normalized Role ID. |
| `location_city`| String | NO | Geo | e.g. "San Francisco". |
| `location_type`| Enum | YES | `REMOTE/HYBRID`| Working model. |
| `start_date` | Date | YES | `ISO8601` | YYYY-MM-DD. |
| `end_date` | Date | NO | `>= start` | Null if current. |
| `is_current` | Bool | YES | Default `false`| "I currently work here". |
| `description` | Text | NO | `max:5000` | Rich text description. |
| `skills_used` | Array | NO | `[SkillID]` | Tags associated with role. |

### 4.2. Entity: `Education`
*Academic credentials.*

| Field | Type | Required | Validation | Description |
|-------|------|----------|------------|-------------|
| `school_name` | String | YES | `min:2` | University name. |
| `degree_type` | Enum | YES | `BS/BA/MS...`| Degree level. |
| `field_of_study`| String | YES | `CS/Arts...` | Major. |
| `start_year` | Int | YES | `1950-Now` | Matriculation. |
| `end_year` | Int | NO | `>= start` | Graduation (expected). |
| `gpa` | Float | NO | `0.0-4.0` | Grade Point Average. |
| `gpa_scale` | Int | NO | `4/5/10` | The scale base. |

### 4.3. Entity: `Skill`
*Competencies.*

| Field | Type | Required | Validation | Description |
|-------|------|----------|------------|-------------|
| `skill_id` | UUID | YES | PK | Taxonomy ID. |
| `name` | String | YES | Read-Only | "Python". |
| `level` | Enum | YES | `1-5` | Beginner to Expert. |
| `years` | Int | NO | `>= 0` | Years of experience. |
| `verified` | Bool | NO | Default `false`| Passed skill assessment. |

---

## 5. API Specification

### 5.1. POST /api/profile/parse-resume
Consumes a binary file and returns structured JSON.

**Request**:
- Content-Type: `multipart/form-data`
- Body: `file` (PDF/DOCX, Max 10MB)

**Response (200 OK)**:
```json
{
  "confidence_score": 0.92,
  "data": {
    "basics": {
      "name": "Jane Doe",
      "email": "jane@gmail.com",
      "phone": "+15550001111"
    },
    "experience": [
      {
        "company": "Google",
        "title": "SWE II",
        "start": "2020-01-01"
      }
    ]
  }
}
```

### 5.2. PATCH /api/profile/experience/{id}
Updates a specific job block.

**Request Body**:
```json
{
  "description": "Led the backend migration to Go.",
  "skills_used": ["sk_go_12", "sk_k8s_99"]
}
```

---

## 6. Frontend State (Redux Slice)

```typescript
type ProfileState = {
  status: 'idle' | 'loading' | 'saving' | 'error';
  completionScore: number;
  sections: {
    personal: PersonalDetails;
    experience: ExperienceBlock[];
    education: EducationBlock[];
    skills: SkillTag[];
  };
  ui: {
    isResumeModalOpen: boolean;
    wizardStep: number;
    activeEditId: string | null;
  };
}
```

---

## 7. Accessibility (A11y)

### 7.1. Forms
- All inputs must have `<label for="id">`.
- Required fields must have `aria-required="true"`.
- Error messages must use `aria-describedby="error-id"`.

### 7.2. Focus Management
- When clicking "Edit" (Pencil Icon), the Modal opens and focus traps inside the modal.
- `initialFocus` should be the first input (e.g., "Job Title").

---

## 8. Telemetry Events

| Event Name | Trigger | Properties |
|------------|---------|------------|
| `upload_resume_start` | File Drop | `file_size`, `file_type`. |
| `upload_resume_success`| Parse Complete | `duration_ms`, `confidence`. |
| `edit_section_save` | Save Click | `section_name` (exp/edu), `fields_changed`. |
| `delete_entry` | Delete Click | `section_name`, `entry_duration` (job length). |

---

## 9. Error Handling

### 9.1. Parser Failures
- If the PDF is image-based ( scanned), the parser returns `error: "OCR_REQUIRED"`.
- **UI**: Show "We couldn't read your resume. Please type manually or try a text-based PDF."

### 9.2. Save Conflicts
- Optimistic UI updates the list immediately.
- If API fails (500), the UI reverts and shows a Toast: "Failed to save changes."

---

## 10. Security (PII)

- **Resume Storage**: Files are stored in S3 (Private Bucket) with `Server-Side Encryption`.
- **Data Scrubbing**: Before sending profile to "Public Search", we hide Email/Phone if the user set visibility to `Private`.

---

## 11. Testing Strategy

### 11.1. Unit (Jest)
- Verify `startDate < endDate` validation logic.
- Verify `gpa` accepts only numbers between 0.0 and 4.0.

### 11.2. E2E (Cypress)
- Start with empty profile.
- Upload `sample_resume.pdf`.
- Assert fields are pre-filled.
- Change "Job Title" and Save.
- Reload page -> Assert "Job Title" persists.

---

## 12. Cross-Module Dependency Matrix

> System Backbone Analysis

### 12.1. OUTBOUND Connections (Profile → Other Modules)

#### 1. TO SEARCH MODULE (Indexing)
**Why**: Candidate data must be searchable by Recruiters immediately.
- **Data Flow**: `profile_id`, `skills_vector`, `location`.
- **Trigger**: `save_profile_success`.
- **Logic**: Upsert to Elasticsearch Index `candidates_v1`.

#### 2. TO ADMIN MODULE (Verification)
**Why**: Credentials require manual vetting.
- **Data Flow**: `document_url`, `claim_id`.
- **Trigger**: User uploads W2/Certificate.
- **SLA**: Admin must review within 24h.

#### 3. TO RECOMMENDATION ENGINE
**Why**: "Jobs you might like" logic.
- **Data Flow**: `job_titles`, `skills_list`.
- **Trigger**: Profile update.

### 12.2. INBOUND Connections (Other Modules → Profile)

#### 1. FROM APPLICATION MODULE
**Why**: "Easy Apply" reads from Profile.
- **Data Flow**: Get `resume_url`, `contact_info`.

#### 2. FROM ANALYTICS SERVICE
**Why**: "Profile Completeness" score calculation.
- **Impact**: Gamified progress bar logic (80% complete).

### 12.3. Critical Path Analysis

| Dependency | Criticality | Failure Impact | Fallback Strategy |
| :--- | :--- | :--- | :--- |
| **Parser Svc** | **P1 (High)** | Resume Upload fails. | "Please type manually". |
| **Taxonomy API** | **P2 (Med)** | Autosuggest breaks. | Allow free text input. |
| **S3 (Storage)** | **P0 (Blocker)** | Avatar/Resume fail. | Disable upload buttons. |

