# Domain Tech Council (DTC) Minutes Reference

Load this file **only** when `meeting_type == tc`. All shared ingestion,
attribution, privacy, validation, and PR rules live in `SKILL.md`.

## Target Path & Dynamic Sources

- **File path:** `tc/<domain>/<YYYY>/<YYYY-MM-DD>.md`
  - Examples: `tc/shopping/2026/2026-11-06.md`, `tc/payments/2026/2026-11-05.md`,
    `tc/lodging/2026/2026-11-10.md`, `tc/food/2026/2026-11-12.md`.
- **Branch slug:** `<abbr>` (e.g., `docs/minutes-stc-2026-11-06`,
  `docs/minutes-ptc-2026-11-05`, `docs/minutes-ltc-2026-11-10`,
  `docs/minutes-ftc-2026-11-12`).
- **Meeting label (for commits/PR titles):** `<ABBR> meeting` (e.g.,
  `docs: add STC meeting minutes for 2026-11-06`, or
  `docs: add FTC meeting minutes for 2026-11-26 (cancelled)` for cancelled
  sessions).
- **Roster & domain metadata:** Read dynamically from `tc/<domain>/README.md`
  and [`MAINTAINERS.md`](https://raw.githubusercontent.com/Universal-Commerce-Protocol/.github/main/MAINTAINERS.md).
  Do **not** read `tc/template.md` or edit `tc/<domain>/README.md` (README
  updates are handled separately); follow the canonical format below.

## Title Format

Use `# UCP {DOMAIN} Tech Council ({ABBR}) Meeting - {YYYY-MM-DD}`:

- Shopping: `# UCP Shopping Tech Council (STC) Meeting - 2026-11-06`
- Payments: `# UCP Payments Tech Council (PTC) Meeting - 2026-11-05`
- Lodging: `# UCP Lodging Tech Council (LTC) Meeting - 2026-11-10`
- Food: `# UCP Food Tech Council (FTC) Meeting - 2026-11-12`
- Newly chartered DTCs (e.g., B2B, Services): use the official council name and
  abbreviation from `tc/<domain>/README.md` or the council charter. _(Note:
  onboarding a new domain slug also requires adding it to `VALID_DOMAINS` in
  `.github/scripts/validate_minutes.py` and adding a matching `tc/<domain>/**`
  rule to `org-tools/governance/rules/meeting-minutes-rules.yml` in
  `Universal-Commerce-Protocol/.github`; without that rule, PRs fall through to
  the `governance-council` fallback.)_

## Canonical Format (Held TC Session)

Follow the format below (3 agenda sections — do **not** add a _"Review of
Action Items from previous meeting"_ section for TC meetings):

<!-- prettier-ignore -->
```markdown
# UCP {DOMAIN} Tech Council ({ABBR}) Meeting - YYYY-MM-DD

**Led by:** <Chair(s)>

## Attendance

- **Present:** <Comma-separated full names, sorted alphabetically>

## 1. General Topics

- **Topic:** <Short noun phrase>
  - **Notes:** <What was said, who said it, what it means.>
  - **Discussion:** <Optional: debate, questions, or trade-offs.>
  - **Decision:** <Optional: explicit consensus or outcome reached.>
  - **Context:** [<PR or issue title>](<full-github-url>)

## 2. Open Discussions & PR Reviews

- **Topic:** <PR or discussion subject>
  - **Notes:** <Positions taken and outcome.>
  - **Discussion:** <Optional: debate or follow-up considerations.>
  - **Decision:** <Optional: explicit consensus or outcome reached.>
  - **Context:** [<PR or issue title>](<full-github-url>)

## 3. New Action Items

- [ ] <Full Name of Owner>: <Task in the imperative.> (Due: YYYY-MM-DD)
```

- Default `(Due: YYYY-MM-DD)` to the next scheduled TC meeting date (+7 days
  for weekly series) unless the record specifies another date.
- Omit optional sub-bullets (`**Discussion:**`, `**Decision:**`, `**Context:**`)
  when they have nothing substantive to add.

## Cancelled TC Session Format

Use this format **only** when cancellation is explicitly confirmed (matches
published cancelled-session records and passes `validate_minutes.py` with zero
warnings):

```markdown
# UCP {DOMAIN} Tech Council ({ABBR}) Meeting - YYYY-MM-DD

**Led by:** N/A (Meeting cancelled)

## Attendance

- **Present:** None

## Agenda & Discussion

- **Topic:** Session Status
  - **Notes:** Meeting cancelled due to <reason>.

## Action Items

- None recorded.
```

## Reviewer Selection

Governance (`meeting-minutes-rules.yml`) requires at least 1 approval from the
vertical's tech council team (`<domain>-tech-council`) or above.

- **Held session:**
  1. Start with the chair(s) listed in `**Led by:**`.
  2. Add up to 2 most notable non-chair participants, ranked by:
     - Primary: number of distinct topics where they took a substantive position
     - Tie-break 1: owns a recorded `**Decision:**`
     - Tie-break 2: number of action items owned
     - Tie-break 3: earlier first substantive contribution
  3. Drop the PR author and deduplicate.
- **Cancelled session:** Because there are no attendees or speakers, suggest
  1–2 active members of the council from `MAINTAINERS.md` (excluding the PR
  author) so the PR receives its required governance approval.
- **Name → GitHub handle resolution:**
  - If the caller has GitHub org permissions to read the vertical's team (which
    is authoritative and changes as seats turn over), resolve roster members'
    names via:

    ```bash
    gh api orgs/Universal-Commerce-Protocol/teams/<domain>-tech-council/members --jq '.[].login'
    gh api users/<login> --jq '.name'
    ```

    > **Warning:** Not every meeting participant has a handle on this team.
    > Guests and sabbatical stand-ins attend and contribute substantively.
    > Never guess a handle.

  - If the Teams API returns `403`/`404` or `gh` is unavailable, list suggested
    reviewers by **full name only** (never guess handles from memory).
  - In **all** cases, present the proposed reviewers and any resolved `@handles`
    in Step 6 and obtain explicit human confirmation of the `@handles` before
    Step 7. Then apply Path A (`--reviewer` for confirmed collaborators only)
    or Path B (list reviewers in the PR body) per `SKILL.md` Step 7.

## Optional Chair Output: Post-Meeting Board Actions (Chat Only)

During Step 6's human review gate (in chat, **not** written into the minutes
file), if discussed PRs/Issues reached clear outcomes, optionally summarize
proposed GitHub Project board updates for the chair to execute manually:

- Move discussed items to `Approved`, `Follow-up / Revisions`, or
  `Redirected / Declined`
- Remove `gov:tc-meeting` where live discussion concluded
- Set target release milestone on approved items
- Leave PR link-back comments to `circle-back.yml` on merge (do not duplicate)
