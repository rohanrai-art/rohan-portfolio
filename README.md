**Live URL:** https://rohanrai-art.github.io/rohan-portfolio/

## Baseline PageSpeed Insights Audit

Audited on [PageSpeed Insights](https://pagespeed.web.dev/) prior to updates:

| Category / Metric | Mobile | Desktop |
| --- | --- | --- |
| Performance | 100 | 100 |
| Accessibility | 96 | 96 |
| Best Practices | 100 | 100 |
| SEO | 90 | 90 |
| Agentic Browsing | 2/2 | 2/2 |
| First Contentful Paint (FCP) | 0.8 s | 0.2 s |
| Largest Contentful Paint (LCP) | 0.8 s | 0.2 s |
| Total Blocking Time (TBT) | 0 ms | 0 ms |
| Cumulative Layout Shift (CLS) | 0 | 0 |
| Speed Index | 0.8 s | 0.2 s |

*(Real-user CrUX Core Web Vitals data: No Data available; lab metrics shown above. Baseline audit noted missing `<meta name="description">` and missing `<main>` landmark.)*

## Post-Deploy PageSpeed Insights Audit

Re-audited on [PageSpeed Insights](https://pagespeed.web.dev/) after recent commits:

| Category / Metric | Mobile | Desktop |
| --- | --- | --- |
| Performance | 100 | 100 |
| Accessibility | 96 | 96 |
| Best Practices | 100 | 100 |
| SEO | 100 | 100 |
| Agentic Browsing | 2/2 | 2/2 |
| First Contentful Paint (FCP) | 0.8 s | 0.2 s |
| Largest Contentful Paint (LCP) | 0.8 s | 0.2 s |
| Total Blocking Time (TBT) | 0 ms | 0 ms |
| Cumulative Layout Shift (CLS) | 0 | 0 |
| Speed Index | 0.8 s | 0.2 s |

*(Real-user CrUX Core Web Vitals data: No Data available; lab metrics shown above.)*

## Optimizations & Hardening Applied (`index.html`)

- **Link Security:** Added `rel="noopener noreferrer"` to the external LinkedIn link (`target="_blank"`) to prevent tabnabbing and referrer leakage.
- **SEO & Metadata:** Added `<meta name="description">` for search engine snippets and SEO compliance.
- **Browser & Theme Integration:** Added `<meta name="theme-color" content="#0f172a">` and `<meta name="color-scheme" content="dark">` to match the dark UI theme without extra rendering overhead.
- **Zero-Request Favicon:** Added an inline SVG `<link rel="icon" type="image/svg+xml" ...>` data URI so browsers display a crisp icon with zero additional network requests.

## Before / After Summary

### PageSpeed Insights Comparison

| Category / Metric | Mobile (Before) | Mobile (After) | Desktop (Before) | Desktop (After) |
| --- | --- | --- | --- | --- |
| Performance | 100 | 100 | 100 | 100 |
| Accessibility | 96 | 96 | 96 | 96 |
| Best Practices | 100 | 100 | 100 | 100 |
| SEO | 90 | 100 (+10) | 90 | 100 (+10) |
| Agentic Browsing | 2/2 | 2/2 | 2/2 | 2/2 |
| First Contentful Paint (FCP) | 0.8 s | 0.8 s | 0.2 s | 0.2 s |
| Largest Contentful Paint (LCP) | 0.8 s | 0.8 s | 0.2 s | 0.2 s |
| Total Blocking Time (TBT) | 0 ms | 0 ms | 0 ms | 0 ms |
| Cumulative Layout Shift (CLS) | 0 | 0 | 0 | 0 |
| Speed Index | 0.8 s | 0.8 s | 0.2 s | 0.2 s |

### Technical Changes

| Area | Before | After |
| --- | --- | --- |
| External `target="_blank"` link | Missing `rel` attribute | Hardened with `rel="noopener noreferrer"` |
| Meta description | Not present (SEO: 90) | Added descriptive `<meta name="description">` (SEO: 100) |
| Browser theme integration | Not configured | Added `theme-color` (`#0f172a`) and `color-scheme` (`dark`) |
| Favicon | None (404 / missing) | Inline SVG data-URI icon (zero extra requests) |
