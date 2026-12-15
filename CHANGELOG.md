# Changelog

## [0.1.5] - 2026-12-15

- Syntax, warning and danger colours come from the theme (Obsidian's `--code-*` and `--color-*` variables), so the viewer follows the theme and light/dark mode like code blocks do. Safety hint sentences and the lines-rendered note mix the warning or danger colour with the text colour, so they stay readable on light themes.

## 0.1.4 - 2026-11-16

- Maintenance verification for Obsidian 1.15.1 on macOS desktop.
- Add reproducible official Obsidian lint checks; no runtime code change.

## 0.1.3 - 2026-10-25

- Cross-platform production build.
- Plugin-version to min-app-version mapping.


All notable changes to Script Viewer are documented here.

## 0.1.0 - 2026-06-08

- Initial local release.
- Add read-only source view for `.sh`, `.bash`, `.zsh`, `.bat`, `.cmd`, `.ps1`, `.ahk`, `.command`, and `.bats`.
- Add line numbers, soft wrap, search, source filtering, outline filtering, refresh, interpreter summary, risk hints, and render caps.
- Add parser fixtures and smoke checks for read-only and never-execute constraints.
