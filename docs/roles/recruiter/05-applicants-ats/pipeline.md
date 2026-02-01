# Pipeline Stage Rules

> Logic for Kanban Pipeline Automation

---

## 1. Default Stages
1. **Inbox**: New applications
2. **Screening**: Shortlisted for review
3. **Interview**: Active interview process
4. **Offer**: Offer extended
5. **Hired**: Offer accepted

## 2. Automation Triggers
- **Auto-Move**: If candidate books interview -> Move to "Interview" stage
- **Stagnation Alert**: If candidate in "Inbox" > 7 days -> Flag as "At Risk"
