# joshherreman-portfolio

Single-page static resume/portfolio for joshherreman.com. One `index.html`, inline CSS, no build step, no scripts, no third-party requests.

Vault note: `Personal/Job Search Positioning/` in the AugmentedBrian vault (resume source of truth is `Personal/work-experience.md`).

## Moving this

- **Host:** Vercel, scope `StevesWork`, auto-deploys from this repo (`master`).
- **Config:** `vercel.json` (security headers, clean URLs). Nothing is set only in the dashboard except the custom domain.
- **Domain:** joshherreman.com, registered at GoDaddy. DNS points `@` and `www` at Vercel; the apex redirects to `www`.
- **Env vars:** none.
- **Third-party services:** none. No forms, analytics or collected data, so nothing to export.
- **Elsewhere:** any static host works. Serve `index.html` and reproduce the headers in `vercel.json`.
