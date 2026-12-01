# Universal Commerce Protocol — Meeting Minutes Agent Guidelines

This repository is the public archive of meeting minutes for the Universal
Commerce Protocol (UCP) Governing Council (GC), Domain Tech Councils (DTCs),
and Domain Working Groups (DWGs).

Canonical org-wide policies live in [`Universal-Commerce-Protocol/.github`](https://github.com/Universal-Commerce-Protocol/.github):

- [`GOVERNANCE.md`](https://github.com/Universal-Commerce-Protocol/.github/blob/main/GOVERNANCE.md) — council charters, DWG oversight, and the 1-week minutes publication guideline
- [`MAINTAINERS.md`](https://github.com/Universal-Commerce-Protocol/.github/blob/main/MAINTAINERS.md) — public DTC member rosters and active DWGs
- [`CONTRIBUTING.md`](https://github.com/Universal-Commerce-Protocol/.github/blob/main/CONTRIBUTING.md) — fork-based PR flow, Conventional Commits, and CLA requirements
- [`meeting-minutes-rules.yml`](https://github.com/Universal-Commerce-Protocol/.github/blob/main/org-tools/governance/rules/meeting-minutes-rules.yml) — per-path approval rules enforced by CI

## Repository Layout

| Path                                                        | Contents                                                                                                   |
| :---------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------- |
| `tc/<domain>/<YYYY>/<YYYY-MM-DD>.md`                        | Domain Tech Council (DTC) minutes (`shopping`, `payments`, `lodging`, `food`, and newly chartered domains) |
| `tc/<domain>/dwg/<slug>/<YYYY>/<YYYY-MM-DD>.md`             | Domain Working Group (DWG) minutes nested under their sponsoring DTC                                       |
| `tc/<domain>/README.md`, `tc/<domain>/dwg/<slug>/README.md` | Council/DWG metadata, status, participant rosters, and deliverables                                        |
| `gc/<YYYY>/GC-<YYYY-MM-DD>.md`                              | Governing Council minutes                                                                                  |
| `.github/scripts/validate_minutes.py`                       | Structural validator (path/date, headers, canonical `- **Topic:**` markers, unlinked PR warnings)          |
| `.github/scripts/circle_back.py`                            | Extracts PR/Issue URLs under `- **Topic:**` blocks and posts link-back comments on merge                   |

## Workflows & Skills

- **Drafting or publishing DTC or DWG meeting minutes (including cancelled sessions):**
  Read and follow [`.agents/skills/ucp-meeting-minutes/SKILL.md`](.agents/skills/ucp-meeting-minutes/SKILL.md)
  before making any edits or opening a PR.

### Example Prompts (for new users)

You do not need a rigid prompt format — the agent infers meeting type, domain,
and date from your transcript and asks only if something is ambiguous. Examples:

- _"Draft Shopping TC meeting minutes from `https://docs.google.com/document/d/<doc-id>/edit`."_ _(requires a configured Google Docs reader/MCP; otherwise export `.docx`)_
- _"Draft Payments TC meeting minutes from `~/Downloads/ptc-2026-11-19.docx`."_
- _"Create Bulk Product Discovery DWG minutes from `notes.md` for 2026-12-02."_
- _"Log a cancelled Lodging TC meeting for 2026-11-24 (cancelled due to low attendance)."_

## Repo-Wide Invariants & Local Checks

Before committing or opening any pull request in this repository:

1. **Public-only content:** Never commit private or company-internal links,
   email addresses, internal bug IDs, or off-the-record chatter.
2. **Validate structure and circle-back links locally:**

   ```bash
   python3 .github/scripts/validate_minutes.py <path-to-minutes.md>
   GITHUB_TOKEN="$(gh auth status >/dev/null 2>&1 && gh auth token 2>/dev/null || true)" python3 .github/scripts/circle_back.py <path-to-minutes.md>
   ```

3. **Run formatting/linting checks** (if `pre-commit` is installed):

   ```bash
   pre-commit run --files <path-to-minutes.md>
   ```

4. **PR hygiene:** Always branch fresh from `origin/main` (or `upstream/main` on
   a fork), use Conventional Commits PR titles (`docs: ...`), fill out the
   org-level PR template accurately, and ensure the Google CLA (`cla/google`)
   is signed.
