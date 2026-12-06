# kOA Ambient UI

**One visual identity. Multiple systems. Context-aware interfaces.**

kOA Ambient UI is a framework-independent design language and reference implementation for the kOA ecosystem. It combines Ambient Futurism, restrained crystal materiality, architectural geometry, semantic motion and contextual interaction into a shared visual and behavioral contract.

The design is intended to make complex systems feel calm, precise, legible and continuous. It is not a universal application framework or a requirement to replace existing frontends.

## Core commitments

- **Permanent brand identity:** `#1E6864` is the ecosystem-wide brand color.
- **Central appearance authority:** `registry/appearance.json` is the single editable source for colors and foundational tokens. All consuming applications use versioned generated artifacts.
- **Chromatic pairing:** independently themed systems pair the brand with a companion color, conceptually aligned with Kin City. Proposed assignments must be verified before approval.
- **Digital materiality:** mineral work surfaces, restrained crystal overlays, raised content and localized luminous state cues.
- **Semantic motion:** transitions explain continuity, relationships and state changes rather than decorate the interface.
- **Contextual interaction:** stable primary navigation and tools that emerge when relevant, without hiding essential functionality.
- **Accessible progressive enhancement:** opaque, keyboard-operable and reduced-motion alternatives are foundational, not optional.

## Ecosystem scope

| Interface | Design expression |
| --- | --- |
| Orgo | Operational calm |
| Kor | Ambient smartphone interface |
| Ékole | Guided learning |
| UCKK | Institutional clarity |
| Konstellation | Semantic continuity |
| Konstellation Light | Lightweight semantic exploration |

The application profiles and the chromatic registry have different scopes. The smartphone interface is documented as an interaction profile, not a palette entity.

## Architecture

```mermaid
flowchart TD
    A[Canonical appearance registry] --> B[Deterministic generator]
    B --> C[CSS and SCSS]
    B --> D[JSON and JavaScript]
    C --> E[Web and theme integrations]
    D --> F[Native and desktop integrations]
    E --> G[Application-specific UI]
    F --> G
```

Applications retain ownership of data, authorization, domain logic, workflows and state. The design system defines appearance and interaction contracts; it is not a runtime service for those application responsibilities.

## Wiki contents

- [Getting started](Getting-Started)
- [Design language](Design-Language)
- [Chromatic system](Chromatic-System)
- [Application profiles](Application-Profiles)
- [Integration guide](Integration-Guide)
- [Governance and releases](Governance-and-Releases)
- [Quality and conformance](Quality-and-Conformance)

- [Technology stack](Technology-Stack)
- [Technology registry](Technology-Registry)
- [Rendering architecture](Rendering-Architecture)
- [Motion architecture](Motion-Architecture)
- [Spatial UI architecture](Spatial-UI-Architecture)
- [Digital materials](Digital-Materials)
- [Progressive enhancement](Progressive-Enhancement)
- [Technology adoption record](Technology-Adoption-Record)

## Technology governance

`registry/technologies.json` is the canonical policy inventory, independent of appearance. It distinguishes inherited observations from recommendations and experiments. Generated catalog entries specify targets, design purpose, fallback and adoption gates. No new frontend runtime dependencies are installed.

## Current status

This wiki documents repository version **0.4.0**, a working reference implementation and proposed specification. Kin City mappings remain unverified; companion colors are proposed, not official. The release gate requires approved mappings. Existing applications have not been certified against the specification. Technology profiles reflect reviewed public material and must be revalidated before adoption.
