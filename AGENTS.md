# Repository Guidelines

## Project Structure & Module Organization
This repository is a single-purpose shell script for generating `colors.toml` from theme files.

- `make-colors.sh`: main script. Reads a theme directory and extracts colors from `alacritty.toml`, `kitty.conf`, `warp.yaml`, or `ghostty.conf`.
- Output: writes `colors.toml` into the provided theme directory (overwrites if present).

Expected theme layout example:

```sh
themes/omarchy-foo-theme/
  alacritty.toml
  kitty.conf
  warp.yaml
  ghostty.conf
```

## Build, Test, and Development Commands
No build step or package manager is used. Run the script directly:

```sh
./make-colors.sh themes/omarchy-foo-theme
```

- The argument is a theme directory path. If a relative path is provided and missing, the script also checks `omarchy-<name>-theme` in the current directory.

## Coding Style & Naming Conventions
- Shell: POSIX `sh` (`#!/bin/sh`) with `set -eu`.
- Indentation: 2 spaces, no tabs.
- Functions: `lower_snake_case` (e.g., `get_toml_value`).
- Variables: `snake_case` in lowercase for locals, e.g. `theme_path`, `selection_background`.
- No formatter or linter is configured; keep changes minimal and aligned with existing patterns.

## Testing Guidelines
No automated tests are present. Validate changes by running the script against a sample theme directory and verifying that `colors.toml` is created with all required keys.

## Commit & Pull Request Guidelines
This directory does not appear to be a git repository, so no commit message conventions can be inferred. If you initialize git, use short, imperative summaries (e.g., "Add theme fallback") and keep PRs focused:

- Describe behavior changes and include a sample invocation/output when relevant.
- Note any new theme file assumptions or supported formats.

## Configuration & Usage Notes
- The script prefers `alacritty.toml` when present; otherwise it reads `ghostty.conf` and falls back to `warp.yaml` or `kitty.conf` values.
- Missing required colors will fail the run with a list of missing keys; ensure theme files define all colors.
