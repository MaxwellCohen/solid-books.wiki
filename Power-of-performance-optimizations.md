Three focused changes to [solid-books](https://github.com/MaxwellCohen/solid-books) took the mobile PageSpeed Insights score from **80 to 99** and mobile Largest Contentful Paint (LCP) from **4.66 s ("poor") to 2.10 s ("good")**, without making the JavaScript bundle any bigger.

Both sites are live and run the same app: [solid-books.vercel.app](https://solid-books.vercel.app/) is `main`, and [solid-books-optimized.vercel.app](https://solid-books-optimized.vercel.app/) is the [`optimized`](https://github.com/MaxwellCohen/solid-books/tree/optimized) branch.

## PageSpeed Insights results

Measured with the PageSpeed Insights API, 5 runs per URL and device; the tables show medians. The baseline matches the original report that started this work (score 79, LCP 4.7 s).

**Mobile**

| | solid-books.vercel.app (`main`) | solid-books-optimized.vercel.app |
|---|---|---|
| Performance score | 80 (runs: 78–82) | **99** (runs: 96–99) |
| FCP | 2.41 s | **1.50 s** |
| LCP | 4.66 s (poor) | **2.10 s** (good) |
| TBT | 0 ms | 50 ms |
| CLS | 0 | 0 |
| Speed Index | 2.41 s | **1.50 s** |
| Render-blocking requests | 2 | **0** |
| CSS downloaded | 9.2 KB | 0 (inlined) |
| JS | 66.5 KB | 66.9 KB |
| Images | 1,194 KB | **226 KB** (−81%) |

**Desktop**

| | `main` | optimized |
|---|---|---|
| Performance score | 93 | **100** |
| FCP | 0.69 s | **0.36 s** |
| LCP | 1.53 s | **0.48 s** |
| Speed Index | 1.55 s | **0.43 s** |
| Images | 1,194 KB | **126 KB** |

- **Mobile LCP is now "good".** It dropped from 4.66 s to 2.10 s, under the 2.5 s threshold, and stayed between 2.10 and 2.25 s across runs.
- **No render-blocking requests remain**, which accounts for most of the 0.9 s gain in First Contentful Paint (FCP) on mobile.
- **Images are 81% smaller on mobile** (90% on desktop).
- **Total Blocking Time (TBT) rose from 0 to 50 ms on mobile** with the same amount of JS. That's still well inside "good" (under 200 ms) and looks like run-to-run noise, but it's the only metric that didn't improve.

## What changed

The work was split into separate commits so each change could be measured on its own.

1. **Self-hosted variable fonts.** Geist now comes from `@fontsource-variable` instead of Google Fonts, and the latin font file is preloaded. This removes a cross-origin stylesheet that blocked rendering for about 750 ms.
2. **Inlined CSS.** The whole Tailwind stylesheet is about 8 KB gzipped, so it goes straight into `<head>` instead of being a separate render-blocking request. It's wrapped in `<NoHydration>` so the CSS isn't also bundled into the client JS.
3. **Covers through the host's image optimizer.** Nitro's `vercel.config.images` and `netlify.config.images` options set up Vercel's and Netlify's image CDNs. Covers get an AVIF/WebP `srcset`, `sizes` values that match the real grid and detail layouts (the old ones overstated the width by about 2× on desktop), and explicit `width`/`height`. Preload links mirror the `srcset` through `imagesrcset`/`imagesizes`, so no cover downloads twice.
4. **Guardrails in CI.** A budget script fails the build on any render-blocking CSS or third-party request, or when CSS, JS (including deferred scripts) or preload counts grow past their limits. Playwright tests check that the main content and LCP image are in the server HTML before hydration, that fonts load without layout shift, that each cover downloads once at the rendered size, and that an early scroll survives hydration.

One experiment didn't make it in: giving only the first 3 covers `fetchpriority="high"` (instead of 10) made no measurable difference, so it was reverted.

## A second measurement: Lighthouse

The same Lighthouse engine, run from a laptop against both live deployments with Lighthouse's standard simulated mobile and desktop throttling, 5 runs each (medians):

**Mobile**

| | solid-books.vercel.app (`main`) | solid-books-optimized.vercel.app |
|---|---|---|
| Performance score | 93 (runs: 79–97) | **100** (runs: 99–100) |
| FCP | 1.84 s | **1.00 s** |
| LCP | 3.04 s (runs: 2.3–4.4 s) | **1.69 s** (runs: 1.4–1.9 s) |
| TBT | 58 ms | 32 ms |
| CLS | 0 | 0 |
| Speed Index | 1.84 s | **1.05 s** |
| Render-blocking requests | 2 | **0** |
| CSS downloaded | 8.5 KB | 0 (inlined) |
| JS | 63.5 KB | 64.0 KB |
| Images | 1,191 KB | **216 KB** (−82%) |

**Desktop**

| | `main` | optimized |
|---|---|---|
| Performance score | 98 | **100** |
| FCP | 0.72 s | **0.31 s** |
| LCP | 1.04 s | **0.45 s** |
| Image render delay (part of LCP) | 423 ms | **33 ms** |
| Images | 1,191 KB | **117 KB** |

- **LCP is faster and steadier.** On `main`, mobile LCP swung between 2.3 and 4.4 s across runs, which is how PageSpeed Insights can report 4.7 s and a score of 79. The optimized site stayed between 1.4 and 1.9 s.
- **The two render-blocking requests are gone** (the Google Fonts and app stylesheets). That's where the FCP gain comes from.
- **Images are much smaller and sized to the layout.** Vercel serves AVIF at the rendered size, so desktop gets smaller files than mobile instead of everyone getting the full ~300 px JPEG.
- **Unchanged:** CLS stays at 0 and JS is the same size, as expected.

- **LCP was steadier as well as faster.** On `main`, mobile LCP swung between 2.3 and 4.4 s across runs; the optimized site stayed between 1.4 and 1.9 s.
- **Image render delay** (part of LCP) on desktop fell from 423 ms to 33 ms once nothing blocked rendering.

A laptop's network and CPU aren't Google's, so these numbers are a little kinder than PageSpeed Insights. Both measurements tell the same story.
