# Crane International Academy — Digital Experience Preview

**Maintainer:** LX Obsidian Labs  
**Project type:** Institutional website redesign preview  
**Status:** Preview / not approved for official launch  
**Last documentation review:** 21 December 2026

This repository contains an independent redesign preview for Crane International Academy (CIA). It is intended to improve programme discovery, admissions guidance and access to institutional information. It does **not** replace or modify the existing official CIA website.

> **Publication boundary:** This preview is not an official admissions system. Programme categories are illustrative until confirmed against the current prospectus. The preview does not collect student applications or personal information.

## Quick links

- [Documentation index](docs/DOCS_INDEX.md)
- [Product specification](docs/PRODUCT_SPEC.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Implementation status](docs/IMPLEMENTATION_STATUS.md)
- [Security and privacy](docs/SECURITY_AND_PRIVACY.md)
- [Testing and acceptance](docs/TESTING_AND_QUALITY.md)
- [Preview notes](docs/PREVIEW.md)

## Current experience

The inspected home page includes:
- A responsive institutional landing page and primary navigation.
- Introductory information about the academy.
- Illustrative programme categories: Business Studies, Engineering Studies, Information Technology, Education & Development, Hospitality & Tourism and Occupational Skills.
- Admissions guidance that directs prospective students to the existing official website.
- Campus-support messaging that deliberately avoids publishing unverified addresses or contacts.
- Attribution to LX Obsidian Labs.

These are source-inspected UI elements, not evidence of an approved institutional publication or live admissions workflow.

## Technology and runtime

The repository includes:
- Next.js 15.5, React 19 and TypeScript.
- Tailwind CSS 4 and the Tailwind PostCSS integration.
- A `worker.mjs` preview-serving path described in [Preview notes](docs/PREVIEW.md).

The repository has both a Next.js application manifest and a separate Worker preview implementation. Treat them as distinct execution paths until their relationship and intended deployment source are formally reconciled.

### Local development

Requires a compatible Node.js runtime and npm.

```bash
npm install
npm run dev
npm run lint
npm run build
```

The commands are declared in `package.json`; successful execution has not been established by this documentation update.

## Official information and approvals

Before publication, the academy must approve:
- Current programme names, availability, accreditation and entry requirements.
- Fees, application procedures, intake dates and campus contact details.
- Institutional logo, photography, prospectus and handbook rights.
- The final visual identity and all claims made on the site.

Use the existing [official CIA website](https://ciacademy.co.za/) for current verified institutional information until approval is recorded.

## Release truth

The preview note records that Cloudflare accepted a Worker deployment in November 2026, but independent HTTP and visual verification remain outstanding. A configured or accepted deployment is not proof of a production-ready or officially approved site.

No student authentication, admissions database, payment processing, custom-domain cutover or automated production deployment is claimed.

## Ownership and attribution

Website redesign implementation and engineering documentation: **LX Obsidian Labs**. Institutional names, programme information, marks and photographs remain subject to CIA approval and applicable rights. No licence for third-party institutional materials is implied.
