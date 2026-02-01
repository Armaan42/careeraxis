# User Flows: Job Posting

> Workflows for Creation

---

## 1. Master Flow: Posting a Job (Happy Path)

**Objective**: Create standard role.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Recruiter
    participant Wizard
    participant AI_Service
    participant DB
    
    Recruiter->>Wizard: Enter Title "React Dev"
    Recruiter->>Wizard: Click "Generate Description"
    
    Wizard->>AI_Service: POST /generate {title: 'React Dev'}
    AI_Service-->>Wizard: Return "We are looking for..."
    
    Recruiter->>Wizard: Edit Salary "$120k"
    Recruiter->>Wizard: Add Question "Years of Exp?"
    Recruiter->>Wizard: Click Publish
    
    Wizard->>DB: INSERT INTO jobs (status='OPEN')
    DB-->>Wizard: Success
    Wizard->>Recruiter: "Job is Live! Share link."
```

---

## 2. Secondary Flow: Saving Draft

**Objective**: Finish later.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Recruiter
    participant Wizard
    participant Redis
    
    Recruiter->>Wizard: Enter Title
    Recruiter->>Wizard: Click "Exit"
    
    Wizard->>Recruiter: Prompt "Save Draft?"
    Recruiter->>Wizard: Yes
    
    Wizard->>Redis: SET job_draft_user_1 {...}
    Wizard->>Recruiter: Redirect to Dashboard
```

---

## 3. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Missing Salary | Leave blank | Error "Required" |
| **TC-02** | Profanity | Description contains swear | Block Publish |
