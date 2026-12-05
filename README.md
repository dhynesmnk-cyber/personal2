# personal2

David Hynes' personal CV site. A single self-contained `index.html` (no build step, no dependencies) plus agent-readable Markdown versions.

## Files

- `index.html` — the whole website. Hash-routed views (home, Coldpath, Wärtsilä, Tier-1 advisory, CV, and one page per governance & observability tool: `#/gov-eval`, `#/gov-trace`, `#/gov-steer`, `#/gov-review`, `#/gov-ledger`, `#/gov-policy`), live month-year stamp, scroll animations, and two interactive demos ported from the real Coldpath source (gate visualiser + suppression auditor). Open it directly in a browser or deploy as-is.
- `site.md` — agent-readable version of the full site content.
- `cv.md` — agent-readable version of the CV.
- `README.md` — this file.

## Deploy (Netlify)

Drag the folder onto Netlify, or connect this repo. The site is a single static file; no build command and no publish directory other than the root are needed. Hash routes (`#/coldpath`, `#/cv`, etc.) work without redirect rules.

To deploy elsewhere, serve `index.html` from any static host.

## Notes

- All copy is written without em dashes and without "it's not X, it's Y" or "three X, one Y" constructions.
- The phone number is +61 411 039 718 (no leading 0).
- The hero date stamp is generated from the current date in JavaScript, so it updates automatically.
- Scroll animations respect `prefers-reduced-motion`.

## Contact

d.hynes.mnk@gmail.com · +61 411 039 718 · https://www.linkedin.com/in/david-hynes-b22608249 · https://github.com/dhynesmnk-cyber
