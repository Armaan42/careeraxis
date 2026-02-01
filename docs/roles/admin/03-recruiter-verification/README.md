# Recruiter Verification Module

> The Gatekeeper (KYB)

---

## 1. Executive Summary

The **Recruiter Verification Module** is the firewall against scams.
**Objective**: Ensure every recruiter represents a legitimate legal entity.
**Process**: Domain Verification (DNS) + Document Upload (Incorporation Cert) + LinkedIn Cross-Check.

**Metric**: "Time to Verify" (SLA: 24 hours).

---

## 2. Strategic Objectives

### 2.1. Fraud Prevention
- **Goal**: Stop "Fake Job" scams.
- **Tactic**: Block generic emails (`@gmail.com`) unless manually vetted.

### 2.2. Brand Protection
- **Goal**: Stop impersonation (e.g. Someone claiming to be "Google HR").
- **Tactic**: Email domain must match Company Website domain.

---

## 3. Component Architecture

### 3.1. Zone A: Verification Queue
**Component**: `VerificationInbox`
- **Columns**: Pending, Under Review, Escalated.
- **Card**: Company Name, Risk Score, Docs attached.

### 3.2. Zone B: Review Console
**Component**: `BusinessReviewer`
- **Tools**: Whois Lookup integration, OpenCorporates API widget.

---

## 4. Data Dictionary

### 4.1. Entity: `VerificationRequest`

| Field | Type | Description |
|-------|------|-------------|
| `request_id` | UUID | PK. |
| `company_id` | UUID | FK. |
| `submitter_id` | UUID | FK. |
| `status` | Enum | `PENDING`, `APPROVED`, `REJECTED`. |
| `documents` | Array | `[{type: 'TAX_ID', url: '...'}]`. |
| `risk_signals` | JSON | `{domain_age_days: 2}`. |

---

## 5. API Specification

### 5.1. POST /api/admin/verify/approve
Grant access.

**Request**: `{"request_id": "req_1", "notes": "Checked OpenCorporates"}`

### 5.2. POST /api/admin/verify/reject
Ban.

**Request**: `{"reason": "DOCS_FORGED"}`

---

## 6. Frontend State

```typescript
type KYBState = {
  queue: Request[];
  activeCase: RequestDetails | null;
  externalData: WhoisData | null;
}
```

---

## 7. Business Logic (Auto-Decision)

**Rule: Green Lane**
- IF `domain_age > 1 year` AND `email_domain == website_domain` AND `matches_linkedin_page`:
- AUTO-APPROVE (Low Risk).

**Rule: Red Lane**
- IF `domain_age < 30 days` OR `ip_reputation == poor`:
- REQUIRE MANUAL REVIEW + PHONE CALL.

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `verif_decision` | `outcome`, `time_taken` | Ops efficiency. |
| `auto_approve` | `score` | Algorithm efficacy. |

---

## 9. Accessibility

- **Document Viewer**: Must allow zooming and downloading for accessibility tools.
- **Reject Modal**: Must force a "Reason Code" selection (Keyboard navigable).

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `kyb.queue` | "Verification Queue" | "Cola de Verificación" |
