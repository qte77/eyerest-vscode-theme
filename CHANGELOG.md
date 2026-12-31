<!-- markdownlint-disable MD024 no-duplicate-heading -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

**Types of changes**: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`

## [Unreleased]

### Changed

- `.claude/settings.json` no longer sets `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`:
  with the user-level `CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000` it made
  compaction fire at about 100K tokens
- Re-pinned the qte77/.github reusable workflows (`bump-version.yml`, `tag-release.yml`) from v0.1.2 to the v0.1.3 tag commit: the bump stops when the base branch moved after its checkout (qte77/.github#82)
- Release flow moved to the `qte77/.github` reusable workflows, pinned to the v0.1.2 tag commit (#21).
  `bump-and-release.yml` now only opens the signed bump PR (bump-my-version 1.8.1 as before); the new
  `tag-release.yml` tags `vX.Y.Z` on main after that PR merges, and the new `release-vsix.yml` then builds
  the vsix on that tag (vsce pinned to 4.1.1), publishes the GitHub Release with the vsix attached and
  moves `v0` to the tag's commit. The new `publish-release.yml` re-runs that release for a given `vX.Y.Z`
  tag. `.github/scripts/delete_branch_pr_tag.sh` is removed: no workflow calls it any more, and the
  reusables never delete tags
- Claude Code `.claude/settings.json` sets `BASH_MAX_OUTPUT_LENGTH` to `15000` and
  `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` to `50` ([env vars](https://code.claude.com/docs/en/env-vars));
  `.claude/scripts/statusline.sh` is refreshed from claude-code-plugins 60388b9e: it shows context
  used and the autocompact point, and guards non-numeric input
- Bump and Release workflow builds the vsix on Node.js 24 (was 20)

### Fixed

- The Makefile runs each recipe with `.SHELLFLAGS := -ec`. Under `.ONESHELL` make checked only a recipe's last command, so `make png` (called by `release-vsix.yml`) could pass after an image failed to convert; now the first failing command stops the recipe (qte77/qte77#262)
- `release-vsix.yml` also drops a trailing `---` or blank line that has trailing spaces or a CR (CRLF
  changelogs) from the release notes, the same trim as qte77/.github `publish-release.yml` (qte77/.github#84)
- The CHANGELOG bump step searched for `## [Unreleased]` followed directly by `---`, so any bump with
  Unreleased entries failed ("Did not find"). It now matches the `## [Unreleased]` heading alone and
  moves the Unreleased entries under the new version heading

### Security

- Bump and Release passes step outputs and the ref name to `run:` scripts through environment variables instead of `${{ }}` expansion (zizmor template-injection)
- Pin all GitHub Actions `uses:` refs in workflows to immutable full-length commit SHAs (tag kept as a comment)
- Group Dependabot `github-actions` and `npm` updates by security vs. version; version updates come once a month, major versions included

---

## [0.3.0] - 2026-03-29

---

## [0.2.0] - 2026-03-29

### Added

- Makefile with `package`, `install`, `png`, `clean` targets for vsix builds
- Auto-generated vsix README with PNG screenshots (absolute GitHub raw URLs)
- Direct `curl` install from GitHub Releases in README
- Build section in README
- Bump and Release GHA workflow with vsix artifact upload
- Dependabot for npm + GitHub Actions
- CodeQL security scanning

### Changed

- Unified light/dark screenshot SVGs into single files with `prefers-color-scheme`
- Wrapped README screenshots in `<details><summary>` for collapsible previews
- Moved variants table below screenshot previews
- Darkened Green Dark foreground (`#A8D4A2` → `#8CB888`), strengthened hover effects
- Split `assets/images/` into `assets/logos/` and `assets/screenshots/`
- Makefile version derived dynamically from `package.json`
- Bumpversion config in `pyproject.toml` (was `.bumpversion.toml`)

### Removed

- `.vscode/launch.json` (unused for theme extension)
- Static `README.vsix.md` (now auto-generated)

## [0.1.0] - 2026-03-28

### Added

- EyeRest Dark — warm umber bg, yellow-green-amber accents, zero blue
- EyeRest Light — warm parchment bg, deep earth accents, zero blue
- EyeRest Green Dark — deep forest bg, all-green palette, green text
- EyeRest Green Light — yellow-green bg, dark green text, minimal blue
- EyeRest BluBlock Dark — zero-blue palette for 100% blue-blocking goggles
- EyeRest BluBlock Light — warm parchment, zero-blue syntax for goggles
- EyeRest Dusk Dark — plum-gray bg, earth-tone accents
- EyeRest Dusk Light — pale sage bg, earth-tone accents
- Semantic highlighting for all themes
- Full 16-color ANSI terminal palette per theme
- Bracket pair colorization (6 colors)
- 5 logo options (SVG + PNG)
- Scientific sources in README
