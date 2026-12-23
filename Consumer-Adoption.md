# Consumer adoption and source cohorts

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** registry/appearance.json is the color authority, and registry/style-profiles.json owns membership and inheritance. Scoped .koa-facet primitives are reused through bounded adapters; host navigation, business state and permissions stay with applications. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


Design Facet 0.8.0 remains selected. The 0.9.1 cohort review is historical. The owner source documents integration release 0.9.4 with source candidates for Konnaxion and Koali Spaces using a shared typed Ant Design adapter. These are source integrations, not runtime conformance.

| Repository | Cohort | Declared dependencies |
| --- | --- | --- |
| HomePage-initkoa.org | `react18-next14` | next 14.2.35, react 18.2.0, react-dom 18.2.0, typescript 5.9.3 |
| Konnaxion | `react18-antd5-next15` | antd 5.26.2, next 15.5.27, react 18.2.0, react-dom 18.2.0, typescript ^5.9.3 |
| Orgo | `react19-next16` | next 16.3.4, react 19.1.0, react-dom 19.1.0, typescript 5.8.3 |
| Koali-Spaces | `react18-antd5-next15` | antd 5.26.2, next 15.5.24, react 18.2.0, react-dom 18.2.0, typescript 5.9.3 |
| Konstellation | `svelte5-astro7` | @astrojs/svelte 9.0.1, astro 7.3.5, svelte 5.57.1 |
| Konstellation-Light | `semantic-dom` | static DOM |

`registry/style-profiles.json` owns assignment and inheritance; `registry/source-cohorts.json` records source hashes. `registry/appearance.json` alone owns official theme and system colors; the separately governed legacy Koali contextual preference catalog is not an official palette. Each consumer has a small `facet-consumer.json` with profile and release reference, no local palette.

## Staging

Run `npm run build`, then `python scripts/stage-consumer.py --profile konnaxion --output <new-directory>` for local review. For a release candidate supply `--design-ref <40-hex-commit>`; the receipt identifies the declared pin, not a proof of remote content. The tool only writes a new staging directory, never the consumer checkout. Assets are generated copies, not independently editable definitions. Do not activate a candidate before matching the actual immutable commit and qualifying the consumer.

Other application theming is intentionally unchanged. HomePage has integrated Facet; its production build has passed locally, with runtime and visual qualification pending. Host integration is scoped: HomePage Gateway 0.9.3.1 has an owner-reported successful local build, shared assets 0.9.2, and is closed by owner decision; runtime/publication gates remain distinct. Konstellation Light retains its existing Pages and service-worker assets. Konnaxion and Koali Spaces have source candidates, not full runtime qualification. Preserve each host’s existing providers and business rules.

Documentation publication is a distinct cohort. First qualify the central Wiki with strict mode; then verify actual GitHub repository visibility, content clearance, Pages ownership and commit before generating the pinned consumer workflow.

## Central Wiki projection

The Design Definition Wiki mirrors normative specifications from `docs/`. Run `python scripts/stage-wiki.py --output <new-directory>` and review the generated canonical pages against the Wiki before updating it. The Wiki Home, navigation and historical editorial pages remain separately maintained. Other product Wikis remain their respective editorial sources.


## Current workspace overlays

| Overlay | Scope | Gate |
|---|---|---|
| 0.9.4 | Shared typed Ant Design workspace adapter | Source integration only |
| 0.9.4.1 | Canonical primary restored after derivation; consumer receipts updated | Consumer validation separately required |
| 0.9.4.2 | Eight Konnaxion personal profiles restored, two Facet profiles added | New host projection requires fresh validation and visual review |

The package version stays 0.9.4 and the visual selection stays 0.8.0. HomePage is unchanged. See [Ant Design workspace adoption](Antd-Workspace-Adoption) and [Facet Shared Workspace Qualification](Facet-Shared-Workspace-Qualification).
