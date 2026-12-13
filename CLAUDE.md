# Notes for Claude

- This is the SUTR alliance recruiting site (Server 2296, Last War: Survival). Audience: players deciding whether to join.
- `site/` is the published folder; `site/index.html` is a single self-contained page with inline styles. No build step, no frameworks.
- Keep it one page and fast on phones. Accent colour is `#f5a524`; fonts are Oswald (headings) and the system stack.
- Placeholders in square brackets (e.g. `[YOUR DISCORD INVITE LINK]`, `[R5 NAME]`) are waiting on real values from alliance leadership. Don't invent values for them.
- Every merge to `main` redeploys the live site, so open pull requests rather than pushing to `main`.
- Planned: Claude GitHub Action for issue/PR requests, scheduled updates, and possibly a Discord bot (would live in `bot/`, never in `site/`).
