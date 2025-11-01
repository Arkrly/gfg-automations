
# gfg-automations — Automation Hub

This repository is intended to host and manage small automation scripts and tools for routine tasks and web automations. The goal is to centralize useful automations (userscripts, small utilities, and examples) so they’re easy to find, install, and extend.

## What this repo is for

- Central storage for automation scripts and documentation.
- Maintain small, single-purpose automations (userscripts, helpers, snippets).
- Provide clear guidelines for adding new automations so contributors can add and test safely.

## Contents

- `auto-next-vid/` — Example userscript that auto-advances GeeksforGeeks video lessons (see `AutoNextVideo_README.md`).
- (future) `screenshots/`, `examples/`, `tools/` — folders you can add for assets, demo scripts, or helper tools.

## Quick start

1. Browse the folders and open the subfolder README for each automation (e.g., `auto-next-vid/AutoNextVideo_README.md`).
2. For userscripts, install with Tampermonkey/Violentmonkey by creating a new script and pasting the code.
3. For other scripts, follow the subfolder's README for requirements and usage.

## How to add a new automation

1. Create a new folder under the repo root named after your automation (for example `auto-clipboard-cleaner`).
2. Add a short README: purpose, usage, requirements, and a copyable install snippet.
3. Include the script file (`.user.js`, `.py`, `.ps1`, etc.) and any small test or example.
4. If it’s a userscript, include a header block (`@name`, `@match`, `@grant`) and a short install note.
5. Open a pull request with a concise description of behavior and any privacy/security notes.

## Example: Auto Next Video

- Located at `auto-next-vid/`.
- Purpose: Detects when a `<video>` ends and clicks the site’s Next button (original target: GeeksforGeeks course pages).
- See `auto-next-vid/AutoNextVideo_README.md` for the full script and install steps.

## Guidelines & best practices

- Keep automations small and well-documented.
- Avoid embedding secrets or credentials. If automation requires credentials, document how to supply them securely (e.g., environment variables, local config excluded from VCS).
- Include one short example or test showing the expected behavior when possible.

## Contributing

1. Fork the repo and create a branch for your automation.
2. Add your folder, README, and script.
3. Open a PR describing the automation, how to test, and any risks.

## License

Most automations here are intended for personal productivity and educational use. Add a license file in each automation folder or a top-level LICENSE as needed (MIT is a common choice).

## Need help or want changes?

Tell me which automations you'd like added or improved. I can:

- Add a `.user.js` installable file for an existing README.
- Add a CONTRIBUTING.md or template PR checklist.
- Add CI checks or quick tests for runnable scripts.

---

Repository generated README (updated to act as a central automation hub). See subfolders for per-tool docs.
