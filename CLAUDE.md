Handling: Unclassified — public

# CLAUDE.md

Instructions for AI coding agents working in this repository (claude-mods). Human contributors: see CONTRIBUTING.md where present.

## What this repository is
Three small add-ons (`effort-picker`, `usage-meter`, `cold-chat-warning`) that change only how Claude's own chat window behaves. They hold no project data and make no network calls. Licence: Apache-2.0.

## Checks: run before the first push
```bash
claude plugin validate <mod>
claude plugin test <mod>
```
Run both for every mod you touched.

## Rules
- A mod stays small, reads no project data and makes no network call. Adding either needs the owner's approval.
- Every behaviour change ships with a test in that mod's `tests/` folder.
- No client, programme or contract names, no secrets, no project content in any mod or test.
- Never write the owner's private name. Use TLS.

## Git workflow
- Never commit or push to `main`; never force-push. One branch per change (`feature/`, `fix/` or `docs/`), one complete push per pull request.
- Author commits as the owner (GitHub `TLS-sys`); credit Claude with a `Co-Authored-By:` trailer. Do not use `--no-verify`.
- Open a pull request into `main` and fill in the PR template if there is one. Explain what changed and why in plain words first, then the technical detail. Never merge or approve a PR yourself.
- A path owned by `@TLS-sys` in `.github/CODEOWNERS` is red and needs the owner's approval: start the PR title with `[RED]` and list the red files at the top of the description. Do not split, rename or move files to land in the green zone.
- Never weaken, skip or bypass a check, the CLA, the red-zone gate or the owner-approval gate. Never sign the CLA for the owner.

## Stop and ask
Before anything irreversible (deleting files or branches, history rewrites, releases, deploys), touching a red path the owner did not name, adding a dependency or an outbound network call, or anything whose scope you are unsure about. If unsure whether something belongs here, leave it out and say so in the PR.
