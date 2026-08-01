# Personal Homepage — Design

## Purpose

A personal introduction/portfolio page for Leo Chen, MD: a urologic
oncologist-scientist working at the intersection of surgery, precision
medicine, and AI. Serves as the root GitHub Pages site
(`leochenmd.github.io`), replacing no existing content (nothing there
today). Audience: professional/academic visitors, e.g. collaborators,
fellowship/faculty search committees, conference contacts.

Content is a condensed set of highlights drawn from the full CV
(`ChenLeo_CV_20260701.docx`), not a full CV reproduction — the CV lists 17
peer-reviewed publications, a dense training/mentoring history, and many
awards; this page picks out the highlights and skips the rest.

## Non-goals

- Not a full CV/publication list. No pagination, filtering, or search.
- No contact form, email address, phone number, or mailing address
  anywhere on the page.
- No CMS, build step, bundler, or JS framework — plain HTML/CSS/vanilla JS,
  matching the convention already used in the sibling `anatomy_guide` repo.
- Not going live yet: the repo stays private/local and GitHub Pages stays
  disabled until the user explicitly approves publishing. This spec covers
  building and locally verifying the site only.

## Content sections (single scrolling page)

1. **Sticky nav** — name/wordmark on the left; anchor links on the right
   (About, Research, Projects, Publications); small LinkedIn
   (`linkedin.com/in/leochenmd`) and GitHub (`github.com/leochenmd`) icon
   links, opening in a new tab. No other contact info anywhere in the nav
   or footer.
2. **Hero** — circular headshot (`KaiserHeadshot.jpeg`, cropped/resized),
   name "Leo Chen, MD," a one-line tagline ("Urologic Oncologist-Scientist
   · AI & Precision Medicine"), and current role ("Society of Urologic
   Oncology Fellow, Cleveland Clinic").
3. **About** — 3-4 sentence bio: surgeon-scientist identity, training arc
   (Pittsburgh MD/PSTP → Stanford residency/chief resident → Stanford
   Clinical Assistant Professor & Kaiser Permanente attending → University
   of Toronto endourology fellowship → Cleveland Clinic SUO fellowship),
   what motivates the AI/precision-medicine focus.
4. **Research & Focus** — short blurb plus 3-4 highlight areas (e.g.
   AI-assisted surgical planning, deep learning for prostate/kidney
   imaging, precision oncology in uro-oncology). Not exhaustive, not a
   section-per-topic breakdown.
5. **Featured Projects** — two cards:
   - **AI-SKALPEL / skalpel-viewer** — kidney stone 3D surgical-planning
     visualizer; one-line description; link to GitHub
     (`github.com/leochenmd/skalpel-viewer`) if/when that repo is public
     (it is currently private — link omitted or marked private until it
     is, decided at implementation time based on current repo visibility).
   - **CT Anatomy Tutorial** — one-line description; link to the live site
     (`leochenmd.github.io/ct-anatomy-tutorial/`) and its GitHub repo
     (`github.com/leochenmd/ct-anatomy-tutorial`).
6. **Selected Publications** — 4-6 hand-picked first-author papers (not
   all 17), simply formatted (citation text, no abstracts), e.g.
   CorrSigNIA (Medical Image Analysis), the Stanford prostate MRI JU deep
   learning paper, the pediatric posterior fossa tumor AJNR paper, and the
   AI-SKALPEL AUA poster tying directly to the Featured Projects section.
   Exact picks finalized during implementation, prioritizing first-author
   + highest-relevance-to-AI/precision-medicine papers.
7. **Training highlights** — condensed one-line-per-stage timeline (not
   the CV's granular multi-line entries): Cleveland Clinic SUO Fellow →
   UofT Endourology Fellow → Stanford Clinical Asst. Professor / Kaiser
   Permanente Attending → Stanford Urology Residency (Chief Resident) →
   MD, University of Pittsburgh (Physician Scientist Training Program).
8. **Footer** — LinkedIn + GitHub links only (same as nav), no other
   contact info, small copyright line.

## Visual style

"Professional clinician with a modern feel" — in between clinical-minimal
and dark-mode tech:

- Light background (white/very light gray), dark slate body text.
- Primary color: a deep clinical blue/navy (trust, medicine). Accent
  color: a warm/teal accent used sparingly for links, section dividers,
  and the project cards' hover state — not a loud, saturated palette.
- Typography: a clean modern sans-serif (system font stack, e.g. `-apple-
  system, "Segoe UI", Inter, sans-serif` — no external font loading, to
  keep the page dependency-free) with a heavier weight for headings to
  read as "modern" without needing a second typeface.
- Generous whitespace, subtle card shadows for the project section,
  circular cropped headshot, sticky nav with a subtle background/blur on
  scroll.
- Fully responsive: nav collapses sensibly on mobile widths, hero
  stacks (photo above text), project cards go single-column.

## Technical approach

- Plain HTML/CSS/vanilla JS, single `index.html`, no build step, no
  framework — same convention as `anatomy_guide`.
- Structure:
  ```
  leochenmd.github.io/
    index.html
    assets/
      css/site.css
      img/headshot.jpg       # processed/cropped from KaiserHeadshot.jpeg
    README.md
    docs/superpowers/specs/  # this spec
  ```
- Small vanilla JS only for a nice-to-have scrollspy (highlighting the
  active nav link as the user scrolls past each section) — optional
  polish, not required for the page to function; plain anchor scrolling
  works without it.
- Headshot: crop/resize `KaiserHeadshot.jpeg` to a reasonable web size
  (e.g. ~400x400) and convert/compress for web delivery; original stays
  only in Dropbox, not committed at full resolution.
- No analytics, no third-party scripts, no external font/icon CDN calls
  (inline SVG for the LinkedIn/GitHub icons instead, to keep the page
  fully self-contained and match `anatomy_guide`'s dependency-free
  approach).

## Data flow

None — fully static, hand-authored content. No CMS, no data fetching, no
API calls. Publication/bio text is authored directly into `index.html`,
condensed from the CV rather than templated/generated from it.

## Error handling

Not applicable in the traditional sense (no runtime logic beyond nav
scrollspy). The one thing to verify carefully: every external link
(LinkedIn, GitHub, CT Anatomy Tutorial live site/repo) resolves and opens
correctly, and the skalpel-viewer link is only included if that repo is
actually public at implementation time (it is currently private).

## Testing / verification

- Local preview via `python3 -m http.server`, manual click-through of nav
  anchors and external links.
- Playwright pass (same pattern used for `anatomy_guide`): page loads with
  no console errors, all anchor links scroll to the correct section, all
  external links have correct `href`s and `target="_blank"`, responsive
  layout checked at a mobile viewport width, headshot image loads.
- No contact info (email/phone/address) present anywhere in the rendered
  HTML — explicit grep check as part of verification, not just a visual
  read-through.

## Deployment / publishing (explicitly gated)

- Repo `leochenmd.github.io` is created and worked on locally (git
  initialized already). It is **not** pushed to a public GitHub repo and
  GitHub Pages is **not** enabled as part of this work.
- If/when a GitHub remote is created, it is created **private** by
  default.
- Going public (repo visibility + enabling Pages) happens only after the
  user explicitly reviews the finished site and approves — a separate,
  confirmed step, not part of this implementation pass.

## Open items deferred to implementation

- Exact final wording of the bio, tagline, and research-focus blurb
  (drafted during implementation for the user's review, not fixed here).
- Final selection of which 4-6 publications to feature.
- Whether the skalpel-viewer project card includes a GitHub link
  (depends on that repo's visibility at the time).
