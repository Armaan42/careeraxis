# Talent Search Module (Sourcing)

> The Headhunting Engine

---

## 1. Executive Summary

The **Talent Search Module** allows recruiters to proactively find candidates who haven't applied.
It searches the entire **Public Profile Database** (30M+ users).
**Monetization**: "InMail Credits" are required to message these candidates.

---

## 2. Strategic Objectives

### 2.1. Precision (Boolean Search)
- **Feature**: Supports `AND`, `OR`, `NOT`, `()` logic.
- **Example**: `(Java OR Kotlin) AND "San Francisco" NOT "Junior"`.

### 2.2. Diversity Sourcing
- **Feature**: "Hide PII" toggle.
- **Goal**: Blind sourcing (Hiding names/photos) to reduce unconscious bias.

---

## 3. Component Architecture

### 3.1. Zone A: Query Builder
**Component**: `AdvancedSearchForm`
- **Fields**: Keywords, Location, Years Exp, Companies (Ex-Google).

### 3.2. Zone B: Candidate Card
**Component**: `TalentCard`
- **Metrics**: "Open to Work", "Likely to Move" (Predictive AI).

---

## 4. Data Dictionary

### 4.1. Entity: `CandidateDocument` (Elastic)

| Field | Type | Description |
|-------|------|-------------|
| `uid` | ID | PK. |
| `skills` | Text | Vectorized. |
| `last_active` | Date | Recency. |
| `opentowork` | Bool | Facet. |
| `diversity_tags`| Array | Protected (Agg only). |

---

## 5. API Specification

### 5.1. GET /api/sourcing/search
Query the pool.

**Request**: `q=Java&diversity=female&blind=true`

### 5.2. POST /api/sourcing/save
Add to project.

---

## 6. Frontend State

```typescript
type SourcingState = {
  query: string;
  results: Candidate[];
  cart: string[]; // Selected UIDs
}
```

---

## 7. Business Logic (Credits)

**Rule: InMail Cost**
- Viewing public data is Free.
- Sending a message costs 1 Credit.
- If candidate replies, Credit is refunded.

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `boolean_search` | `complexity` | Power user adoption. |
| `unlock_profile` | `credits_remaining`| Upsell trigger. |

---

## 9. Accessibility

- **Search Results**: Keyboard navigation `j`/`k` to move between cards.
- **Blind Mode**: Screen readers should respect the "Hidden Name" (read as "Candidate #123").

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `source.filter.exp` | "Years of Experience" | "Años de Experiencia" |
