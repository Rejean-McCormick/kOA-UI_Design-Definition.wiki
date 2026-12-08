# Application profiles

These profiles translate one design language into domain-appropriate experiences. Technology notes reflect previously reviewed public documentation and manifests, not an exhaustive dependency audit or execution of the six applications. Reverify current branches and package versions before implementation. All additions below are proposals unless explicitly described as part of the observed baseline. No local palette overrides are permitted.

| System ID | Expression | Observed / reported baseline | Enhancement focus |
| --- | --- | --- | --- |
| `orgo` | Operational | Next.js, TypeScript; operational views and inspectors | L1–L2, dense data and workflows |
| `kor` | Mobile | Smartphone interface host; documented Kotlin / Jetpack Compose; brand only; manifests unverified | L1–L2, tactile interaction and accessibility |
| `ekole` | Learning | Python-backed web interfaces; existing brand update | L1–L2, guided learning |
| `uckk` | Campus | Moodle, custom theme and extensions | L1, institution-wide clarity |
| `konstellation` | Cognitive | Astro, Svelte 5, Hyparquet, semantic projections | L1–L3, semantic morphing |
| `konstellation-light` | Lightweight cognitive | HTML/CSS/JS, service-worker file, bubble navigation | L1–L2, low-cost vector interaction |

## Orgo — operational calm

**UI surfaces:** work queues, work-item details, processes, profiles, timelines, forms, offline state and contextual inspectors. Prefer compact stable tables and split views rather than full-screen navigation for every action.

**Technical translation:** React composition and Next.js layouts maintain a persistent shell; CSS Grid/Subgrid and container queries preserve alignment as a side inspector opens; SVG renders process maps; stable IDs and optional View Transitions convey continuity from a work item to its detailed record. Use existing queue/synchronization state as the source of visible status. A new animation library such as Motion for React is optional only if native transitions are insufficient.

**Acceptance:** selection survives inspector opening and closing, keyboard focus returns to the selected item, critical status labels remain readable without color, and queue actions remain usable with animations disabled. Do not change business rules or synchronization guarantees.

## Kor — ambient mobile

**Identity:** Kor is the kOA smartphone interface. Its profile defines mobile layout, interaction and accessibility; it consumes shared UI primitives directly.

**UI surfaces:** mobile context, navigation, alerts and quick actions. Use a stable destination model, safe-area-aware layout, clear touch targets, short sheets and a restrained tactile hierarchy. The supplied Kor specification documents native Kotlin / Jetpack Compose; verify actual Gradle manifests and runtime before applying an adapter.

**Technical translation:** consume generated JSON via Compose Material semantic roles; use native motion, accessibility and haptics APIs. Web projections are separate surfaces. Haptic feedback is opt-in and supplemental. Provide non-gesture alternatives and explicit feedback. Never force crystal blur on low-powered devices.

**Acceptance:** no clipped content at safe-area boundaries, one-handed primary actions, accessible alternative to gestures, correct screen-reader focus, and usable offline/limited-connectivity state where the product supports it.

## Ékole — guided learning

**UI surfaces:** portal, learner activities, teacher tools and progression. Prioritize reading and comprehension; separate learning from administrative density.

**Technical translation:** integrate CSS variables with existing HTML templates; use semantic HTML, native details/dialog elements where appropriate, SVG for learning maps and Web Animations for short transitions. Provide progressive disclosure of instructions and feedback. Canvas may support specialized exercises with an accessible equivalent. Web Components may be useful for repeated independent widgets, not mandatory.

**Acceptance:** activities work without effects, feedback is understandable without color, teacher workflows retain direct access, keyboard and touch work, and focus is not stolen by automated guidance. Never equate animated progress with learning outcomes.

## UCKK — institutional clarity

**UI surfaces:** campus navigation, course landing pages, activities, progress, reports and dashboard blocks. Maintain Moodle workflows and standard affordances.

**Technical translation:** import generated CSS/SCSS into the approved Moodle theme build. Use Mustache and supported renderer/theme extension points for shell and panel styling. Use the JavaScript module/build conventions of the deployed Moodle version; do not assume a particular loader version. Improve course-format layouts and dashboard composition through supported APIs. Keep course content readable, not translucent. Do not fork core merely to achieve an effect.

**Acceptance:** authentication, enrollment, course navigation, grading and access controls remain unchanged; theme remains upgradeable; standard and custom components work with keyboard and assistive technology.

## Konstellation — semantic continuity

**UI surfaces:** semantic projections such as constellation, tree, chronology, matrix and evidence/causality views. Visual forms are alternative representations of objects, not different objects.

**Technical translation:** Svelte 5 reactive state and derived values connect selection to visual state; Spring/Tween, keyed lists, FLIP and crossfade can express re-projection; Astro islands limit hydration to interactive regions where the existing architecture permits. Hyparquet supports selective reading where the data pipeline can exploit it. SVG serves smaller accessible graphs; Canvas or WebGL can be introduced for high-density rendering with keyboard/list alternatives. Web Workers are optional for expensive layout computation. 3D and WebGPU are experiments behind capability checks.

**Semantic morphing contract:** stable entity ID and selection survive a view change; position and color alone do not encode epistemic status; links, provenance, uncertainty and evidence remain explicit. Preserve camera position when helpful, give a reset action and never animate semantic changes misleadingly.

**Acceptance:** entity identity survives projection switches, focus is preserved, legends remain accurate, graph navigation is available without a pointer, and large layouts do not block essential UI interaction.

## Konstellation Light — semantic economy

**UI surfaces:** bubble navigation, selection/recentering, lightweight browser embed, offline status when supported. Preserve the essential visual relationship to Konstellation without importing its full runtime.

**Technical translation:** consume generated CSS and native DOM APIs; use SVG, CSS transitions or Web Animations for bubble changes; maintain stable IDs and bounded visual density. Respect the existing service-worker lifecycle and cache versioning when tokens change. No added framework is needed for the initial adoption; avoid shader-heavy effects.

**Acceptance:** static assets run without a build-time dependency in the consuming app; navigation remains understandable with reduced motion; embed responds to its available width; offline caches do not silently mix releases. Test the existing bubble-count limits and recentring behavior.

## Cross-system prioritization

1. Central colors for registered systems; shared typography, focus, status and base surfaces across all six interfaces.
2. Orgo and Konstellation: pilot operational and cognitive reference components.
3. Ékole and UCKK: adopt with domain-specific content hierarchy and Moodle-compatible theming.
4. Kor: qualify the documented Compose stack and implement native token mapping.
5. Konstellation Light: enforce a lightweight reference budget and visual compatibility.
6. Introduce procedural graphics only where measurable user benefit justifies complexity.

See [Technology stack](Technology-Stack) for the baseline evidence and adoption matrix. The [Technology registry](Technology-Registry) governs recommendations separately from installed dependencies.

## HomePage — public ecosystem gateway

HomePage uses the common Ambient UI contracts without its own chromatic scope. See [HomePage integration](HomePage-Integration).

## Shared implementation

See [Shared style families](Shared-Style-Families) for the new documentary evidence and reuse matrix. The registry records exact archive references.

## Référence propriétaire — snapshot du 7 décembre 2026

Consumer adoption contract, not certification of all apps.

### Consumer adoption and source cohorts

Design Facet 0.8.0 remains selected. Integration release 0.9.1 reviews source snapshots, not installed dependencies or runtime conformance.

| Repository | Cohort | Declared dependencies |
| --- | --- | --- |
| HomePage-initkoa.org | `react18-next14` | next 14.2.35, react 18.2.0, react-dom 18.2.0, typescript 5.9.3 |
| Konnaxion | `react18-antd5-next15` | antd 5.26.2, next 15.5.27, react 18.2.0, react-dom 18.2.0, typescript ^5.9.3 |
| Orgo | `react19-next16` | next 16.3.4, react 19.1.0, react-dom 19.1.0, typescript 5.8.3 |
| Koali-Spaces | `react18-antd5-next15` | antd 5.26.2, next 15.5.24, react 18.2.0, react-dom 18.2.0, typescript 5.9.3 |
| Konstellation | `svelte5-astro7` | @astrojs/svelte 9.0.1, astro 7.3.5, svelte 5.57.1 |
| Konstellation-Light | `semantic-dom` | static DOM |

`registry/style-profiles.json` owns assignment and inheritance; `registry/source-cohorts.json` records source hashes. `registry/appearance.json` alone owns official theme and system colors; the separately governed legacy Koali contextual preference catalog is not an official palette. Each consumer has a small `facet-consumer.json` with profile and release reference, no local palette.

### Staging

Run `npm run build`, then `python scripts/stage-consumer.py --profile konnaxion --output <new-directory>` for local review. For a release candidate supply `--design-ref <40-hex-commit>`; the receipt identifies the declared pin, not a proof of remote content. The tool only writes a new staging directory, never the consumer checkout. Assets are generated copies, not independently editable definitions. Do not activate a candidate before matching the actual immutable commit and qualifying the consumer.

Other application theming is intentionally unchanged. HomePage has integrated Facet; its production build has passed locally, with runtime and visual qualification pending. The next gate for the other hosts is integration of real shell, controls and graph styles. In particular HomePage has a v0.5 bridge, Koali Spaces has an appearance registry and provider, and Konstellation Light has existing Pages and service-worker assets. These must be reconciled, not overwritten.

Documentation publication is a distinct cohort. First qualify the central Wiki with strict mode; then verify actual GitHub repository visibility, content clearance, Pages ownership and commit before generating the pinned consumer workflow.

Source du dépôt : `docs/consumer-adoption.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
