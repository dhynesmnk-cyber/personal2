# personal2

David Hynes' personal CV site. A single self-contained `index.html` (no build step, no dependencies) plus agent-readable Markdown versions.

## Files

- `index.html`: the whole website. Hash-routed views (home, Ndustrial: Coldpath + Eventpath at `#/coldpath`, Wärtsilä, Tier-1 advisory, CV, and one page per governance & observability tool: `#/gov-eval`, `#/gov-trace`, `#/gov-steer`, `#/gov-review`, `#/gov-ledger`, `#/gov-policy`, `#/gov-verify`). Home sections can be linked directly as `#/home/<section>` (for example `#/home/contact`). Live month-year stamp, scroll animations, and two interactive demos ported from the real Coldpath source (gate visualiser + suppression auditor). The formal verification page (`#/gov-verify`) adds a third demo: an exhaustive check of every run of a $1,000-a-month spend rule in a small model, showing two versions that pass every test and still break the rule. Open it directly in a browser or deploy as-is.
- `cv.pdf`: one-page PDF of the CV view, linked from the "Download CV" buttons. Regenerate it whenever the CV view changes (open `#/cv`, Print, Save as PDF, A4).
- `cv.md`: agent-readable version of the CV.
- `site.md`: agent-readable version of the full site content.
- `llms.txt`: short index for AI agents and screening tools, pointing to the files above.
- `submission-447.pdf`: the full submission to the Parliament of Australia's Joint Select Committee on Artificial Intelligence, as lodged.
- `submission-447.md`: agent-readable summary of the submission's recommendations. It deliberately leaves out the personal background in section 1; the PDF has the full text.
- `img/eventpath-*.webp`: three Eventpath screenshots for the Ndustrial case study. Account names, domains and people are replaced with placeholders before capture, so the client's target list never appears on the public site.
- `og.png`: 1200×630 link-preview image used by LinkedIn, Slack and others.
- `headshot.jpg` (add this): portrait photo, ideally 4:5 and at least 480×600. The hero shows it when the file exists and hides the slot when it does not.
- `README.md`: this file.

## Deploy (Netlify)

Drag the folder onto Netlify, or connect this repo. The site is a single static file; no build command and no publish directory other than the root are needed. Hash routes (`#/coldpath`, `#/cv`, etc.) work without redirect rules.

To deploy elsewhere, serve `index.html` from any static host.

## Notes

- All copy is written without em dashes and without "it's not X, it's Y" or "three X, one Y" constructions.
- The phone number is +61 411 039 718 (no leading 0).
- Positioning: AI Delivery Lead; Melbourne home base; remote in any time zone, hybrid or on-site, open to relocating anywhere; full-time or contracts of six months or more. Lead with flexibility: the site never states a preference for remote.
- The month-year stamp ("Anyone can build an AI tool in December 2026") in the How I run delivery section is generated from the current date in JavaScript, so it updates automatically.
- The "Why it matters now" section on the home page (`#/home/now`) is dated December 2026 to March 2027, and its figures (Amazon Threat Intelligence, Anthropic Project Glasswing, METR) and tools (AWS Greenlight, LLM-written proofs) are fixed in the copy. Review it by March 2027.
- Scroll animations respect `prefers-reduced-motion`.
- Internal links have real `#/...` addresses and use `history.pushState`, so Back, open-in-new-tab and keyboard navigation work.

## Contact

d.hynes.mnk@gmail.com · +61 411 039 718 · https://www.linkedin.com/in/david-hynes-b22608249 · https://github.com/dhynesmnk-cyber
