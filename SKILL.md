---
name: ui-design-handoff-fidelity
description: Enforce a UI design handoff workflow that requires assets, tokens, static fidelity mocks, and device/screenshot QA before engineering integration. Use when designing or implementing app/web UI from references, Open Design/Figma/Stitch outputs, screenshots, visual directions, or when the user asks for 1:1 UI recreation, design assets, tokens, handoff packages, or pixel fidelity.
---

# UI Design Handoff Fidelity

## When This Triggers

Use this skill for UI design tasks where the output must become real product UI, especially when:

- The user provides or asks for a design reference, visual direction, screenshot, Figma/Open Design/Stitch artifact, or landing/app UI.
- The user asks for "1:1", "pixel perfect", "还原设计稿", "真机 QA", "assets", "tokens", or "handoff".
- A design artifact might otherwise be only a PNG/JPEG preview.

## Core Rule

Do not treat a JPEG/PNG preview as the final design handoff.

Do not start design work without a clear PRD and technical context. If PRD, Tech Spec, information architecture, target platform, or engineering constraints are missing, stop design execution and first produce or request those documents.

The handoff must include:

- `preview` screenshot for visual acceptance.
- `assets/` with hero images, product images, thumbnails, icons, logos, and other non-code visuals.
- `tokens` documenting colors, typography, spacing, radius, shadows, icon sizes, and component states.
- A static UI artifact or mock implementation before real data integration.
- Screenshot QA comparing reference vs implementation.

## Workflow

0. **Verify product and technical documents**
   Confirm there is a clear PRD and technical document/spec. Design must be driven by product requirements, target users, platform constraints, data states, and engineering boundaries. If these are missing or vague, create/update the documents first; do not generate visual design yet.

1. **Freeze one visual source**
   Pick one reference as the source of truth. If text specs conflict with the image, image wins for visual details; PRD/Tech-Spec wins for business semantics.

2. **Demand a real handoff package**
   For Open Design/Figma/Stitch or image-generation work, ask for source/artifact files, assets, tokens, and a preview. Do not accept a single screenshot as sufficient.

3. **Select the right design mode**
   Choose a mode that matches the artifact: mobile app, onboarding, dashboard, prototype, template, or design-system work. Do not ask for a full app in one generation when a core flow or single screen is the right scope.

4. **Write or select DESIGN.md**
   Confirm the active design system before generating screens. If brand/design language is missing, create or choose a DESIGN.md first; do not let each screen invent its own palette, typography, spacing, components, motion, and anti-patterns.

5. **Write a fidelity spec**
   Before implementation, document canvas, safe areas, colors, typography, spacing, major component dimensions, icon requirements, image assets, and acceptance states.

6. **Stage 1: build static pixel-fidelity first**
   Create a static mock page/screen with fixed data. Do not read stores, repositories, network, auth, AI, payments, or notifications. The only goal is matching the frozen reference.

7. **Run screenshot QA**
   Capture implementation screenshots on the target runtime/device. Compare against the frozen reference in this order: structure, spacing, typography, components, assets/icons, then fine polish.

8. **Iterate with a QA log**
   Track issues by priority. Fix P0 visual blockers before integrating real data.

9. **Stage 2: integrate real data**
   Only after static fidelity passes, replace mock data with real state. Do not redesign while connecting data. If real data creates overflow or missing states, update the fidelity spec and QA log before changing UI.

10. **Stage 3: componentize and refactor**
   Only after static fidelity and real-data integration pass, split components and clean architecture. Componentization must preserve the approved visual output; do not refactor and redesign in the same step.

## Hard Gates

Stop and raise the issue if:

- PRD, Tech Spec, platform constraints, or target data states are missing.
- The design handoff lacks independent image/icon assets.
- Tokens are missing or colors/sizes are only implicit in a screenshot.
- The implementation is being connected to business state before static fidelity is approved.
- Componentization/refactoring starts before static fidelity and real-data integration are approved.
- Icons are temporary text glyphs instead of stable vector/PNG/icon components.
- Device screenshots show text truncation, overlap, cropped hero images, or bottom navigation covering primary actions.

## References

For detailed checklists, read `references/checklists.md`.
