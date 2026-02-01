# Career Insights Module

> The Data Dashboard

---

## 1. Executive Summary

The **Insights Module** provides candidates with market intelligence.
**Value Prop**: "Am I paid enough?" and "Is my resume working?".

**Visualization**: Heavy use of Charts (Recharts/D3).
**Monetization**: Some advanced insights (e.g., "Salary by Company") are locked behind Premium.

---

## 2. Strategic Objectives

### 2.1. Resume Optimization
- **Feature**: "Profile Views Funnel".
- **Logic**: Views -> Clicks -> Contacts. Identify the bottleneck.

### 2.2. Salary Negotiation
- **Feature**: "Market Worth Calculator".
- **Data**: Aggregated from verified salary submissions + Job Post ranges.

---

## 3. Component Architecture

### 3.1. Zone A: Profile Performance
**Component**: `FunnelChart`
- **Metrics**: Search Appearances, Profile Views.

### 3.2. Zone B: Market Data
**Component**: `SalaryBellCurve`
- **Input**: Role, Location, Years of Exp.
- **Output**: 25th, 50th, 75th Percentiles.

---

## 4. Data Dictionary

### 4.1. Entity: `SalaryPoint`

| Field | Type | Description |
|-------|------|-------------|
| `point_id` | UUID | PK. |
| `role_normalized`| ID | Taxonomy. |
| `amount` | Int | Base Salary. |
| `currency` | Enum | USD/EUR. |
| `location` | ID | Geo. |
| `source` | Enum | `USER_SUBMITTED`, `JOB_POST`. |

---

## 5. API Specification

### 5.1. GET /api/insights/salary
Fetch distribution.

**Response**:
```json
{
  "median": 120000,
  "top_10": 180000,
  "sample_size": 450
}
```

---

## 6. Frontend State

```typescript
type InsightsState = {
  salaryData: Distribution | null;
  profileStats: TimeSeries[];
  isLoading: boolean;
}
```

---

## 7. Business Logic (Outlier Removal)

**Rule: Sanity Check**
- Ignore salary < $10k/yr (Data entry error).
- Ignore salary > $10M/yr (Troll).
- **Z-Score Filter**: Remove points > 3 Standard Deviations from mean.

---

## 8. Accessibility

- **Charts**: Must provide `role="img"` and `aria-label="Bar chart showing 50% increase in views"`.
- **Tables**: Provide a tabulated data version for screen reader users who cannot see the chart.

---

## 9. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `calculate_salary` | `role` | Demand signal. |
| `upgrade_premium` | `source` (insights) | Conversion. |

---

## 10. Cross-Module Dependency Matrix

> System Backbone Analysis

### 10.1. OUTBOUND Connections (Insights → Other Modules)

#### 1. TO BILLING (Premium)
**Why**: Detailed salary data is a paid feature.
- **Data Flow**: `check_entitlement(user_id, "salary_v2")`.
- **Trigger**: User clicks "Unlock".

#### 2. TO PROFILE
**Why**: "Improve Profile" suggestions link directly to edit mode.
- **Data Flow**: `navigate_to_section("experience")`.

### 10.2. INBOUND Connections (Other Modules → Insights)

#### 1. FROM ANALYTICS ENGINE
**Why**: The funnel (Views -> Clicks) is calculated nightly.
- **Data Flow**: `daily_stats_rollup`.
- **Latency**: 24h (Batch Job).

#### 2. FROM SEARCH (Recruiter)
**Why**: "Appearances in Search" metric comes from Recruiter activity.
- **Data Flow**: `search_impression_event`.

### 10.3. Critical Path Analysis

| Dependency | Criticality | Failure Impact | Fallback Strategy |
| :--- | :--- | :--- | :--- |
| **Data Warehouse** | **P2 (Med)** | Charts don't load. | Show "Data updating..." placeholder. |
| **Currency API** | **P3 (Low)** | FX conversion fails. | Default to USD. |

