# Admin Platform Overview

> The Super-Admin Cockpit

---

## 1. Executive Summary

The **Platform Overview** is the dashboard for the internal Operations Team.
**Purpose**: Monitor business health and system stability.
**Capabilities**:
1.  **Metric Aggregation**: Real-time revenue (Stripe), traffic (Google Analytics), and load (AWS).
2.  **Emergency Controls**: "Maintenance Mode" toggle.

---

## 2. Strategic Objectives

### 2.1. Fraud Detection
- **Goal**: Spot anomalies.
- **Visualization**: "New Signups" velocity. Spikes indicate bot attacks.

### 2.2. Revenue Operations
- **Goal**: MRR (Monthly Recurring Revenue) tracking.
- **Implementation**: Sync with Stripe Sigma.

---

## 3. Component Architecture

### 3.1. Zone A: Core Vitals
**Component**: `KPICards`
- **Metrics**: Total ARR, Active Users (DAU), Open Jobs.

### 3.2. Zone B: Geo Distribution
**Component**: `WorldMap`
- **Lib**: `react-simple-maps`.
- **Data**: Heatmap of active sessions.

### 3.3. Zone C: System Status
**Component**: `ServiceHealth`
- **Indicators**: API Latency p95, Database CPU, Queue Depth.

---

## 4. Data Dictionary

### 4.1. Entity: `PlatformStats`

| Field | Type | Description |
|-------|------|-------------|
| `timestamp` | Date | Hourly bucket. |
| `revenue_cents`| Int | Gross volume. |
| `jobs_posted` | Int | Throughput. |
| `error_rate` | Float | HTTP 5xx %. |

---

## 5. API Specification

### 5.1. GET /api/admin/overview
Fetch aggregated stats.

**Response**:
```json
{
  "financials": {"mrr": 5000000},
  "traffic": {"live_users": 1542}
}
```

---

## 6. Frontend State

```typescript
type AdminHomeState = {
  timeRange: '24h' | '7d';
  data: StatsObject;
  alerts: SystemAlert[];
}
```

---

## 7. Business Logic (Alerting)

**Rule: Thresholds**
- If `error_rate > 1%`: Flash Red Banner.
- If `revenue < avg - 20%`: Send Email to CFO.

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `admin_login` | `ip_address` | Security audit. |
| `toggle_maintenance`| `reason` | Change management. |

---

## 9. Accessibility

- **Dashboards**: High contrast mode support for operations centers (Dark Mode default).
- **Interactive Graphs**: Keyboard accessible tooltips.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `admin.mrr` | "Monthly Revenue" | "Ingresos Mensuales" |
