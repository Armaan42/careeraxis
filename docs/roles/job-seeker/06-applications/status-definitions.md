# Application Status Logic

> Definitions of Pipeline Stages

---

## 1. Status Definitions
- **Applied**: Application submitted, no recruiter action
- **Viewed**: Recruiter opened the application
- **Shortlisted**: Moved to "Considering" bucket
- **Interviewing**: Interview scheduled
- **Offer**: Offer letter generated/sent
- **Rejected**: Explicit rejection or auto-reject rule triggered

## 2. Transition Rules
- **Immutable**: Cannot move back from "Rejected" to "Applied"
- **Automated**: "Viewed" triggers automatically on open
