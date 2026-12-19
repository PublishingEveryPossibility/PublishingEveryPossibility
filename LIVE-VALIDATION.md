# Live deployment validation — Publishing Every Possibility

**Test date:** December 19, 2026 (4:17–4:19 AM EST for Lighthouse); browser regression followed.  
**Public website:** https://publishingeverypossibility.com/  
**Scope:** Three primary routes × mobile/desktop Lighthouse; 11 public routes with 56 automated accessibility and interaction scan states (mobile 320×800 and desktop 1440×900).

The deployed Home, Products and Live Demos HTML and primary JavaScript/CSS matched the final local deployment package byte for byte. The previous local build is documented in [ACCESSIBILITY.md](ACCESSIBILITY.md).

## Lighthouse results

Lighthouse 12.2.1, headless Chromium 131. Default mobile simulated throttling and desktop preset; one successful cold navigation audit per page/device through the test environment's network proxy. Six final URLs were the expected production routes, and all returned successful HTTP audit results.

| Page | Device | Performance (baseline → live) | Accessibility (baseline → live) | Best practices | SEO | LCP (live, s) | CLS (live) | Payload (baseline → live, MiB) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Home | Mobile | 95 → 96 | 96 → 100 | 100 | 100 | 1.39 | 0.000 | 6.41 → 0.168 |
| Home | Desktop | 95 → 92 | 96 → 100 | 100 | 100 | 0.61 | 0.000 | 6.41 → 0.273 |
| Products | Mobile | 76 → 96 | 100 → 100 | 100 | 100 | 1.54 | 0.000 | 8.66 → 1.475 |
| Products | Desktop | 79 → 95 | 100 → 100 | 100 | 100 | 0.48 | 0.000 | 8.66 → 1.472 |
| Live Demos | Mobile | 98 → 97 | 100 → 100 | 100 | 100 | 1.27 | 0.000 | 1.46 → 0.084 |
| Live Demos | Desktop | 95 → 97 | 100 → 100 | 100 | 100 | 0.47 | 0.000 | 1.46 → 0.084 |

All six runs achieved 100 accessibility, 100 best practices, 100 SEO and zero measured CLS. All scored at least 92 performance. Mobile payload fell approximately 97% on Home, 83% on Products, and 94% on Live Demos versus the previous public deployment. These are lab measurements rather than field Core Web Vitals or controlled network benchmarks.

Performance is not uniformly higher than the previous baseline: desktop Home scored 92 vs. 95, and mobile Live Demos scored 97 vs. 98. Desktop Home had a 3.27-second Speed Index despite a 0.61-second LCP; lab results may vary across network conditions. Remaining responsive-image savings were reported for desktop Home (~134 KiB), desktop Products (~24 KiB) and demos (~7–8 KiB). The original autoplay intro deliberately downloads a video asset; it is retained. Lighthouse's modern-image-format, offscreen-image and unsized-image audits passed on all six runs.

## Automated accessibility regression

- **56 live scan states, 0 detected axe-core violations**, 0 test assertion errors, 0 recorded page/HTTP/request errors, 0 horizontal-overflow states and 0 invalid main-landmark states.
- 11 routes × desktop and narrow mobile, including skip link activation and keyboard focus, carousel on-demand loading/autoplay, product controls and modal focus, continuous countdown while hidden, demo-only form status, untimed practice, keyboard memory game, research controls and intro skip/replay in normal- and reduced-motion modes.
- A read-only HTTP guard was configured to block unexpected non-read requests; the demo-only pre-order path was tested without sending an actual email.
- Manual review flags (not automatic failures): 24 states with color-contrast items and 6 with label/content-name matching items. These require human evaluation, as described in the original report.
- Eight unit tests passed on the matching local build; unit tests were not rerun on the production host.

## Evidence

- [Live Lighthouse scores (CSV)](lighthouse-live-scores.csv) — baseline, local build and live measurements.
- [Live axe scan results (CSV)](axe-live-scan-results.csv) — all 56 completed states.
- [Original remediation report](ACCESSIBILITY.md) — criteria, methodology, engineering changes and manual checklist.
- [Original Lighthouse scores](lighthouse-scores.csv) and [local axe scan results](axe-scan-results.csv) are retained for the comparison.

## Conformance status

Live automated verification is complete. Automated testing does not establish full WCAG or Section 508 conformance. Manual assistive-technology evaluation (NVDA/VoiceOver, real-device touch, zoom/reflow, forced colors and full visual contrast/animation review) is still required before asserting full conformance. No website source or deployment settings were changed during this audit.
