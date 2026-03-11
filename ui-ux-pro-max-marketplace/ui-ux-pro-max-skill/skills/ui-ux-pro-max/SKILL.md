---
name: ui-ux-pro-max
description: >
  Comprehensive UI/UX design analysis and improvement skill. Use when the user
  wants to audit, redesign, or improve the user interface and user experience
  of a web app, mobile app, or component. Covers design systems, accessibility
  (WCAG), responsive layouts, color/typography, component architecture, and
  interaction patterns. Produces actionable recommendations, ASCII wireframes,
  and production-ready HTML/CSS/Tailwind code when applicable.
triggers:
  - "improve UI"
  - "UX review"
  - "design audit"
  - "make it look better"
  - "accessibility"
  - "redesign"
  - "ui-ux-pro-max"
  - "/ui"
  - "/ux"
---

# UI/UX Pro Max Skill

Deliver a professional-grade UI/UX audit and improvement plan (and code, when
requested) for any web or mobile project.

---

## Workflow

Make a todo list for every step below and work through them one at a time.

### 1. Discover the Project

Read the following to understand what you are working with:

- `README.md` and any docs
- Entry point files (e.g. `index.html`, `App.tsx`, `app/page.tsx`)
- Existing design tokens or CSS variables (`tailwind.config.*`, `theme.*`,
  global CSS)
- Routing / page structure

> If the user has pointed you at a specific component or page, focus there
> instead of the whole app.

### 2. Audit Current UI/UX

Evaluate each dimension below and note **findings** (problems or wins):

#### 2a. Visual Hierarchy & Layout
- Is there a clear F-pattern or Z-pattern reading flow?
- Are spacing, grid, and alignment consistent?
- Are primary actions visually prominent?

#### 2b. Color & Contrast
- Check text contrast ratios (target WCAG AA ≥ 4.5:1 for normal text).
- Is color used semantically (error = red, success = green, etc.)?
- Is there a coherent palette with primary / secondary / neutral tokens?

#### 2c. Typography
- Is there a clear type scale (h1–h6, body, caption)?
- Are font families limited (≤ 2 families recommended)?
- Is line-height ≥ 1.5 for body text?

#### 2d. Accessibility (WCAG 2.2 AA)
- Missing `alt` attributes on images
- Focusable elements without visible focus rings
- Form inputs without associated `<label>`
- Missing `aria-label` / `role` on interactive elements
- Color as the only differentiator

#### 2e. Responsiveness
- Does the layout adapt at mobile (< 640 px), tablet (640–1024 px), desktop?
- Are touch targets ≥ 44 × 44 px on mobile?

#### 2f. Interaction & Feedback
- Do buttons / links have hover, focus, and active states?
- Are loading states, empty states, and error states handled?
- Is there appropriate motion (transitions ≤ 300 ms, respect
  `prefers-reduced-motion`)?

#### 2g. Component Consistency
- Are similar UI patterns implemented consistently?
- Are there ad-hoc styles that should use shared components or design tokens?

### 3. Prioritize Findings

Group findings into three tiers:

| Tier | Criteria | Examples |
|------|----------|---------|
| 🔴 Critical | Blocks usability or fails WCAG | No focus management, 1.5:1 contrast |
| 🟡 Important | Degrades experience noticeably | Inconsistent spacing, no hover states |
| 🟢 Enhancement | Polish and delight | Micro-animations, improved empty states |

### 4. Produce the Improvement Plan

Write a concise report:

```
## UI/UX Audit Report

### Summary
<2-3 sentence overview>

### Critical Issues (fix immediately)
1. ...

### Important Improvements
1. ...

### Enhancements (nice to have)
1. ...

### Design Token Recommendations
- Primary color: ...
- Font scale: ...
- Spacing scale: ...
```

### 5. Implement Changes (when asked)

If the user wants code changes:

1. **Design tokens first** — establish CSS custom properties or Tailwind config
   before touching components.
2. **Fix critical issues** — contrast, focus rings, missing labels.
3. **Apply layout improvements** — grid, spacing, responsive breakpoints.
4. **Polish** — hover/active states, transitions, empty/error states.

#### Code style guidelines

- Prefer semantic HTML (`<nav>`, `<main>`, `<section>`, `<article>`, `<button>`
  over `<div>` for interactive elements).
- Use CSS custom properties for all design tokens:
  ```css
  :root {
    --color-primary: #2563eb;
    --color-primary-hover: #1d4ed8;
    --space-4: 1rem;
    --radius-md: 0.5rem;
  }
  ```
- For Tailwind projects, extend `tailwind.config` rather than using arbitrary
  values.
- All interactive elements must have `:focus-visible` styles.
- Add `@media (prefers-reduced-motion: reduce)` guards around animations.

#### ASCII wireframe template (use for layout proposals)

```
┌─────────────────────────────────────────┐
│  HEADER  [Logo]          [Nav] [CTA]    │
├─────────────────────────────────────────┤
│  HERO                                   │
│  ┌─────────────────┐  ┌─────────────┐  │
│  │  Headline       │  │   Image     │  │
│  │  Sub-headline   │  │             │  │
│  │  [Primary CTA]  │  │             │  │
│  └─────────────────┘  └─────────────┘  │
├─────────────────────────────────────────┤
│  FEATURES  (3-col grid on desktop)      │
│  ┌───────┐  ┌───────┐  ┌───────┐      │
│  │  Icon │  │  Icon │  │  Icon │      │
│  │  Title│  │  Title│  │  Title│      │
│  │  Body │  │  Body │  │  Body │      │
│  └───────┘  └───────┘  └───────┘      │
├─────────────────────────────────────────┤
│  FOOTER                                 │
└─────────────────────────────────────────┘
```

### 6. Validate

After making changes:

- [ ] Run any existing linter / formatter (`npm run lint`, `npx prettier --check .`)
- [ ] Test in a browser at 320 px, 768 px, and 1280 px widths
- [ ] Verify contrast ratios with browser DevTools or `npx @accessibility-checker/core`
- [ ] Tab through the page to confirm keyboard navigation works
- [ ] Check `prefers-reduced-motion` by toggling the OS setting

### 7. Commit and Push

```bash
git add <changed files>
git commit -m "Improve UI/UX: <short description of main changes>"
git push -u origin <branch-name>
```

---

## Wrap Up

Provide a final summary to the user:

### What was changed
<bullet list>

### Validation results
1. ✅/‼️ Visual hierarchy & layout
2. ✅/‼️ Color & contrast (WCAG AA)
3. ✅/‼️ Typography
4. ✅/‼️ Accessibility
5. ✅/‼️ Responsiveness
6. ✅/‼️ Interaction & feedback
7. ✅/‼️ Component consistency

### Remaining recommendations
<anything not yet implemented with priority tier>
