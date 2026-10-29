On the live Vercel sites, the optimized branch scores 100 on mobile (up from 93) and roughly halves load times. I couldn't use PageSpeed Insights itself: Google's shared daily quota for keyless API calls was used up, so every request was refused. Instead I ran the same Lighthouse engine from this machine against both deployments, with Lighthouse's standard simulated mobile and desktop conditions, 5 runs each (medians below).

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

My machine's network and CPU aren't Google's, so PageSpeed Insights' own numbers will differ somewhat. Running https://pagespeed.web.dev/ on both URLs in your browser doesn't use that API quota, so you can get the official numbers there to put next to the original report.