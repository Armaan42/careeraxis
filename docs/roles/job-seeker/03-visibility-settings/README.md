# Visibility Settings Module

> The Privacy Control Plane

---

## 1. Executive Summary

The **Visibility Settings Module** empowers users to control who sees their PII (Personally Identifiable Information). In a double-sided marketplace, "Privacy" is a feature, not just a setting.

**Philosophy**: "Open by default, Private by choice."
**Key Feature**: "Block Current Employer". This is the #1 requested feature to prevent awkward workplace conversations.

---

## 2. Strategic Objectives

### 2.1. Trust & Safety
- **Goal**: Prevent harassment/stalking.
- **Implementation**: "Block User" and "Hide Profile from Public Search" toggles.

### 2.2. Career Stealth
- **Goal**: Allow users to look for jobs without alerting their current boss.
- **Implementation**: "Masked Profile" mode (Shows "Senior Dev at Big Tech Co" instead of "Senior Dev at Google").

---

## 3. Component Architecture

### 3.1. Zone A: Global Visibility Toggle
**Component**: `OpenToWorkSwitch`
- **States**:
  - `ACTIVE`: Visible in search. Badge = "Open to Work".
  - `PASSIVE`: Visible but no badge.
  - `OFF`: Hidden from search.

### 3.2. Zone B: Exclusion Lists (Blacklist)
**Component**: `CompanyBlockList`
- **Input**: Autocomplete Search ("Acme Corp").
- **Action**: Add to exclusion array.
- **Effect**: Recruiters associated with `company_id` return 0 results for this user.

### 3.3. Zone C: Data Sharing Preferences
**Component**: `ConsentForm`
- **Toggles**:
  - "Allow AI Matching" (Legal Reqt).
  - "Share Resume with 3rd Party Recruiters".
  - "Allow Salary Insights (Anonymized)".

---

## 4. Data Dictionary (Privacy Settings)

### 4.1. Entity: `UserPrivacyConfig`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `user_id` | UUID | PK | Linked User. |
| `visibility_level` | Enum | `PUBLIC`| `PUBLIC`, `MASKED`, `PRIVATE`. |
| `is_open_to_work` | Bool | `true` | Badge visibility. |
| `block_companies` | Array | `[]` | List of CompanyIDs banned. |
| `block_users` | Array | `[]` | List of RecruiterIDs banned. |
| `salary_privacy` | Enum | `SHARED` | `SHARED`, `PRIVATE`. |
| `hide_phone` | Bool | `true` | Hide phone from recruiters? |
| `hide_email` | Bool | `true` | Use internal relay instead? |

### 4.2. Entity: `BlockRule`

| Field | Type | Description |
|-------|------|-------------|
| `rule_id` | UUID | Unique ID. |
| `target_type` | Enum | `COMPANY` or `RECRUITER`. |
| `target_value` | UUID | The entity ID to block. |
| `created_at` | Date | Timestamp. |

---

## 5. API Specification

### 5.1. PATCH /api/settings/privacy
Update global toggles.

**Request**:
```json
{
  "visibility_level": "MASKED",
  "hide_phone": true
}
```

### 5.2. POST /api/settings/block
Add a rule.

**Request**:
```json
{
  "target_type": "COMPANY",
  "target_id": "cmp_google_123"
}
```

### 5.3. GET /api/settings/privacy
Fetch current config.

---

## 6. Frontend State

```typescript
type PrivacyState = {
  config: UserPrivacyConfig;
  blockedCompanies: CompanySummary[];
  isDirty: boolean; // Unsaved changes
}
```

---

## 7. Business Logic (The Masking Algorithm)

**Scenario**: User selects `MASKED` mode.
**Search Result Transformation**:
- `name`: "Jane Doe" -> "Candidate #9921"
- `current_company`: "Google" -> "Unknown Tech Company" (Genericized via Industry Mapping)
- `avatar`: URL -> `default_avatar_blurred.png`
- `resume`: Button "Request Access" (Recruiter must ask permission to view PII).

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `block_company` | `company_id` | Measures fear of employer. |
| `toggle_visibility` | `new_state` | Measures churn (leaving market). |
| `enable_masking` | `true` | Measures demand for stealth. |

---

## 9. Accessibility

- **Toggles**: Must use `<button role="switch" aria-checked="true">`.
- **Search Inputs**: "Block Company" input must announce "Acme Corp added to block list" via `aria-live`.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `privacy.block_title` | "Block Companies" | "Bloquear Empresas" |
| `privacy.helper` | "They won't see you in search results." | "No te verán en los resultados." |

---

## 11. Cross-Module Dependency Matrix

> System Backbone Analysis

### 11.1. OUTBOUND Connections (Visibility → Other Modules)

#### 1. TO SEARCH ENGINE (Indexing)
**Why**: Changes to visibility must propagate to the Search Index immediately.
- **Data Flow**: `is_visible`, `blocked_companies`.
- **Trigger**: User toggles "Private Mode".
- **Impact**: Profile removed from search results within < 500ms.

#### 2. TO RECRUITER MODULE (Filtering)
**Why**: Blocked companies must never see this candidate.
- **Data Flow**: `exclusion_list`.
- **Logic**: `IF recruiter.company_id IN user.blocked_list THEN Result = NULL`.

#### 3. TO NOTIFICATION SERVICE
**Why**: Security alerts.
- **Trigger**: "Download My Data" requested.
- **Action**: detailed email with download link.

### 11.2. INBOUND Connections (Other Modules → Visibility)

#### 1. FROM AUTH SERVICE
**Why**: Account deletion requires strong auth.
- **Data Flow**: `re_auth_token` (2FA).

### 11.3. Critical Path Analysis

| Dependency | Criticality | Failure Impact | Fallback Strategy |
| :--- | :--- | :--- | :--- |
| **Search Re-Indexer** | **P0 (Blocker)** | Privacy leak (Private user still visible). | Queue update + Retry. |
| **Legal Service** | **P2 (Med)** | Data download fails. | "Try again later". |

