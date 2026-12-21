# Release and Operations

**Status:** Preview deployment notes exist; production operations are not approved.

## Current preview

`docs/PREVIEW.md` records a Cloudflare Worker preview URL and a deployment accepted in November 2026. Independent HTTP and visual verification were outstanding in that note.

## Before official release

1. Obtain written approval for the content, visual identity, assets and domain.
2. Reconcile Next.js and Worker deployment paths and identify the canonical source.
3. Run lint, build and functional/accessibility checks.
4. Verify the production hostname, TLS, security headers and external links.
5. Confirm monitoring, support owner, incident process and rollback.
6. Publish only after the academy approves the release.

## Rollback

Document the previous known-good deployment identifier and a tested rollback procedure before promoting a new version. Do not treat a successful upload/deployment acceptance as a completed smoke test.
