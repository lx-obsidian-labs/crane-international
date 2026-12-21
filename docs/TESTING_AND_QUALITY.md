# Testing and Quality Plan

**Status:** Acceptance plan; test execution not yet recorded.

## Automated checks

The root manifest declares:
- `npm run lint` — ESLint.
- `npm run build` — Next.js production build.

Run these in a clean environment using the repository lockfile. Record the commit SHA, runtime versions, command, exit status and relevant output. Do not infer passing tests from the presence of scripts.

## Functional checks

- Main navigation links reach the intended sections.
- Admissions CTA opens the approved official destination.
- Programme labels and copy match the approved catalogue.
- No placeholder campus details are presented as verified facts.
- External links use safe target/rel attributes.
- All responsive breakpoints remain usable.

## Accessibility checks

- Keyboard-only navigation and visible focus.
- Semantic heading order and landmarks.
- Descriptive link text and accessible names.
- Sufficient text and control contrast.
- Zoom/reflow and reduced-motion behavior.
- Screen-reader review of navigation and content sections.

## Release evidence

Before release, attach:
- Reviewed commit SHA.
- Lint/build results.
- Route and link smoke-test results.
- Mobile/browser test matrix.
- Accessibility findings and remediation.
- Institutional content and asset approval.
- Deployment verification and rollback instructions.
