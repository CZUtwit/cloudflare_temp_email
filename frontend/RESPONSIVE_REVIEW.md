# Frontend responsive review

## Scope

This pass focuses on responsive presentation and interaction feedback for the existing Vue 3 + Naive UI frontend. It preserves the existing routes, API requests, validation, state management, and business actions.

## Findings addressed

1. The application shell used fixed `100vh` heights for its main content wrappers. Long pages and admin forms could feel constrained by the viewport height. The shell now uses a natural document flow with a viewport-sized minimum height.
2. The original responsive rules were concentrated around the 640px breakpoint. The new responsive layer adds tablet, mobile, and narrow-phone breakpoints, fluid spacing, and safer minimum-width behavior for nested page content.
3. Tab navigation, admin data tables, and long text can exceed a narrow viewport. Tabs now support horizontal touch scrolling, tables scroll within their own region, and long content can wrap without widening the page.
4. Fixed-width dialogs and drawers need viewport constraints on mobile. Their maximum widths/heights are now bounded by the available viewport.
5. Button hover feedback could remain visually active on touch devices. Hover animation is now limited to fine-pointer devices; pressed, keyboard-focus, disabled, and touch-target states have been refined.

## Files changed

- `src/App.vue` — app-shell sizing and normal document flow.
- `src/main.js` — loads the responsive style layer.
- `src/styles/neo-brutalist.css` — button interaction states.
- `src/styles/responsive.css` — new global responsive rules.

No API, routing, store, data model, or business component logic was changed.

## Suggested viewport checks

- Desktop: 1440px and 1280px wide.
- Small laptop/tablet: 1024px and 768px wide.
- Phone: 390px and 360px wide; optionally 320px for the narrowest layout.
- Verify header navigation, address controls, inbox list/reader, tabs, forms, dialogs, data tables, and multi-action buttons.

## Validation status

- CSS syntax parsing: passed for both `neo-brutalist.css` and `responsive.css`.
- Production build and Vitest suite: not run in this environment because package installation timed out before dependencies were available.
- A browser-level visual pass is still recommended after importing the project into the normal development environment.
