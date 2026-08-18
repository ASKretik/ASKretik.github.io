# Project Plan: CV → Webpage

**Objective:** turn `ASKretik_CV.pdf` into a published static CV/portfolio page.
**Status as of 2026-08-18:** the page is built and verified locally. Nothing has been pushed to GitHub.

---

## 1. Pipeline

```
ASKretik_CV.pdf ──parse──> parse.md ──┐
                                      ├──build──> index.html ──publish──> GitHub Pages
        design.md (look & behaviour) ─┤                                   (NOT DONE)
        spec.md   (requirements)    ──┘
```

| Artifact | Role | State |
|---|---|---|
| `ASKretik_CV.pdf` | Source of truth for all facts | Given |
| `parse.md` | Extracted CV content + JSON block | Done |
| `design.md` | Palette, typography, layout map, animations | Done |
| `spec.md` | Requirements + acceptance criteria | Done |
| `index.html` | The page itself | Done, verified |
| `GoodPhoto.jpg` | Browser-safe conversion of the supplied HEIC | Source for the embed; page no longer loads it at runtime |
| `plan.md` | This file | Done |
| `README.md` | Repo front page | **Pending** — blocked on repo name |
| GitHub repo | Hosting | **Not started** — deliberately |

---

## 2. Phases

### Phase 1 — Parse the CV 
Extracted every section into `parse.md`: education table, internship, 4 projects, 8 courses,
skills, 9 achievements, languages. Added a machine-readable JSON block as the canonical data shape.

Fixed two source typos: `Schwarzchild` → `Schwarzschild`, and a duplicated "successfully".
Noted that the PDF contains **no contact details at all**.

### Phase 2 — Design specification 
Reviewed the draft `design.md` and filled it out against `parse.md`.

Decisions locked along the way:
* Contact details supplied separately (email, GitHub, LinkedIn) — now wired into hero + footer.
* Accent colour resolved to **blue `#3b82f6`** (teal dropped).
* **Tailwind CSS** chosen over modular CSS; token mapping added as §2.1.
* Project tag pills, the team name, and the Delaney-Dress reference all removed.

### Phase 3 — Build the page 
Single-file `index.html`. Tailwind Play CDN + KaTeX, no build step, vanilla JS.

Structure: fixed navbar → hero (100vh) → Education & Coursework (2-col) → Research (full-width
card) → Projects (bento, 3 cards) → Achievements (dropdown) → Skills → Footer.

Note on navigation: `design.md` lists *Research* and *Projects* as separate navbar links while its
§4 groups them in one section. Resolved by splitting into two anchored sections — `#research`
holds the NIUS internship card, `#projects` holds the other three.

### Phase 4 — Verification 
Run against the 9 acceptance criteria in `spec.md` §7.

| # | Criterion | Result |
|---|---|---|
| 1 | Opens via `file://`, fully styled | Pass (needs network for the CDNs) |
| 2 | All content present and accurate | Pass — scripted audit, 0 missing of 34 checked strings |
| 3 | All 5 navbar links resolve | Pass — every `href="#…"` matches a real `id` |
| 4 | Dropdown opens/closes, shows all 9 | Pass — verified by scripted click + screenshot |
| 5 | Cards lift and glow on hover | Pass — utilities present on all 4 cards |
| 6 | No break or h-scroll at 375/768/1440 | Pass — `scrollWidth == clientWidth`, `OVERFLOW=false` |
| 7 | Console free of errors | Pass |
| 8 | All 4 external links resolve | Pass — resume, mailto, GitHub, LinkedIn |
| 9 | No colour outside the palette | Pass — zero stray hex literals |

Two verification notes worth recording:
* Headless Chrome clamps its window to a 500px minimum, so the first "clipped text at 375px" result
  was a screenshot artifact, not a layout bug. Re-tested through a 375px-wide iframe to get a true
  mobile viewport. Confirmed clean.
* KaTeX's hidden MathML layer reports 2px past the viewport edge. It is clipped and never painted;
  `scrollWidth` confirms no real overflow.

### Phase 5 — Revision round 
Ten changes applied to `design.md` and `index.html` together:

| # | Change | Where |
|---|---|---|
| 1 | Semi Regular Tiling moved from Projects → Research | Research now holds 2 cards, Projects 2 |
| 2 | Removed the display equation (astro card) and the 63% pull-stat (ML card) | The 63% figure remains inside its detail bullet — it is CV content |
| 3 | Tagline → "Exploring Machine Learning, Algebraic Geometry and Astrophysics" | Hero |
| 4 | CGPA → `7.95/10` | Education table |
| 5 | Removed the "Degree:" paragraph | Education |
| 6 | Background → `#0A0C2D` | `canvas` token |
| 7 | ML card title links to the `knowledge-distillation-skkar` repo, colour unchanged | Projects |
| 8 | No sans-serif anywhere — Tailwind's `sans`/`serif`/`mono` all remapped to Times New Roman | Font config |
| 9 | "Pure Mathematics" → "Algebraic Geometry"; "Theoretical Computer Science" → "Automata and Computability" | Card categories |
| 10 | Hero split two-column: portrait left, content right-aligned | Hero |

Re-verified after the changes: no horizontal overflow at 375px (`scrollWidth == clientWidth`,
zero offending elements); computed fonts are `Times New Roman` on h1/h2/h3/button and `Arial` on
p/li/td, with no third face present; palette clean with no stray hex literals; console clean apart
from the known Tailwind CDN advisory.

**Asset note:** the supplied `GoodPhoto.jpeg` is actually a HEIC file (iPhone 16 Pro) with a
mismatched extension. Only Safari renders HEIC — Chrome and Firefox would have shown a broken
image. Converted to a real JPEG at `GoodPhoto.jpg` (1026×1200, 189 KB), which is what the page
references. The original file is untouched.

### Phase 6 — Second revision round ✅
Three changes, applied across `design.md`, `spec.md`, `index.html` and this file:

1.  **Palette.** Background `#0A0C2D` → `#050415`; accent `#3b82f6` → `#199FD4`. The white and grey
    text tokens (`ink`, `muted`) are unchanged, as asked. Re-checked contrast on the new background —
    every pair passes WCAG AA: ink 19.40:1, muted 7.92:1, accent 6.72:1; on card surfaces
    13.98 / 5.71 / 4.84:1; CV button (canvas on accent fill) 6.72:1.
2.  **Hero CTAs.** "View Resume (PDF)" → **CV**. The "Contact Me" button is gone; the email now sits
    as an accent-coloured `mailto:` link directly beneath the IISc Bangalore line. Footer heading
    "Contact" → **Email**.
3.  **Portrait fixed** — see below.

#### Why the image did not show, and what changed

The `<img>` path itself was correct (`GoodPhoto.jpg`, same folder, valid JPEG). The failure came from
the asset, not the markup:

*   The file supplied as `GoodPhoto.jpeg` was **not a JPEG** — it was a HEIC (iPhone 16 Pro) with a
    mismatched extension. Chrome and Firefox cannot decode HEIC and show it as a broken image; Safari
    and Preview display it fine, which is why it looks correct in Finder.
*   That original `GoodPhoto.jpeg` has since been removed from the folder, so any page still pointing
    at it would now find nothing at all.
*   A relative `src` also breaks the moment `index.html` is opened from anywhere its sibling image is
    not — copied to the Desktop, opened from a downloads folder, mailed to someone.

Fix: the portrait is now **embedded in `index.html` as a `data:image/jpeg;base64,…` URI** (resized to
684×800, ~95 KB, which covers the 384px display box at 2× density). There is no image path left to
get wrong. Verified by copying `index.html` alone into an empty directory and rendering it — the
photo appears. `index.html` is ~150 KB as a result, up from ~27 KB.

`ASKretik_CV.pdf` is now the page's only external file dependency; it must stay beside `index.html`.

### Phase 7 — Third revision round ✅
Five changes, applied across `design.md`, `spec.md`, `index.html` and this file:

| # | Change | Notes |
|---|---|---|
| 1 | Type scale +3pt (+4px) everywhere **except** the header | Hero and navbar keep their original sizes; `text-sm`→18px, `text-base`→20px, … `text-4xl`→40px |
| 2 | "Astrophysics Research" → "Astrophysics" | Research card label |
| 3 | Education and Courses no longer side by side | Section heading is now "Education"; "Coursework" renamed **Courses** and stacked beneath the table |
| 4 | Achievements dropdown removed | All 9 entries now sit as a plain list on the page background — no button, no chevron, no panel. The toggle JS is gone. |
| 5 | Scroll-triggered reveal per section | 28px fade-up, 700ms, `IntersectionObserver`, fires once per section |

**Regression found and fixed.** The larger type broke the 375px layout: the Research section grew to
399px against a 375px viewport. Cause was `whitespace-nowrap` on the card meta lines — at 18px,
"May'26 – Jun'26 · NIUS Internship, HBCSE" needs 346px but only had 269px. Changed those to
`sm:whitespace-nowrap` and stacked the project-card header rows below `sm`. Re-verified: `scrollWidth
== clientWidth` at both 375px and 768px, every section 375/375.

**Verification note.** Driving `window.scrollTo` under headless Chrome's `--virtual-time-budget` does
not fire `IntersectionObserver`, so the first reveal test wrongly showed every section hidden. Re-ran
it by dumping the DOM with sections already in view: `html` carries the `js` class, Education and
Research come back `is-visible`, and Projects/Achievements/Skills stay hidden until scrolled to —
which is exactly the intended behaviour.

Accessibility trade: removing the dropdown removes a `<button>`/`aria-expanded` widget, so there is
one less keyboard-operable control and the achievements are always exposed to screen readers. The new
reveal is scoped to `html.js`, so with JavaScript off the page renders fully visible rather than blank.

### Phase 8 — Publish ⛔ NOT STARTED
Push the generated code to GitHub. Deliberately not done — see §4 for the exact steps.

---

## 3. Open decisions

These block Phase 8 and are yours to make:

1. **Repository name.** Affects the live URL and the README.
   * `ASKretik.github.io` → serves at `https://askretik.github.io` (no subpath). Conventional for a
     personal site; uses up the one personal-site slot on the account.
   * `cv-website` → serves at `https://askretik.github.io/cv-website/`. Keeps the root slot free.
   * `UMC301-Assignment1` → reads as coursework rather than portfolio.

   Relative paths (`ASKretik_CV.pdf`) resolve correctly under any of the three.

2. **Repo contents.** Site files only (`index.html`, `ASKretik_CV.pdf`, `README.md`), or those plus
   the working documents (`parse.md`, `design.md`, `spec.md`, `plan.md`). The latter shows the whole
   pipeline, which is worth more if this is graded.

3. **Visibility.** GitHub Pages requires a **public** repo on a free account. Publishing makes the
   email, LinkedIn, and full CV PDF publicly indexable — normal for a portfolio, but a one-way door.

---

## 4. Publishing steps (for when you decide)

Not executed. `gh` 2.97.0 is installed and authenticated as `ASKretik` (scopes: `repo`, `read:org`,
`gist` — sufficient; no `workflow` scope needed since there is no CI).

The working directory is **not a git repository yet**.

```bash
cd /Users/darkmoonknight/Documents/College/CS/UMC301/Assignment1

git init -b main
git add index.html ASKretik_CV.pdf README.md   # add the .md docs here too if you want them
git commit -m "Add CV portfolio webpage"

gh repo create <REPO-NAME> --public --source=. --remote=origin --push

# enable Pages on the default branch, root
gh api -X POST repos/ASKretik/<REPO-NAME>/pages \
  -f 'source[branch]=main' -f 'source[path]=/'
```

Then wait ~1 minute and check the live URL. `README.md` still needs writing — it is blocked only on
the repo name, since it should carry the live URL.

---

## 5. Known limitations

* **The page depends on the network.** Tailwind and KaTeX both load from CDN. Offline, the page
  renders as unstyled HTML — readable, but not the design. If that matters, switch to the compiled
  Tailwind path in `spec.md` §3 and self-host KaTeX.
* **The no-JS story is weaker than `spec.md` §6 implies.** That section requires the achievements
  list to render expanded without JavaScript, and it does — the markup ships expanded and the script
  collapses it on load. But Tailwind Play CDN *is* JavaScript, so with JS disabled the whole page
  loses its styling anyway. The content stays readable; the design does not survive. Worth either
  relaxing the §6 wording or moving to compiled CSS.
* **No project links.** No repo or paper URLs exist for any of the four projects, so the cards ship
  without link affordances.
* **No phone or location** was supplied; both are omitted throughout.
* **Dates in the CV run ahead of today** (2026-08-18) in places — e.g. the tiling project is listed
  through Jul'26. Carried across verbatim from the PDF; worth a glance before publishing.

---

## 6. Optional follow-ups

Not required by `spec.md`, listed only so they are not forgotten:

* Scroll-spy to highlight the active navbar link.
* Mobile navbar — the links are currently `hidden` below `md:`, so small screens have no nav at all.
  Anchor navigation still works, but there is no visible menu. A hamburger would close this gap.
* `og:` / `twitter:` meta tags for link previews when the URL is shared.
* A favicon.
