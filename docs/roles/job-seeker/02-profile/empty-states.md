# Empty States: Job Seeker Profile

> Visual Specifications for Profile Sections

---

## 1. Design Philosophy

A profile is never "Empty". It is "Incomplete".
We do not use "No Data" states. We use "Placeholder" states that mimic the populated state but prompt for input.

**Principle**: "Ghost Data".
Show what the profile *could* look like structure-wise, to encourage filling the gaps.

---

## 2. Component Specifications

### 2.1. The "Add Section" Card
Used when a list (like Experience) has 0 items.

```typescript
interface AddSectionProps {
  section: 'experience' | 'education' | 'projects';
  illustration: IllustrationId;
  title: string;
  subtitle: string;
  ctaLabel: string;
}
```

**Visual Style**:
- **Background**: `var(--color-bg-subtle)`
- **Border**: `1px dashed var(--color-primary-300)`
- **Hover**: `border-color: var(--color-primary-500)`, `cursor: pointer`
- **Icon**: Center aligned, 48px.

---

## 3. Scenario Matrix

### 3.1. Scenario: No Experience
**Context**: New grad or career switcher.

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_briefcase_outline` |
| **Headline** | "Where have you worked?" |
| **Body Copy** | "Showcase your professional history. Internships and freelance work count too!" |
| **CTA Label** | "+ Add Position" |
| **Secondary CTA** | "I have no experience" (Hides section) |

### 3.2. Scenario: No Education
**Context**: User skipped education step.

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_mortarboard_outline` |
| **Headline** | "Add your education" |
| **Body Copy** | "Degrees, bootcamps, and certifications help recruiters verify your background." |
| **CTA Label** | "+ Add Education" |

### 3.3. Scenario: No Skills
**Context**: Critical error (Profile strength 0).

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_tools_color` |
| **Headline** | "What are you good at?" |
| **Body Copy** | "Add at least 5 skills to appear in search results." |
| **CTA Label** | "Browse Skill Tags" |
| **Suggestion** | *Auto-show chips based on Job Title (e.g. Designer -> Figma, Sketch)* |

### 3.4. Scenario: No Portfolio/Projects
**Context**: Optional section empty.

| Component | Value / Spec |
|-----------|--------------|
| **Illustration** | `ill_folder_open` |
| **Headline** | "Projects & Portfolio" |
| **Body Copy** | "A link to your GitHub, Behance, or a personal website goes a long way." |
| **CTA Label** | "+ Add Project" |

---

## 4. Copy Matrix (Localization)

| Key | En-US | Es-ES | De-DE | Fr-FR |
|-----|-------|-------|-------|-------|
| `empty.exp.title` | "Where have you worked?" | "¿Dónde has trabajado?" | "Wo haben Sie gearbeitet?" | "Où avez-vous travaillé?" |
| `empty.exp.body` | "Showcase your history." | "Muestra tu historia." | "Zeigen Sie Ihren Verlauf." | "Montrez votre histoire." |
| `empty.edu.title` | "Add your education" | "Añade tu educación" | "Ausbildung hinzufügen" | "Ajoutez votre formation" |
| `empty.skill.title`| "What are you good at?" | "¿En qué eres bueno?" | "Was können Sie gut?" | "En quoi êtes-vous bon?" |

---

## 5. Accessibility (A11y)

### 5.1. Keyboard Interaction
- The entire "Empty State Card" should be a `<button>` or trigger.
- **Tab**: Focuses the card.
- **Enter**: Opens the "Add Modal".

### 5.2. Screen Readers
- `aria-label`: "Add Experience Section".
- Do not read the placeholder body text if it's purely decorative. Focus on the Action.

---

## 6. QA Checklist

- [ ] **Height**: Does the empty card match the height of a populated card (approx)?
- [ ] **Mobile**: Does the illustration stack above the text on screens < 400px?
- [ ] **Dark Mode**: Is the dashed border visible against the dark background? (Should use `rgba(255,255,255,0.2)`).
