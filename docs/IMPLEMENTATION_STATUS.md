# Implementation Status

**Review date:** 21 December 2026  
**Evidence boundary:** Selected source files and repository documentation inspected; no build, test, HTTP smoke test or visual test was executed in this review.

| Capability | Status | Evidence / limitation |
|---|---|---|
| Home page and navigation | Implemented in source | `src/app/page.tsx` |
| Programme category cards | Implemented in source | Six illustrative categories; explicitly pending prospectus verification |
| Admissions guidance | Implemented in source | Links to existing official CIA website |
| Campus information | Content intentionally deferred | No unverified address or contact details published |
| Next.js development/build scripts | Declared | `package.json`; execution not verified |
| Worker preview | Documented as deployed | `docs/PREVIEW.md` records Cloudflare acceptance; independent HTTP/visual checks outstanding |
| Student applications and accounts | Not implemented / not claimed | No application data collection in current preview description |
| Payments and student records | Not implemented / not claimed | No such workflow evidenced |
| Institutional content approval | Pending | Written CIA approval required |
| Brand and image rights | Pending | Confirm before official publication |

## Verification still required

- Install from the committed lockfile and run lint/build.
- Reconcile Next.js and Worker execution paths.
- Test all routes and external links.
- Perform mobile, keyboard and screen-reader checks.
- Run an HTTP smoke test and visual review against the preview deployment.
- Obtain institutional approval for content, identity and publication.
- Record the reviewed commit SHA and exact CI evidence before changing any status to Verified or Released.
