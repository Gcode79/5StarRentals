# Arena Brief — 5StarRentals

Role split (Joshua, 2027-01-01): Arena works on the site through this repo. Astro keeps charge of deployments. Arena does not deploy, merge to production, or touch any other venture/repo — this thread stays separate from all previous operations.

## Inherit this state

- `index.html` — current site mock-up, single self-contained file, built around the client's animated 3D logo (`assets/logo-3d-animated-loop.mp4`, still `assets/logo-3d-enhanced.png`).
- Brand: red crown, red star with script G, silver woven pattern, Honor / Unity / Respect / Loyalty / Love. Palette red/black/white/chrome. Never substitute another venture's palette or assets.
- `docs/competitor-research.md` — competitor teardown + Waikiki going rates (checked 2026-12-31). Standard 50cc day rate $40–$50; mock-up sample is $45/day mid-market.
- `README.md` — placeholder checklist. Unknown client facts (name spelling, phone, address, hours, fleet, real prices, deposit/insurance, booking method, reviews, photos) are labeled placeholders/SAMPLE. Never present samples or invented reviews/ratings/testimonials as real client facts.

## Guardrails

- Booking panel is a demo: estimates a total, sends nothing. Do not wire real bookings, payments, or form submissions without Joshua's explicit authorization.
- Pricing position is Joshua's open decision: undercut $35/day, mid-market $45/day, premium $50/day. Do not change sample pricing position on your own.
- Keep requirements/deposit/coverage visible on the page (competitors bury them in FAQs — that is the gap this site beats).
- Premium bar: coherent, polished, mobile-first, reduced-motion support, focus-visible states, no broken hero media.
- Audit your own work until clean; report defects found and fixed, with evidence. Deployment, merging for release, and production verification are Astro's after QA.
