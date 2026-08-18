# Specification: Personal CV & Portfolio Webpage

## 1. Goal
Build a single-page, static personal CV and portfolio website for **A S Kretik**, rendering the
parsed CV data as a responsive dark-mode page, and publish the source to GitHub.

## 2. Inputs (authoritative sources)
| File | Role |
|---|---|
| `parse.md` | **Content.** All text, dates, scores, and lists. Includes a machine-readable JSON block at the bottom — treat that as the canonical shape of the data. |
| `design.md` | **Design.** Palette, typography, layout map, interactivity, and animations. Its §4 Page Layout & Content Map fixes the section order and per-section content. |
| `ASKretik_CV.pdf` | Original source; shipped alongside the page as the **CV** button target. |

Rule of precedence: if `parse.md` and `design.md` disagree on wording, `design.md` §4 wins — it is
the copy-edited presentation layer. If either disagrees with the PDF on a *fact* (a score, a date,
a name), the PDF wins.

## 3. Environment & Tooling Constraints
*   **Markup:** Raw HTML5. Single `index.html` — no templating engine, no framework.
*   **Styling:** **Tailwind CSS via the Play CDN** (`https://cdn.tailwindcss.com`), configured
    inline with the `tailwind.config` block given in `design.md` §2.1. No npm install, no build
    step, no committed CSS bundle.
    *   *Rationale:* the deliverable is a static page on GitHub Pages, and `design.md` §3 already
        requires a CDN dependency for math rendering. A build pipeline buys nothing here.
    *   *Upgrade path (optional, not required):* if the CDN's payload or FOUC becomes a problem,
        swap to the Tailwind CLI (`npx tailwindcss -i src.css -o dist/style.css --minify`) and commit
        `dist/style.css`. The config block is portable as-is.
*   **Scripting:** Vanilla JavaScript only. No jQuery, no bundler. Total JS is expected to be small
    — an `IntersectionObserver` for the scroll reveal and the KaTeX bootstrap are the whole of it.
*   **Math rendering:** KaTeX or MathJax from CDN, per `design.md` §3.
*   **No backend.** No forms that POST, no analytics, no cookies. Email is a plain `mailto:` link.
*   **Portrait embedded.** The hero photo ships inside `index.html` as a `data:image/jpeg;base64,…`
    URI rather than as a linked file. This removes the whole class of broken-image failures caused by
    a missing or mis-pathed asset, and keeps criterion §7.1 (opens standalone via `file://`) true even
    if the HTML is copied somewhere on its own. Cost: `index.html` is ~150 KB instead of ~27 KB.

## 4. Content Requirements
Every item below must appear on the page. Sourced from `parse.md`, laid out per `design.md` §4.

*   **Hero:** name, subtitle, email link (directly under the IISc line), tagline, a single **CV** button → `ASKretik_CV.pdf`, GitHub + LinkedIn icons. No "Contact Me" button.
*   **Navbar:** Education · Research · Projects · Achievements · Skills — each anchor-linked.
*   **Education:** heading "Education"; all 3 rows of the academic profile table (B.Tech 7.95/10 / Class XII 95.4% / Class X 95.4%). No "Degree:" summary line.
*   **Courses:** all 8 UG courses, under a "Courses" heading placed **below** the education table — not beside it.
*   **Research:** 2 cards — Black Hole Shadows (label "Astrophysics") and Semi-regular Hyperbolic
    Tilings (Algebraic Geometry).
*   **Projects:** 2 cards — Knowledge Distillation Paradigms (Machine Learning, title hyperlinked to
    its repo) and Regularity Preserving Relations (Automata and Computability).
*   Each of the 4 cards carries its date range and detail bullets. No display equation on the
    astrophysics card; no 63% pull-stat callout on the ML card.
*   **Achievements:** all 9 entries as a plain always-visible list on the page background — no dropdown, no card.
*   **Skills:** both groups — Programming (Python, C, C++) and Mathematics (Discrete Probability,
    Markov Chains, Combinatorics).
*   **Footer:** languages (English, Hindi, Tamil), an **Email** block (labelled "Email", not "Contact"), repeated CV + social links.

**Excluded content** (previously in circulation, deliberately dropped): project tag pills, the team
name, and the Delaney-Dress reference. Do not reintroduce them.

## 5. Design Fidelity Requirements
*   **Palette:** exactly the five colours in `design.md` §2 — `#050415` canvas, `#1e293b` surface,
    `#f8fafc` ink, `#94a3b8` muted, `#199FD4` accent — wired through the Tailwind config. No raw hex
    literals in the markup.
*   **Typography:** `Times New Roman` for `h1`–`h3`, `Arial` for body. Everything below the header
    runs +3pt (+4px) larger than the hero/navbar, which keep their original sizes.
*   **Animations:** card hover lift + accent glow and smooth anchor scrolling on the shared
    `duration-300` baseline, plus a scroll-triggered fade-up reveal on every section below the hero
    (700ms, fires once per section) — see `design.md` §3.
*   **Responsive:** verified at 375px (mobile), 768px (tablet), and 1440px (desktop). Two-column
    grids collapse to one column below `md:`. No horizontal scroll at any width.

## 6. Accessibility Requirements
*   The scroll-reveal hiding styles are scoped to `html.js`, so with JavaScript disabled every
    section renders visible rather than blank (progressive enhancement). Reduced-motion users get the
    content with the transition suppressed.
*   Semantic landmarks: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`. One `<h1>` only.
*   Visible focus rings on all interactive elements (do not `outline: none` without a replacement).
*   External links carry `target="_blank" rel="noopener"`.
*   `motion-reduce:` variants honour `prefers-reduced-motion`.
*   Body and muted text both meet WCAG AA contrast against their backgrounds.

## 7. Acceptance Criteria (Verification)
The build is done when all of the following hold:
1.  `index.html` opens directly in a browser (`file://`) and renders fully styled — no server needed.
2.  Every content item in §4 is present and matches the source data exactly (scores, dates, percentages).
3.  All five navbar links scroll to their correct sections.
4.  All 9 achievements are visible without interaction.
5.  Project cards visibly lift and glow on hover.
6.  No layout break or horizontal scroll at 375px / 768px / 1440px, at the enlarged type scale.
7.  Browser console is free of errors.
8.  All four external links resolve: CV PDF, `mailto:`, GitHub, LinkedIn.
9.  No colour outside the §2 palette appears in the rendered page.
10. The portrait renders even when `index.html` is opened from a directory containing nothing else.
11. Each section below the hero fades up on first scroll into view, and every section is visible with
    JavaScript disabled.

## 8. Deliverables & Publishing
*   **Files:**
    *   `index.html` — the complete page (markup + inline Tailwind config + inline JS + embedded portrait).
    *   `ASKretik_CV.pdf` — must sit beside `index.html` so the CV button resolves. This is now the
        page's **only** external file dependency.
    *   `README.md` — one-paragraph description, live URL, and how to run it locally.
*   **Repository:** the working directory is **not currently a git repo** — it needs `git init`
    before anything can be pushed.
    *   **Repo name is an open decision.** `ASKretik.github.io` is the natural pick for a personal
        site (GitHub Pages serves it at the root domain, no subpath). A project repo such as
        `cv-website` also works but serves from `/cv-website/`, which affects relative asset paths.
    *   Owner: `https://github.com/ASKretik`
*   **Hosting:** GitHub Pages, from the default branch. No CI workflow required — Pages serves
    static files directly.
*   **Push:** only after the acceptance criteria in §7 are met, and only on explicit go-ahead.

## 9. Open Items
*   Repository name (see §8).
*   No phone number or location was supplied; both are omitted from the page.
*   Only Knowledge Distillation has a repo link; the other three cards ship without one.
