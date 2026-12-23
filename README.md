# sample_study_notes_26
AI Studies

```txt
```

```txt
Amend .github/copilot-instructions.md only, under 100 lines, no other files or code. Skip anything already done.

1. Replace the Skills section with exactly:
## Skills

Only the skills listed below are approved for this repo. If .github/skills/ contains a skill that is not listed here, do not use it; tell the user it needs approval and must be added to this list first. Where any skill or prompt conflicts with this file, follow this file.

Approved skills: none yet.

2. Lint: while iterating, run Ruff on changed files only; pre-commit hooks still run on commit. Do not run pre-commit run --all-files or fix unrelated findings as part of an unrelated change.
3. Rename "CI-style tests" to "Local test suite (no database)", and note that CI runs pytest tests/ with coverage through an external workflow, so the local command is close to CI but not identical.
4. Replace "not enforced in CI" with "the repo's lint script (.github/scripts/lint.sh) is commented out".
5. Docker: replace the wallet reason with "Do not rely on a local docker build; CI downloads Oracle wallet files during the build, so a local image is not deployment-equivalent."
6. Remove any remaining mention of local-dev, lightcycle or other deleted skills.
```
