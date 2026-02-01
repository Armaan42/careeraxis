# Job Search Module

> The Discovery Engine

---

## 1. Executive Summary

The **Job Search Module** is the core revenue driver. It matches candidate intent with recruiter inventory.
It is powered by **ElasticSearch** (or Algolia), supporting:
1.  **Full-text search** (Keywords).
2.  **Geospatial filtering** (Radius search).
3.  **Faceted Navigation** (Filters).

**Performance SLA**: Search Results must render in < 200ms.
**Relevance**: Top 3 results must account for 60% of clicks (CTR).

---

## 2. Strategic Objectives

### 2.1. Precision vs Rewrite (SEO)
- **Goal**: Handle synonyms seamlessly.
- **Example**: Searching "React developer" matches "Frontend Engineer with React skills".
- **Implementation**: Vector Search (Embeddings) + Keyword Boosting.

### 2.2. Zero-Result Handling
- **Goal**: Never show a blank screen.
- **Fallback**: If "Scala in Antarctica" = 0, show "Scala Remote" or "Java in Antarctica".

---

## 3. Component Architecture

### 3.1. Zone A: The Omnibar
**Component**: `GlobalSearchInput`
- **Features**:
  - Type-ahead suggestions (Debounce 300ms).
  - Recent Searches (LocalStorage).
  - Category Chips ("Remote", "Urgent").

### 3.2. Zone B: Filter Panel (Faceted)
**Component**: `SearchFilters`
- **Facets**:
  - `Job Type`: [Full-time, Contract, Internship].
  - `Experience`: [Entry, Senior, Director].
  - `Salary`: Range Slider ($50k - $500k).
  - `Date Posted`: [Past 24h, Past Week].

### 3.3. Zone C: SERP (Search Engine Results Page)
**Component**: `JobResultList`
- **Layout**: Split View (List on Left, Detail on Right) for Desktop.
- **Virtualization**: Infinite Scroll (load more on scroll).

---

## 4. Data Dictionary (Search Index Schema)

This schema defines the shape of the document in ElasticSearch.

| Field | Type | Index Type | Description |
|-------|------|------------|-------------|
| `job_id` | UUID | Keyword | Primary Key. |
| `title` | Text | Text + Vector | "Senior Backend Engineer". |
| `company_name` | Text | Keyword | "Acme Corp". |
| `skills` | Array | Keyword | `['sk_java', 'sk_sql']`. |
| `location_geo` | GeoPoint| Geo | `[lat, lon]`. |
| `salary_min` | Int | Integer | For range filtering. |
| `salary_max` | Int | Integer | For range filtering. |
| `is_remote` | Bool | Boolean | Filter flag. |
| `posted_at` | Date | Date | Decay function input. |
| `boost_score` | Float | Float | Sponsored Job multiplier (1.0 - 5.0). |

---

## 5. API Specification

### 5.1. GET /api/jobs/search
The main query endpoint.

**Request Params**:
- `q`: "python"
- `location`: "San Francisco"
- `radius`: "25mi"
- `filters`: JSON `{salary_min: 100000}`
- `page`: 1

**Response (200 OK)**:
```json
{
  "total_hits": 142,
  "execution_time_ms": 45,
  "hits": [
    {
      "id": "job_123",
      "title": "Python Dev",
      "score": 0.98,
      "snippet": "We need a <b>Python</b> expert..."
    }
  ],
  "facets": {
    "job_type": {"Full-time": 100, "Contract": 42}
  }
}
```

### 5.2. GET /api/jobs/suggestions
Type-ahead.

**Request**: `q=jav`
**Response**: `["Java", "JavaScript", "Java Architect"]`

---

## 6. Frontend State (Redux Slice)

```typescript
type SearchState = {
  query: string;
  filters: FilterSet;
  results: JobHit[];
  total: number;
  status: 'idle'|'loading'|'error';
  selectedJobId: string | null;
}
```

---

## 7. Business Logic (Ranking Algorithm)

The final score is a composite:
`TotalScore = (BM25_Text_Score * 0.7) + (Vector_Cosine * 0.3) * Decay(posted_at) * Boost(is_sponsored)`

1.  **Text Match**: Does the title match the query?
2.  **Vector Match**: Is the semantic meaning similar?
3.  **Recency**: Newer jobs score higher.
4.  **Sponsorship**: Paid listings get a multiplier.

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `search_execute` | `query`, `filter_count` | Understanding intent. |
| `click_result` | `job_id`, `rank_position` | Measuring relevance (P@K). |
| `zero_results` | `query` | Identifying content gaps. |

---

## 9. Accessibility

- **Filters**: Must use `<fieldset>` and `<legend>`.
- **Live Regions**: "Showing 45 results" must be announced via `aria-live="polite"`.
- **Keyboard**: Up/Down arrows should navigate the list result.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `search.placeholder` | "Job title, keywords, or company" | "Cargo, palabras clave o empresa" |
| `filter.salary` | "Base Salary" | "Salario Base" |

---

## 11. Testing Strategy

### 11.1. Unit (Jest)
- Verify query builder constructs valid Elastic JSON.
- Verify `SalaryRange` formatter ($10k - $20k).

### 11.2. E2E (Cypress)
- Type "React".
- Assert URL updates to `?q=React`.
- Filter by "Remote".
- Assert results list updates.
- Click result -> Assert Detail View opens.

---

## 12. Cross-Module Dependency Matrix

> System Backbone Analysis

### 12.1. OUTBOUND Connections (Search → Other Modules)

#### 1. TO APPLICATION MODULE (ATS)
**Why**: SERP must show "Applied" badge if user already applied.
- **Data Flow**: `List[JobID]`.
- **Logic**: `IF job_id IN user.applications THEN show_badge`.

#### 2. TO SAVED JOBS MODULE
**Why**: Heart icon state.
- **Data Flow**: `List[JobID]`.
- **Logic**: Index-time join or Client-side merge.

#### 3. TO DATA WAREHOUSE (Analytics)
**Why**: Search queries power the "Demand" metrics for Recruiters.
- **Data Flow**: `query_string`, `filters`, `zero_result_flag`.

### 12.2. INBOUND Connections (Other Modules → Search)

#### 1. FROM RECRUITER (Job Posting)
**Why**: New jobs must appear in search.
- **Data Flow**: `job_document`.
- **Latency**: Near real-time (< 2s).

#### 2. FROM PROFILE (Visibility)
**Why**: Blocked companies should not appear in search results.
- **Data Flow**: `blocked_company_ids`.
- **Logic**: Automatic query filter `exclude(company_id)`.

### 12.3. Critical Path Analysis

| Dependency | Criticality | Failure Impact | Fallback Strategy |
| :--- | :--- | :--- | :--- |
| **ElasticSearch** | **P0 (Blocker)** | No results shown. | Show "Recent Jobs" (SQL fallback). |
| **ATS Service** | **P2 (Med)** | "Applied" badges missing. | Show clean list. |
| **Geo Service** | **P2 (Med)** | Radius search fails. | Fallback to text match only. |

