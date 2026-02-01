# Analytics & Logs Module

> The Data Lake Interface

---

## 1. Executive Summary

The **Analytics & Logs Module** is not just for charts, but for **Governance**.
It provides access to raw system logs, API usage metrics, and "Query Builder" for ad-hoc analysis.
**Audience**: DevOps, Data Scientists, and Compliance Officers (GDPR).

---

## 2. Strategic Objectives

### 2.1. Compliance (GDPR/CCPA)
- **Goal**: Right to Erasure audit.
- **Record**: Proof that User ID `123` was actually deleted from all 14 microservices.

### 2.2. Cost Control
- **Goal**: Monitor Snowflake/AWS spend.
- **Alert**: "Query Cost > $50" triggers warning.

---

## 3. Component Architecture

### 3.1. Zone A: Log Explorer
**Component**: `LogViewer`
- **Lib**: Integration with Kibana/Datadog APIs.
- **Search**: `service:payment AND level:error`.

### 3.2. Zone B: Query Builder
**Component**: `SQLRunner`
- **Safety**: Read-Only access to Replica DB.

---

## 4. Data Dictionary

### 4.1. Entity: `AuditLog`

| Field | Type | Description |
|-------|------|-------------|
| `trace_id` | UUID | PK. |
| `actor_id` | UUID | Who did it. |
| `resource` | String | `User:123`. |
| `action` | Enum | `UPDATE`. |
| `diff` | JSON | `{old: 'A', new: 'B'}`. |

---

## 5. API Specification

### 5.1. GET /api/admin/logs/search
Full text search.

**Request**: `q=error&start=now-1h`

### 5.2. POST /api/admin/analytics/export
Generate CSV.

---

## 6. Frontend State

```typescript
type LogState = {
  logs: LogEntry[];
  loading: boolean;
  liveTail: boolean;
}
```

---

## 7. Business Logic (Retention)

**Rule: Data Lifecycle**
- Hot Storage (Elasticsearch): 30 days.
- Cold Storage (S3 Glacier): 7 years (Legal requirement for finance).

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `run_query` | `duration_ms` | DB performance. |
| `export_pii` | `reason` | Security alert. |

---

## 9. Accessibility

- **Log Viewer**: Must support "Pause" on live tail to allow screen readers to catch up.
- **Colors**: Error logs (Red) must have icon `⛔`.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `logs.live` | "Live Tail" | "Registros en Vivo" |
