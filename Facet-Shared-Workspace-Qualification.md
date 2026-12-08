# Facet shared workspace qualification

## Authority and versions

Facet 0.8.0 is the selected visual reference. Integration package 0.9.4 supplies the common React/Ant Design workspace adapter. The compatibility overlays 0.9.4.1 and 0.9.4.2 do not change the package version or visual authority. The former reapplies canonical primary after Ant Design dark/compact derivation; the latter restores Konnaxion's eight personal theme profiles and adds two Facet choices, retaining stored IDs where possible. Koali Spaces and HomePage are unchanged by 0.9.4.2. See [Ant Design workspace adoption](Antd-Workspace-Adoption).

`registry/appearance.json` is the editable official registry; generated `dist/` is not an edit surface. Brand `#1E6864` remains canonical. Personal presentation choices are not system companion approvals. Five assignments remain unapproved: orgo, ekole, uckk, konstellation, konstellation-light.

## Reproduce central checks

Use Node 20+ from the repository root. The snapshot may omit generated assets or binary reference material:

```bash
npm run build
npm run check
npm run validate
npm test
npm run docs:test
```

| Check | V10 isolated snapshot rerun (2026-12-08) |
|---|---|
| Before generation | `check` failed on stale/missing `dist/preview-data.js`; initial tests 37 pass / 9 fail |
| Build, check, validate | PASS after generation |
| Node tests after generation | 56 pass / 1 fail: `labs/initkoa/baseline/desktop-light-01-home.png` absent |
| Documentation Python suite | 12/12 pass |

Restore the authentic missing historical image from the owner checkout before rerunning the suite; do not manufacture an audit image. The source snapshot result is not a determination that the owner's complete checkout fails. `validate:release` is a separate approval gate; ordinary validation does not grant approval to proposed companions.

## Consumer gate

Review pinned generated workspace assets and receipts; then run the consumer's own locked typecheck, build and real interaction tests. Konnaxion must preserve all ten profile choices, existing preference IDs, routing and business behavior. Check light/dark, three densities, world selection, forms, tables, navigation and mobile drawer; inspect actual profile materials and status colors. Koali Spaces must retain its Space policy resolver, immersive/framed navigation and contextual accent policy. Do not change the selected Facet geometry or central brand to solve a host projection issue.

No Git or publication permission, runtime deployment, consumer WCAG conformance or companion approval follows from this local test result. Source: `CHANGELOG.md`, `package.json`, `docs/antd-workspace-adoption.md`, `docs/quality.md`, `tests/edition.test.mjs`.
