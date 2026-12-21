# Architecture — Crane International Academy Preview

**Status:** Source-informed architecture note; runtime verification outstanding.

## 1. Repository components

The inspected repository contains:
- `src/app/` — Next.js App Router application.
- `src/components/` — reusable interface components.
- `src/lib/` — application utility modules.
- `worker.mjs` — separate Worker preview implementation.
- `package.json` — Next.js development, build, start and lint scripts.

The preview note describes the Worker path as serving dependency-free responsive HTML, shared CSS, server-side catalogue search, programme/campus detail routes, admissions guidance, student links, a printable prospectus and a 404 page.

## 2. Execution paths

Two paths are present and must not be conflated:
1. **Next.js path:** local application development and build via the root npm scripts.
2. **Worker preview path:** a standalone `worker.mjs` implementation described in `docs/PREVIEW.md`.

The authoritative deployment source, parity between these paths and the release promotion process must be confirmed before production changes.

## 3. Data and external dependencies

The preview note states that the Worker path does not collect application data. The home page directs visitors to the official CIA website for admissions and current information.

No database, authentication service, payment provider or admissions API is established by the inspected home page and preview note.

## 4. Trust boundaries

- Public visitors can view the preview.
- Institutional facts are external inputs and require CIA approval.
- External official-site links are outside this repository's control.
- Deployment configuration and secrets must remain outside committed source.

## 5. Architecture decisions required

- Select and document one canonical production build/deployment path.
- Define how institutional content is reviewed and updated.
- Decide whether future forms are out of scope or require an approved backend.
- Define rollback, monitoring and incident ownership before official launch.
