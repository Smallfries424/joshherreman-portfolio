# joshherreman-portfolio — Agent Instructions

Single-page static resume/portfolio for joshherreman.com. One `index.html`, inline CSS, no build, no
scripts, no third-party requests.

The resume facts come from the vault: canonical source is
`~/projects/AugmentedBrian/Personal/work-experience.md`; positioning notes are in
`Personal/Job Search Positioning/`. Update the vault first, then render here.

## Run
Open `index.html` in a browser.

## Rules
- **Default branch is `master`.** Vercel (scope `StevesWork`) auto-deploys from it.
- Zero external requests, no analytics, no forms. Don't add any.
- `vercel.json` carries the security headers and clean URLs; keep them.
- Hosting/DNS details: see "Moving this" in `README.md`.
