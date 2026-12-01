# Student-Study-Portal
An interactive learning website where students can study their complete syllabus in one place, with a simple, clean and user-friendly interface built using HTML, CSS, and JavaScript.

Kaksha - Online Learning Platform | Documentation
1 # Kaksha – Online Learning Platform
2
3 **Theme:** Online Learning Platform (Web Dev I Lab – Assignment 5, Capstone: Responsive Website Project)
4
5 A responsive, single-page landing site for a fictional online learning platform called **Kaksha**. It is 
    built with only **HTML5 and CSS3** (no JavaScript, no frameworks).
6
7 ## Project structure
8
9 ```
10 kaksha/
11 ├── index.html      # semantic page structure
12 ├── style.css       # all styling, variables, layouts, breakpoints
13 ├── images/         # SVG logo, hero illustration, course art, avatars
14 └── README.md
15 ```
16
17 ## Sections implemented
18
19 | Section | What it shows |
20 | --- | --- |
21 | Header / Nav | Logo, brand name, internal links, "Skip to main content", mobile menu toggle |
22 | Hero | Headline, tagline, two call-to-action buttons, platform stats, lesson-player illustration |
23 | Courses | Six course cards in a CSS Grid with CSS-only category tabs (All, Coding, Data, Design) |
24 | How it works | Four-step ordered list |
25 | Testimonials | Three learner quotes using `figure`, `blockquote` and `figcaption` |
26 | Pricing | Starter, Pro (featured) and Team plans |
27 | FAQ | Accordion built with `details` and `summary` |
28 | Contact | Form with labels, placeholders, required fields, select, textarea and checkbox, plus an `aside` 
    with contact details |
29 | Footer | Links, SVG social icons, copyright |
30
31 ## Layout techniques and breakpoints
32
33- **Flexbox:** header, navigation, buttons, card footers, footer, form fields.
34- **CSS Grid:** hero, course cards, steps, testimonials, pricing, contact layout.
35- **CSS variables** in `:root` for colours, fonts, spacing and radius.
36- **Relative units:** `rem`, `em`, `%`, `clamp()` for fluid type and spacing.
37
38 | Breakpoint | Behaviour |
39 | --- | --- |
40 | `min-width: 1400px` | Slightly larger root font size for big screens |
41 | `max-width: 1024px` | Two-column card grids |
42 | `max-width: 768px` | Single-column grids, stacked header, hamburger menu |
43 | `max-width: 480px` | Full-width buttons, tighter padding for small phones |
44
45 ## Visual polish
46
47- Palette: ink navy, teal, marigold and sky blue, with good text contrast.
48- Fonts: Bricolage Grotesque (headings) and Figtree (body) from Google Fonts, with system fallbacks.
49- Hover effects and `transition: all 0.25s ease` on cards, buttons, links and inputs.
50- One keyframe animation: the hero illustration floats in on page load.
51- Interactive UI without JavaScript: course tabs (radio inputs), FAQ accordion (`details`), mobile menu 
    (checkbox).
52
53 ## Accessibility
54
55- Semantic elements: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`.
56- Meaningful `alt` text on every image, `aria-label` on navigation and icon links.
57- Every form field has an associated `label`.
58- Visible keyboard focus, and `prefers-reduced-motion` is respected.
59
60 ## How to open
61
62 1. Download or clone the project folder.
63 2. Double-click `index.html` to open it in any modern browser (Chrome, Edge, Firefox, Safari).
64 3. An internet connection is needed only for the Google Fonts; the site still works offline with fallback 
    fonts.
65
66 Optional: publish it with **GitHub Pages** (Settings, then Pages, then deploy from the `main` branch) and add
     the link here:

Kaksha - Online Learning Platform | Documentation
67 `https://<your-username>.github.io/<repository-name>/`
68
69 ## Notes
70
71 All course names, prices, learner names and statistics are sample content created for this student project.
