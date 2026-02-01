# CMS & Support Module

> The Static Content Manager

---

## 1. Executive Summary

The **CMS Module** manages "non-app" content like FAQs, Blog Posts, and Legal Docs.
**Integration**: Headless CMS (Contentful/Strapi) wrapper.
**Translation**: Supports localization workflows (sending strings to translation vendors).

---

## 2. Strategic Objectives

### 2.1. Self-Service
- **Goal**: Deflect Support Tickets.
- **Tactic**: "Start typing..." search in Help Center.

### 2.2. Legal Compliance
- **Goal**: ToS Versioning.
- **Constraint**: If ToS changes, all users must re-accept on next login.

---

## 3. Component Architecture

### 3.1. Zone A: Article Editor
**Component**: `WYSIWYG`
- **Lib**: Editor.js.
- **Features**: Embed Image, Video, Code Block.

### 3.2. Zone B: Taxonomy
**Component**: `CategoryManager`
- **Tree**: `Help -> Recruiters -> Billing`.

---

## 4. Data Dictionary

### 4.1. Entity: `HelpArticle`

| Field | Type | Description |
|-------|------|-------------|
| `article_id` | UUID | PK. |
| `slug` | String | `how-to-refund`. |
| `content` | Text | HTML. |
| `locale` | String | `en-US`. |
| `is_published` | Bool | Visibility. |

---

## 5. API Specification

### 5.1. POST /api/admin/cms/publish
Make live.

### 5.2. POST /api/admin/cms/translate
Send to API.

**Request**: `{"target_langs": ["es", "fr"]}`

---

## 6. Frontend State

```typescript
type CMSState = {
  articles: Article[];
  drafts: Article[];
}
```

---

## 7. Business Logic (Cache)

**Rule: CDN Invalidation**
- When Article X is published:
- System triggers `AWS CloudFront Invalidation` for `/help/article-x`.
- Ensures users see the update immediately.

---

## 8. Telemetry

| Event | Props | Why? |
|-------|-------|------|
| `publish_article`| `words` | Content velocity. |
| `view_help` | `slug` | User pain points. |

---

## 9. Accessibility

- **Heading Structure**: Editor must enforce `H1 -> H2` hierarchy.
- **Alt Text**: Required on all image uploads.

---

## 10. Localization

| Key | En-US | Es-ES |
|-----|-------|-------|
| `cms.publish` | "Publish" | "Publicar" |
