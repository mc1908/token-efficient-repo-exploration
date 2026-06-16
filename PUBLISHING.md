# Publishing Checklist

This file is for preparing the public repository version of `token-efficient-repo-exploration`.

## Target Repository Shape

Use the contents of this directory as the repository root:

- `SKILL.md`
- `README.md`
- `.skillsignore`
- `.gitignore`
- `references/`
- `assets/`

Optional before release:

- `LICENSE.txt`
- screenshots or example transcripts if they materially help adoption

## Pre-Publish Checklist

1. Create the GitHub repository `mc1908/token-efficient-repo-exploration`.
2. Copy this directory to the repository root.
3. Confirm `README.md` install commands point at `mc1908/token-efficient-repo-exploration`.
4. Confirm `LICENSE.txt` is present with the MIT license text.
5. Re-read `SKILL.md` descriptions and trigger phrases to confirm they still match the public positioning.

## Install Verification

Before publishing broadly, verify both install paths:

```bash
npx skills add mc1908/token-efficient-repo-exploration
npx skills add mc1908/token-efficient-repo-exploration -g
```

Expected local install path:

- `.agents/skills/token-efficient-repo-exploration/`

## Suggested First Release Positioning

Prefer conservative wording for the first public version:

- designed for token-efficient ambiguous repo exploration
- focused on narrowing relevant files, docs, specs, config, or symbols before deeper reading

