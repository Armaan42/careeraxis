# Company Profile Module

> The Employer Brand HQ

---

## 1. Executive Summary

The **Company Profile Module** manages the public face of the organization. This is what candidates see when they research the company.
It includes "Culture Pages", "Benefits", "Office Locations", and "Team Testimonials".

**Strategic Value**: Strong employer branding increases application conversion by 40%.
**Permissions**: Only `ADMIN` or `BRAND_MANAGER` roles can edit this.

---

## 2. Strategic Objectives

### 2.1. Verification (KYB - Know Your Business)
- **Goal**: Prevent fake companies.
- **Process**: Upload Incorporation Cert + Verify Domain (DNS TXT record).

### 2.2. Visual Storytelling
- **Feature**: "Life at [Company]" gallery.
- **Compliance**: Images checked for NSFW content via AWS Rekognition.

---

## 3. Component Architecture

### 3.1. Zone A: Core Identity
**Component**: `BrandEditor`
- **Fields**: Logo (Square), Cover (Wide), Tagline.
- **Domain**: `careeraxis.com/company/google`

### 3.2. Zone B: Rich Content
**Component**: `CultureBlock`
- **Widgets**: YouTube Embed, Glassdoor Rating, Tech Stack.

---

## 4. Data Dictionary

### 4.1. Entity: `Company`

| Field | Type | Description |
|-------|------|-------------|
| `company_id` | UUID | PK. |
| `name` | String | Legal Name. |
| `slug` | String | Unique URL. |
| `industry` | Enum | SaaS / Retail / etc. |
| `size` | Enum | 1-10, 11-50... |
| `website` | URL | Validated. |
| `is_verified` | Bool | Trust Badge. |
| `social_links`| JSON | `{linkedin: '...', twitter: '...'}`. |

### 4.2. Entity: `Benefit`

| Field | Type | Description |
|-------|------|-------------|
| `benefit_id` | UUID | PK. |
| `category` | Enum | Health/Remote/... |
| `description` | String | "401k with 5% match". |
| `icon_name` | String | Material UI Icon. |

---

## 5. API Specification

### 5.1. GET /api/companies/{slug}
Public fetch.

### 5.2. PATCH /api/companies/me
Update profile.

**Request**:
```json
{
  "description": "Building the future of AI.",
  "locations": ["San Francisco", "Remote"]
}
```

### 5.3. POST /api/companies/verify-domain
Trigger DNS check.

---

## 6. Frontend State

```typescript
type CompanyState = {
  profile: CompanyProfile;
  verificationStatus: 'idle' | 'pending' | 'verified';
  isEditing: boolean;
}
```

---

## 7. Business Logic (SEO)

**Rule: Structured Data**
- We auto-generate `JSON-LD` (Organization Schema) for every company page.
- This ensures Google Search highlights the logo and social links.

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `update_profile` | `sections_changed` | Engagement. |
| `verify_attempt` | `method` | Security funnel. |

---

## 9. Accessibility

- **Images**: Require Alt Text for all uploaded media.
- **Color**: Brand colors (primary color picker) must calculate contrast against white text. If contrast < 4.5, force black text.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `company.industry` | "Industry" | "Industria" |
| `company.size` | "Company Size" | "Tamaño" |
