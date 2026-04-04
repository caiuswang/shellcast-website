# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Marketing website for ShellCast — a mobile terminal app for SSH/Mosh sessions on iOS/iPadOS. Static site with no build step or framework.

## Development

```bash
python3 -m http.server 8080
# Open http://localhost:8080
```

No build, lint, or test commands — this is plain HTML/CSS/JS.

## Deployment

Pushes to `master` auto-deploy via GitHub Actions (rsync to server). See `.github/workflows/deploy.yml`.

## Architecture

- **4 HTML pages**: `index.html` (home), `features.html`, `themes.html`, `setup.html`
- **`style.css`**: Single shared stylesheet, CSS custom properties for theming (dark palette)
- **`script.js`**: Shared JS — navbar scroll effect, mobile menu, scroll-based fade-in animations
- **`images/`**: Screenshots captured from iOS Simulator via XCUITest (see README for recapture command)
- Fonts: Inter + JetBrains Mono via Google Fonts
- Icons: Inline SVGs, no icon library

## Syncing with the App

This website reflects the latest state of the ShellCast app at `~/tmux-tailscale-ssh`. When updating the site, check that repo for new features or UI changes that need to be reflected here. The README tracks the last-synced commit.

## Commit Rules

- **Every commit must include sync status**: note which commit from `~/tmux-tailscale-ssh` the website is synced to (or "no app sync" if the change is website-only).
- **Every commit must include AI agent co-author**:
  ```
  Co-Authored-By: Claude <noreply@anthropic.com>
  ```

## Key Conventions

- Each page includes its own `<nav>` and `<footer>` — there's no templating; edits to shared elements must be replicated across all 4 HTML files.
- Responsive design uses CSS media queries (mobile, tablet, desktop breakpoints).
