# Accord Project dependency maintenance

> Dependency snapshot: **2026-09-13**. This page describes the npm package release order and the downstream repository upgrade order. Arrows in the diagram mean **release/update this prerequisite before the consumer**.

## Current status

The latest stable npm packages do **not** currently form one installable Concerto 5 stack:

- The Concerto monorepo has published its eight packages at `5.0.0`, and `@accordproject/concerto-metamodel@3.17.0` is compatible with them.
- `@accordproject/concerto-codegen@6.2.0` still requires Concerto Core, Util, and Vocabulary `^4.2.0`.
- The Markdown packages at `1.0.1` still require Concerto `^4.1.x`.
- `@accordproject/cicero-core@2.1.1` pins Concerto Core and Util `4.1.4`.
- `@accordproject/template-engine@4.2.1` pins Codegen `4.1.3` and Concerto `4.1.4`.

**Do not run an organization-wide `npm update` to `latest`.** Keep consumers on a coherent Concerto 4.x bridge until the Codegen, Markdown, Cicero, and Template Engine releases described below exist.

## Upgrade dependency diagram

```mermaid
flowchart TD
    MM["concerto-metamodel<br/>3.17.0 released"]
    C5["concerto packages<br/>5.0.0 released"]
    CG["concerto-codegen next<br/>BLOCKER: 6.2.0 peers on 4.2"]
    MD["markdown-transform next<br/>BLOCKER: 1.0.1 peers on 4.1"]
    MODELS["models<br/>build and deploy"]
    CCLI["concerto-cli next"]
    CTOOLS["Concerto consumers<br/>conformance, docs, .NET,<br/>VS Code web extension"]
    CPLAY["concerto-playground<br/>browser canary"]
    CICERO["cicero-core next<br/>template-archive"]
    ENGINE["template-engine next"]
    CICEROCLI["cicero-cli next<br/>template-archive"]
    TPLAY["template-playground"]
    APAP["apap"]
    LIB["cicero-template-library"]
    REST["Remaining active consumers<br/>and legacy modernization"]

    MM --> C5
    C5 --> CG
    C5 --> MD
    C5 --> MODELS
    CG --> MODELS
    C5 --> CCLI
    CG --> CCLI
    C5 --> CTOOLS
    CG --> CTOOLS
    C5 --> CPLAY
    CG --> CPLAY
    C5 --> CICERO
    MD --> CICERO
    C5 --> ENGINE
    CG --> ENGINE
    MD --> ENGINE
    CICERO --> ENGINE
    ENGINE --> CICEROCLI
    ENGINE --> TPLAY
    CICERO --> TPLAY
    MD --> TPLAY
    ENGINE --> APAP
    CCLI --> APAP
    MODELS --> LIB
    CCLI --> LIB
    CICEROCLI --> LIB
    ENGINE --> LIB
    TPLAY --> REST
    LIB --> REST

    classDef complete fill:#d9f7be,stroke:#389e0d,color:#135200;
    classDef blocker fill:#fff1f0,stroke:#cf1322,color:#820014;
    classDef consumer fill:#e6f4ff,stroke:#1677ff,color:#003a8c;
    class MM,C5 complete;
    class CG,MD,CICERO,ENGINE blocker;
    class MODELS,CCLI,CTOOLS,CPLAY,CICEROCLI,TPLAY,APAP,LIB,REST consumer;
```

The diagram is deliberately a release-prerequisite graph, not every manifest edge. Development-only cycles are omitted. The one runtime repository cycle is shown as split package releases: `template-engine` consumes `cicero-core`, while `cicero-cli` (in `template-archive`) consumes `template-engine`.

## Stable package baseline

| Package family | Repository | npm `latest` | Concerto compatibility | Required action |
|---|---|---:|---|---|
| `@accordproject/concerto-metamodel` | [concerto-metamodel](https://github.com/accordproject/concerto-metamodel) | `3.17.0` | Used by Concerto 5 | Complete; no new release required |
| Concerto Core, CTO, Util, Analysis, Vocabulary, Linter, default ruleset, Concertino | [concerto](https://github.com/accordproject/concerto) | `5.0.0` | Internally aligned on 5.0 | Complete; fix release-order/tooling debt separately |
| `@accordproject/concerto-codegen` | [concerto-codegen](https://github.com/accordproject/concerto-codegen) | `6.2.0` | Peers on Core/Util/Vocabulary `^4.2.0` | Publish a Concerto 5-compatible release |
| Eight `@accordproject/markdown-*` packages | [markdown-transform](https://github.com/accordproject/markdown-transform) | `1.0.1` | Peers/runtime ranges are `^4.1.x` | Publish one coordinated Concerto 5-compatible release |
| Cicero Core, CLI, and generator | [template-archive](https://github.com/accordproject/template-archive) | `2.1.1` | Core pins Concerto `4.1.4` | Release Core before Template Engine; release CLI afterward |
| `@accordproject/template-engine` | [template-engine](https://github.com/accordproject/template-engine) | `4.2.1` | Pins Concerto `4.1.4`, Codegen `4.1.3` | Publish after Codegen, Markdown, and Cicero Core |
| `@accordproject/concerto-cli` | [concerto-cli](https://github.com/accordproject/concerto-cli) | `4.1.0` | Uses Concerto `4.2.0` and Codegen `5.1.0` | Publish after the compatible Codegen release |

Many repositories use release workflows that set the version only in the release runner. Consequently, checked-in versions are stale even when npm and the matching Git tag are current:

| Repository | Version on `main` | npm `latest` |
|---|---:|---:|
| `concerto-codegen` | `5.1.0` | `6.2.0` |
| `markdown-transform` workspaces | `1.0.0` | `1.0.1` |
| `template-archive` workspaces | `1.0.0` | `2.1.1` |
| `template-engine` | `3.0.1` | `4.2.1` |
| `concerto-cli` | `4.0.2` | `4.1.0` |

Use npm metadata and release tags to establish the installed baseline. Fix checked-in version synchronization before the next release so builds are reproducible from source.

## Ordered full-stack upgrade

### Phase 0: stabilize the Concerto 4.x bridge and release process

This phase can start immediately and does not claim Concerto 5 compatibility.

1. Update lagging consumers to the latest mutually compatible 4.x line where practical: Concerto `4.2.0`, Codegen `6.2.0`, Concerto CLI `4.1.0`, Markdown `1.0.1`, Cicero `2.1.1`, and Template Engine `4.2.1`.
2. Expect exact transitive `4.1.4` copies from Cicero and Template Engine until those packages are republished; verify that multiple Concerto instances do not cross API boundaries.
3. Repair version synchronization and trusted-publishing jobs in producer repositories. Several unstable jobs currently fail for missing npm authentication, and some tag scripts still use deprecated `::set-output`.
4. In `concerto`, replace the stale Codegen override to `^5.0.0-beta.2` and publish workspaces in dependency order rather than declaration order.
5. Pin the npm major used by CI/release automation. The effective ecosystem floor is generally Node 22 and npm 10, while trusted publishing currently requires npm 11.5.1 or newer.

### Phase 1: unblock Concerto 5 producers

The two workstreams below can run in parallel.

1. **Codegen:** publish a release whose peer dependencies admit Core, Util, and Vocabulary 5.x. The implementation already builds against Concerto 5: an isolated Node 24 run passed 676 tests with one fixture mismatch, then 677 after correcting three expected regex strings for Concerto 5's escaping fix. Prefer dual peer ranges such as `^4.2.0 || ^5.0.0`, move the development/test baseline to 5.0 (or matrix-test both), update the CTO dev dependency, lockfile, fixtures, and npm engine floor, then run every format verifier. Codegen is independently versioned, so use its next normal release; reserve a new major for intentionally dropping Concerto 4 support.
2. **Markdown:** publish all eight workspaces together with Concerto 5-compatible peer/runtime ranges and regenerated artifacts. Prefer an additive dual range (`^4.1.x || ^5.0.0`) if the test matrix proves both lines; otherwise publish a new major that requires 5.

Exit gate: clean npm resolution with no forced peer overrides for both the Codegen and Markdown packages against Concerto 5.

### Phase 2: upgrade schema, CLI, and direct Concerto consumers

After the Codegen release:

1. Publish a Concerto CLI release with the entire Concerto 5 family plus compatible Codegen. Add `@accordproject/concerto-vocabulary` as a direct dependency; the CLI imports it today but receives it only through Codegen's peer installation.
2. Upgrade [models](https://github.com/accordproject/models), add an explicit Concerto 5 runtime bucket, regenerate all outputs, and deploy. Keep historical versioned model URLs immutable and deploy imported models before dependants. Make per-model parse/codegen failures fail CI before using this repository as a compatibility gate.
3. Upgrade `concerto-conformance`, `concerto-docs`, `concerto-dotnet`'s JavaScript validator fixture, and `vscode-web-extension` in parallel.
4. Upgrade `concerto-playground` after both Concerto 5 and compatible Codegen are available. Replace the deep Concertino serializer import with its public API and remove or upstream the private Codegen `inferModel` import. Treat its worker, browser bundle, code generation, JSON import, and graph round trips as the browser canary.

### Phase 3: publish Cicero Core without waiting for Cicero CLI

Update `cicero-core` to the Concerto 5 and new Markdown releases, then publish and validate it independently.

Do **not** try to publish the complete `template-archive` workspace set as one first step. That creates a repository-level cycle:

1. Template Engine needs the new `cicero-core`.
2. `cicero-cli` needs the new Template Engine.

Break the cycle with a selected-workspace or prerelease sequence: **Cicero Core → Template Engine → Cicero CLI**. Preserve template archive fixtures as the integration gate.

### Phase 4: publish a Concerto 5 Template Engine

After Codegen, Markdown, and Cicero Core:

1. Promote `@accordproject/markdown-transform` to a direct dependency; it is imported by source but currently arrives transitively.
2. Remove or replace the deep `@accordproject/cicero-core/types/src/script` import.
3. Replace the Webpack alias to `@accordproject/concerto-core/dist/concerto-core.js`; Concerto 5 uses package exports and no longer exposes the old bundle contract.
4. Upgrade the complete Concerto family, Codegen, Markdown packages, and Cicero Core atomically.
5. Publish only after Node tests, coverage, the UMD/browser build, Playwright, and offline template fixtures pass.

### Phase 5: finish Cicero and upgrade primary applications

1. Publish `cicero-cli` against the new Template Engine, then complete the `template-archive` release.
2. Upgrade [template-playground](https://github.com/accordproject/template-playground) after Template Engine, Cicero Core, and Markdown are available.
3. Upgrade the APAP root's Concerto CLI independently, then its Reference Implementation after Template Engine. APAP is an integration gate, not currently a functioning npm publisher; repair or remove its release workflow before treating `@accordproject/apap-ri` as published.
4. Upgrade [cicero-template-library](https://github.com/accordproject/cicero-template-library) last in this phase because it consumes Models, Concerto CLI/Codegen, Cicero, Markdown, and Template Engine. Recompile and render all 57 active templates and compare the five currently expected failures rather than accepting new failures.

### Phase 6: remaining active consumers and legacy modernization

Upgrade these independently after their prerequisite producers are stable:

- `labs-cicero-classify`
- `template-compiler`
- `template-cli`
- `demo-template`
- `vscode-extension`
- `web-components`

The last four contain very old Accord package generations, removed packages, or mixed major lines. Treat them as explicit modernization/deprecation decisions, not blockers for the core rollout. In particular, decide whether `vscode-extension` is superseded by `vscode-web-extension`, and split `web-components`' modern editor package from its legacy Storybook/UI packages if necessary.

## Template Playground baseline

The current `template-playground` lockfile illustrates why the producer order matters:

| Direct package | Declared | Resolved | npm `latest` |
|---|---:|---:|---:|
| `@accordproject/cicero-core` | `^1.0.1` | `1.0.1` | `2.1.1` |
| `@accordproject/concerto-core` | `^4.1.4` | `4.1.4` | `5.0.0` |
| `@accordproject/concerto-cto` | `^4.1.4` | `4.1.4` | `5.0.0` |
| `@accordproject/markdown-common` | `^1.0.1` | `1.0.1` | `1.0.1` |
| `@accordproject/markdown-template` | `^1.0.1` | `1.0.1` | `1.0.1` |
| `@accordproject/markdown-transform` | `^1.0.1` | `1.0.1` | `1.0.1` |
| `@accordproject/template-engine` | `^4.0.0` | `4.0.0` | `4.2.1` |

Its transitive graph also resolves Codegen `4.1.3`, Metamodel `3.13.1`, and Concerto Util/Vocabulary `4.1.4`. A direct Concerto 5 bump would therefore mix incompatible peers and duplicate runtime classes. Upgrade it only in Phase 5, then run unit tests, the production build, and Playwright end-to-end tests.

## Active repository scan

The scan included every non-archived, non-fork `accordproject` repository updated on or after **2025-09-13**: 35 repositories total. Twenty-three contained an `@accordproject/*` package declaration or dependency reference.

| Repository | Role in this roadmap | Upgrade phase |
|---|---|---:|
| `concerto-metamodel` | Runtime prerequisite for Concerto 5; dev-tool consumer | Complete / post-rollout tooling refresh |
| `concerto` | Core package producer | Complete / Phase 0 hygiene |
| `concerto-codegen` | Generator producer and current peer blocker | Phase 1 |
| `markdown-transform` | Eight-package producer and current peer blocker | Phase 1 |
| `concerto-cli` | CLI producer and integration consumer | Phase 2 |
| `models` | Model/artifact producer and Codegen integration gate | Phase 2 |
| `concerto-conformance` | Core/CLI compatibility suite | Phase 2 |
| `concerto-docs` | CTO consumer | Phase 2 |
| `concerto-dotnet` | JavaScript Core validation fixture | Phase 2 |
| `concerto-playground` | Browser/codegen consumer | Phase 2 |
| `vscode-web-extension` | Modern editor consumer | Phase 2 |
| `template-archive` | Cicero Core/CLI/generator producer | Phases 3 and 5 |
| `template-engine` | Template runtime producer | Phase 4 |
| `template-playground` | Primary browser application | Phase 5 |
| `apap` | CLI/build consumer and runtime integration gate | Phase 5 |
| `cicero-template-library` | Models/CLI/engine integration and deployed content | Phase 5 |
| `labs-cicero-classify` | Concerto consumer | Phase 6 |
| `template-compiler` | Older compiler consumer | Phase 6 / modernization |
| `template-cli` | Legacy CLI consumer | Phase 6 / modernization |
| `demo-template` | Legacy template consumer | Phase 6 / modernization |
| `vscode-extension` | Legacy editor with retired package dependencies | Phase 6 / modernization |
| `web-components` | Mixed legacy and modern package consumers | Phase 6 / modernization |
| `technical-steering-committee` | `@accordproject/contributors` utility; no Accord dependency edge | No action |

The following active repositories had no relevant Accord npm package edge and were excluded after inspection: `.github`, `concerto-rust`, `concerto-tree-sitter`, `concerto-validate-rs`, `lab-contract-design`, `labs-cicero-classify-api`, `skills`, `techdocs`, `vimeo-summary`, `whitepaper-2024`, `www.accordproject.org`, and `zed-concerto`.

## Validation gates

Every phase must use each repository's checked-in CI commands and lockfile, not only a successful install.

| Area | Minimum gate |
|---|---|
| Concerto | Node 22/24 on Windows, macOS, and Linux; build, unit tests, coverage, browser Playwright, ESM smoke test, and conformance suite |
| Codegen | Node 22/24 on three operating systems; 677-test suite and coverage; all 16 Docker format verifiers; package tarball test; downstream CLI/Models/browser smoke tests |
| Markdown | Node 22 three-OS build and Jest coverage; rebuild UMD packages; Playwright Chromium conversion/render tests |
| Cicero | Unit/integration suite, archive fixtures, TypeScript runtime templates, and selected-workspace publish dry run |
| Template Engine | Node 22 three-OS build/test/coverage plus UMD build and Playwright Chromium |
| Models | `npm ci && npm run build` with parse, import resolution, and every generator failure made fatal; diff generated artifacts |
| Concerto Playground | TypeScript/Vite build, Vitest, Playwright, worker validation, JSON/Schema import, graph round trips, and browser bundle inspection |
| Template Playground | Unit tests, production build, and Playwright end-to-end tests |
| Cicero Template Library | Node 22/24 three-OS tests; compile, archive, deserialize, draft, init, and trigger all 57 active templates |
| APAP | Root and server build/lint/test plus PostgreSQL schema/RLS smoke test |

## Unreleased `main` notes

- Concerto has no unreleased runtime change after `5.0.0`; the post-tag commit only synchronized package versions.
- Metamodel has no unreleased schema/API change after `3.17.0`.
- Codegen's only post-`6.2.0` source change makes generated C# `ExtensionData` nullable; it is unrelated to Concerto 5 readiness.
- Markdown's only post-`1.0.1` change repairs permissions for the version-sync pull request.
- Template Archive has no unreleased code after Cicero `2.1.1`; its checked-in `1.0.0` workspace versions are release placeholders.
- Template Engine `main`, tag `v4.2.1`, and npm `4.2.1` point to the same code despite the stale source version.
- Models and both playgrounds are continuously deployed applications/content rather than versioned npm releases; compare against deployed behavior and `main`.
- APAP main is substantially ahead of its latest alpha tag, and its current npm publish workflows reference missing scripts/workspaces. Treat current `main` as the compatibility target but not as a releasable npm package.

## Maintenance rule after this migration

For patch/minor upgrades, start at the changed producer and update only its transitive consumers in diagram order. For a new major, rerun the organization inventory, verify peer ranges from npm metadata, identify cycles at package level, and publish selected packages or prereleases to break those cycles before updating applications.
