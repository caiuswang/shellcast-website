# ShellCast Website

Marketing website for [ShellCast](https://github.com/caiuswang/shellcast) — a mobile terminal app for managing remote SSH/Mosh sessions from your iPhone or iPad.

## Pages

- **Home** (`index.html`) — Hero, feature overview, screenshots, how it works, use cases
- **Features** (`features.html`) — Detailed breakdown of tmux, Mosh, SSH/Tailscale, voice input, keyboard
- **Themes** (`themes.html`) — Dual theme system: app themes (Graphite, Emerald) and terminal themes (Default, Solarized Dark, Monokai, Dracula, Nord)
- **Setup** (`setup.html`) — Step-by-step getting started guide, server requirements, tips

## Tech Stack

- Static HTML/CSS/JS (no build step)
- [Inter](https://fonts.google.com/specimen/Inter) + [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) via Google Fonts
- Inline SVG icons (no icon library dependency)
- Responsive design (mobile, tablet, desktop)

## Development

```bash
# Serve locally
python3 -m http.server 8080

# Then open http://localhost:8080
```

## Screenshots

Screenshots in `images/` are captured from the iOS Simulator via XCUITest. To recapture:

```bash
cd /path/to/shellcast-app/ShellCast
xcodebuild -project ShellCast.xcodeproj \
  -scheme ShellCastUITests \
  -destination "platform=iOS Simulator,id=<UDID>" \
  -only-testing "ShellCastUITests/ScreenshotTests/testTakeAllScreenshots" \
  test
```

## Sync

Last synced with ShellCast app at commit [`3be2467`](https://github.com/caiuswang/shellcast/commit/3be2467) (`refactor: unify AI agent tab switching with fixed-width tabs`).

When updating the website, check ShellCast commits after this point for new features or UI changes that need to be reflected here.

## License

MIT
