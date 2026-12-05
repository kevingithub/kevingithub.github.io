# kevingithub.github.io

Personal site for Kevin Chen / Lanna Labs, hosted on GitHub Pages.

## Structure

- `index.html` — personal homepage (English): intro, project cards for HablaYa, MoneyTrail, Lanfield, Deep Sit, and AI Agent SEO, contact.
- `ai-agent-seo/index.html` — AI Agent SEO waitlist landing page (English).
- `style.css` — shared styles, plain CSS, no framework.

## Waitlist form status

The waitlist form on `ai-agent-seo/` has no backend yet. The form UI is in place
with three fields (Email, Product URL, one sentence about your product), and an
HTML comment in `ai-agent-seo/index.html` marks where the Tally embed goes.
When the Tally form is ready, replace the `<form id="waitlist-form">` block
with the Tally embed code.

## Deploy

GitHub Pages, legacy build from the `main` branch, root path. Push to `main`
and Pages rebuilds automatically.
