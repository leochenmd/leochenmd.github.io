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

Revised per the user's own outline pass (2026-08-01), replacing the earlier
nav-driven structure with a continuous top-to-bottom narrative separated by
full-width divider rules — no sticky nav, no Contact section, no email
link anywhere on the page.

1. **Hero** — circular headshot (`KaiserHeadshot.jpeg`, cropped/resized),
   name "Leo Chen, MD," a stacked role line ("Urologic Oncologist / Robotic
   Surgeon / AI Researcher"), tagline ("Building AI that advances precision
   oncology, surgical decision-making, and medical education."), and
   GitHub (`github.com/leochenmd`) + LinkedIn (`linkedin.com/in/leochenmd`)
   icon links opening in a new tab. No Google Scholar link, no email link.
2. **About** — 3-4 sentence bio: surgeon-scientist identity, training arc,
   what motivates the AI/precision-medicine focus.
3. **Journey** — vertical flow, one node per stage, rendered using each
   institution's official logo (not text arrows): Georgia Tech →
   University of Pittsburgh → Stanford → Kaiser Permanente → University of
   Toronto → Cleveland Clinic. Each node pairs the logo with a short
   subtitle (degree/role) underneath: "B.S. Applied Math & Biomedical
   Engineering" / "MD, Physician Scientist Training Program" / "Urology
   Residency & Chief Residency" / "Clinical Assistant Professor, Attending
   Urologist" / "Endourology and Minimally Invasive Surgery Fellow" /
   "Society of Urologic Oncology Fellow". See "Institution logos" under
   Technical approach for sourcing/usage details.
4. **Clinical Focus** — a short tag/pill list, not prose: Urologic
   Oncology, Robotic Surgery, Kidney Cancer, Bladder Cancer, Prostate
   Cancer, Testicular Cancer.
5. **Research** — four one-sentence blurbs, each its own short block:
   - **Multimodal AI** — one sentence.
   - **Medical Imaging AI** — one sentence.
   - **Clinical AI** — one sentence; includes an inline link to
     AI-SKALPEL/skalpel-viewer (kidney stone 3D surgical-planning
     visualizer), matching the tagline's "surgical decision-making." Link
     to GitHub (`github.com/leochenmd/skalpel-viewer`) only if/when that
     repo is public (currently private — omit the link until it is,
     decided at implementation time based on current repo visibility).
   - **Medical Education** — one sentence; includes an inline link to the
     CT Anatomy Tutorial (live site `leochenmd.github.io/ct-anatomy-
     tutorial/` and its GitHub repo `github.com/leochenmd/ct-anatomy-
     tutorial`), matching the tagline's "medical education."
   No separate "Featured Projects" section — project links live inline
   inside these Research blurbs instead, per the user's explicit choice.
6. **Selected Publications** — 4-6 hand-picked first-author papers (not
   all 17), simply formatted (citation text, no abstracts), e.g.
   CorrSigNIA (Medical Image Analysis), the Stanford prostate MRI JU deep
   learning paper, the pediatric posterior fossa tumor AJNR paper, and the
   AI-SKALPEL AUA poster (which also ties to the Clinical AI blurb above).
   Exact picks finalized during implementation, prioritizing first-author
   + highest-relevance-to-AI/precision-medicine papers.
7. **Footer** — GitHub + LinkedIn links only (mirrors the hero), small
   copyright line. No Contact section, no email link, no other contact
   info anywhere on the page.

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
- Generous whitespace, circular cropped headshot, full-width horizontal
  divider rules between sections (matching the user's own mockup) instead
  of a nav bar — the page reads as one continuous top-to-bottom narrative.
- Journey section rendered as a vertical flow of institution logos (each
  logo sized/boxed consistently regardless of the source logo's native
  aspect ratio, e.g. a fixed-height container with the logo centered) with
  a subtitle underneath each, connected by a simple line/arrow between
  nodes; Clinical Focus rendered as small pill/tag elements; Research
  rendered as four short stacked blocks.
- Fully responsive: hero stacks (photo above text/links), Journey nodes
  and Clinical Focus tags reflow sensibly at mobile widths (logos likely
  shrink and the flow may go single-column on narrow screens).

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
      img/logos/              # institution logos for the Journey section
    README.md
    docs/superpowers/specs/  # this spec
  ```
- No nav bar and thus no scrollspy JS needed — the page has no JS
  dependency beyond, optionally, a trivial fade/reveal-on-scroll touch if
  it's cheap to add cleanly; not required for the page to function.
- Headshot: crop/resize `KaiserHeadshot.jpeg` to a reasonable web size
  (e.g. ~400x400) and convert/compress for web delivery; original stays
  only in Dropbox, not committed at full resolution.
- No analytics, no third-party scripts, no external font/icon CDN calls
  (inline SVG for the LinkedIn/GitHub icons instead, to keep the page
  fully self-contained and match `anatomy_guide`'s dependency-free
  approach).

### Institution logos

Six logos needed: Georgia Tech, University of Pittsburgh, Stanford,
Kaiser Permanente, University of Toronto, Cleveland Clinic. These are
each institution's registered trademark — using them here to factually
identify "where I trained/worked" on a personal, non-commercial page is
standard practice (the same way a CV or LinkedIn profile shows employer
logos) and doesn't imply endorsement by the institution, but sourcing
still matters:

- Pull each logo from the institution's own official brand/press-kit
  page where one is published, or a clean vector copy from Wikimedia
  Commons (most major universities/hospital systems have one) — not an
  arbitrary image-search result, to keep quality and provenance clean.
- Store as `assets/img/logos/<institution-slug>.svg` (or `.png` if no
  clean SVG is available), sized/boxed consistently in CSS so differing
  native logo proportions don't break the row/column alignment.
- Each gets descriptive `alt` text (institution name) for accessibility;
  this is also what a screen reader announces in place of the logo image,
  so the subtitle text doesn't need to repeat the institution name if the
  alt text already carries it.
- If a clean official/Commons asset can't be found for a given
  institution at implementation time, fall back to that node's plain
  institution-name text rather than a low-quality or unofficial logo —
  flagged to the user rather than silently shipping a mediocre image.

## Data flow

None — fully static, hand-authored content. No CMS, no data fetching, no
API calls. Publication/bio text is authored directly into `index.html`,
condensed from the CV rather than templated/generated from it.

## Error handling

Not applicable in the traditional sense (no nav/scrollspy logic anymore).
The one thing to verify carefully: every external link (GitHub, LinkedIn,
CT Anatomy Tutorial live site/repo) resolves and opens correctly, and the
skalpel-viewer link is only included if that repo is actually public at
implementation time (it is currently private).

## Testing / verification

- Local preview via `python3 -m http.server`, manual click-through of all
  external links.
- Playwright pass (same pattern used for `anatomy_guide`): page loads with
  no console errors, all external links have correct `href`s and
  `target="_blank"`, responsive layout checked at a mobile viewport width,
  headshot image loads, Journey/Clinical Focus/Research sections render
  correctly at both desktop and mobile widths.
- No contact info (email/phone/address) present anywhere in the rendered
  HTML — explicit grep check as part of verification, not just a visual
  read-through. No Google Scholar link present either, per the final
  answer (GitHub + LinkedIn only).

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

- Exact final wording of the bio and the four Research blurbs (drafted
  during implementation for the user's review, not fixed here).
- Final selection of which 4-6 publications to feature.
- Whether the skalpel-viewer link (inside the Clinical AI blurb) is
  included (depends on that repo's visibility at the time).
- Which specific official/Commons logo asset is used per institution
  (resolved per-institution during implementation; any institution
  without a clean available logo falls back to plain text per the
  "Institution logos" note above).
