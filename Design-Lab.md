# kOA Ambient UI Design Lab

> Historical v0.6 study. Facet is now selected; see [Facet design](Facet-Design). Six workshops and archived alternatives remain research only.

**One language. Five laboratories.** Version 0.6.0 is an experimental visual workspace, not a production redesign. The existing reference contracts remain those carried forward from v0.5.0. No consumer repository, installation or deployment is changed by this package.

## Run

From the repository root, use `npm run lab` (Node 20+; no npm install needed), then open `http://127.0.0.1:8080/labs/`. Alternatively open `labs/index.html` directly in a browser. The lab is plain HTML, CSS, SVG and JavaScript, deliberately independent from the consumer's frontend framework. The server is loopback-only. Stop it with Ctrl+C. The original catalogue is still at `/showcase/`.

| Lab | Status | Scope |
|---|---|---|
| initkoa | Active pilot | Gateway, connections, reading, optical material bench, actual v0.5 visual audit |
| konnaxion | Starter | Collaborative context and shared surfaces |
| orgo | Starter | Operational selection and contextual inspector |
| konstellation | Starter | Semantic instrument and object identity |
| konstellation-light | Starter | Lightweight semantic exploration |

Every directory includes its own brief, config, entry page and a place for experiment records. Starter screens use illustrative content only. No technical stack or business integration is prescribed for them. Konnaxion has no confirmed companion in the appearance registry; it uses the universal brand fallback. Orgo and both Konstellation labs use their existing proposed system scopes. Neither a lab nor a host adds a palette entry.

## Review workflow

1. Open initkoa and compare `Flat / baseline-like`, `Crystal` and `Prismatic` with the same content. The flat preset is a control specimen, not the exact v0.5 production site; the actual baseline is separately linked.
2. Compare faceted and soft geometry, field intensity, light/dark, opaque, grayscale, and motion on/off. The phone frame is a responsive container test; use a real device or Playwright viewport for device conformance.
3. Explore the same object in Connections map/list, use keyboard selection, search, and the reading surface. In Materials, vary optical distortion on the grid specimen only.
4. Enter a review decision and notes. Export the JSON and store it in the lab's `experiments/` directory. Export does not change registry or production contracts.
5. Compare promising candidates across other lab folders, including in grayscale. Do not promote an effect merely because it looks futuristic on one screen.

## Shared files and boundaries

- `catalog.json`: lab directory metadata, not a palette or technology registry.
- `shared/lab.css`: experimental visual grammar, all chromatic values derived from `dist/tokens.css`; generic white/black alpha used for highlights and shadows.
- `shared/lab.js`: shared interactive harness, local theme preference, review export.
- `<lab>/config.js`: illustrative scenario content and optional existing palette scope only.
- `initkoa/baseline/`: selected actual v0.5 screenshots and an aggregate report; not part of the production assets.

Do not import `labs/shared/` into a consumer as a stable contract. Promote selected primitives through review into `registry/appearance.json`, `components/`, `adapters/`, and `docs/` only when needed, keeping the existing palette authority and technology evidence rules. The release gate remains unchanged.

## initkoa pilot

The pilot includes Gateway, Connections, Reading, and Materials. The other four labs are intentionally prepared as concept scaffolds, without new stack commitments. See the repository’s `labs/initkoa/README.md` for experiments and promotion criteria. The actual v0.5 audit is included in the repository; the wiki does not duplicate its screenshots.
