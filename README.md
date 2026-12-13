# SUTR alliance site

One-page recruiting site for **SUTR**, Server 2296, *Last War: Survival*.

## How to edit (no tools needed)

1. Open [`site/index.html`](site/index.html) on GitHub and click the pencil icon.
2. Change the text you want. Placeholders look like `[YOUR DISCORD INVITE LINK]` or `[R5 NAME]`.
3. Scroll down, choose **Create a new branch and start a pull request**, and describe the change.
4. Once the pull request is merged into `main`, the live site redeploys automatically within a minute or two.

Not sure how to change something? Open an issue with the **Content change** template and describe what you want.

## Asking Claude

If you have write access, mention `@claude` in an issue or comment, for example: "@claude change the minimum power to 40M". Claude replies on the issue and opens a pull request with the change. Review it, merge it, and the site updates.

## Layout

| Path | What it is |
| --- | --- |
| `site/` | Everything that gets published. `index.html` is the whole page. |
| `.github/` | Issue templates now; GitHub Actions (Claude, scheduled updates) later. |
| `CLAUDE.md` | Notes for Claude when it works on this repo. |

Future pieces (a Discord bot, scheduled data updates) will get their own top-level folders, such as `bot/` and `scripts/`, so they never get published with the site.

## Hosting

The host publishes the `site/` folder from the `main` branch. There is no build step.
