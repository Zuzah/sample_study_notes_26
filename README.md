# sample_study_notes_26
AI Studies

Amend .github/copilot-instructions.md only, under 100 lines, no other files or code:

1. Skills: replace "None yet" with: "No skills in .github/skills/ are approved for this repo yet. local-dev describes a different product (CM Platform, Java/React) and must be ignored here; use the Commands section of this file for setup. Where any skill or prompt in .github/ conflicts with this file, follow this file." Also say .github/prompts/dev.prompt.md is CSS-focused and does not apply to this service.
2. Lint: explain the distinction: while iterating, run Ruff on changed files only; pre-commit hooks run on commit. Do not run pre-commit run --all-files or fix unrelated findings as part of an unrelated change, even if a skill suggests it.
3. Rename "CI-style tests" to "Local test suite (no database)". Note that CI runs pytest tests/ with coverage through an external workflow, so the local command is close to CI but not identical.
4. Replace "not enforced in CI" with "the repo's lint script (.github/scripts/lint.sh) is commented out".
5. Docker: replace the wallet reason with: "Do not rely on a local docker build; CI downloads Oracle wallet files during the build, so a local image is not deployment-equivalent."