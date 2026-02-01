# Payments & Revenue Module

> The Finance Console

---

## 1. Executive Summary

The **Payments Module** is the interface for Managing Subscriptions, Handling Disputes (Chargebacks), and Tax Compliance.
**Tech Stack**: Deep integration with **Stripe** (Subscriptions) and **Avalara** (Tax).
**Access**: Highly restricted (requires `FINANCE_ADMIN` role).

---

## 2. Strategic Objectives

### 2.1. Dispute Management
- **Goal**: Win disputes.
- **Evidence**: Start Date, Last Login IP, Terms of Service acceptance log.

### 2.2. Refund Policy
- **Goal**: Customer satisfaction vs Revenue retention.
- **Rule**: Self-serve refund if < 7 days. Manual approval if > 7 days.

---

## 3. Component Architecture

### 3.1. Zone A: Ledger
**Component**: `TransactionTable`
- **Columns**: Payer, Amount, Status (Succeeded/Failed), Date.

### 3.2. Zone B: Subscription Details
**Component**: `SubInspector`
- **Actions**: Cancel Immediately, Cancel at Period End, Apply Coupon.

---

## 4. Data Dictionary

### 4.1. Entity: `LedgerEntry`

| Field | Type | Description |
|-------|------|-------------|
| `txn_id` | String | Stripe Chg ID. |
| `amount_net` | Int | Less fees. |
| `fee_stripe` | Int | Processing fee. |
| `tax_collected`| Int | VAT/Sales Tax. |
| `country` | String | ISO Code. |

---

## 5. API Specification

### 5.1. POST /api/admin/payments/{id}/refund
Issue money back.

**Request**: `{"amount": 5000, "reason": "DUPLICATE_CHARGE"}`

**Audit**: Logs `REFUND_ISSUED` by Admin.

---

## 6. Frontend State

```typescript
type FinanceState = {
  transactions: LedgerEntry[];
  mrrBreakdown: ChartData;
}
```

---

## 7. Business Logic (Tax)

**Rule: Digital Goods VAT**
- EU customers MUST be charged VAT based on *their* location (IP/Card Country).
- System must collect VAT ID for B2B Reverse Charge.

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `refund_processed`| `amount` | Revenue leakage. |
| `chargeback_won` | `amount` | Evidence quality. |

---

## 9. Accessibility

- **Currency**: Amounts must be formatted localized (`$1,000.00` vs `1.000,00 €`) and read correctly by screen readers.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `pay.refund` | "Refund" | "Reembolsar" |
