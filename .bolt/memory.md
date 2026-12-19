# Project memory

## Product intent & audience

- Personal **Product Owner / Product Manager portfolio** for **Phạm Phương Anh**, built by transforming the existing **Sciencefolio** static template (`index.html`, `about.html`, `research.html`, `work.html`).
- Audience: recruiters, hiring managers, and peers evaluating her product work.

## Brand personality & voice

- Template ethos: content-first, honest, no decoration; never invent facts; delete empty sections rather than pad them; no dead placeholder links.
- Voice: crisp, modern, outcomes-focused (problem → approach → outcome with metrics); CV is the factual source.

## Visual design & UX direction

- Plain HTML/CSS/JS, no build step, no framework — keep it static.
- Design system: 2px rules, hard corners, no animations/gradients/shadows/rounded corners, centered axis, three heading weights.
- Theme: **grotesk type pack** with **cobalt accent** (confirmed). Google Fonts links on each page trimmed to chosen pack's fonts.
- Nav bar and footer identical across all four pages; one `<h1>` per page; real links/buttons with alt text.
- Copy-a-block editing pattern: duplicate/delete whole `.col` / `.entry` / `.chapter` blocks.

## Decisions, constraints & rationale

- User decisions confirmed:
  - Display line: **"Product Owner"**.
  - Public contact: **both phone and email** approved for the site.
  - Page label: **keep "Work"** (no rename to "Projects").
  - LinkedIn: `https://www.linkedin.com/in/phuong-anh-p-40b4b4246`.
  - Design: grotesk + cobalt; **feature Green SM loyalty gamification and NAB Favorite Management case studies publicly with CV metrics** (approved).
- AGENTS.md rules: replace all "Alex Morgan" placeholders (titles, meta, nav, footer) on all four pages; keep `work.html` filename.
- Content mapping: home teasers → 3 product strengths; "Selected work" → flagship wins; About → PM story + education (Foreign Trade University, Logistics & Supply Chain Management) + experience (Green SM, NAB Vietnam, AHT TECH); Research page → "How I work" case studies + PM toolkit (discovery, requirements, Agile/Scrum, UX prototyping, API specs, data analysis, SQL, Jira, Figma); Work filters with matching `data-type`s.
- Remove Scholar/ORCID links; replace with LinkedIn, email, phone, CV.
- Assets: uploaded CV PDF → `files/cv.pdf` (keep filename); portrait into `images/`; delete placeholder figures rather than leave dangling.
- Do not store credentials or secrets in project memory.
- `netlify.toml`, `.nojekyll`, npm config need no changes.

## Open questions & assumptions

- Awaiting/missing from user: **portrait image**, **GitHub link** (only LinkedIn provided), **city confirmation** (Hanoi, Vietnam assumed but not confirmed).
- No live visual browser check was possible; content/structure checks passed but visual verification remains outstanding.
- `.bolt/prompt` is currently empty; if global instructions are added later, memory defers to them.