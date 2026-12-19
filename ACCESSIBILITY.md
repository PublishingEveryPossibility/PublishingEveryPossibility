# Publishing Every Possibility — accessibility and performance refactor
**Date:** December 19, 2026 | **Build:** local production build from the supplied index.zip | **Deployment:** verified December 19, 2026; see [live deployment validation](LIVE-VALIDATION.md). | **Revision:** restored original automatic motion and continuous countdown.

## Live deployment update

On December 19, 2026, the final build was verified on the public website. All six live Lighthouse runs achieved 100 accessibility, best practices and SEO; all 56 automated live scan states had zero detected axe-core violations. See [live deployment results](LIVE-VALIDATION.md), [live Lighthouse score data](lighthouse-live-scores.csv) and [live axe scan results](axe-live-scan-results.csv). The local results below are retained as the engineering test record. Manual conformance testing remains open.

## Scope and conformance target

The Revised Section 508 Standards incorporate WCAG 2.0 Level A and AA for covered web content (E205.4). The refactor targets that baseline, with additional automated checks for WCAG 2.1 and 2.2 A/AA and accessibility best practices. This is a technical remediation and test record, **not a Section 508 conformance certification, VPAT, or accessibility conformance report**. A private portfolio is not automatically subject to federal Section 508 requirements. For federal procurement use, the scope and responsible party should be established before claiming conformance.

References: 
- https://www.section508.gov/manage/laws-and-policies/
- https://www.section508.gov/test/
- https://www.w3.org/TR/WCAG22/

## Summary of changes

| Area | Change | Relevant WCAG criteria (examples) |
|---|---|---|
| Global navigation | Skip links, single main landmark, current-page navigation indicator, consistent high-contrast focus, reduced-motion rules | 2.4.1, 2.4.3, 2.4.7, 2.3.3 (AAA motion preference support, not required for AA) |
| Homepage | Kept user-supplied contrast changes; descriptive slideshow alternatives; automatic five-second playback (except reduced motion) with pause, arrow keys and status; only first slide preloaded | 1.1.1, 2.1.1, 2.2.2, 4.1.2 |
| Products | Visible planet labels, expanded states and focus transfer to product heading; solid button contrast, readable spec rows, labeled required email input, error handling via native validation and persistent status | 1.3.1, 1.4.3, 2.1.1, 2.4.3, 3.3.1, 3.3.2, 4.1.2, 4.1.3 |
| Products | Stable countdown layout; live countdown with hide/show only; original full-screen four-second silent video with 560ms fade, skip/replay, text alternative and focus management; reduced-motion opt-out | 1.2.1, 2.2.2, 2.3.1 |
| Games | Separate untimed practice and personal-best modes; accessible puzzle descriptions; visible-label matching on links; memory mismatch remains visible until user continues | 2.2.1, 2.1.1, 2.5.3, 4.1.3 |
| Research demos | Skip links, named navigation, explicit chart text and group semantics, accessible simulation canvas label and textual metrics | 1.1.1, 1.3.1, 2.4.1, 4.1.2 |
| Performance | Responsive WebP images, explicit geometry, lazy loading of below-fold and optional imagery, prioritized LCP, compact game previews; original intro video loads automatically in normal-motion mode | Supports faster access and stable layout |
| Build | Rebuilt standalone memory game, cleared obsolete game bundles and included reproducible browser regression suite | Regression prevention |

Original artwork, source history, route structure and branding are retained. Source images and videos remain in the project for editing. The pre-order form is still a demonstration; no address is stored or emailed. The launch date remains September 1, 2027.

## Supporting evidence

- [Lighthouse score data (CSV)](lighthouse-scores.csv) — all six navigation runs with original public baseline and local production-build metrics.
- [axe scan results (CSV)](axe-scan-results.csv) — all 56 initial and interactive scan states, including any manual-review signals.

The portfolio website source and deployable cPanel package are maintained separately; this repository documents the case study.

## Automated and browser interaction results

- Production Vite build and separate Vue CLI game build: successful.
- Unit tests: 8/8 passed (3 arithmetic/anagram/timer tests; 5 memory-game tests).
- axe-core 4.14.1 with Playwright and Chromium 131: **56 scans, zero detected violations** across all 11 routes, desktop (1440×900) and narrow mobile widths (320×800).
- 56 scan states include 22 initial page views; 28 additional interactive states under reduced motion, including second slide, expanded products and forms, intro dialog, games and research demos; plus six normal-motion scans of autoplay slideshow and product intro before/after dismissal.
- Skip links activated with the keyboard and target focus confirmed on all applicable pages (standalone game has no repeating navigation).
- Verified first slide was the only portrait fetched on initial home view and video was not requested on initial product view when reduced motion is enabled. With normal motion, verified the original desktop and portrait videos autoplay at 0.6× (2.4-second source stretched to four seconds), automatically dismiss, and can be skipped.
- Verified product focus, dialog keyboard dismissal and replay focus, continuous countdown updates even while hidden (simulated 61-second clock advance), valid preview-only form submission, untimed puzzle mode, mismatch continuation using keyboard, and localization X slider using arrow keys.
- No horizontal document overflow at 320px width or desktop in the scanned states. No page errors or HTTP failure responses observed in those states.
- Regression script: tests/accessibility.cjs; run npm run test:a11y against preview or a deployed URL.

### Incomplete checks and visual review

axe 4.14.1 returned manual-review flags in 24 scans for color contrast (background gradients/images or symbols), and 6 for icon-only carousel button label matching. These are **not** automatic failures or complete proof of accessibility. The carousel symbols have descriptive button names. The desktop and portrait videos contain no audio stream; visual text is described in the introduction dialog’s accessible description. Representative mobile and desktop screens were visually checked in the initial refactor; current browser regression tests cover restored animation on both sizes. Sample computed/observed color pairs: white over a 65% black carousel scrim on a white image about 7:1; slate-200 (#e2e8f0) on sampled dark amber (#8a3504) about 6.57:1; white/slate on dark product field; slate-400 (#94a3b8) on slate-950 (#020617) about 7.87:1; light text (#f1f5f9) on blue (#1d4ed8) about 6.12:1; ink on amber (#fbbf24) about 11.9:1; violet location text (#c4b5fd) on the indigo panel (#211b5b) about 8.29:1. Representative gradient endpoints for the Dev[Space] heading (#38bdf8 and #a78bfa) on dark background (#101c25) are approximately 8.07:1 and 6.35:1. These sampled checks do not cover every pixel, state, browser, or device.

## Lighthouse navigation results

Lighthouse 12.2.1, headless Chromium 131. One simulated mobile and one desktop run per primary route. Baseline is the previously scanned public deployment; refactored results are from the local static production server. Scores and timings are lab observations, **not controlled hosting benchmarks or field Core Web Vitals**. Transferred bytes are indicative of the reduced payload, but hosting compression, caching and runtime conditions may differ.

| Page | Device | Performance (before → local) | Accessibility (before → local) | LCP s (before → local) | CLS (before → local) | Payload MiB (before → local) |
|---|---|---:|---:|---:|---:|---:|
| Home | Mobile | 95 → 95 | 96 → 100 | 1.63 → 2.65 | .024 → .000 | 6.41 → .310 |
| Home | Desktop | 95 → 100 | 96 → 100 | .77 → .61 | .000 → .000 | 6.41 → .415 |
| Products | Mobile | 76 → 96 | 100 → 100 | 2.26 → 2.55 | .360 → .000 | 8.66 → 1.607 |
| Products | Desktop | 79 → 100 | 100 → 100 | .63 → .56 | .264 → .000 | 8.66 → 1.605 |
| Live Demos | Mobile | 98 → 98 | 100 → 100 | 1.16 → 2.10 | .024 → .000 | 1.46 → .227 |
| Live Demos | Desktop | 95 → 100 | 100 → 100 | .50 → .47 | .014 → .000 | 1.46 → .227 |

All six local runs of the restored-animation build scored 100 accessibility, best practices and SEO. The original automatic intro intentionally adds approximately 1.32 MiB to each product page navigation versus the opt-in-video revision, but original loading behavior is retained. Mobile payload decreased by roughly 95% on Home, 81% on Products and 85% on Live Demos versus the deployed baseline. Desktop reductions were similarly substantial. Mobile LCP was slower in the local simulated runs; do not claim a mobile speed improvement from the difference. The remaining responsive-image opportunities on larger screens and mobile LCP (~2.6 seconds for Home/Products) can be investigated after deployment.

## Manual acceptance checklist before claiming conformance

- [ ] NVDA + Chrome and/or Firefox: read headings/landmarks, slide announcements, product selection, form labels and status, game questions and mismatch feedback, tables and chart data.
- [ ] VoiceOver + Safari (macOS and iOS): swipe navigation and gestures; use introduction skip/replay, dialog focus, and sliders.
- [ ] Keyboard-only: forward and reverse tab sequences, focus ring visibility, no keyboard traps, route transitions, form errors, repeated game moves and all completion states.
- [ ] Windows high contrast/forced colors and browser text-only zoom at 200%; 400% browser zoom reflow (320 CSS pixels is a proxy, not a complete zoom test).
- [ ] Review artwork descriptions with the owner and verify gradient/image contrast and icon visibility in all states. Verify meaning conveyed by charts without relying on color.
- [ ] Check automatic and replayed animation for flashing risk, audio absence and equivalent visual description in both orientations; verify the reduced-motion preference prevents automatic playback.
- [ ] Test with physical touch devices; target sizing, reflow and orientation.
- [x] Verify deployment and repeat Lighthouse and automated accessibility tests on the live site ([results](LIVE-VALIDATION.md)).
- [ ] Review privacy, links and any new features not present in the supplied build.

## Deployment

1. Back up the existing website and keep the original source project safe.
2. Extract the **source** package into a private local development folder; run npm ci and npm run dev for editing.
3. In GreenGeeks cPanel, identify the domain document root before uploading the **deployment** package. Extract its contents so index.html is directly in that root; do not upload the source or node_modules.
4. Keep existing unrelated configuration files and domains intact; remove the uploaded ZIP after extraction. Verify routes, assets and interactive states in a private browser window.
5. Live Lighthouse and automated interaction rechecks were completed December 19, 2026. Complete the remaining manual checklist.

Build note: the local isolated environment blocks a legacy Vue CLI dependency's network-interface discovery; the game was built using a process-local fallback for that OS call, not a modification to production source. Vue CLI also warned about retained unused original image files and outdated Browserslist data. Original assets remain in the package for compatibility; these files are not fetched during the measured initial page views.
