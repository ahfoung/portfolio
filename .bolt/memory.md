# Project memory

## Product intent & audience

- Transforming the existing **Sciencefolio** template (minimal static 4-page personal homepage: `index.html`, `about.html`, `research.html`, `work.html`) into a personal **Product Owner / Product Manager portfolio** for **Phạm Phương Anh**.
- Audience: recruiters, hiring managers, and peers evaluating her product work.

## Brand personality & voice

- Template ethos (per AGENTS.md): content-first, honest, no decoration; never invent facts; delete empty sections rather than pad them; no dead placeholder links.
- Voice for PM positioning: crisp, modern, outcomes-focused (problem → approach → outcome with metrics). CV supplies real metrics.

## Visual design & UX direction

- Plain HTML/CSS/JS, no build step, no framework — intentional; keep it static and framework-free.
- Design system: 2px rules, hard corners, no animations/gradients/shadows/rounded corners, centered axis, three heading weights.
- Theme config: `css/tokens.css` (accent color, fonts), `js/theme.js` (type pack: `grotesk` or `serif`, plus dark/light toggle); Google Fonts link on each page must be trimmed to the chosen pack's fonts.
- Recommended (pending user choice): **grotesk** pack + cobalt or forest accent.
- Nav bar and footer must stay identical across all four pages; one `<h1>` per page; real links/buttons with alt text.
- Copy-a-block editing pattern: items are duplicated/deleted as whole `.col` / `.entry` / `.chapter` blocks.

## Decisions, constraints & rationale

- No files modified yet — awaiting plan approval; CV received and confirmed as the factual source.
- AGENTS.md customization rules: replace all "Alex Morgan" placeholders (titles, meta descriptions, nav, footer) on all four pages; keep `work.html` filename even if relabeled.
- Factual content now available from CV:
  - Experience: **Green SM**, **NAB Vietnam**, **AHT TECH**.
  - Flagship case studies: **Loyalty gamification at Green SM** and **Favorite Management at NAB** (CV metrics to be used, pending permission to feature publicly).
  - Education: Foreign Trade University, Logistics and Supply Chain Management.
  - Skills/toolkit: product discovery, requirements, Agile/Scrum, UX prototyping, API specifications, data analysis, SQL, Jira, Figma.
- Proposed mapping (not yet approved):
  - "Work" label → suggested rename to **Projects** (touches nav on all pages, `<h1>`/`<title>` in `work.html`, home "Selected work" heading + "All work" link).
  - Home research teasers → 3 product strengths/domains (e.g. Discovery, Delivery, Stakeholders); "Selected work" → 3 flagship product wins.
  - About → PM story + Education, Experience (roles with impact one-liners), Talks & honours → "Speaking, certifications & awards" or removed if empty.
  - Research page → "How I work": 2–3 product case studies (problem → approach → outcome) + Methods & tools tag cloud → PM toolkit.
  - Work page filters → e.g. Products / Case studies / Side projects / Talks; each entry's `data-type` must match a filter button.
  - Remove Scholar/ORCID links; replace with LinkedIn, GitHub, email, CV (links still to be supplied).
- Assets: uploaded CV PDF becomes `files/cv.pdf` (keep filename); portrait into `images/`; delete placeholder figures/links rather than leave dangling.
- Suggested display line: "Product Owner / Product Manager · Hanoi, Vietnam" (pending confirmation).
- Do not store phone numbers or any credentials in project memory; if contact details go public, only what the user explicitly approves.
- `netlify.toml`, `.nojekyll` and npm config need no changes; npm error in terminal is harmless.

## Open questions & assumptions

- Awaiting user confirmation on: display line ("Product Owner / Product Manager · Hanoi, Vietnam"?), whether to show phone vs. email-only publicly, keep "Work" vs. rename to "Projects", profile links (LinkedIn/GitHub), design choice (grotesk vs serif, cobalt vs forest accent), and permission to feature Green SM/NAB case studies with CV metrics.
- User has not yet provided: portrait image, LinkedIn/GitHub links, city confirmation.
- `.bolt/prompt` is currently empty; if global instructions are added later, memory defers to them.