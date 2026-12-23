# sample_study_notes_26
AI Studies

.github/workflows/skills-registry.yml:
```yml
name: Copilot skills registry
on:
  pull_request:
    paths:
      - ".github/skills/**"
      - ".github/copilot-instructions.md"
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: bash .github/scripts/check-skills.sh
```


.github/scripts/check-skills.sh:

```sh
#!/usr/bin/env bash
# Fails if .github/skills/ and the "## Skills" list in
# .github/copilot-instructions.md disagree.
set -uo pipefail

instructions=".github/copilot-instructions.md"
skills_dir=".github/skills"

# Skill names listed as "- `name`: ..." under "## Skills"
approved=$(awk '/^## Skills/{f=1; next} /^## /{f=0} f' "$instructions" \
  | sed -nE 's/^- `([A-Za-z0-9_-]+)`.*/\1/p' | sort -u)

# Skill folders that contain a SKILL.md
present=""
if [ -d "$skills_dir" ]; then
  for f in "$skills_dir"/*/SKILL.md; do
    [ -e "$f" ] || continue
    present+="$(basename "$(dirname "$f")")"$'\n'
  done
fi
present=$(printf '%s' "$present" | sort -u)

status=0
for s in $present; do
  if ! grep -qx "$s" <<< "$approved"; then
    echo "::error::Skill '$s' is in $skills_dir/ but is not approved. List it under '## Skills' in $instructions, or remove it."
    status=1
  fi
done
for s in $approved; do
  if ! grep -qx "$s" <<< "$present"; then
    echo "::error::'$s' is listed under '## Skills' but $skills_dir/$s/SKILL.md does not exist."
    status=1
  fi
done

[ "$status" -eq 0 ] && echo "Skills registry OK: $(printf '%s' "$approved" | grep -c . || true) approved skill(s)."
exit "$status"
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
