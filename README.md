# trakr° — website redesign

A from-scratch marketing site for Trakr (marketing research & consultancy), rebuilt against the official
`brand guidelines v4.0` (dark ink base, signal red `#CF2E2E` accent, Tektur/Cairo/Tajawal/JetBrains Mono
type system, tracking-dot motif) and the content published on trakrconsult.com (mission, vision, services,
stats, case studies, contact).

## Structure

- `index.html` — single-page site: hero, stats, approach, services, process, selected work, FAQ, contact.
- `assets/css/styles.css` — brand system as CSS custom properties + components.
- `assets/js/main.js` — nav toggle, scroll reveal, FAQ accordion, live date stamp.

## Run locally

```
python3 -m http.server 8000
```

Then open `http://localhost:8000`.
