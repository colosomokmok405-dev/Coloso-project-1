# Reyman Coloso Jr. — Personal Portfolio

A modern, responsive personal portfolio website for **Reyman Coloso Jr.**, a
2nd Year Bachelor of Science in Information Technology (BSIT) student at
**Kabankalan Catholic College Inc.**

> *"Building Skills. Exploring Technology. Creating Possibilities."*

## About This Site

This is a student portfolio built with plain **HTML5**, **CSS3**, and vanilla
**JavaScript** — no frameworks, no Bootstrap. The design follows an
industrial minimalist direction:

- **Palette:** matte black, warm ivory, burnt orange, concrete gray
- **Typography:** bold editorial display type paired with monospace labels
- **Layout:** asymmetrical grids, oversized section numbers, strong
  contrast between dark and light sections
- **Motion:** subtle scroll-reveal animations and hover transitions
  (respects `prefers-reduced-motion`)

## Sections

| Section | Content |
| --- | --- |
| Hero | Name, role, tagline, intro, profile placeholder, CTA buttons |
| About | Full personal introduction + quick facts |
| Skills | 8 student-level skill cards (HTML, CSS, Java, PHP, MySQL, etc.) |
| Projects | 3 academic/practice projects |
| Education | College info, address, and career goals |
| Contact | Contact details + demonstration form |

## Project Structure

```
coloso-project-1/
├── index.html          # Single-page markup (all sections)
├── css/
│   └── style.css       # Design system, layout, responsive styles
├── js/
│   └── script.js       # Nav toggle, scrollspy, reveal animations, form demo
├── assets/
│   ├── favicon.svg     # Site favicon
│   └── profile-placeholder.svg  # Profile photo placeholder
└── README.md
```

## Features

- Fully responsive (desktop, tablet, mobile)
- Fixed header with scroll-aware styling
- Mobile hamburger navigation with overlay menu
- Scrollspy highlighting of the active section
- IntersectionObserver-based reveal animations
- HTML5 form validation on the demo contact form
- Smooth scrolling between sections
- Semantic HTML5 structure

## Running Locally

Because this is a static site, you can open `index.html` directly in a
browser, or serve it with any static server. Examples:

```bash
# Python
python -m http.server 8000

# Node (with serve)
npx serve .
```

Then visit `http://localhost:8000`.

## GitHub Pages

The site is ready for GitHub Pages deployment — no build step required.

1. Push this repository to GitHub.
2. In **Settings → Pages**, set the source to the `main` branch, root folder.
3. The site will be live at `https://<username>.github.io/coloso-project-1/`.

## Notes

- The contact form is a **front-end demo** — it validates input and shows a
  confirmation message but does not send data anywhere.
- `assets/profile-placeholder.svg` is a placeholder; replace it with a real
  profile photo when available.
- No personal email, phone number, or social media accounts are published.
