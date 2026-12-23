# Source review — 23 December 2026

**kOA-UI_Design-Definition — Facet selected visual 0.8.0; repository integration 0.9.4**

The registry-backed shared style and consumer review remain distinct from visual selection or consumer deployment.

## Scope

Documentary reconciliation of the 23 December 2026 SmartDump. Historical results retain their dates; source presence does not imply a test run, admission or activation.

## Source observations

- design-selection.json records Facet 0.8.0 selected for visual direction and integration package 0.9.4. Older 0.9.0 family documentation is historical contract context, not a newer package.
- registry/appearance.json is the color authority, and registry/style-profiles.json owns membership and inheritance. Scoped .koa-facet primitives are reused through bounded adapters; host navigation, business state and permissions stay with applications.
- The consumer-review source reads immediate child root facet-consumer.json declarations, validates central registry/selection and consumer declarations, and reports issues. A declaration is not deployment qualification.
- Consumer deployment is recorded as not performed; companion mappings remain proposed. Do not promote compatibility overlays or create separate color authorities without the declared gate.

## Owner repository sources

| Repository-relative file | SHA-256 of captured source |
|---|---|
| `design-selection.json` | `5ae995dd1a114407963d1c6134a05b1538871c99cd192cfe3592779570371573` |
| `package.json` | `6fa3628ce32a9eda9c427a3cbdb48fa1c7721e67df39ca907aaee01ded623e45` |
| `docs/shared-style-families.md` | `44b570597ca23c575196c83fabfa0bcc3a38a468794f74eaade08d4cc86bdfc8` |
| `scripts/review-consumers.mjs` | `fc8a1a99f689373e1d77fb9720c7d40602a800abe661c7dffbe7f0cb00c29c4c` |
| `registry/style-profiles.json` | `5f3ccc7978c012ed2c11731872961a69276f4b981d752fc405ac42081f33d197` |

## Wiki navigation

- [Home](Home)
- [Shared Style Families](Shared-Style-Families)
- [Consumer Adoption](Consumer-Adoption)
- [Governance and Releases](Governance-and-Releases)

## Limits of this update

This page reflects supplied snapshots, not live GitHub. The 32 wiki pages excluded from the SmartDump by its security policy are not reconstructed. No product test, build, database access, publication, contract change or index mutation was performed for this page.
