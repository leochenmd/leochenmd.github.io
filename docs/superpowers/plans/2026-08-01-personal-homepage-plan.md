# Personal Homepage Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the single-page `index.html` personal homepage for Leo Chen, MD, per the approved design spec at `docs/superpowers/specs/2026-08-01-personal-homepage-design.md`.

**Architecture:** One static `index.html` + one `assets/css/site.css`, no build step, no framework, no JS dependency beyond (optionally) a trivial scroll-reveal touch. Content is hand-authored, condensed from `ChenLeo_CV_20260701.docx`. Six sections rendered top-to-bottom, separated by full-width divider rules: Hero, About, Journey, Clinical Focus, Research, Selected Publications, Footer.

**Tech Stack:** Plain HTML5, CSS (custom properties, flexbox), vanilla JS (optional only), Python 3 + Pillow for image processing, Playwright (Python) for verification — same toolchain already used for the sibling `anatomy_guide` repo.

## Global Constraints

- No build step, no bundler, no JS framework — plain HTML/CSS/vanilla JS only (spec "Non-goals" / "Technical approach").
- No contact form, email address, phone number, or mailing address anywhere on the page, ever (spec "Non-goals", reaffirmed in "Footer").
- No Google Scholar link (spec "Content sections" item 1, confirmed by user 2026-08-01).
- No sticky nav / no nav bar of any kind — sections are separated by full-width horizontal divider rules only (spec "Content sections" intro, "Visual style").
- No external font/icon CDN calls, no analytics, no third-party scripts — GitHub/LinkedIn icons are inline SVG (spec "Technical approach").
- Institution logos come only from official brand/press-kit pages or Wikimedia Commons — never an arbitrary image-search result — and any institution without a clean available asset falls back to plain text (spec "Institution logos").
- Repo `leochenmd.github.io` stays **private**; GitHub Pages is **not** enabled at any point in this plan. Going public is a separate, explicitly-approved future step (spec "Deployment / publishing").
- Tagline is fixed verbatim: "Building AI that advances precision oncology, surgical decision-making, and medical education." Role stack is fixed verbatim: "Urologic Oncologist / Robotic Surgeon / AI Researcher." University of Toronto stage subtitle is fixed verbatim: "Endourology and Minimally Invasive Surgery Fellow." Clinical Focus tag list is fixed verbatim: Urologic Oncology, Robotic Surgery, Kidney Cancer, Bladder Cancer, Prostate Cancer, Testicular Cancer (spec, as amended 2026-08-01).

---

## File Structure

```
leochenmd.github.io/
  index.html                     # the entire page
  assets/
    css/site.css                 # all styles
    img/
      headshot.jpg                # processed from KaiserHeadshot.jpeg
      logos/
        georgia-tech.svg          # or .png — see Task 5
        pittsburgh.svg
        stanford.svg
        kaiser-permanente.svg
        university-of-toronto.svg
        cleveland-clinic.svg
  README.md
  docs/superpowers/specs/2026-08-01-personal-homepage-design.md   # already exists
  docs/superpowers/plans/2026-08-01-personal-homepage-plan.md     # this file
```

No other files. `index.html` and `site.css` are each built up incrementally across tasks — every task specifies the exact anchor comment or selector to insert at.

---

### Task 1: Project scaffold — HTML skeleton + base CSS

**Files:**
- Create: `index.html`
- Create: `assets/css/site.css`

**Interfaces:**
- Consumes: nothing (first task).
- Produces: the section skeleton every later task inserts into (anchor comments `<!-- HERO CONTENT -->`, `<!-- ABOUT CONTENT -->`, `<!-- JOURNEY CONTENT -->`, `<!-- CLINICAL FOCUS CONTENT -->`, `<!-- RESEARCH CONTENT -->`, `<!-- PUBLICATIONS CONTENT -->`, `<!-- FOOTER CONTENT -->`); CSS custom properties `--color-bg`, `--color-text`, `--color-text-muted`, `--color-primary`, `--color-accent`, `--color-border`, `--font-sans`, `--max-width`; layout classes `.site-section`, `.page`, `.section-heading`, `.site-footer`.

- [ ] **Step 1: Write `index.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Leo Chen, MD</title>
  <meta name="description" content="Leo Chen, MD — Urologic Oncologist, Robotic Surgeon, and AI Researcher.">
  <link rel="stylesheet" href="assets/css/site.css">
</head>
<body>
  <main>
    <section class="site-section hero">
      <div class="page">
        <!-- HERO CONTENT -->
      </div>
    </section>

    <section class="site-section about">
      <div class="page">
        <h2 class="section-heading">About</h2>
        <!-- ABOUT CONTENT -->
      </div>
    </section>

    <section class="site-section journey">
      <div class="page">
        <h2 class="section-heading">Journey</h2>
        <!-- JOURNEY CONTENT -->
      </div>
    </section>

    <section class="site-section clinical-focus">
      <div class="page">
        <h2 class="section-heading">Clinical Focus</h2>
        <!-- CLINICAL FOCUS CONTENT -->
      </div>
    </section>

    <section class="site-section research">
      <div class="page">
        <h2 class="section-heading">Research</h2>
        <!-- RESEARCH CONTENT -->
      </div>
    </section>

    <section class="site-section publications">
      <div class="page">
        <h2 class="section-heading">Selected Publications</h2>
        <!-- PUBLICATIONS CONTENT -->
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="page">
      <!-- FOOTER CONTENT -->
    </div>
  </footer>
</body>
</html>
```

- [ ] **Step 2: Write `assets/css/site.css`**

```css
:root {
  --color-bg: #ffffff;
  --color-text: #1f2937;
  --color-text-muted: #52606d;
  --color-primary: #14304d;
  --color-primary-light: #1f4e79;
  --color-accent: #0f766e;
  --color-border: #e2e8f0;
  --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
    Helvetica, Arial, sans-serif;
  --max-width: 760px;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--color-text);
  background: var(--color-bg);
  line-height: 1.6;
}

.page {
  max-width: var(--max-width);
  margin: 0 auto;
  padding: 0 24px;
}

.site-section {
  padding: 56px 0;
}

.site-section + .site-section {
  border-top: 1px solid var(--color-border);
}

.section-heading {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--color-primary);
  margin: 0 0 20px;
}

.site-footer {
  border-top: 1px solid var(--color-border);
  padding: 32px 0;
  text-align: center;
  color: var(--color-text-muted);
  font-size: 0.875rem;
}

@media (max-width: 640px) {
  .site-section {
    padding: 40px 0;
  }
}
```

- [ ] **Step 3: Verify it loads cleanly**

```bash
cd /home/leo/leochenmd.github.io && python3 -m http.server 8300 &
sleep 1
curl -s http://localhost:8300/ | grep -c "site-section"
kill %1
```

Expected: outputs `6` (one `.site-section` div opening tag string match per section — actually `grep -c` counts matching lines; since the HTML is multi-line pretty-printed, count of the literal string `site-section` across `class="site-section ...">` occurrences should be 6). If it doesn't return 6, check the skeleton wasn't accidentally duplicated or dropped a section.

- [ ] **Step 4: Commit**

```bash
git add index.html assets/css/site.css
git commit -m "feat: scaffold homepage skeleton and base styles"
git push
```

---

### Task 2: Process the headshot asset

**Files:**
- Create: `assets/img/headshot.jpg`

**Interfaces:**
- Consumes: source file `/mnt/c/Users/Leo/Dropbox/DigitalID/KaiserHeadshot.jpeg` (read-only, never modified).
- Produces: `assets/img/headshot.jpg`, a square (1:1) JPEG, ~500x500px, referenced by Task 3 as `assets/img/headshot.jpg`.

- [ ] **Step 1: Check Pillow is available, install if not**

```bash
python3 -c "import PIL; print(PIL.__version__)" || pip3 install --user Pillow
```

- [ ] **Step 2: Crop to square and resize**

```bash
python3 - <<'EOF'
from PIL import Image

src = "/mnt/c/Users/Leo/Dropbox/DigitalID/KaiserHeadshot.jpeg"
dst = "/home/leo/leochenmd.github.io/assets/img/headshot.jpg"

img = Image.open(src)
img = img.convert("RGB")
w, h = img.size
side = min(w, h)
left = (w - side) // 2
top = (h - side) // 2
img = img.crop((left, top, left + side, top + side))
img = img.resize((500, 500), Image.LANCZOS)
img.save(dst, "JPEG", quality=85)
print(f"saved {dst}, size={img.size}")
EOF
```

If the face isn't centered by a plain center-crop (check by opening the saved file), adjust the crop box's `left`/`top` offsets manually and re-run rather than shipping an off-center crop.

- [ ] **Step 3: Verify**

```bash
python3 -c "from PIL import Image; im = Image.open('/home/leo/leochenmd.github.io/assets/img/headshot.jpg'); print(im.size, im.format)"
ls -la /home/leo/leochenmd.github.io/assets/img/headshot.jpg
```

Expected: `(500, 500) JPEG`, file size well under 200KB (if much larger, lower quality to 75-80 and re-save).

- [ ] **Step 4: Commit**

```bash
git add assets/img/headshot.jpg
git commit -m "feat: add processed headshot asset"
git push
```

---

### Task 3: Hero section

**Files:**
- Modify: `index.html` (replace `<!-- HERO CONTENT -->`)
- Modify: `assets/css/site.css` (append hero styles)

**Interfaces:**
- Consumes: `assets/img/headshot.jpg` (Task 2); CSS variables from Task 1 (`--color-primary`, `--color-text-muted`, `--color-accent`, `--font-sans`).
- Produces: classes `.hero-content`, `.hero-photo`, `.hero-text`, `.hero-name`, `.hero-roles`, `.hero-tagline`, `.hero-links`, `.icon-link` — `.icon-link` and the inline SVG markup pattern are reused verbatim by Task 10 (Footer).

- [ ] **Step 1: Replace `<!-- HERO CONTENT -->` in `index.html`**

```html
        <div class="hero-content">
          <img class="hero-photo" src="assets/img/headshot.jpg" alt="Portrait of Leo Chen, MD" width="200" height="200">
          <div class="hero-text">
            <h1 class="hero-name">Leo Chen, MD</h1>
            <p class="hero-roles">Urologic Oncologist<br>Robotic Surgeon<br>AI Researcher</p>
            <p class="hero-tagline">Building AI that advances precision oncology, surgical decision-making, and medical education.</p>
            <div class="hero-links">
              <a class="icon-link" href="https://github.com/leochenmd" target="_blank" rel="noopener" aria-label="GitHub">
                <svg width="22" height="22" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0016 8c0-4.42-3.58-8-8-8z"/></svg>
              </a>
              <a class="icon-link" href="https://www.linkedin.com/in/leochenmd" target="_blank" rel="noopener" aria-label="LinkedIn">
                <svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
              </a>
            </div>
          </div>
        </div>
```

- [ ] **Step 2: Append hero styles to `assets/css/site.css`**

```css
.hero-content {
  display: flex;
  align-items: center;
  gap: 32px;
}

.hero-photo {
  width: 160px;
  height: 160px;
  border-radius: 50%;
  object-fit: cover;
  flex-shrink: 0;
}

.hero-name {
  font-size: 2rem;
  font-weight: 700;
  color: var(--color-primary);
  margin: 0 0 4px;
}

.hero-roles {
  font-weight: 600;
  color: var(--color-text-muted);
  margin: 0 0 12px;
}

.hero-tagline {
  max-width: 46ch;
  margin: 0 0 16px;
}

.hero-links {
  display: flex;
  gap: 16px;
}

.icon-link {
  color: var(--color-text-muted);
  display: inline-flex;
}

.icon-link:hover {
  color: var(--color-accent);
}

@media (max-width: 640px) {
  .hero-content {
    flex-direction: column;
    text-align: center;
  }

  .hero-links {
    justify-content: center;
  }
}
```

- [ ] **Step 3: Verify with Playwright**

```bash
cat > /tmp/claude-1000/-home-leo/d9895bd0-d820-4dcc-9daa-7123202bd334/scratchpad/verify_hero.py <<'EOF'
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page()
    errors = []
    page.on("console", lambda msg: errors.append(msg.text) if msg.type == "error" else None)
    page.goto("http://localhost:8300/")
    page.wait_for_load_state("networkidle")

    assert page.locator(".hero-name").inner_text() == "Leo Chen, MD"
    assert "Urologic Oncologist" in page.locator(".hero-roles").inner_text()
    assert page.locator(".hero-tagline").inner_text().startswith("Building AI that advances")

    github = page.locator('a.icon-link[href="https://github.com/leochenmd"]')
    linkedin = page.locator('a.icon-link[href="https://www.linkedin.com/in/leochenmd"]')
    assert github.get_attribute("target") == "_blank"
    assert linkedin.get_attribute("target") == "_blank"

    photo = page.locator(".hero-photo")
    assert photo.get_attribute("src") == "assets/img/headshot.jpg"
    assert page.evaluate("document.querySelector('.hero-photo').naturalWidth > 0")

    assert errors == [], f"console errors: {errors}"
    print("HERO OK")
    browser.close()
EOF
cd /home/leo/leochenmd.github.io && python3 -m http.server 8300 &
sleep 1
LD_LIBRARY_PATH="/tmp/pwdeps/extracted/usr/lib/x86_64-linux-gnu:/tmp/pwdeps/extracted/usr/lib/x86_64-linux-gnu/nss" python3 /tmp/claude-1000/-home-leo/d9895bd0-d820-4dcc-9daa-7123202bd334/scratchpad/verify_hero.py
kill %1
```

Expected: `HERO OK` printed, no assertion errors.

- [ ] **Step 4: Commit**

```bash
git add index.html assets/css/site.css
git commit -m "feat: build hero section"
git push
```

---

### Task 4: About section

**Files:**
- Modify: `index.html` (replace `<!-- ABOUT CONTENT -->`)
- Modify: `assets/css/site.css` (append about styles)

**Interfaces:**
- Consumes: `.section-heading` (Task 1).
- Produces: class `.about-bio`.

- [ ] **Step 1: Replace `<!-- ABOUT CONTENT -->` in `index.html`**

```html
        <p class="about-bio">Leo Chen is a urologic oncologist and robotic surgeon currently completing a fellowship in urologic oncology at Cleveland Clinic. His clinical training spans Stanford University School of Medicine, where he completed residency and later served as a Clinical Assistant Professor and attending urologist at Kaiser Permanente, and the University of Toronto, where he trained in endourology and minimally invasive surgery. Alongside clinical practice, he builds AI systems for medical imaging and surgical planning, including deep learning models for prostate and kidney imaging and a 3D visualization platform for kidney stone surgery. He holds an MD from the University of Pittsburgh School of Medicine and a B.S. in Applied Mathematics and Biomedical Engineering from Georgia Tech.</p>
```

- [ ] **Step 2: Append about styles to `assets/css/site.css`**

```css
.about-bio {
  max-width: 68ch;
  margin: 0;
}
```

- [ ] **Step 3: Verify content and privacy constraints**

```bash
grep -oE '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}' index.html
grep -oE '\(?[0-9]{3}\)?[-. ]?[0-9]{3}[-. ]?[0-9]{4}' index.html
```

Expected: both commands print nothing (no email address, no phone-number-shaped string anywhere in the file yet). This same pair of checks is re-run as part of Task 12's final pass across the finished page.

- [ ] **Step 4: Commit**

```bash
git add index.html assets/css/site.css
git commit -m "feat: add about section"
git push
```

---

### Task 5: Source institution logos

**Files:**
- Create: `assets/img/logos/georgia-tech.svg` (or `.png`)
- Create: `assets/img/logos/pittsburgh.svg`
- Create: `assets/img/logos/stanford.svg`
- Create: `assets/img/logos/kaiser-permanente.svg`
- Create: `assets/img/logos/university-of-toronto.svg`
- Create: `assets/img/logos/cleveland-clinic.svg`

**Interfaces:**
- Consumes: nothing.
- Produces: a file per institution at `assets/img/logos/<slug>.svg` (or `.png` if no clean vector exists) — consumed by Task 6, which references each by that exact filename. For any institution where no clean official/Commons asset can be found, this task instead records that in a short note (see Step 3) and Task 6 renders that node as plain text instead of an `<img>`.

- [ ] **Step 1: Search for each institution's official/Commons logo**

For each of the six institutions, use `WebSearch`/`WebFetch` to find a clean, transparent-background, official or Wikimedia Commons logo:

```
Georgia Institute of Technology  -> search "Georgia Tech logo site:commons.wikimedia.org" or GT's official brand/identity page
University of Pittsburgh          -> search "University of Pittsburgh logo site:commons.wikimedia.org" or Pitt's brand page
Stanford University               -> search "Stanford University seal OR logo site:commons.wikimedia.org" or Stanford's identity toolkit page
Kaiser Permanente                 -> search "Kaiser Permanente logo site:commons.wikimedia.org" or KP's newsroom/brand page
University of Toronto              -> search "University of Toronto logo site:commons.wikimedia.org" or U of T's brand page
Cleveland Clinic                  -> search "Cleveland Clinic logo site:commons.wikimedia.org" or Cleveland Clinic's newsroom/brand page
```

Prefer an SVG; a high-resolution transparent PNG is an acceptable fallback for any institution without a clean SVG.

- [ ] **Step 2: Download each found asset**

```bash
# repeat per institution once a URL is confirmed, e.g.:
curl -sL "<confirmed-asset-url>" -o /home/leo/leochenmd.github.io/assets/img/logos/georgia-tech.svg
```

- [ ] **Step 3: Verify each file and record any fallback**

```bash
cd /home/leo/leochenmd.github.io/assets/img/logos
for f in georgia-tech pittsburgh stanford kaiser-permanente university-of-toronto cleveland-clinic; do
  ls -la "$f".* 2>/dev/null || echo "MISSING: $f"
done
```

For any institution reported `MISSING` (no clean asset found after a real search — not skipped for convenience), do not fabricate or use a low-quality/unofficial image. Instead, note it explicitly in the commit message and flag it to the user; Task 6 renders that specific node's institution name as plain text with no logo image.

Open each downloaded file to confirm it actually renders as the correct institution's logo (not a broken/placeholder image) — e.g. `xdg-open` locally isn't available in this sandbox, so instead check file size is non-trivial (`ls -la`, expect several KB, not 0 bytes) and, for SVGs, `head -c 200` the file to confirm it starts with valid SVG/XML markup rather than an HTML error page.

- [ ] **Step 4: Commit**

```bash
git add assets/img/logos/
git commit -m "feat: add institution logo assets for Journey section"
git push
```

---

### Task 6: Journey and Clinical Focus sections

**Files:**
- Modify: `index.html` (replace `<!-- JOURNEY CONTENT -->` and `<!-- CLINICAL FOCUS CONTENT -->`)
- Modify: `assets/css/site.css` (append journey and tag-list styles)

**Interfaces:**
- Consumes: logo assets from Task 5 (exact filenames under `assets/img/logos/`); `.section-heading` (Task 1).
- Produces: classes `.journey-flow`, `.journey-node`, `.journey-logo`, `.journey-name` (used only for institutions with a missing-logo fallback), `.journey-subtitle`, `.tag-list`, `.tag`.

- [ ] **Step 1: Replace `<!-- JOURNEY CONTENT -->` in `index.html`**

Use this markup, adjusting any node to the plain-text fallback pattern (commented inline) if Task 5 reported that institution's logo as missing:

```html
        <ol class="journey-flow">
          <li class="journey-node">
            <img class="journey-logo" src="assets/img/logos/georgia-tech.svg" alt="Georgia Institute of Technology">
            <!-- fallback if no logo asset: <p class="journey-name">Georgia Institute of Technology</p> -->
            <p class="journey-subtitle">B.S. Applied Math &amp; Biomedical Engineering</p>
          </li>
          <li class="journey-node">
            <img class="journey-logo" src="assets/img/logos/pittsburgh.svg" alt="University of Pittsburgh">
            <p class="journey-subtitle">MD, Physician Scientist Training Program</p>
          </li>
          <li class="journey-node">
            <img class="journey-logo" src="assets/img/logos/stanford.svg" alt="Stanford University">
            <p class="journey-subtitle">Urology Residency &amp; Chief Residency</p>
          </li>
          <li class="journey-node">
            <img class="journey-logo" src="assets/img/logos/kaiser-permanente.svg" alt="Kaiser Permanente">
            <p class="journey-subtitle">Clinical Assistant Professor, Attending Urologist</p>
          </li>
          <li class="journey-node">
            <img class="journey-logo" src="assets/img/logos/university-of-toronto.svg" alt="University of Toronto">
            <p class="journey-subtitle">Endourology and Minimally Invasive Surgery Fellow</p>
          </li>
          <li class="journey-node">
            <img class="journey-logo" src="assets/img/logos/cleveland-clinic.svg" alt="Cleveland Clinic">
            <p class="journey-subtitle">Society of Urologic Oncology Fellow</p>
          </li>
        </ol>
```

- [ ] **Step 2: Replace `<!-- CLINICAL FOCUS CONTENT -->` in `index.html`**

```html
        <ul class="tag-list">
          <li class="tag">Urologic Oncology</li>
          <li class="tag">Robotic Surgery</li>
          <li class="tag">Kidney Cancer</li>
          <li class="tag">Bladder Cancer</li>
          <li class="tag">Prostate Cancer</li>
          <li class="tag">Testicular Cancer</li>
        </ul>
```

- [ ] **Step 3: Append journey and tag-list styles to `assets/css/site.css`**

```css
.journey-flow {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.journey-node {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  padding: 16px 0;
}

.journey-node:not(:last-child) {
  position: relative;
}

.journey-node:not(:last-child)::after {
  content: "";
  display: block;
  width: 2px;
  height: 24px;
  background: var(--color-border);
  margin-top: 16px;
}

.journey-logo {
  height: 48px;
  max-width: 160px;
  object-fit: contain;
}

.journey-name {
  font-weight: 600;
  color: var(--color-primary);
  margin: 0;
}

.journey-subtitle {
  color: var(--color-text-muted);
  font-size: 0.9rem;
  margin: 8px 0 0;
}

.tag-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.tag {
  border: 1px solid var(--color-primary);
  color: var(--color-primary);
  border-radius: 999px;
  padding: 6px 16px;
  font-size: 0.9rem;
  font-weight: 600;
}
```

- [ ] **Step 4: Verify with Playwright**

```bash
cat > /tmp/claude-1000/-home-leo/d9895bd0-d820-4dcc-9daa-7123202bd334/scratchpad/verify_journey.py <<'EOF'
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page()
    page.goto("http://localhost:8300/")
    page.wait_for_load_state("networkidle")

    nodes = page.locator(".journey-node")
    assert nodes.count() == 6, f"expected 6 journey nodes, got {nodes.count()}"

    subtitles = page.locator(".journey-subtitle").all_inner_texts()
    assert "Endourology and Minimally Invasive Surgery Fellow" in subtitles

    tags = page.locator(".tag").all_inner_texts()
    assert "Testicular Cancer" in tags
    assert len(tags) == 6, f"expected 6 clinical focus tags, got {len(tags)}"

    print("JOURNEY/CLINICAL FOCUS OK")
    browser.close()
EOF
LD_LIBRARY_PATH="/tmp/pwdeps/extracted/usr/lib/x86_64-linux-gnu:/tmp/pwdeps/extracted/usr/lib/x86_64-linux-gnu/nss" python3 /tmp/claude-1000/-home-leo/d9895bd0-d820-4dcc-9daa-7123202bd334/scratchpad/verify_journey.py
```

Expected: `JOURNEY/CLINICAL FOCUS OK`.

- [ ] **Step 5: Commit**

```bash
git add index.html assets/css/site.css
git commit -m "feat: add journey and clinical focus sections"
git push
```

---

### Task 7: Research section

**Files:**
- Modify: `index.html` (replace `<!-- RESEARCH CONTENT -->`)
- Modify: `assets/css/site.css` (append research styles)

**Interfaces:**
- Consumes: `.section-heading` (Task 1); the skalpel-viewer repo visibility check result (Step 1 below — already confirmed private as of 2026-08-01, but re-check live since it can change).
- Produces: classes `.research-grid`, `.research-item`.

- [ ] **Step 1: Re-check skalpel-viewer repo visibility before writing the Clinical AI blurb**

```bash
gh repo view leochenmd/skalpel-viewer --json isPrivate
```

If `isPrivate` is `true` (confirmed true as of 2026-08-01): the Clinical AI blurb below mentions "AI-SKALPEL" as **plain bold text, no link**. If it has since become `false`: change `<strong>AI-SKALPEL</strong>` to `<a href="https://github.com/leochenmd/skalpel-viewer" target="_blank" rel="noopener">AI-SKALPEL</a>` before inserting.

- [ ] **Step 2: Replace `<!-- RESEARCH CONTENT -->` in `index.html`**

```html
        <div class="research-grid">
          <div class="research-item">
            <h3>Multimodal AI</h3>
            <p>Developing multimodal deep learning models that combine imaging, clinical, and pathology data to improve cancer detection and treatment planning.</p>
          </div>
          <div class="research-item">
            <h3>Medical Imaging AI</h3>
            <p>Building deep learning pipelines for prostate and kidney MRI/CT segmentation and lesion detection, published in venues including Medical Image Analysis and the Journal of Urology.</p>
          </div>
          <div class="research-item">
            <h3>Clinical AI</h3>
            <p>Creating tools that bring AI directly into surgical decision-making, including <strong>AI-SKALPEL</strong>, a 3D visualization platform for kidney stone surgical planning.</p>
          </div>
          <div class="research-item">
            <h3>Medical Education</h3>
            <p>Teaching the next generation of AI researchers to read clinical imaging through the <a href="https://leochenmd.github.io/ct-anatomy-tutorial/" target="_blank" rel="noopener">CT Anatomy Tutorial</a>, an interactive 3D and slice viewer for abdominal CT anatomy.</p>
          </div>
        </div>
```

- [ ] **Step 3: Append research styles to `assets/css/site.css`**

```css
.research-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
}

.research-item h3 {
  color: var(--color-primary);
  font-size: 1.05rem;
  margin: 0 0 6px;
}

.research-item p {
  margin: 0;
  color: var(--color-text);
}

.research-item a {
  color: var(--color-accent);
}

@media (max-width: 640px) {
  .research-grid {
    grid-template-columns: 1fr;
  }
}
```

- [ ] **Step 4: Verify with Playwright**

```bash
cat > /tmp/claude-1000/-home-leo/d9895bd0-d820-4dcc-9daa-7123202bd334/scratchpad/verify_research.py <<'EOF'
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page()
    page.goto("http://localhost:8300/")
    page.wait_for_load_state("networkidle")

    items = page.locator(".research-item")
    assert items.count() == 4, f"expected 4 research items, got {items.count()}"

    ct_link = page.locator('a[href="https://leochenmd.github.io/ct-anatomy-tutorial/"]')
    assert ct_link.count() == 1
    assert ct_link.get_attribute("target") == "_blank"

    skalpel_link = page.locator('a[href="https://github.com/leochenmd/skalpel-viewer"]')
    # Expect 0 while the repo is private; if it's been made public, expect 1 with target=_blank instead.
    assert skalpel_link.count() == 0, "skalpel-viewer repo is private — expected no link, found one"

    print("RESEARCH OK")
    browser.close()
EOF
LD_LIBRARY_PATH="/tmp/pwdeps/extracted/usr/lib/x86_64-linux-gnu:/tmp/pwdeps/extracted/usr/lib/x86_64-linux-gnu/nss" python3 /tmp/claude-1000/-home-leo/d9895bd0-d820-4dcc-9daa-7123202bd334/scratchpad/verify_research.py
```

Expected: `RESEARCH OK`.

- [ ] **Step 5: Commit**

```bash
git add index.html assets/css/site.css
git commit -m "feat: add research section"
git push
```

---

### Task 8: Selected Publications section

**Files:**
- Modify: `index.html` (replace `<!-- PUBLICATIONS CONTENT -->`)
- Modify: `assets/css/site.css` (append publications styles)

**Interfaces:**
- Consumes: `.section-heading` (Task 1).
- Produces: class `.pub-list`.

- [ ] **Step 1: Replace `<!-- PUBLICATIONS CONTENT -->` in `index.html`**

Six hand-picked entries: three first-author AI-focused presentations/publications (including the AI-SKALPEL one, tying directly to the Research section above) plus three notable peer-reviewed co-authored papers, chosen for AI/precision-medicine relevance over the CV's other 11 publications and its awards/memberships (which stay off the page per the spec's non-goals).

```html
        <ol class="pub-list">
          <li>Chen LC, Ma J, Wang B, Pace KT. "AI-SKALPEL: AI-segmentation of kidney anatomy and lithiasis for precision and enhanced learning." <em>Journal of Urology</em>, 2026;215(5S):e101.</li>
          <li>Chen LC, Bien N, Fan RE, Rajpurkar P, Thong A, Wang N, Ahmadi S, Rusu M, Brooks J, Ng A, Sonn GA. "Automated detection of prostate cancer on multiparametric MRI using deep neural networks trained on spatial location and pathology of biopsy cores." American Urological Association National Meeting, 2019.</li>
          <li>Chen LC, Quon JL, Teslovich NC, Fan RE, Yeom K, Sonn GA. "Detection of small renal masses using deep learning." Western Section American Urological Association, 2019.</li>
          <li>Bhattacharya I, Seetharaman A, Kunder C, Shao W, Chen LC, Soerensen SJC, Wang JB, Teslovich NC, Fan RE, Ghanouni P, Brooks JD, Sonn GA, Rusu M. "Selective identification and localization of indolent and aggressive prostate cancers via CorrSigNIA: an MRI-pathology correlation and deep learning framework." <em>Medical Image Analysis</em>, 2022;75:102288.</li>
          <li>Soerensen SJC, Fan RE, Seetharaman A, Chen LC, Shao W, Bhattacharya I, Kim YH, Sood R, Borre M, Chung BI, To'o KJ, Rusu M, Sonn GA. "Deep Learning Improves Speed and Accuracy of Prostate Gland Segmentations on Magnetic Resonance Imaging for Targeted Biopsy." <em>Journal of Urology</em>, 2021;206(3):604-612.</li>
          <li>Wang NN, Zhou SR, Chen LC, Tibshirani R, Fan RE, Ghanouni P, Thong AE, To'o KJ, Ghabili K, Nix JW, Gordetsky JB, Sprenkle P, Rais-Bahrami S, Sonn GA. "The Stanford prostate cancer calculator: Development and external validation of online nomograms incorporating PI-RADS scores to predict clinically significant prostate cancer." <em>Urologic Oncology</em>, 2021;39(12):831.e19-831.327.</li>
        </ol>
```

- [ ] **Step 2: Append publications styles to `assets/css/site.css`**

```css
.pub-list {
  margin: 0;
  padding-left: 20px;
}

.pub-list li {
  margin-bottom: 14px;
  color: var(--color-text);
}

.pub-list li:last-child {
  margin-bottom: 0;
}
```

- [ ] **Step 3: Verify**

```bash
cat > /tmp/claude-1000/-home-leo/d9895bd0-d820-4dcc-9daa-7123202bd334/scratchpad/verify_pubs.py <<'EOF'
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page()
    page.goto("http://localhost:8300/")
    page.wait_for_load_state("networkidle")

    items = page.locator(".pub-list li")
    count = items.count()
    assert 4 <= count <= 6, f"expected 4-6 publications, got {count}"
    assert "AI-SKALPEL" in items.nth(0).inner_text()

    print(f"PUBLICATIONS OK ({count} entries)")
    browser.close()
EOF
LD_LIBRARY_PATH="/tmp/pwdeps/extracted/usr/lib/x86_64-linux-gnu:/tmp/pwdeps/extracted/usr/lib/x86_64-linux-gnu/nss" python3 /tmp/claude-1000/-home-leo/d9895bd0-d820-4dcc-9daa-7123202bd334/scratchpad/verify_pubs.py
```

Expected: `PUBLICATIONS OK (6 entries)`.

- [ ] **Step 4: Commit**

```bash
git add index.html assets/css/site.css
git commit -m "feat: add selected publications section"
git push
```

---

### Task 9: Footer

**Files:**
- Modify: `index.html` (replace `<!-- FOOTER CONTENT -->`)
- Modify: `assets/css/site.css` (append footer styles)

**Interfaces:**
- Consumes: `.icon-link` and the inline SVG markup from Task 3 (reused verbatim, same GitHub/LinkedIn icons and hrefs); `.site-footer` (Task 1).
- Produces: classes `.footer-links`, `.footer-copyright`.

- [ ] **Step 1: Replace `<!-- FOOTER CONTENT -->` in `index.html`**

```html
      <div class="footer-links">
        <a class="icon-link" href="https://github.com/leochenmd" target="_blank" rel="noopener" aria-label="GitHub">
          <svg width="20" height="20" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0016 8c0-4.42-3.58-8-8-8z"/></svg>
        </a>
        <a class="icon-link" href="https://www.linkedin.com/in/leochenmd" target="_blank" rel="noopener" aria-label="LinkedIn">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
        </a>
      </div>
      <p class="footer-copyright">&copy; 2026 Leo Chen.</p>
```

- [ ] **Step 2: Append footer styles to `assets/css/site.css`**

```css
.footer-links {
  display: flex;
  justify-content: center;
  gap: 16px;
  margin-bottom: 8px;
}

.footer-copyright {
  margin: 0;
}
```

- [ ] **Step 3: Verify**

```bash
cat > /tmp/claude-1000/-home-leo/d9895bd0-d820-4dcc-9daa-7123202bd334/scratchpad/verify_footer.py <<'EOF'
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page()
    page.goto("http://localhost:8300/")
    page.wait_for_load_state("networkidle")

    footer_links = page.locator(".site-footer .icon-link")
    assert footer_links.count() == 2, f"expected 2 footer icon links, got {footer_links.count()}"
    assert page.locator(".footer-copyright").inner_text().startswith("©")

    print("FOOTER OK")
    browser.close()
EOF
LD_LIBRARY_PATH="/tmp/pwdeps/extracted/usr/lib/x86_64-linux-gnu:/tmp/pwdeps/extracted/usr/lib/x86_64-linux-gnu/nss" python3 /tmp/claude-1000/-home-leo/d9895bd0-d820-4dcc-9daa-7123202bd334/scratchpad/verify_footer.py
```

Expected: `FOOTER OK`.

- [ ] **Step 4: Commit**

```bash
git add index.html assets/css/site.css
git commit -m "feat: add footer"
git push
```

---

### Task 10: Visual polish pass (responsive + hover states)

**Files:**
- Modify: `assets/css/site.css` only.

**Interfaces:**
- Consumes: all classes produced by Tasks 1, 3, 6, 7, 9.
- Produces: no new classes — refines existing rules only (adds `a:hover` states for `.research-item a`, confirms `.journey-flow`/`.tag-list`/`.research-grid` all reflow correctly under 640px, adds a subtle `.hero-photo` box-shadow for polish).

- [ ] **Step 1: Append refinement rules to `assets/css/site.css`**

```css
.research-item a:hover {
  text-decoration: none;
}

.hero-photo {
  box-shadow: 0 2px 12px rgba(20, 48, 77, 0.15);
}

a {
  color: var(--color-accent);
}
```

- [ ] **Step 2: Verify responsive layout with Playwright at a mobile viewport**

```bash
cat > /tmp/claude-1000/-home-leo/d9895bd0-d820-4dcc-9daa-7123202bd334/scratchpad/verify_responsive.py <<'EOF'
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page(viewport={"width": 375, "height": 812})
    page.goto("http://localhost:8300/")
    page.wait_for_load_state("networkidle")

    # No horizontal overflow at mobile width
    scroll_width = page.evaluate("document.documentElement.scrollWidth")
    client_width = page.evaluate("document.documentElement.clientWidth")
    assert scroll_width <= client_width + 1, f"horizontal overflow: scrollWidth={scroll_width} clientWidth={client_width}"

    page.screenshot(path="/tmp/claude-1000/-home-leo/d9895bd0-d820-4dcc-9daa-7123202bd334/scratchpad/mobile_screenshot.png", full_page=True)
    print("RESPONSIVE OK")
    browser.close()
EOF
LD_LIBRARY_PATH="/tmp/pwdeps/extracted/usr/lib/x86_64-linux-gnu:/tmp/pwdeps/extracted/usr/lib/x86_64-linux-gnu/nss" python3 /tmp/claude-1000/-home-leo/d9895bd0-d820-4dcc-9daa-7123202bd334/scratchpad/verify_responsive.py
```

Expected: `RESPONSIVE OK`, no horizontal overflow. Open the saved screenshot and visually confirm the hero stacks (photo above text), journey nodes stay centered and readable, and tag list wraps sensibly.

- [ ] **Step 3: Commit**

```bash
git add assets/css/site.css
git commit -m "style: responsive and hover polish pass"
git push
```

---

### Task 11: Full verification pass + README

**Files:**
- Create: `README.md`
- No further changes to `index.html` or `site.css` unless this pass finds a real defect (if it does, fix it in this task and note what was wrong).

**Interfaces:**
- Consumes: the finished `index.html` and `assets/css/site.css` from all prior tasks.
- Produces: nothing new — this is the final gate before considering the page done.

- [ ] **Step 1: Write `README.md`**

```markdown
# leochenmd.github.io

Personal homepage for Leo Chen, MD — a single static `index.html`, no
build step, no framework. See `docs/superpowers/specs/` for the design
spec and `docs/superpowers/plans/` for the implementation plan.

## Local preview

```
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.

## Status

This repo is private and GitHub Pages is not enabled. Publishing (making
the repo public and turning on Pages) is a separate step pending final
review and approval.
```

- [ ] **Step 2: Full-page Playwright pass**

```bash
cat > /tmp/claude-1000/-home-leo/d9895bd0-d820-4dcc-9daa-7123202bd334/scratchpad/verify_full.py <<'EOF'
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page()
    errors = []
    failed_requests = []
    page.on("console", lambda msg: errors.append(msg.text) if msg.type == "error" else None)
    page.on("requestfailed", lambda req: failed_requests.append(req.url))
    page.goto("http://localhost:8300/")
    page.wait_for_load_state("networkidle")

    assert errors == [], f"console errors: {errors}"
    assert failed_requests == [], f"failed requests: {failed_requests}"

    external_links = page.locator('a[target="_blank"]').all()
    assert len(external_links) >= 4, f"expected at least 4 external links (2 hero + 2 footer, plus research links), got {len(external_links)}"
    for link in external_links:
        assert link.get_attribute("rel") == "noopener", f"missing rel=noopener on {link.get_attribute('href')}"

    scholar_links = page.locator('a[href*="scholar.google"]')
    assert scholar_links.count() == 0, "found a Google Scholar link — spec says none"

    print("FULL PAGE OK")
    browser.close()
EOF
LD_LIBRARY_PATH="/tmp/pwdeps/extracted/usr/lib/x86_64-linux-gnu:/tmp/pwdeps/extracted/usr/lib/x86_64-linux-gnu/nss" python3 /tmp/claude-1000/-home-leo/d9895bd0-d820-4dcc-9daa-7123202bd334/scratchpad/verify_full.py
```

Expected: `FULL PAGE OK`.

- [ ] **Step 3: Explicit no-contact-info grep across the whole file**

```bash
grep -inE '(mailto:|@gmail|@[a-z0-9.-]+\.(com|edu|org)|[0-9]{3}[-. ][0-9]{3}[-. ][0-9]{4}|\([0-9]{3}\)[ ]?[0-9]{3})' index.html
```

Expected: no output. If anything matches, it's a real defect — remove it before proceeding; do not mark this task done with a match present.

- [ ] **Step 4: Kill the local server**

```bash
kill %1 2>/dev/null || true
```

- [ ] **Step 5: Commit and push**

```bash
git add README.md
git commit -m "docs: add README"
git push
git log --oneline
```

- [ ] **Step 6: Confirm deployment gate is still closed**

```bash
gh repo view leochenmd/leochenmd.github.io --json isPrivate,url
```

Expected: `isPrivate: true`. Do **not** run `gh repo edit --visibility public` or enable GitHub Pages as part of this plan — that only happens after the user explicitly reviews the finished site and approves, per the spec's "Deployment / publishing" section.

---

## Self-Review Notes

- **Spec coverage:** Hero (Task 3), About (Task 4), Journey (Task 6), Clinical Focus (Task 6), Research incl. conditional skalpel-viewer link (Task 7), Selected Publications (Task 8), Footer (Task 9), no-nav/divider layout (Task 1), responsive (Task 10), no-contact-info verification (Tasks 4 and 11), private-repo/no-Pages gate (Task 11 Step 6) — all spec sections have a task.
- **Placeholder scan:** all code blocks contain real, final content (actual bio text, actual publication citations, actual tagline/role copy) rather than TBD markers; the only genuinely open item — which exact logo file gets used per institution — is handled as a real research task (Task 5) with a defined fallback behavior, not a placeholder.
- **Type/name consistency:** `.icon-link` + its exact inline SVG markup is defined once in Task 3 and reused verbatim in Task 9; `.section-heading` (Task 1) is used identically by Tasks 4/6/7/8; anchor comments defined in Task 1 (`<!-- HERO CONTENT -->` etc.) are consumed exactly once each by their matching task; asset filenames from Task 5 match exactly what Task 6 references.
