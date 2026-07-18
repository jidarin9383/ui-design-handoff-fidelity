# UI Design Handoff Fidelity Checklists

## Pre-Design Document Gate

Before creating visual designs, confirm these exist and are specific enough:

- PRD: user, problem, core jobs, non-goals, primary flows, acceptance criteria.
- Tech Spec: target platform, framework, routes/pages, data sources, state ownership, API boundaries, device/runtime constraints.
- Information architecture: screens, navigation, primary actions, empty/error/loading states.
- Content/data states: realistic sample data, long text cases, permissions, limits.
- Design constraints: brand direction, accessibility needs, localization, asset requirements.

If any item is missing, do not proceed to visual design. First create or update the missing product/technical documentation and get alignment.

## App UI Brief Checklist

Before commissioning or generating app UI, collect:

- App type: habit tracker, AI assistant, commerce, finance, fitness, operations tool, etc.
- Target users: beginner, expert, operator, consumer, admin, creator, etc.
- Platform and device: iOS, Android, HarmonyOS, responsive mobile web, tablet, desktop.
- First screens or core flow: login, home, detail, create/edit, settings, checkout, onboarding.
- Primary job to be done: the task users must complete, not just a theme.
- Business constraints: permissions, plan limits, subscriptions, privacy, offline, notification rules.
- Data states: realistic populated state, empty state, loading, error, disabled, success, long text.
- Brand tone: minimal, trustworthy, playful, dense operational, editorial, native-app, etc.
- Non-goals and anti-patterns: what the UI must not become.

Avoid vague briefs like "make a beautiful app". Convert them into concrete jobs, screens, states, and constraints first.

## DESIGN.md Gate

Before generating multiple screens:

- Use an existing brand/design system if available.
- If no brand exists, create or choose a DESIGN.md first.
- DESIGN.md should define palette, typography, spacing, component rules, interaction/motion, voice, and anti-patterns.
- All generated screens must consume the same DESIGN.md; do not let each screen invent a new visual language.

When working with Open Design or similar tools, ask for the active DESIGN.md as part of the handoff package.

## Design Mode Selection

Choose the artifact mode by task:

- `prototype`: high-fidelity single screen or focused flow with HTML/JSX/source artifact.
- `mobile-app`: standard mobile app screens and native-app layout language.
- `mobile-onboarding`: launch, value proposition, login, signup, permissions.
- `dashboard`: dense operational/admin/analytics tools.
- `template`: fast baseline when quality floor matters more than originality.
- `design-system`: when tokens, components, variants, and reusable styles are the deliverable.

Do not generate the whole app at once. Prefer:

1. Core path, 3-5 screens.
2. State coverage: loading, empty, error, success, disabled.
3. Boundary screens: permission denied, network failure, payment failure, plan limit.
4. Component language: buttons, lists, cards, forms, nav, sheets/modals.

## Refinement Workflow

Iterate locally and specifically. Prefer feedback like:

- "Increase task-list density and reduce marketing feel."
- "This CTA looks like a landing page; make it a native toolbar action."
- "Add edit, archive, and share states to the detail page."
- "Reduce nested cards and make the surface hierarchy flatter."
- "Match the active DESIGN.md; remove default purple-blue gradients."

Avoid regenerating from scratch unless the visual direction is fundamentally wrong.

## Three-Stage Implementation Gate

Required order:

1. Static pixel-fidelity implementation with fixed mock data.
2. Real-data integration without redesigning the approved visual structure.
3. Componentization/refactor after visual fidelity and data integration are approved.

Do not merge these phases. In particular, do not componentize first and do not connect stores/repositories before the static screen passes screenshot QA.

## Handoff Package Checklist

Required deliverables:

- `preview.png` or `preview.jpg`: visual acceptance screenshot.
- `assets/hero/`: independent hero images, preferably transparent PNG/WebP when overlayed.
- `assets/images/`: product/place/person/item thumbnails and content images.
- `assets/icons/`: SVG or PNG icons with clear naming.
- `tokens.md` or `design-tokens.json`: colors, typography, spacing, radius, shadows, icon sizes.
- `manifest.md` or `asset-manifest.json`: asset names, dimensions, purpose, and replacement rules.
- Static source artifact: HTML/CSS/JS, React, ArkUI mock, Figma frame, or equivalent editable structure.
- DESIGN.md or equivalent design-system document.

Nice to have:

- Empty/error/loading/long-text states.
- Dark/light variants if relevant.
- Component state table: default, pressed, selected, disabled, error.

## Prompt For Open Design Or Similar Tools

Use this shape when commissioning design work:

```text
Create a mobile app UI artifact, not only a screenshot.
Deliver:
1. Editable/runnable static page source.
2. /assets directory with independent hero images, thumbnails, and icons.
3. tokens.md or design-tokens.json.
4. preview.png for visual acceptance.
5. asset manifest with size, purpose, and usage notes.
6. DESIGN.md or equivalent active design-system document.

The preview is for QA only. Engineering must not have to crop assets out of the preview.
```

## Engineering Handoff Checklist

Before engineering integration, confirm:

- The UI artifact is source/editable, not only image output.
- Assets are independent files, not cropped manually from the preview.
- Tokens are documented and can map to the target stack.
- Component states are specified.
- The static mock can be recreated in the target stack before wiring real data.
- The target framework constraints are known: ArkUI, SwiftUI, React Native, Flutter, Web, etc.

## Fidelity Spec Checklist

Document before coding:

- Reference path and canvas size.
- Target runtime/device size and safe-area assumptions.
- Page background and surface colors.
- Typography scale: title, section title, item title, body, label.
- Spacing: page margins, module gaps, card padding, row gaps.
- Major component dimensions: hero, stats, list rows, buttons, bottom nav, sheets.
- Asset requirements: source file, intended size, crop/fit mode.
- Icon requirements: asset name, size, stroke/weight, selected/unselected colors.
- Acceptance states: empty, populated, error, selected, expanded, scrolled.

## Static Implementation Rules

- Use fixed mock data.
- Do not read or mutate repositories, stores, sessions, auth, notifications, AI, payments, or network.
- Keep a visible switch or separate route to enter/exit the fidelity mock.
- Prefer stable assets over text glyphs for icons.
- Use stable dimensions for fixed-format controls.

## Security And Privacy Gate

For real app UI:

- Do not include API keys, tokens, credentials, or real user data in prompts, artifacts, or screenshots.
- BYOK/API settings must use environment variables or secure settings, not repository files.
- Login, payment, profile, health, finance, and personal-data flows must include privacy, permission, error, and boundary states in the brief.
- Generated UI artifacts are not security implementations. Engineering still needs auth, authorization, input validation, XSS/CSRF protections where relevant, server-side validation, rate limits, and log redaction.

## Screenshot QA Order

Compare in this order:

1. Structure: major regions, vertical rhythm, visible first viewport.
2. Assets: hero, images, icons, cropping, transparency.
3. Spacing: margins, component padding, row heights.
4. Typography: font size, weight, line height, truncation.
5. Components: buttons, cards, nav, sheets, selected states.
6. Polish: shadows, borders, dividers, color balance.

## QA Log Template

```md
# Screen Fidelity QA

Reference:
- path:
- size:

Implementation:
- screenshot:
- device/runtime:

P0:
- [ ] Issue, expected, actual, fix direction.

P1:
- [ ] Issue, expected, actual, fix direction.

P2:
- [ ] Issue, expected, actual, fix direction.

Next screenshot target:
- filename:
```
