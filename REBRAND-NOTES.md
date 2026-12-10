# Keystone Rebrand Notes (Buildcrest template)

Source: Buildcrest Webflow construction company template
(https://buildcrest.webflow.io/), built from the free live demo,
same as Kindred, Savor and Haven.
New brand: Keystone. Template number 10.
Date: 9 Dec 2026.
Status: rebranded, verified locally. Not yet on GitHub or Vercel. No repo yet.

## Structure

- `archive/`: the Buildcrest download as captured, untouched. Do not edit.
- `working-copy/`: the rebranded Keystone static site. This is what ships.
- `deploy/`: `download.py`, `repair-assets.py`, `build-working-copy.py`,
  `rebrand.py`, `build-logo.py`, `prune.py`, `verify-local.py`,
  `final-check.py`.
- `verification/`: screenshots from the download and rebrand checks.
- `keystone-home-1440x960.png`: home page screenshot at 1440x960, for the portfolio card.

## Pages and routes (35)

- `/` (home), `/about`, `/blog`, `/contact`, `/project`, `/service`,
  `/style-guide`, `/changelog`, `/licenses`, `/privacy-policy`,
  `/terms-conditions`, `/404`.
- 5 blog posts: key-structural-decisions-that-matter,
  managing-a-successful-construction-project,
  what-businesses-should-know-before-building,
  how-smart-planning-prevents-overruns,
  how-to-upgrade-while-staying-operational.
- 12 project pages: axis-office-complex, central-business-tower,
  horizon-living-estate, metro-retail-hub, urban-exchange-development,
  oakridge-residences, willow-park-townhomes, crestview-apartments,
  heritage-row-renewal, downtown-office-upgrade,
  riverside-home-extension, market-street-fit-out.
- 6 service pages: commercial-construction, custom-homes,
  home-building, industrial-facilities, manufacturing-facilities,
  retail-office-fit-outs.
- 9 routes were found by the crawler beyond the 26 seeds: the 2 extra
  blog posts and 7 extra project pages listed above.

## Download

- `deploy/download.py` fetched 35 routes and 176 assets, 20 MB.
- 20 first-pass failures, all the same cause: the URL collector's
  regex excluded ")", so filenames with parentheses such as
  "Frame 2147239180 (2).avif" were truncated and returned 403.
  `deploy/repair-assets.py` re-collected URLs with a fixed collector
  (parens allowed, comma-joined video URLs split, trailing `")`
  stripped) and repaired 10 files; the hero video mp4, webm and
  poster were already in the manifest from a later round. After the
  repair every URL referenced by the site's text files resolves and
  the manifest failure list was cleared.
- The site also carried a marketplace review snippet,
  `window.__WF_REVIEW_BRIDGE` with a bridgeToken, phoning home to
  validation-worker.createsomething.workers.dev. The inline script
  block was removed in `build-working-copy.py`. No trace of it
  remains.

## Brand changes

- Text: "Buildcrest" replaced with "Keystone" 408 times plus 38
  lowercase "buildcrest" (asset names and URLs) across all 35 HTML
  files. Titles, meta titles and descriptions, nav wordmark, footer,
  headings, copyright "© 2026 Keystone All rights reserved."
- Title suffix " - Webflow HTML website template" stripped from every
  page title and meta title (105 replaces). The `<meta
  name="generator" content="Webflow">` tag removed from all 35 pages.
- Meta description "A professional Webflow template" reworded to
  "A professional website template".
- "Powered by Webflow" footer badge (`<div>Powered by <a
  href="https://www.webflow.com">Webflow</a></div>`) removed from all
  35 pages.
- Logo rebuilt by `deploy/build-logo.py`: the original lockup is a
  two-tone wordmark drawn as SVG paths, "Build" in one colour and
  "crest" in another, no separate mark. It was re-rendered with PIL
  in the site's own font, AspektaVF (the TTF downloaded as a site
  asset), keeping the same split: "Key" in the accent colour,
  "stone" in the second colour. Nav (460x88 canvas, amber on white),
  footer (788x152, white on grey #7C7C7C), big footer wordmark
  (1385x235, amber on white). The three `<img>` srcs were rewritten
  to the new PNG files and the old SVG files deleted.
- Favicons rebuilt: an amber keystone trapezoid (wider at the top)
  on the dark brand background (35, 28, 20). 32x32 PNG and WEBP,
  256x256 Web Clip PNG.
- Contact details: info@buildcrest.com to info@keystone.com. Phone
  +1 (000) 000-0000 and address 1234 Maple Avenue, Los Angeles,
  CA 90001, US left as clearly placeholder details, no real details
  invented. Alexander needs to supply real contact details.
- Footer legal links: template typos fixed, "Social Meda" to
  "Social Media", "Styleguide" to "Style Guide". Section headings
  fixed too, "Service Provide" to "Services Provided" and "What Our
  Customer Say" to "What Our Customers Say".
- Shared CSS file renamed from
  buildcrest.webflow.shared.58e91ef17.css to
  keystone.shared.58e91ef17.css, references updated in all 35 pages.
  Trap found and fixed: the generic lowercase replace ran before
  the specific CSS rule, so the HTML briefly pointed at
  keystone.webflow.shared while the file was keystone.shared and
  the stylesheet 404d on every page (36 console errors in the first
  verify run). `rebrand.py` now runs the specific CSS rule first.
- No visible Webflow or Framer text or badge anywhere. The webflow.js
  script files are a code dependency, left as-is, not visible
  branding. The GSAP 3.12.5 files from cdnjs are also kept as a code
  dependency: the template's inline code calls gsap and
  ScrollTrigger on all 35 pages, so removing them would break the
  animations. The GSAP 3.15.0 files (4 files) were pruned as
  unreferenced after their script tags were removed.

## Pruning

- 4 unreferenced files removed (15 KB): GSAP 3.15.0 CustomEase,
  SplitText, gsap.min.js and ScrollTrigger.min.js, whose script tags
  were removed in the build step and nothing references.
- `deploy/prune.py` first flagged 10 more files, all false positives:
  filenames with parentheses, where the pages use %20 with literal
  parens and the script's quote() encoded parens as %28/%29.
  Prune now also checks the literal-parens form. After the fix it
  reports 0 unreferenced files.

## Verification (local, Playwright route interception, sandboxed Chromium)

- All 35 routes load, titles read Keystone (or the page name), hero
  "Build What Your Dream Depends On" renders, no horizontal overflow
  at 1440 wide (scrollWidth 1440 equals clientWidth 1440).
- Home page: 0 console errors, 0 failed requests. The stats video
  plays (readyState 4). Lenis smooth scroll works, Webflow IX present.
- Rendered text checked on 11 sampled pages (home, about, service,
  project, blog, contact, one blog post, one project page, one
  service page, style guide, 404): zero "Buildcrest" and zero
  "Webflow" text visible.
- The flagged "broken" images in the verify output are false
  positives: lazy images inside hidden slider slides (the 3 hero
  backgrounds, testimonial photos, project images), hover state
  duplicates of the arrow icons, and the hidden video play button.
  A focused probe showed the hero backgrounds decode
  (naturalWidth 1440 and 2160) and the arrow icons render
  (naturalWidth 20) in their visible copies, and the SVG check in
  `final-check.py` shows 50 of 65 SVGs rendering with the other 15
  all inside hidden elements.
- Home screenshot at 1440x960: nav shows the Keystone logo, hero
  slider on slide 2 of 3, footer shows the Keystone logo, fixed legal
  links, info@keystone.com and "© 2026 Keystone All rights reserved."
- Note for future runs: Lenis hijacks window.scrollTo, so a
  scroll-back before a screenshot leaves the shot at the footer.
  Both verify and final-check now reload the home page fresh for
  the top screenshot.

## Caveats (not changed)

- Sample data is template content, not his results: 15+ years of
  construction experience, 120+ projects delivered, 98% projects
  completed on schedule, all project names, locations, dates and
  stories, all 5 testimonials, all blog posts by "Oliver Hayes",
  all FAQ answers. Never quote them as real results.
- Contact details are placeholders: info@keystone.com is a rebranded
  placeholder, phone is +1 (000) 000-0000, address is 1234 Maple
  Avenue, Los Angeles, CA 90001, US, hours 9:00 AM to 5:00 PM.
- The contact form is front end only: method get, no action, the
  submission goes nowhere in the static copy. There is no newsletter
  form.
- Footer legal pages (Licence, Privacy, T and C) are real pages.
  Social links point to generic facebook.com, x.com, linkedin.com
  and instagram.com homepages, not his profiles.
- Projects and blog were CMS-powered on Webflow. In the static copy
  every CMS item is baked in as a plain HTML page. No new post or
  project can be added without editing HTML. All CMS content is fixed
  at download time.
- The 404 page is a real route. The changelog, licenses and style
  guide pages are included as downloaded.
- The shared CSS file is 226 KB and the site is 20 MB total, mostly
  avif and webp photos plus one hero video (mp4 and webm).

## Files for the GitHub push

- Text manifest (snapshot push, text files only):
  `~/workspace/buildcrest-template/keystone-paths.txt`, NUL delimited.
- Binary batches (browser upload, at most 18 files per batch):
  `~/workspace/buildcrest-template/keystone-binary-batches.txt`.
- Text files: 35 HTML, 15 JS, 2 CSS, 19 SVG, sitemap.xml, robots.txt,
  REBRAND-NOTES.md.
- Binary files: 68 avif, 64 webp, 9 png, 3 jpg, 1 mp4, 1 webm, 1 ttf.
