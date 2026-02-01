# User Flows: Hiring Overview

> Workflows for Day-to-Day Operations

---

## 1. Master Flow: The Morning Routine

**Objective**: Clear the inbox and prep for interviews.

### 1.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Recruiter
    participant Dashboard
    participant Calendar_API
    participant ATS_API
    
    Recruiter->>Dashboard: Log In
    Dashboard->>ATS_API: GET /stats
    Dashboard->>Calendar_API: GET /today
    
    Dashboard->>Recruiter: Show "3 Interviews Today"
    
    Recruiter->>Dashboard: Click "View 9:00 AM Candidate"
    Dashboard->>ATS_API: GET /candidates/101/kit
    ATS_API-->>Dashboard: Return Resume + Scorecard
    
    Dashboard->>Recruiter: Open "Interview Mode"
```

---

## 2. Secondary Flow: Quick Review (Triage)

**Objective**: Process new applicants rapidly.

### 2.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Recruiter
    participant Widget
    participant Modal
    participant API
    
    Recruiter->>Widget: Click "15 New Applicants"
    Widget->>Modal: Open Quick Review Overlay
    
    loop For Each Candidate
        Modal->>Recruiter: Show Resume Snippet
        alt Good Fit
            Recruiter->>Modal: Press 'A' (Advance)
            Modal->>API: POST /application/move {stage: 'Screen'}
        else No Fit
            Recruiter->>Modal: Press 'R' (Reject)
            Modal->>API: POST /application/reject
        end
    end
```

---

## 3. Tertiary Flow: Analyzing Pipeline Health

**Objective**: Find bottlenecks.

### 3.1. Sequence Diagram

```mermaid
sequenceDiagram
    actor Recruiter
    participant Analytics
    
    Recruiter->>Analytics: Filter "Engineering Roles"
    Analytics->>Analytics: Calculate Pass Rates
    Analytics->>Recruiter: Show "Screen -> Interview = 10% (Low)"
    
    Recruiter->>Analytics: Click "Drill Down"
    Analytics->>Recruiter: List reasons "Salary too high"
```

---

## 4. Test Cases

| ID | Scenario | Input | Expected |
|----|----------|-------|----------|
| **TC-01** | Calendar Sync | Google API Down | Show "Cached" events + Warning |
| **TC-02** | Timezone | Cand in NY, Rec in LA | Display correct local times |
