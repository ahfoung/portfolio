# Project memory

## Product intent & audience

- Transforming the existing **Sciencefolio** template (minimal static 4-page personal homepage: `index.html`, `about.html`, `research.html`, `work.html`) into a personal **Product Owner / Product Manager portfolio**.
- Audience: recruiters, hiring managers, and peers evaluating the user's product work.

## Brand personality & voice

- Template ethos (per AGENTS.md): content-first, honest, no decoration; never invent facts; delete empty sections rather than pad them; no dead placeholder links.
- Suggested voice for PM positioning: crisp, modern, outcomes-focused (problem → approach → outcome with metrics).

## Visual design & UX direction

- Plain HTML/CSS/JS, no build step, no framework — intentional; keep it static and framework-free.
- Design system: 2px rules, hard corners, no animations/gradients/shadows/rounded corners, centered axis, three heading weights.
- Theme config: `css/tokens.css` (accent color, fonts), `js/theme.js` (type pack: `grotesk` or `serif`, plus dark/light toggle); Google Fonts link on each page must be trimmed to the chosen pack's fonts.
- Suggested (pending user choice): **grotesk** pack + one accent color (cobalt or forest offered as options).
- Nav bar and footer must stay identical across all four pages; one `<h1>` per page; real links/buttons with alt text.
- Copy-a-block editing pattern: items are duplicated/deleted as whole `.col` / `.entry` / `.chapter` blocks.

## Decisions, constraints & rationale

- No files modified yet — user explicitly requested inspection and plan approval first; awaiting approval.
- AGENTS.md customization rules to follow: replace all "Alex Morgan" placeholders (titles, meta descriptions, nav, footer) on all four pages; keep `work.html` filename even if relabeled.
- Proposed mapping (not yet approved):
  - "Work" label → suggested rename to **Projects** (user to confirm; touches nav on all pages, `<h1>`/`<title>` in `work.html`, home "Selected work" heading + "All work" link).
  - Home research teasers → 3 product strengths/domains (e.g. Discovery, Delivery, Stakeholders); "Selected work" → 3 flagship product wins.
  - About → PM story + Education, Experience (roles with impact one-liners), Talks & honours → "Speaking, certifications & awards" or removed if empty.
  - Research page → "How I work": 2–3 product case studies (problem → approach → outcome) + Methods & tools tag cloud → PM toolkit (Jira, Figma, SQL, agile).
  - Work page filters → e.g. Products / Case studies / Side projects / Talks; each entry's `data-type` must match a filter button.
  - Remove Scholar/ORCID links; replace with LinkedIn, GitHub, email, CV.
- Assets: replace `files/cv.pdf` with real CV (keep filename); portrait into `images/`; delete placeholder figures/links rather than leave them dangling. No actual credentials/tokens stored in this project.
- `netlify.toml`, `.nojekyll` and npm config need no changes; npm error in terminal is harmless.

## Open questions & assumptions

- Awaiting user approval of the customization plan before any edits.
- User to provide: name, title line, city, one-sentence positioning, profile links, and a pasted CV or rough list of roles/products/projects.
- Keep "Work" or rename to "Projects"?
- Which type pack (grotesk vs serif) and accent color?
- `.bolt/prompt` is currently empty; if global instructions are added later, memory defers to them.