---
paths:
  - "**/*.{tsx,jsx,vue,svelte,astro}"
  - "**/*.{css,scss,sass,less}"
  - "**/*.html"
---

# Frontend standards

- Follow the existing design system: components, spacing, typography, color tokens. Do not introduce a visual redesign when the task is a functional fix.
- Support responsive layouts and verify important screens at relevant widths.
- Maintain accessibility: semantic elements, labels, focus order, keyboard navigation, sufficient contrast, alt text.
- Handle every state: initial, loading, empty, error, success, and stale.
- Avoid duplicated or derived state; keep a single source of truth.
- Prevent unnecessary re-renders and expensive work in render paths.
- Prevent async races: cancel or ignore stale requests, disable double submission, handle unmounts.
- Validate forms on the client for UX and on the server for correctness.
- Never put secrets in client code or public environment variables.
- Check the browser console for errors and warnings.
- A frontend change is not complete because it compiles. Exercise it in a browser.
