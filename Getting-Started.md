# Getting started — Facet

**Selected visual design: 0.8.0. Shared integration package: 0.9.4.** These are distinct decisions: a selected design is not a deployed consumer release. Use the central design repository; no consumer-specific palette or old laboratory overlay should replace the reference.

## Local design and validation

From the repository root with Node and Python available:

```bash
npm run build
npm run validate
npm run check
npm test
npm run lab
```

| Script | Actual declared action |
|---|---|
| `build` | Build appearance tokens, technology registry, style profiles, workspace compatibility |
| `validate` | Validate those registries and workspace compatibility |
| `check` | Check generated outputs against authority |
| `test` | Node test runner (`tests/*.test.mjs`) |
| `lab` | Start lab server; selected reference is the default entry |
| `validate:release` | Separate release validation of appearance, technology and profile registries |

`registry/appearance.json` owns color roles; `registry/style-profiles.json` owns reuse families and scope assignment; `registry/technologies.json` owns technology policy. Consumer dependencies and actual runtime qualification are independent. All five companion mappings remain proposed.

## Local documentation projection

Python 3.12 is the CI reference; install the pinned parser dependency only in the intended environment:

```bash
python -m pip install -r documentation/requirements.txt
npm run docs:test
npm run docs:preview
npm run lab
```

Open `http://127.0.0.1:8080/documentation/preview/` using the local server's actual URL. The preview uses the example Wiki, not the latest remote content. For a real local Wiki, use the `documentation/engine/build.py` invocation in [Facet Documentation](Facet-Documentation). Strict validation must succeed before publication. Wiki Markdown is editorial authority; generated site files are disposable projections.

## Choose the right consumer path

- [Facet Design](Facet-Design) defines the selected visual behavior.
- [Consumer Adoption](Consumer-Adoption) and [Ant Design Workspace Adoption](Antd-Workspace-Adoption) cover shared implementation.
- [Facet Documentation](Facet-Documentation) covers independent Wiki sources and gated Pages publication.
- [Design Lab](Design-Lab) retains historical experiments, not alternative production defaults.

Sources: `README.md`, `package.json`, `docs/facet-documentation.md`, `docs/antd-workspace-adoption.md`. The commands are source-declared, not a claim of current installation or test execution.
