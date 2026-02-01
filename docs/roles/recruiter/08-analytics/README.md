# Recruiter Analytics Module

> The Data Lab

---

## 1. Executive Summary

The **Analytics Module** provides Hiring Managers and Recruiters with ROIs.
**Key Metrics**: Time to Hire (TTH), Cost per Hire (CPH), Source Quality.

**Exportability**: All charts must be exportable to PDF/CSV for Board Meetings.

---

## 2. Strategic Objectives

### 2.1. Pipeline Velocity
- **Metric**: "Days in Stage".
- **Insight**: "Candidates spend 12 days in 'Review' -> Hiring Manager is the bottleneck."

### 2.2. DE&I Compliance (EEOC)
- **Metric**: "Pass Rate by Gender".
- **Insight**: "Females drop off at Tech Test stage".

---

## 3. Component Architecture

### 3.1. Zone A: Filters
**Component**: `AnalyticsDateRange`
- **Presets**: Last Quarter, YTD, Custom.

### 3.2. Zone B: The Funnel
**Component**: `ConversionFunnel`
- **Vis**: Waterfall Chart.
- **Layers**: Applied -> Screen (20%) -> Interview (50%) -> Offer (10%).

---

## 4. Data Dictionary

### 4.1. Entity: `HireEvent`

| Field | Type | Description |
|-------|------|-------------|
| `event_id` | PK | UUID. |
| `start_date` | Date | "T0". |
| `hire_date` | Date | "T1". |
| `source` | Enum | `Agency`, `Direct`. |
| `salary` | Int | For CPH. |

### 4.2. Entity: `ReportDefinition`

| Field | Type | Description |
|-------|------|-------------|
| `report_id` | UUID | PK. |
| `query_json` | JSON | Saved Filters. |
| `schedule` | Cron | "Weekly Email". |

---

## 5. API Specification

### 5.1. GET /api/analytics/funnel
Stats.

**Request**: `job_id=all&start=2023-01-01`

**Response**:
```json
{
  "stages": [
    {"name": "Applied", "count": 1000},
    {"name": "Screen", "count": 200}
  ],
  "conversion_rate": 0.02
}
```

---

## 6. Frontend State

```typescript
type AnalyticsState = {
  data: ChartData;
  isGeneratingPDF: boolean;
  filters: AnalyticsFilters;
}
```

---

## 7. Business Logic (Anonymization)

**Rule: Small Sample Suppression**
- If a bucket (e.g. "Hispanic Females in Eng") has < 5 candidates, **DO NOT SHOW** stats.
- Prevents re-identification of individuals.

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `download_report` | `type` | Utility. |
| `filter_change` | `field` | Report customization. |

---

## 9. Accessibility

- **Charts**: Use Highcharts "Sonification" module if possible, or provide detailed Table View.
- **Colors**: Do not use Red/Green alone for Good/Bad.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `metric.tth` | "Time to Hire" | "Tiempo de Contratación" |
