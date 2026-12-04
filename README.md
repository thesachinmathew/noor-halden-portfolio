# Noor Halden — Portfolio

Zero-dependency static site (HTML, CSS, vanilla JS). All mockups are generated as inline SVG/CSS, so nothing external is loaded.

## Run
- Open `index.html` directly, or
- `npm start` (serves on http://localhost:3000), or
- VS Code: Live Server → "Open with Live Server".

## Structure
- `index.html` – shell, nav, lightbox
- `css/styles.css` – tokens, layouts, responsive rules
- `js/data.js` – three fictional projects (Lumen, Fathom, Halo) and copy
- `js/mockups.js` – SVG/CSS device, brand and ad mockup generators
- `js/app.js` – hash router, filters, prototype, lightbox, form validation
- `assets/resume.html` – printable resume (Ctrl/Cmd+P → Save as PDF)

Routes: `#/home #/product #/branding #/marketing #/consumer #/cases #/case/lumen #/about`

Edit names, email and LinkedIn in `js/data.js` (`ME`). All projects are fictional concept work.
