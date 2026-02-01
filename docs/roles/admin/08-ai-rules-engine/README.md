# AI Rules Engine Module

> The Brain Control

---

## 1. Executive Summary

The **AI Rules Engine** allows Admins to tune the heavy machinery (Matching Algorithms).
**Risk**: Changing these parameters affects millions of users instantly.
**Controls**: Changes require "Dual Approval" (Four-Eyes Principle).

---

## 2. Strategic Objectives

### 2.1. Bias Mitigation
- **Goal**: Fairness.
- **Feature**: "Demographic Parity" dial. Adjust weights to ensure equal outcome probability across groups.

### 2.2. Marketplace Balance
- **Goal**: Liquidity.
- **Feature**: "New User Boost". Give new signups +20% visibility for 7 days.

---

## 3. Component Architecture

### 3.1. Zone A: Weight Sliders
**Component**: `AlgorithmTuner`
- **Inputs**: "Skill Match Weight" (0-100), "Location Weight" (0-100).

### 3.2. Zone B: Simulation Playground
**Component**: `MatchSimulator`
- **Input**: Sample Job + Sample Resume.
- **Output**: "Match Score: 85%".

---

## 4. Data Dictionary

### 4.1. Entity: `AlgoConfig`

| Field | Type | Description |
|-------|------|-------------|
| `config_version`| Int | PK. Incremental. |
| `weights` | JSON | `{skills: 0.5, exp: 0.3}`. |
| `deployed_at` | Date | Timestamp. |
| `approved_by` | UUID | Second admin. |

---

## 5. API Specification

### 5.1. POST /api/admin/ai/simulate
Test run.

**Request**: `{"job_text": "...", "resume_text": "..."}`

### 5.2. POST /api/admin/ai/deploy
Rollout.

**Request**: `{"version": 52, "percentage": 10}` (Canary).

---

## 6. Frontend State

```typescript
type AIState = {
  currentConfig: Config;
  draftConfig: Config;
  simulationResult: number | null;
}
```

---

## 7. Business Logic (Versioning)

**Rule: No Hot Swaps**
- You cannot change live weights instantly.
- Flow: Draft -> Simulate -> Request Approval -> Scheduled Deploy.

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `update_weights`| `changes` | Governance. |
| `run_sim` | `score` | QA usage. |

---

## 9. Accessibility

- **Sliders**: Must work with Arrow Keys.
- **Graphs**: Scatterplots of match distribution need textual summary.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `ai.weight` | "Weight" | "Peso" |
