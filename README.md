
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

## Optimizations & Hardening Applied (`index.html`)

- **Link Security:** Added `rel="noopener noreferrer"` to the external LinkedIn link (`target="_blank"`) to prevent tabnabbing and referrer leakage.
- **SEO & Metadata:** Added `<meta name="description">` for search engine snippets and SEO compliance.
- **Browser & Theme Integration:** Added `<meta name="theme-color" content="#0f172a">` and `<meta name="color-scheme" content="dark">` to match the dark UI theme without extra rendering overhead.
- **Zero-Request Favicon:** Added an inline SVG `<link rel="icon" type="image/svg+xml" ...>` data URI so browsers display a crisp icon with zero additional network requests.

## Before / After Summary

| Area | Before | After |
| --- | --- | --- |
| External `target="_blank"` link | Missing `rel` attribute | Hardened with `rel="noopener noreferrer"` |
| Meta description | Not present (SEO: 90) | Added descriptive `<meta name="description">` |
| Browser theme integration | Not configured | Added `theme-color` (`#0f172a`) and `color-scheme` (`dark`) |
| Favicon | None (404 `/favicon.ico` request) | Inline SVG data-URI favicon (0 extra network requests) |
| Performance architecture | Lightweight single-file HTML/CSS | Preserved zero-dependency, fast single-file structure |
