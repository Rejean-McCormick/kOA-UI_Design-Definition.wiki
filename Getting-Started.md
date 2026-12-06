# Getting started

## Prerequisites

Use Node.js 20 or newer for generation and testing. No npm dependencies or external assets are required by the reference package. Python 3 is needed for the included preview server command.

## Build and validate

From the main repository root:

```sh
npm run build
npm run validate
npm run check
npm test
```

Launch the browser preview:

```sh
npm run preview
```

Open `http://localhost:8080/examples/`. The preview demonstrates shared surfaces, theme switching, registered system selection, contextual inspectors and opaque mode. It is not a live copy of any application.

## Adopt the tokens

Pin a repository revision or versioned artifact. Import the generated CSS, then the optional reference primitives. For example:

```html
<link rel="stylesheet" href="dist/tokens.css">
<link rel="stylesheet" href="adapters/primitives.css">
<main class="koa-ui" data-koa-system="orgo" data-koa-theme="dark">
  <section class="koa-panel koa-shell">
    <h1>Operations</h1>
    <button class="koa-button koa-primary">Open work item</button>
    <button class="koa-button koa-companion">Explore context</button>
  </section>
</main>
```

Adjust asset paths to the consumer's deployment. Use semantic CSS variables rather than copying color values. A host interface without a system identity consumes the common brand, theme and foundational tokens directly. For non-web environments, consume `dist/tokens.json` using the native platform's theme mechanism.

## Repository reference

| Path | Purpose |
| --- | --- |
| `registry/appearance.json` | Editable appearance authority |
| `scripts/build.mjs` | Generation and validation |
| `dist/tokens.css` | Runtime CSS tokens |
| `dist/tokens.scss` | Sass brand and companion map |
| `dist/tokens.json` | Portable token data |
| `dist/appearance.mjs` | JavaScript appearance resolution |
| `dist/preview-data.js` | Browser preview data |
| `adapters/primitives.css` | Reference UI primitives |
| `adapters/antd.mjs` | Ant Design 5 adapter, where applicable |
| `examples/` | Reference preview |
| `tests/` | Automated checks |

## Change an appearance decision

Edit `registry/appearance.json`, regenerate outputs and run the checks above. Do not edit generated artifacts or create local palette authorities. Proposed colors may be previewed, but `npm run validate:release` must succeed before an approved release. See [Chromatic system](Chromatic-System) and [Governance and releases](Governance-and-Releases).

## Recommended adoption order

1. Inventory the consumer's actual UI stack, component surfaces and constraints.
2. Apply shared tokens and verify baseline readability, focus and interaction.
3. Establish screenshots and performance baselines in both appearance modes.
4. Add restrained materials, contextual panels and motion only where they help.
5. Check the consumer against [Quality and conformance](Quality-and-Conformance).
6. Pin and document the adopted version.

Continue with the [Integration guide](Integration-Guide) for framework-specific examples.

`npm run build` also generates `dist/technologies.json` and `dist/technology-catalog.md`. Edit `registry/technologies.json` to propose technology policy changes. See [Technology Registry](Technology-Registry) and [Technology Adoption Record](Technology-Adoption-Record).
