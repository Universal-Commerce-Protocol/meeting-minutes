# Universal Commerce Protocol - Meeting Minutes Agent Guidelines

This repository is the public archive of meeting minutes for the Universal Commerce Protocol (UCP) Governing Council (GC), Domain Tech Councils (DTCs), and Domain Working Groups (DWGs). See [`README.md`](README.md) for the directory layout, templates, and org governance policies.

## Workflows & Skills

- **Drafting or validating DTC or DWG meeting minutes:** Follow [`.agents/skills/ucp-meeting-minutes/SKILL.md`](.agents/skills/ucp-meeting-minutes/SKILL.md).

## Repo-Wide Checks

1. **Public-only content:** Never put private or company-internal links (including source meeting docs), email addresses, internal bug IDs, or off-the-record remarks in committed files, commit messages, or PR descriptions.
2. **Validate locally before opening a PR:**

   ```bash
   pre-commit run --files <path-to-minutes.md>                 # if installed
   python3 .github/scripts/validate_minutes.py <path-to-minutes.md>
   python3 .github/scripts/circle_back.py <path-to-minutes.md> # dry-run only; set GITHUB_TOKEN if rate-limited
   ```

3. **PR hygiene:** Branch fresh from updated `main` (this repo squash-merges) and follow [`CONTRIBUTING.md`](https://github.com/Universal-Commerce-Protocol/.github/blob/main/CONTRIBUTING.md) (Conventional Commits titles such as `docs: ...`, the org PR template, and a signed Google CLA).
