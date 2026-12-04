# Pencil Box: behind the scenes page

The files mirror your site's folders, so you can copy everything into the root of your site and commit it.

## What goes where

| File | Where | New or changed |
|---|---|---|
| `behind-the-scenes-pencil-box.html` | site root | new: the page |
| `project.css` | site root | new: the shared project-page template (only what `styles.css` doesn't have). Loads after `styles.css`; classes start `pj-`. Meant for the Postcard page and, later, the case studies too |
| `project.js` | site root | new: band grain, section strip, lazy videos, speaker button (about 6 KB), shared the same way |
| `script.js` | site root | changed, two small edits: links marked `data-no-slide` skip the page slide, and arriving at a `#section` lands there straight away instead of gliding down from the top |
| `index.html` | site root | changed, one line: the **See behind the scenes** button on the Pencil Box card |
| `images/pencil-box/` | new folder | 27 WebP images, the swallows SVG and `pencil-box-share.jpg` for link previews |
| `videos/pencil-box/` | new folder | 7 MP4 loops and their poster JPGs |

**What to commit:** everything above. If your local `script.js` or `index.html` is newer than the GitHub copy from 20 Nov, don't overwrite it. Make these two edits by hand instead:

- `script.js`, inside `initPageTransitions()`, replace
  `document.querySelectorAll('a[href*="index.html"], .back-home')`
  with
  `document.querySelectorAll('a[href*="index.html"]:not([data-no-slide]), .back-home:not([data-no-slide])')`
- `script.js`, just above `document.addEventListener('DOMContentLoaded', …)` at the top, add
  ```js
  const arrivingAtHash = !!window.location.hash;
  if (arrivingAtHash) document.documentElement.style.scrollBehavior = 'auto';
  ```
  and in `handleMotionPreferences()`, replace the line under `// Initial check` with
  ```js
  if (arrivingAtHash && document.readyState !== 'complete') {
      window.addEventListener('load', function() {
          setTimeout(function() { updateMotionPreferences(prefersReducedMotion); }, 300);
      });
  } else {
      updateMotionPreferences(prefersReducedMotion);
  }
  ```
- `index.html`, inside `<article class="pb-card pb" id="pbCard">`, add this line straight after `<div data-pencilbox></div>`:
  ```html
  <p class="pb-bts"><a href="behind-the-scenes-pencil-box.html" class="cta-button" style="margin-top: 0">See behind the scenes</a></p>
  ```

When a later "Behind the scenes" Play item replaces that button, link its card to `behind-the-scenes-pencil-box.html` the same way.


**When you change `project.css` or `project.js` later,** also change the `?v=…` tag where the page loads them (e.g. `?v=2026-12-03e` → `?v=2026-12-04a`), so browsers fetch the new file instead of a cached copy (as you already do for `pencilbox.css`).

## Optional, later

- **A photo for "What comes next?"** The section works as it is. If you add one later, the markup is waiting in an invisible comment in section 5: save the photo as `images/pencil-box/pencil-box-next-sketch.webp`, give it alt text (it has `alt="TODO"` in the comment) and uncomment it.

## Alt text

Every image has its alt text. Where several images make up one picture with one description (the six early pencil trials, the sketch and vector lids, the five pencil swatches and the three lid layouts), the description is on the first image and the others have an empty `alt=""`, so screen readers read it once instead of repeating it.

## How it behaves

- **Page entry and exit:** plain page loads, no slide. Links to the page don't contain `case-study`, so they load normally; its own links back home (back arrow, Try buttons, the "Try it" link) carry `data-no-slide`. Back home, the page opens straight at the Pencil Box (this also makes the postcard page's Back land on Play without the glide). The case studies still slide as before.
- **Links:** both **Try the pencil box** buttons and the back arrow go to `index.html#pbCard`. There's no second end button. The template's "Next: Postcard" card is left out until that page exists.
- **Videos:** nothing plays until the page has settled (about 0.7 s after it appears). `preload="none"`, so nothing downloads at first. Each video starts loading when it's about a screen away, plays while on screen and pauses when it scrolls away or the tab is hidden. They're muted, looping and `playsinline`. There's deliberately no `autoplay` attribute: it would make browsers download every video straight away, so the script starts them instead. With reduced motion, nothing plays on its own and each video shows its controls. To give a video a speaker button, add `data-sound` to its `<video>` tag (none have one now).
- **Images:** crops, tone and "Blend into page" are baked into the files, so they don't need CSS filters. Each image is sized for where it's shown at 2× (rows of three 600 px, swatches 360 px, pairs about 900–1000 px, never upscaled). Each keeps its original colour profile (most of your screenshots and photos are Display P3), so colours match what you see on your Mac; the three blended onto the page cream are converted to standard sRGB first, so their paper matches the page exactly. All have `width`/`height` and `loading="lazy"`. The page has no plain image above the fold; the cover is the video poster, which is preloaded.
- **Seam / Diagonal pairs** are cut with `clip-path`, as in the template, and the ones set to stack become two framed images on phones (600 px and narrower).
- **Section strip:** it sticks to the top and highlights the section in view, with the coral progress line. On narrow screens it starts to the right of your back arrow, which sits a little higher on this page (8 px from the top, 12 px on phones) so it lines up with the strip.

## Weight

About 3.6 MB in total: the page, CSS and JS 39 KB, images 1.15 MB, posters 0.36 MB, videos 2.1 MB. On first load only the page, the cover poster and the cover loop (~0.75 MB) download. Everything else follows as you scroll.
