---
name: frontend-design
description: Guidance for intentional UI design, visual hierarchy, and component-library alignment when building new UI or reshaping an existing one.
license: Complete terms in LICENSE.txt
---

# Frontend Design

## Component Library & Design System First

- Inspect `package.json` and existing theme files before writing UI.
- **Theme, don't fight**: When a UI library is installed (e.g., Ant Design, MUI, shadcn/ui, Radix, Mantine, Chakra), express visual identity through its native theme/token system (e.g., AntD `ConfigProvider` / `theme.token`, MUI `createTheme` / `sx`, CSS variables) rather than overriding internal selectors or rebuilding standard controls (forms, tables, modals, selects, toasts).
- Compose the library's layout, spacing, and typography primitives to keep interaction idioms and density consistent; build custom components only for domain-specific patterns the library does not cover.
- Without a UI library, define a compact token set first: semantic color roles, typography scale, spacing scale, border radius, and elevation.

## Visual Hierarchy & Layout

- Ground aesthetic direction, information density, and tone in the product's domain and primary user workflow. Explicit brief or brand rules always take precedence.
- Spend boldness in one place: establish one clear focal point per view and keep surrounding chrome quiet.
- Treat structure as information: use borders, dividers, elevation, badges, and numbering only when they encode grouping, hierarchy, or a true sequence—never as decoration.
- Use 1–2 typefaces with a clear type scale, intentional weight contrast, and comfortable line measure.

## Avoid Generic AI Defaults

Unless explicitly requested by the brief or existing design system, avoid:
- Chopping unrelated content into identical rounded cards with uniform soft shadows or decorative gradient washes.
- Tracked-out ALL-CAPS eyebrow labels above every heading, `01 / 02 / 03` markers on non-sequential items, `→` on every button/link, or accenting a single word in a headline as a stylistic crutch.
- Blanket hover lifts on every card or fade-and-slide-up entrances on every section.

## Interaction, States & UX Copy

- Cover all interactive states: default, hover, focus-visible, active, disabled, loading, empty, and error.
- Use motion to clarify state transitions and user actions (expand, confirm, reorder); use non-triggered motion sparingly (at most one orchestrated focal moment).
- Write copy in the user's vocabulary, not system internals ("Notifications", not "Webhook config"). Use sentence case, active-voice CTAs, and consistent action-to-feedback labels ("Publish" → "Published").
- Make error and empty states actionable: state clearly what happened and the next step, without apology or filler.

## Quality Floor & Verification

- Build in responsive layouts, WCAG contrast, keyboard navigation with visible focus rings, and `prefers-reduced-motion` by default.
- When a live preview is available, visually inspect the rendered UI in the browser and remove any element or decoration that does not serve the user's task.
