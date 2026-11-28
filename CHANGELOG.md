# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Place SideQuest: Pittsburgh above Wild Apricot exports. Omit the pet section from Minimal while retaining Engineer, Cosmic, and CLI pet interactions.
- Give the SQUARK gameplay image a smooth rounded border and remove its colored side bar.
- Move SideQuest: Pittsburgh into the main project layout with its description, stack, status, and native gallery. Rename More Projects to Games and keep SQUARK as its only entry.
- Refresh design-system Game 6 examples and add its verified public Storybook action. Update Plexarr to the current sample-library interface, SQUARK to connected mountain gameplay, and SideQuest to native discovery, guide, and collection screens.
- Share SideQuest descriptions and its SQLite/MapLibre/Fastify/Postgres stack between cards and CLI. Preserve original artwork, gameplay recordings, design references, and dated capture provenance.

- Replace the Cosmic hero illustration with the Blender astronaut and asteroid, a once-playing wave, reduced-motion/limited-connection stills, and download-failure recovery. Include editable source, reusable skinned GLB, and rebuild/validation tools.
- Share navigation labels with their destination headings and remove the GitHub introduction and contribution-history disclosure.

- Rebuild CLI mode as a single terminal session with an in-terminal guide, contextual help, command history, completion, and appearance/exit commands. The prompt follows the latest output and scrolls with the transcript. Use ls/cd navigation, a two-line delayed welcome, and a responsive identity row with macOS dots. The red dot exits; yellow and green are decorative. Preserve accessible output links and compatibility aliases.
- Lead with Software Engineer and the Angular/React/TypeScript stack, pair the hero work action with Contact and retain navigation résumé downloads, and put selected work and professional experience before supporting content.
- Curate public projects with real design-system captures, a synthetic-data BitStockerz walkthrough, actual fixture-driven Wild Apricot exports, and a private Plexarr screenshot carousel. Retain the writing carousel.
- Add the anonymous public SQUARK browser demo and use named CLI directories.
- Condense About and Skills around implementation evidence, omit the stylized portrait, show GitHub contributions directly with the profile avatar, and align the CLI wording. Update contact copy.
- Replace the Open Graph image, favicons, and shared identity with the approved JP-and-cursor design.

- Give professional work the primary Experience layout, move the résumé action beside the work history, and condense education into supporting credentials.
- Keep project source links, status, and privacy labels visible at rest, with theme-aware focus styles and larger touch targets.
- Serve responsive WebP project logos sized for their featured artwork and 60px icon slots. Keep the original PNG masters outside the public assets and add a repeatable optimization command.

### Fixed

- Pin browser-installing CI jobs to Ubuntu 24.04 so `ubuntu-latest` upgrades cannot break Playwright 1.59.1 installation.
- Preserve readable project-card title contrast while hovering the current demo galleries.

- Keep captured portfolio content visible in prerendered HTML when JavaScript is disabled, and omit the duplicate fallback summary after a successful prerender.
- Reveal the About approach vertically so its offscreen entrance does not widen tablet layouts.
- Cancel delayed section navigation when visitors interact or choose another destination so contact validation retains field focus; wait for slow chunks within a bounded 12-second window.

- Reconcile BitStockerz and design-system claims against current source and CI. Share their standard/CLI descriptions, stacks, and lifecycle labels; identify MySQL/MariaDB persistence, stored-bar paper pricing, disabled live-data integration, and the design system's prerelease and preview limits.
- Remove synthetic GitHub contribution statistics and reject the legacy cache format. Contribution outages now show an unavailable state while retaining real profile and repository data, including in the CLI theme.
- Make GitHub refreshes bypass cached results and prevent stale requests from overwriting newer data.
- Normalize project repository URLs to avoid duplicate path separators.

### Security

- Raise the `basic-ftp` override to 6.2.6 without upgrading unrelated development tools.

- Update development dependencies `fast-uri` to 3.1.9, `qs` to 6.16.2, and `serialize-javascript` to 7.1.4.
- Update the transitive `source-map-js` dependency to 1.2.2 to resolve GHSA-68fv-2mgg-jv7q and restore the production dependency audit gate.

### Documentation

- Recheck all guides, including the README, against the final project order, theme-specific pet availability, and SQUARK image treatment.
- Recheck final project grouping, manual-test sequencing, prerender evidence, procedural/GLB caching, optional provider settings, and parsed request-body limits. Remove obsolete budget limits from the generated PR size report.

- Audit maintained guides against source, correct API failure behavior and CLI examples, and distinguish dated implementation records from current instructions.

## [1.2.1] - 2026-07-03

### Fixed

- Hero poster images for the engineer and cosmic themes now frame the scene exactly like the live 3D canvas, eliminating the visible jump when the WebGL scene replaces the poster. The capture script reads the WebGL drawing buffer directly (the previous element screenshot could not capture the canvas region that bleeds past the viewport, producing posters that were cropped and padded with white), posters are captured at wide aspect ratios so their `object-fit: cover` crop matches the camera's fixed vertical FOV, and the mobile poster variant is now selected with `(max-aspect-ratio: 3/4)` instead of `(orientation: portrait)` so squarish windows no longer get the phone poster.
- Cosmic and engineer hero posters now fade out over the live WebGL canvas instead of disappearing in a single frame, eliminating the poster-to-3D flicker. The static poster stays in a dedicated overlay above the canvas (its `src` never swaps during the handoff), and the fade is skipped when `prefers-reduced-motion` is enabled.

### Documentation

- Added a root roadmap for remaining portfolio work and refreshed README, PWA, and JP_CLI documentation to match the current implementation.
- Refreshed roadmap status and next-step guidance after the `v1.2.1` release; offline reliability (Priority 1) is the next feature track.

## [1.2.0] - 2026-07-01

### Added

- Interactive 3D hero backgrounds for the engineer theme (an animated circuit board with flowing data packets) and the cosmic theme (a nebula dome with a procedural starfield), built with three.js and `@react-three/fiber` from Blender-authored GLB models. The scenes lazy-load after first paint and fall back to a static poster (cosmic) or SVG board (engineer) under reduced-motion, save-data, and visual-test conditions.

### Changed

- The cosmic hero now renders a 3D nebula scene with a `cosmos-poster.webp` fallback instead of an autoplay background video.
- three.js and `@react-three/fiber` are isolated into a dedicated lazy-loaded `vendor-three` bundle chunk to keep them out of the initial critical path.
- Dependabot is now explicitly configured and documented as security-only, and its auto-merge workflow only targets grouped security remediation PRs.
- Removed a stale release-docs-only workflow and aligned the release docs with the repo's manual release process.

### Removed

- The legacy cosmic hero `cosmos.mp4` video (and its PWA precache entry), the now-unused `cosmos-first-frame.webp` poster, the hero mask and cosmic star SVG assets, and the wild-apricot-exports "Download npm Package" card CTA.

### Documentation

- Standardized the repository around a manual changelog, release branches, and a root `RELEASE.md` guide shared with the other application repos.

## 1.1.17

### Patch Changes

- 86a39d1: chore(deps-dev): bump @types/node from 25.5.2 to 25.6.0 in the typescript group across 1 directory
- f419927: chore(deps-dev): bump @vercel/node from 5.7.0 to 5.7.4
- 8bc3b64: chore(deps-dev): bump dotenv from 17.4.1 to 17.4.2
- e56b335: chore(deps-dev): bump globals from 17.4.0 to 17.5.0
- e400a28: chore(deps-dev): bump the linting group across 1 directory with 3 updates

## 1.1.16

### Patch Changes

- 54b61f1: ci(deps): bump dependabot/fetch-metadata from 2 to 3
- a6f273f: ci(deps): bump actions/github-script from 8 to 9
- 925a6bd: chore(deps): bump the react group across 1 directory with 2 updates

## 1.1.15

### Patch Changes

- 81a6dd9: gitignore file added
- 26eb870: chore(deps-dev): bump basic-ftp from 5.2.0 to 5.2.1
- 7bb446c: chore(deps-dev): bump basic-ftp from 5.2.1 to 5.2.2
- 25a2f26: chore(deps-dev): bump the testing group with 4 updates

## 1.1.14

### Patch Changes

- 512a0f8: chore(deps-dev): bump @types/node from 25.5.0 to 25.5.2 in the typescript group
- 1e89ba0: chore(deps-dev): bump @vercel/node from 5.6.22 to 5.7.0
- 90ffe97: chore(deps-dev): bump dotenv from 17.3.1 to 17.4.1
- 8f7c47b: chore(deps): bump @newrelic/browser-agent from 1.312.0 to 1.312.1
- e44577e: removes requirement of changesets on dependabot prs

## 1.1.13

### Patch Changes

- 41e19c7: chore(deps-dev): bump @playwright/test from 1.59.0 to 1.59.1 in the testing group

## 1.1.12

### Patch Changes

- 7b30cb5: Fixes the navigation menu to allow closing, and not allow scroll while open

## 1.1.11

### Patch Changes

- 2324c83: chore(deps-dev): bump @playwright/test from 1.58.2 to 1.59.0 in the testing group
- f1342e2: chore(deps-dev): bump typescript-eslint from 8.57.2 to 8.58.0 in the linting group
- c4f8730: chore(deps): bump @newrelic/browser-agent from 1.311.0 to 1.312.0
- 28e0bf4: chore(deps-dev): bump lodash-es from 4.17.23 to 4.18.1
- 3fcb654: chore(deps): bump lodash from 4.17.23 to 4.18.1

## 1.1.10

### Patch Changes

- 9f8a5dd: Hide the floating theme switcher while the mobile navigation menu is open so it cannot overlap or interfere with the menu.

## 1.1.9

### Patch Changes

- d0d4b1a: Remove framer-motion and small performance improvements

## 1.1.8

### Patch Changes

- 5c246a0: chore(deps-dev): bump the testing group with 3 updates
- cd89220: chore(deps-dev): bump @vercel/node from 5.6.18 to 5.6.22
- ea9f2d5: Document the build-time app config pipeline and remove unused GitHub, analytics, and animation helpers.

## 1.1.7

### Patch Changes

- 24f656c: Fix deferred section rendering in short landscape viewports. This removes the stalled deferred-section cascade, hardens orientation-change and near-page-end handling, improves reveal timing in short viewports, and adds regression coverage for landscape scrolling and deep-link navigation.

## 1.1.6

### Patch Changes

- 97afae9: Performance and bundle optimization pass with deferred section rendering. Extracted shared deferred navigation utility, fixed hash-based navigation for non-nav links and direct URL loads, and rewrote the Navigation IntersectionObserver to dynamically observe sections as they mount.

## 1.1.5

### Patch Changes

- 80496f4: Add deterministic Playwright visual regression coverage and contributor workflow documentation.

## 1.1.4

### Patch Changes

- 5dd4ddc: Harden accessibility behavior across navigation, dialogs, tabs, forms, and the CLI theme while adding automated accessibility coverage and stronger contrast regression checks.

## 1.1.3

### Patch Changes

- ae14cdf: chore(deps): bump lucide-react from 0.577.0 to 1.0.1
- 2d4dc3b: chore(deps-dev): bump picomatch from 2.3.1 to 2.3.2

## 1.1.2

### Patch Changes

- fbfef5d: Fix the resume download so PDF requests are not rewritten to the app shell by the PWA service worker.

## 1.1.1

### Patch Changes

- e2515ed: Migrate automated versioning, release PRs, and GitHub releases to Changesets.

## [1.1.0] - 2026-03-23

### Added

- Homepage prerendering during production builds so crawlers receive
  rendered homepage HTML.

### Changed

- SEO metadata, structured data, and sitemap output for improved search
  visibility and richer link previews.

### Deprecated

### Removed

### Fixed

- Prerender server cleanup when Chromium launch fails during build-time
  rendering.

### Security

---

## [1.0.0] - 2026-03-08

### Added

- Initial portfolio website setup
- React 19.1.1 with TypeScript 5.9
- Vite (Rolldown 7.1.14) build configuration with aggressive optimization
- Progressive Web App (PWA) support with offline functionality
  - Service Worker with Workbox
  - Web App Manifest for installability
  - Smart caching strategies (Cache-first, Network-first, Stale-while-revalidate)
  - PWA update prompt component
  - Automatic service worker generation
- Automated sitemap generation
  - Dynamic sitemap.xml created during build
  - Vite plugin for automatic generation
  - Configurable routes and priorities
- Automated changelog and versioning
  - commit-and-tag-version (standard-version successor)
  - Conventional Commits based semantic versioning
  - Automatic CHANGELOG.md updates
- Comprehensive testing setup
  - Vitest 4.0.5 with 85% coverage thresholds
  - Playwright 1.56.1 with multi-browser support
  - Testing Library for React component testing
- SEO optimization with React Helmet Async
- Privacy-friendly analytics with Umami
- Real-time error monitoring with New Relic Browser Agent
- ESLint 9.39.1 with strict a11y rules
- Prettier 3.6.2 for code formatting
- Git hooks with Husky 9.1.7
- Conventional Commits enforcement with Commitlint
- VS Code debugging configurations
- Strict TypeScript configuration with error handling validation
- Performance budgets and bundle size monitoring
- Vercel deployment configuration and documentation
- Comprehensive documentation in docs/ folder
- CLI theme command `exit`/`quit` to switch from CLI back to the default `engineer` theme
- `docs/CLI_THEME.md` with CLI layout, controls, and command reference

### Changed

- CLI theme presentation and interactions:
  - Fullscreen terminal-focused layout with navbar hidden
  - Keyboard-first staged input model (`Arrow`/`Space`/`0-9` stage, `Enter` executes)
  - Compact/mobile view ordering updated so terminal content appears before the menu
  - CLI prompt/title naming updated to `jp@cli: ~%` and `JP CLI`
  - CLI theme switcher moved to bottom-right with upward-opening options menu

### Deprecated

### Removed

- Accessibility testing suite (axe-core, a11y-helper, accessibility.spec.ts)
- Visual regression testing (visual.spec.ts, snapshots, workflows)
- Related npm scripts (test:a11y:_, test:visual:_)
- Accessibility and visual testing documentation

### Fixed

### Security

---
