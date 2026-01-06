# Copilot / AI Agent Instructions

This is a minimal static site repository. The goal of these instructions is to help an AI coding agent be immediately productive without guessing project intent.

Summary
- Type: Single-page static website (HTML only).
- Entry: [index.html](index.html#L1).
- Runtime: No build tools. Serve by opening the file in a browser or using a local webserver (e.g. XAMPP `htdocs` → http://localhost/flower).

What to change
- Prefer small, focused edits to `index.html` unless the user requests new structure.
- If adding assets, create an `assets/` or `static/` directory at the repo root and update paths in `index.html`.

Project conventions & patterns (discoverable)
- No package.json, no task runner, no automated tests in repository — keep changes simple and self-contained.
- File references are relative to the repository root (e.g., [index.html](index.html#L1)).

Developer workflows (how to run & test changes)
- Quick preview: open [index.html](index.html#L1) in any browser.
- Local server (recommended for testing): place the folder under your XAMPP `htdocs` and open http://localhost/flower.

Integration points & constraints
- This repo contains only client-side assets. Do not assume any backend APIs or build pipeline unless the user adds them.
- On Windows development, path separators may be `\\` in tooling, but links in this repo use `/`.

Agent-specific guidance (do this first)
1. Read [index.html](index.html#L1) top-to-bottom to understand structure before editing.
2. Ask clarifying questions if the requested change affects hosting, routing, or adds server-side code.
3. Propose small, reversible pull requests; include a brief description of what was changed and why.

What not to do
- Don't scaffold large frameworks, package.json, or CI configuration without explicit user permission.
- Don't remove or rename `index.html` unless directed.

Examples
- To add an image, create `assets/images/` and reference it from [index.html](index.html#L1) with a relative path.
- To test layout changes, run the file via XAMPP at http://localhost/flower and verify in multiple browsers.

If anything here is unclear or you want additions (build steps, linters, CI), ask and I will extend this file.
