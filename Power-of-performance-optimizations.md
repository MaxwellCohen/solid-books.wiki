I ran [solid-books](https://github.com/MaxwellCohen/solid-books) through PageSpeed Insights and got a 79 on mobile. Desktop was fine at 98, but on a phone the first book cover took 4.7 seconds to show up. That's firmly in "poor" territory, and for a demo meant to show off how fast Solid is, it was a little embarrassing.

So I went after it. Three fairly boring changes later, the mobile score is 99 and that cover shows up in about 2.1 seconds. The JavaScript bundle didn't grow at all.

You can compare the two yourself. [solid-books.vercel.app](https://solid-books.vercel.app/) is still running `main`, and [solid-books-optimized.vercel.app](https://solid-books-optimized.vercel.app/) is running the [`optimized`](https://github.com/MaxwellCohen/solid-books/tree/optimized) branch. Same app, same data.

## The numbers

These come from the PageSpeed Insights API. I ran each URL five times per device, since single runs bounce around by a few points, and took the median. The `main` numbers line up with the report I started from, which is reassuring.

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

The one I cared about most was mobile LCP, and it's now under the 2.5 second line where Google starts calling it "good". It also stopped jumping around. Every run landed between 2.10 and 2.25 seconds.

The biggest single win was images. The page used to download about 1.2 MB of book covers, and now it's around 226 KB on a phone and 126 KB on desktop.

Total Blocking Time went from 0 to 50 ms on mobile. I didn't add any JavaScript, so I'm fairly sure that's just noise, and it's still nowhere near the 200 ms limit. I'd rather mention it than pretend every number went down.

## What I actually changed

I did this as a handful of small commits so I could measure each one on its own instead of guessing which change helped.

### 1. Stop loading fonts from Google

The site pulled Geist from Google Fonts. That sounds harmless, but it means the browser has to connect to two more servers and download a stylesheet before it can draw any text. PageSpeed blamed it for about 750 ms of blocking.

I switched to the `@fontsource-variable` packages, so the font files now ship with the app, and added a preload for the one font file the home page actually needs. First paint on mobile dropped by almost a second from this change alone.

### 2. Put the CSS straight into the page

All of the site's CSS, Tailwind included, is about 8 KB gzipped. That's small enough that making the browser fetch it as a separate file costs more than it saves, so now it's written directly into the `<head>` of every page.

There was one Solid-specific catch. Because the document gets hydrated, a plain `<style>` tag would have shipped the whole stylesheet a second time inside the client JavaScript. Wrapping it in `<NoHydration>` keeps it server-only, and the browser leaves the existing tag alone.

### 3. Serve covers at the size they're actually shown

This is where most of the weight was. Every cover was the full Goodreads JPEG, some of them 250 KB, displayed in a grid tile about 116 pixels wide on a phone.

Vercel and Netlify both have image optimizers built in, and Nitro can set them up through its `vercel.config.images` and `netlify.config.images` options. Covers now use a `srcset`, so the browser picks a size and gets AVIF or WebP back. I also fixed the `sizes` attribute, which was claiming the images were about twice as wide as they really are on desktop, and gave every image an explicit width and height.

The detail that's easy to miss: the top covers are preloaded in the `<head>`, and those preload links have to describe exactly the same `srcset` and `sizes` as the `<img>` tags. If they don't match, the browser downloads each cover twice and the preload makes things slower.

### 4. Make it hard to undo

Performance work tends to quietly regress, so I added a couple of guardrails to CI.

A small budget script builds the site and fails if there's any render-blocking CSS, any third-party script or stylesheet in the way of rendering, or if the CSS, the JavaScript (counting deferred scripts too), or the number of preloads grows past a set limit.

There are also four Playwright tests. They check that the main content and the first cover are already in the server HTML before any JavaScript runs, that fonts load without shifting the layout, that each cover downloads exactly once at a sensible size, and that scrolling before the page finishes hydrating doesn't snap you back to the top.

My first version of the "downloads once" test passed even when I broke it on purpose, because on a high-density phone screen every option rounds up to the biggest image. Running it at 1× pixel density fixed that, and now it catches the mismatch.

### What didn't work

I tried marking only the first three covers as high priority instead of the first ten, on the theory that they'd stop fighting over bandwidth. It made no measurable difference, so I took it back out.

## Checking it a second way

Before I had PageSpeed numbers, I ran Lighthouse from my laptop against both live sites. It's the same engine with the same simulated phone and network, five runs each, medians again.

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

My laptop is faster and better connected than whatever Google runs PageSpeed on, so these numbers are a bit kinder. The pattern is the same, though. The old site's mobile LCP swung anywhere from 2.3 to 4.4 seconds depending on the run, which explains how it could score 79 one day and 93 another, and the new one barely moves.
