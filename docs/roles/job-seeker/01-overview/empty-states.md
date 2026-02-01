# Empty States: Job Seeker Overview

> Visual Specifications & Content Strategy for Zero Data

---

## 1. Design Philosophy

Empty states are not "Empty". They are "Calls to Action".
**The 4 P's Framework**:
1.  **Placement**: Where does it appear?
2.  **Problem**: Why is it empty?
3.  **Promise**: What happens if I fill it?
4.  **Path**: What is the button to click?

---

## 2. Component Specifications

### 2.1. The "Base Empty Card" (React Component)
All empty states share this base architecture.

```typescript
interface EmptyStateProps {
  variant: 'spot' | 'feature' | 'page'; // illustration size
  illustration: IllustrationId;
  title: string;
  description: string;
  action: {
    label: string;
    onClick: () => void;
    variant: 'primary' | 'secondary' | 'outline';
  };
  layout?: 'vertical' | 'horizontal';
}
```

### 2.2. CSS Design Tokens (Theme: Light)
- **Container**:
  - `background`: `var(--color-surface-card)`
  - `border`: `1px dashed var(--color-border-neutral)` (To signify "Fill me")
  - `padding`: `var(--spacing-xl) (32px)`
  - `border-radius`: `var(--radius-lg)`
- **Typography**:
  - `Title`: `font-weight: 600`, `size: 18px`, `color: var(--text-primary)`
  - `Body`: `font-weight: 400`, `size: 14px`, `color: var(--text-secondary)`, `max-width: 420px`

---

## 3. Scenario Matrix

### 3.1. Scenario: New User (No Applications)
**Context**: User just registered. The "My Applications" widget is empty.

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_rocket_launch_color` (Asset ID: #8822) |
| **Headline** | "Your career launchpad starts here" |
| **Body Copy** | "You haven't applied to any jobs yet. Once you do, track their status (Interview, Offer, etc.) right here." |
| **CTA Label** | "Find Your First Job" |
| **CTA Destination** | `/jobs/search` |
| **Analytics ID** | `empty_state_apps_click` |

**Variant: A/B Test (Fear of Missing Out)**
- **Headline**: "300 new jobs posted today"
- **Body**: "Don't miss out. Start your search now."

### 3.2. Scenario: No Notifications
**Context**: User clicks the "Bell" icon, but has no alerts.

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_sleeping_cat_gray` (Asset ID: #9901) |
| **Headline** | "All caught up" |
| **Body Copy** | "We'll notify you about interview invites and job alerts here." |
| **CTA Label** | "Adjust Alert Settings" |
| **CTA Destination** | `/settings/notifications` |

### 3.3. Scenario: Feed Error (Network Down)
**Context**: The "Smart Feed" failed to load.

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_broken_robot_red` (Asset ID: #ERROR_500) |
| **Headline** | "We couldn't load your feed" |
| **Body Copy** | "It looks like a temporary connection issue. Please give us a moment." |
| **CTA Label** | "Try Again" |
| **CTA Action** | `feedQuery.refetch()` |

### 3.4. Scenario: No "Saved Jobs"
**Context**: Widget "Jobs You Like" is empty.

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_bookmark_folder_outline` |
| **Headline** | "Save jobs for later" |
| **Body Copy** | "Tap the bookmark icon on any job description to build your shortlist." |
| **CTA Label** | None (Informational only) |

---

## 4. Illustration Catalog

| Asset ID | Description | Color Palette | Usage |
|----------|-------------|---------------|-------|
| `ill_rocket` | Rocket ship taking off. | Primary Blue, Orange Fire | Start of a journey. |
| `ill_ghost` | Friendly ghost. | Grayscale (Opacity 50%) | Search yielded 0 results. |
| `ill_search` | Magnifying glass over map. | Primary Blue | Encouraging discovery. |
| `ill_lock` | Padlock on folder. | Red/Gray | Permission denied. |

---

## 5. Accessibility (A11y) Implementation

### 5.1. Alt Text Strategy
Illustrations in empty states are often decorative, but sometimes convey meaning.

- **Decorative**: Use `alt=""` (Empty string) if the Headline explains the context fully.
  - *Example*: The "No Notifications" cat image adds no info.
- **Informative**: Use descriptive text if it adds context.
  - *Example*: A "Offline" icon should have `alt="No Internet Connection"`.

### 5.2. Focus Management
- When an empty state replaces a list (e.g., Feed -> Empty), **Focus** must be moved to the Empty State Container so screen reader users know the content changed.
- `useEffect(() => { containerRef.current?.focus() }, [isEmpty])`

---

## 6. QA Checklist

- [ ] **Responsiveness**: Does the illustration scale down on mobile (max-width: 100%)?
- [ ] **Dark Mode**: Do the illustrations have a "Dark Variant" or do we use CSS filters? (Rule: Use `invert()` filter or dedicated dark assets).
- [ ] **Contrast**: Is the grey body text readable (Ratio 4.5:1)?
- [ ] **CTA Tap Area**: Is the button at least 44x44px?

---

## 7. Localization (i18n)

**Key**: `empty.apps.no_data`
- **En**: "No applications yet"
- **Fr**: "Pas encore candidature" (Note: shorter length)
- **De**: "Noch keine Bewerbungen" (Note: length check)

Strings must be tested for overflow in the "Card Compact" view.
