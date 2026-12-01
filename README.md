# Student-Study-Portal
An interactive learning website where students can study their complete syllabus in one place, with a simple, clean and user-friendly interface built using HTML, CSS, and JavaScript.

Kaksha - Online Learning Platform | Documentation
 # Kaksha – Online Learning Platform

 **Theme:** Online Learning Platform (Web Dev I Lab – Assignment 5, Capstone: Responsive Website Project)

A responsive, single-page landing site for a fictional online learning platform called **Kaksha**. It is 
    built with only **HTML5 and CSS3** (no JavaScript, no frameworks).

## Project structure

```
 kaksha/
 ├── index.html      # semantic page structure
 ├── style.css       # all styling, variables, layouts, breakpoints
 ├── images/         # SVG logo, hero illustration, course art, avatars └── README.md
 
## Sections implemented

| Section | What it shows |
| --- | --- |
| Header / Nav | Logo, brand name, internal links, "Skip to main content", mobile menu toggle |
| Hero | Headline, tagline, two call-to-action buttons, platform stats, lesson-player illustration |
| Courses | Six course cards in a CSS Grid with CSS-only category tabs (All, Coding, Data, Design) |
| How it works | Four-step ordered list |
| Testimonials | Three learner quotes using `figure`, `blockquote` and `figcaption` |
| Pricing | Starter, Pro (featured) and Team plans |
| FAQ | Accordion built with `details` and `summary` |
| Contact | Form with labels, placeholders, required fields, select, textarea and checkbox, plus an `aside` 
    with contact details |
| Footer | Links, SVG social icons, copyright |

## Layout techniques and breakpoints

 **Flexbox:** header, navigation, buttons, card footers, footer, form fields.
 **CSS Grid:** hero, course cards, steps, testimonials, pricing, contact layout.
 **CSS variables** in `:root` for colours, fonts, spacing and radius.
 **Relative units:** `rem`, `em`, `%`, `clamp()` for fluid type and spacing.

| Breakpoint | Behaviour |
| --- | --- |
| `min-width: 1400px` | Slightly larger root font size for big screens |
| `max-width: 1024px` | Two-column card grids |
| `max-width: 768px` | Single-column grids, stacked header, hamburger menu |
| `max-width: 480px` | Full-width buttons, tighter padding for small phones |

## Visual polish

Palette: ink navy, teal, marigold and sky blue, with good text contrast.
Fonts: Bricolage Grotesque (headings) and Figtree (body) from Google Fonts, with system fallbacks.
Hover effects and `transition: all 0.25s ease` on cards, buttons, links and inputs.
One keyframe animation: the hero illustration floats in on page load.
Interactive UI without JavaScript: course tabs (radio inputs), FAQ accordion (`details`), mobile menu 
    (checkbox).

## Accessibility

Semantic elements: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`.
Meaningful `alt` text on every image, `aria-label` on navigation and icon links.
Every form field has an associated `label`.
Visible keyboard focus, and `prefers-reduced-motion` is respected.

## How to open
1. Download or clone the project folder.
2. Double-click `index.html` to open it in any modern browser (Chrome, Edge, Firefox, Safari).
3. An internet connection is needed only for the Google Fonts; the site still works offline with fallback 
    fonts.

Optional: publish it with **GitHub Pages** (Settings, then Pages, then deploy from the `main` branch) and add
     the link here:

Kaksha - Online Learning Platform | Documentation
67 `https://<your-username>.github.io/<repository-name>/`
68
69 ## Notes
70
71 All course names, prices, learner names and statistics are sample content created for this student project.
