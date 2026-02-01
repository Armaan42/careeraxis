# Billing & Plans Module

> The Monetization Engine

---

## 1. Executive Summary

The **Billing Module** manages the financial relationship with the customer.
**Model**: SaaS Subscription (Seats) + Usage-Based (Credits for InMail).
**Compliance**: Must handle VAT/GST for global customers and generate PDF Invoices.

---

## 2. Strategic Objectives

### 2.1. Expansion Revenue
- **Goal**: Upsell.
- **Feature**: "Add Seat" workflow must be frictionless (1-click for Admin).

### 2.2. Churn Prevention
- **Goal**: Win-back.
- **Implementation**: "Downgrade Flow" asks for reason and offers a discount (20% off for 3 months) before confirming cancellation.

---

## 3. Component Architecture

### 3.1. Zone A: Plan Overview
**Component**: `SubscriptionCard`
- **Data**: Current Tier (Growth), Renewal Date, Seat Usage (4/5 active).

### 3.2. Zone B: Credit Balance
**Component**: `CreditTopUp`
- **Visual**: Gauge Chart.
- **Action**: "Buy 100 Credits".

---

## 4. Data Dictionary

### 4.1. Entity: `Subscription` (Stripe Sync)

| Field | Type | Description |
|-------|------|-------------|
| `sub_id` | String | Stripe Sub ID. |
| `company_id` | UUID | FK. |
| `plan_id` | Enum | `STARTER`, `GROWTH`, `ENTERPRISE`. |
| `quantity` | Int | Seats. |
| `status` | Enum | `active`, `past_due`. |

### 4.2. Entity: `Invoice`

| Field | Type | Description |
|-------|------|-------------|
| `inv_id` | String | Stripe Invoice ID. |
| `amount` | Int | Cents. |
| `pdf_url` | URL | S3 Link. |
| `paid_at` | Date | Timestamp. |

---

## 5. API Specification

### 5.1. POST /api/billing/checkout
Create Session.

**Request**: `{"plan": "GROWTH", "seats": 5}`

**Response**: `{"url": "stripe.com/checkout/..."}`

### 5.2. POST /api/billing/portal
Manage Card.

---

## 6. Frontend State

```typescript
type BillingState = {
  subscription: SubDetails;
  invoices: Invoice[];
  cards: PaymentMethod[];
}
```

---

## 7. Business Logic (Dunning)

**Rule: Payment Failure**
- Day 0: Retry Card. Email Admin.
- Day 3: Retry. Email Admin + Team. Show Banner "Service Interruption Warning".
- Day 7: Lock Account (Read-Only).

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `purchase_success` | `amount` | Revenue. |
| `cancel_sub` | `reason` | Churn. |

---

## 9. Accessibility

- **Forms**: Credit Card inputs (Stripe Elements) are automatically accessible.
- **Tables**: Invoice history must use proper Headers.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `bill.seats` | "Seats" | "Asientos" |
| `bill.next_bill`| "Next Billing Date" | "Próxima Factura" |
