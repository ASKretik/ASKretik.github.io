# Webpage Design Specification: Personal CV & Portfolio

## 1. Meta & Tech Stack
*   **Framework:** Raw HTML5, **Tailwind CSS** (Play CDN, no build step), and vanilla JavaScript.
*   **Responsiveness:** Must be fully mobile-responsive. Use Tailwind's `grid`/`col-span-*` utilities for complex layouts and `flex` utilities for alignments, with `md:` as the single desktop/mobile switch.
*   **Overall Vibe:** Clean, academic, and technical. Minimalist with plenty of whitespace.

## 2. Global Styling (Design Tokens)
*   **Typography:**
    *   Headings: `Times New Roman`.
    *   Body: `Arial`
    *   **Body scale is +3pt (+4px) relative to the header.** Everything from the Education section
        down is one notch larger than the hero/navbar, which keep their original sizes: `text-sm`→18px,
        `text-base`→20px, `text-lg`→22px, `text-xl`→24px, `text-2xl`→28px, `text-3xl`→34px, `text-4xl`→40px.
    *   **No sans-serif anywhere else.** The generic `sans-serif` keyword must not appear in any font stack, and no third typeface may be introduced. Anything not explicitly body copy falls back to `Times New Roman` — including Tailwind's default `sans`, `serif`, and `mono` families, which are all remapped to it.
*   **Color Palette (Dark Mode Default):**
    *   Background: Near-black indigo (`#050415`).
    *   Surface/Card Backgrounds: Slightly lighter slate (`#1e293b`).
    *   Primary Text: Off-white (`#f8fafc`).
    *   Secondary Text: Light gray (`#94a3b8`).
    *   Accent Color: Cyan-blue (`#199FD4`) for links and hover states.

### 2.1 Tailwind token mapping

Every value above is registered once in the Tailwind config so the rest of the page uses semantic class names, never raw hexes:

```html
<script src="https://cdn.tailwindcss.com"></script>
<script>
  tailwind.config = {
    theme: {
      extend: {
        colors: {
          canvas:  '#050415',  // page background
          surface: '#1e293b',  // cards and chips
          ink:     '#f8fafc',  // primary text
          muted:   '#94a3b8',  // secondary text, dates, labels
          accent:  '#199FD4',  // links, hover states, name in hero
        },
        fontFamily: {
          heading: ['"Times New Roman"', 'Times', 'serif'],
          body:    ['Arial', 'Helvetica'],
          // Defaults remapped to Times New Roman so no stray utility can
          // reach a sans-serif face.
          sans:    ['"Times New Roman"', 'Times', 'serif'],
          serif:   ['"Times New Roman"', 'Times', 'serif'],
          mono:    ['"Times New Roman"', 'Times', 'serif'],
        },
      },
    },
  };
</script>
```

*   **Usage:** `bg-canvas`, `bg-surface`, `text-ink`, `text-muted`, `text-accent`, `border-accent`, `font-heading`, `font-body`.
*   Put `font-body bg-canvas text-ink` on `<body>`; put `font-heading` on every `h1`–`h3`.

## 3. Interactivity & Animations
*   **Smooth Scrolling:** Clicking navbar links should smoothly scroll to the section. `scroll-smooth` on `<html>`, plus `scroll-mt-20` on each section so the sticky navbar doesn't overlap the heading on landing.
*   **Hover States:** Cards should lift slightly on hover (Y-axis translation) with a subtle box-shadow glow. `transition-all duration-300 hover:-translate-y-1 hover:shadow-lg hover:shadow-accent/20 hover:border-accent`.
*   **Math Rendering:** Include a CDN link to MathJax or KaTeX in the `<head>` so any LaTeX formulas in project descriptions render beautifully.
*   **Scroll reveal:** every section below the hero — Education, Research, Projects, Achievements,
    Skills, and the footer — fades up into place the first time it enters the viewport. 28px rise,
    700ms on `cubic-bezier(0.16, 1, 0.3, 1)`, driven by an `IntersectionObserver` that unobserves
    after the first reveal so it never replays. The hero is excluded — it is above the fold.
    *   The hiding styles are scoped to `html.js` (a one-line inline shim sets the class), so with
        JavaScript off nothing is ever hidden. Reduced-motion users get the content with no transition.
*   **Shared motion language:** `duration-300` and Tailwind's default easing are the baseline for the hover transitions on the page — card lift, chip hover, link colour. The scroll reveal above runs longer by design. Wrap the lot in `motion-reduce:transition-none` to respect `prefers-reduced-motion`.

---

## 4. Page Layout & Content Map

All content below is drawn from `parse.md`, except the contact details in the box directly beneath, which were supplied separately.

**Contact details** (not present in `ASKretik_CV.pdf`):
*   Email: `kretikas@iisc.ac.in`
*   GitHub: `https://github.com/ASKretik`
*   LinkedIn: `https://www.linkedin.com/in/kretik-a-s-b66515326`

### Section 1: Hero / Header
*   **Layout:** Two-column split, full viewport height (`100vh`).
    *   **Left half — portrait.** The embedded photo (see the image asset note below), rounded, constrained to a sensible max width so it never dominates the fold.
    *   **Right half — header content**, right-aligned and vertically centred.
    *   **Mobile (`< md`):** collapses to a single column — photo on top, content beneath, centre-aligned.
*   **Content:**
    *   Name: **A S Kretik** (Large, bold, accent color).
    *   Subtitle: Undergraduate, BTech in Mathematics and Computing @ IISc Bangalore.
    *   Email: `kretikas@iisc.ac.in`, rendered as a `mailto:` link in the accent colour **directly beneath the IISc Bangalore line** — not as a button.
    *   Tagline: "Exploring Machine Learning, Algebraic Geometry and Astrophysics."
    *   Call-to-Action (CTA) Button: a single button labelled **"CV"** → `ASKretik_CV.pdf`. There is no "Contact Me" button; the email link above replaces it.
    *   Social Links: GitHub icon → `https://github.com/ASKretik`; LinkedIn icon → `https://www.linkedin.com/in/kretik-a-s-b66515326`. Both open in a new tab (`target="_blank" rel="noopener"`).
*   **Image asset note:** the supplied `GoodPhoto.jpeg` was actually a HEIC file (iPhone) with a mismatched extension — no browser except Safari renders HEIC. It was converted to a real JPEG, resized to 684×800 (enough for the 384px display box at 2× density), and **embedded directly into `index.html` as a `data:image/jpeg;base64,…` URI**. The portrait therefore has no file-path dependency: the page renders it correctly from any directory, even with no image file beside it.
*   **Navbar links (drives the smooth scroll):** Education · Research · Projects · Achievements · Skills

### Section 2: Education
*   **Heading:** "Education".
*   **Layout:** A single full-width column, stacked — Academic Profile first, Courses beneath it. Not side by side at any breakpoint.

*   **Academic Profile:**

    | Qualification | Score | Institution | Year |
    |---|---|---|---|
    | B.Tech in Mathematics and Computing | 7.95/10 | Indian Institute of Science | 2028 |
    | Class XII (CBSE) | 95.4% | Maharishi Vidya Mandir Sr. Sec. School | 2024 |
    | Class X (CBSE) | 95.4% | Maharishi Vidya Mandir Sr. Sec. School | 2022 |

*   **Courses** (heading is "Courses"; all UG level, render as a wrapped chip/pill grid; chips take the same accent-border hover as cards, without the lift):
    *   Probability and Statistics
    *   Introduction of AI and ML
    *   Automata and Computability
    *   Introduction to Stochastic Processes
    *   Numerical Methods
    *   Data Structures and Algorithms
    *   Computer Systems
    *   Linear Algebra

### Section 3: Research (Bento Box Layout)
*   **Layout:** A CSS Grid "bento box" style where each item is a distinct card. Both research cards span the full width, stacked.
*   **Card metadata:** each card carries a right-aligned date range in secondary text.

*   **Card 1: Astrophysics** — *May'26 – Jun'26 · NIUS Internship, HBCSE*
    *   Title: Tests of Gravity using Black Hole Shadows
    *   Description: Mathematical formulations for black hole geodesics, effective potentials, and shadow geometries in General Relativity.
    *   Detail bullets:
        *   Assigned under Prof. Sanved Kolekar, Indian Institute of Astrophysics, through the National Initiative on Undergraduate Students (NIUS), HBCSE.
        *   Applying four-vector mechanics to compute complex photon trajectories within curved spacetime geometries; established rigorous theoretical baselines across Schwarzschild and Kerr spacetime metrics.
        *   Simulating and analyzing the optical signatures of black hole shadows to test and evaluate theoretical models of gravity.
    *   *No display equation on this card.*

*   **Card 2: Algebraic Geometry** — *May'26 – Jul'26*
    *   Title: Semi-regular Hyperbolic Tilings
    *   Description: Research on semi-regular tilings of closed hyperbolic surfaces of genus two and above, built from Fuchsian groups.
    *   Detail bullets:
        *   Combinatorial algorithm to find a valid tiling using Fuchsian groups for a given vertex type in the hyperbolic plane, for genus ≥ 2.
        *   Used fundamental polygons and edge words to verify surface gluings, avoiding non-orientable manifolds and analyzing connections to algebraic geometry.
    *   *Carries the page's only LaTeX — the inline \(g \geq 2\) — which keeps the KaTeX hookup exercised.*

### Section 4: Projects (Bento Box Layout)
*   **Layout:** Same card treatment as Research. Two cards in a 2-up grid, reflowing to one column on mobile.

*   **Card 1: Machine Learning** — *Mar'26 – Apr'26*
    *   Title: Knowledge Distillation Paradigms — **hyperlinked** to `https://github.com/ASKretik/knowledge-distillation-skkar`, opening in a new tab. The title keeps its existing colour (primary text, not accent); only the hover state and an external-link affordance signal that it is clickable.
    *   Description: Researched homogeneous, heterogeneous, and self-distillation paradigms using Vision Transformers and CNNs.
    *   Detail bullets:
        *   Investigated KD frameworks across three paradigms: dark knowledge transfer, continual learning, and predictive reliability for medical AI.
        *   Engineered multi-exit ResNet architectures using Self-Distillation, cutting inference latency by over 63% while significantly reducing Expected Calibration Error (ECE).
        *   Implemented Masked Generative Distillation to transfer Vision Transformer shape-biases to standard CNNs; used multi-teacher feature replay to mitigate catastrophic forgetting.
    *   *No pull-stat callout — the 63% figure appears only within the detail bullet above.*

*   **Card 2: Automata and Computability** — *Mar'26 – Apr'26*
    *   Title: Regularity Preserving Relations
    *   Description: Seminar work on the Seiferas–McNaughton characterisation of relations that preserve regularity of languages.
    *   Detail bullets:
        *   Co-presented a 40-minute technical seminar unpacking the Seiferas–McNaughton paper on regularity-preserving relations.
        *   Derived the equivalence of u.p.-preserving and regularity-preserving relations, and explicitly characterised regularity-preserving functions over unary alphabets.

*   **Note:** Of the four items, only Knowledge Distillation has a repo. The other three ship without a link affordance.

### Section 5: Achievements
*   **Layout:** A plain bulleted list rendered straight onto the page background — no card, no surface panel, no expand/collapse control. All nine entries are visible at all times.
*   **Content:**
    *   AIR 3047 in JEE Advanced 2024
    *   99.59 Percentile in JEE Mains 2024
    *   Selected for Shriram Scholarship by CMI entrance exam (for Top 35 test takers)
    *   INAO Qualified (2023, 2024)
    *   State Top 1% in NSEP 2024, NSEA 2023
    *   23 Marks in SMMC 2024 (Pair)
    *   RMO 2024 Attendee
    *   IAAC Silver Honour 2024
    *   1448 Rated in Codeforces

### Section 6: Skills
*   **Layout:** Two labelled rows, each a wrapped pill grid matching the coursework chips.
*   **Programming** (proficient): Python · C · C++
*   **Mathematics** (strong): Discrete Probability · Markov Chains · Combinatorics

### Section 7: Footer
*   **Languages:** English, Hindi, Tamil
*   Repeat the resume PDF link and social icons from the hero.
*   Labelled **Email** (not "Contact"): `kretikas@iisc.ac.in` as a `mailto:` link.

---

## 5. Open Items
*   No phone number or location supplied — omitted throughout.
*   `Arial` is itself a sans-serif typeface, so §2's "no sans-serif" rule is implemented as: no generic `sans-serif` keyword in any stack, no additional typefaces, and every default family remapped to Times New Roman. Say if you meant a serif body face instead.
*   Repository name for the GitHub push — see `spec.md` §8.
