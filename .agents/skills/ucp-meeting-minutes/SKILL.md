---
name: ucp-meeting-minutes
description: >-
  Convert Domain Tech Council (DTC) and Domain Working Group (DWG) meeting
  transcripts or notes (Google Docs / cloud-doc URLs via a configured reader,
  .docx, .md, .txt, .vtt, .srt, or pasted text) into compliant Markdown minutes
  for Universal-Commerce-Protocol/meeting-minutes, validate them locally, and
  prepare a pull request across all verticals (Shopping, Payments, Lodging,
  Food, and newly chartered domains). Also handles cancelled TC and DWG session
  stubs. Use when drafting, formatting, validating, or publishing UCP TC or DWG
  meeting minutes or logging a cancelled session. Don't use for Governing
  Council (GC) minutes, automated PR stewardship or auto-merging, or editing
  repository README files.
---

# UCP Meeting Minutes

Convert meeting records into compliant public Markdown minutes in
`Universal-Commerce-Protocol/meeting-minutes`, validate locally, obtain human
review, and open a clean pull request (via direct push or personal fork).

## Step 1: Identify Parameters & Load One Reference

Determine five parameters from the user prompt and input file:

- `meeting_type`: `tc` (Domain Tech Council) or `dwg` (Domain Working Group)
- `domain`: lowercase vertical slug (e.g., `shopping`, `payments`, `lodging`, `food`, or a newly chartered domain under `tc/`)
- `date`: meeting date in `YYYY-MM-DD`
- `dwg_slug`: lowercase kebab-case folder name (required when `meeting_type` is `dwg`, e.g., `bulk-product-discovery`)
- `cancelled`: `true` only when the user explicitly confirms cancellation or provides a cancellation notice

If `meeting_type`, `domain`, or `dwg_slug` is omitted in the prompt, infer it
from the transcript header and attendees cross-checked against
[`MAINTAINERS.md`](https://raw.githubusercontent.com/Universal-Commerce-Protocol/.github/main/MAINTAINERS.md)
and existing directories under `tc/`. If still ambiguous, stop and ask the user
before drafting.

**Load exactly one reference file** for the target format (do **not** read
`tc/template.md` or `tc/dwg-template.md`, and do not load both references):

- If `meeting_type == tc`: read [`references/tc.md`](references/tc.md) only.
- If `meeting_type == dwg`: read [`references/dwg.md`](references/dwg.md) only.

## Step 2: Ingest the Meeting Record

Accept any of these inputs (no vendor-specific cloud CLI required):

- **Google Docs / cloud-doc URLs:** If a
  Google Docs or cloud-doc reader/MCP is already configured in your environment,
  read the URL directly. Fetch **all document tabs** (Quick notes, Full notes,
  Transcript) — not just Tab 1 — and inspect strikethrough metadata on absent
  invitees where supported. If no reader is configured, authentication fails, or
  the reader drops tabs or strikethrough, ask the user to download and provide a
  local `.docx` export instead.
- **`.docx` (recommended local export for Google Docs / multi-tab Meet notes):**
  Downloading a Google Doc via _File → Download → Microsoft Word (`.docx`)_
  exports all tabs in a single file and preserves strikethrough formatting
  (`<w:strike/>`) on absent invitees. Inspect `.docx` XML (`word/document.xml`)
  with Python's standard library (`zipfile` + `xml.etree.ElementTree`) so
  struck-through names are distinguished from present attendees. Treat a run as
  struck through only when `<w:strike>` is present and its `w:val` is absent or
  truthy; `w:val="0"` or `w:val="false"` explicitly turns strikethrough off.
- **`.md`, `.txt`, `.vtt`, `.srt`**, or **pasted text** in chat.
- **Shared transcript rules:** Treat the raw Transcript tab as ground truth over
  AI-generated Summary/Next Steps tabs (which can mis-transcribe protocol terms
  or assign company names as action owners), resolve raw email-only invitee
  entries against `MAINTAINERS.md` or the DWG `README.md`, and never carry
  emails or the source doc URL into the published minutes.
- **Do not ingest `.pdf` files.** If given a `.pdf`, ask the user to provide a
  Google Docs URL (if a reader is configured) or export a local `.docx` / `.md`
  file instead.

## Step 3: Stop Conditions

Check these before creating any files or branches:

1. **Missing or ambiguous input:** Never infer that a meeting was cancelled
   simply because no transcript was supplied. If no input exists and the user
   has not explicitly confirmed cancellation, stop and ask. If multiple
   conflicting records exist for the same date, stop and ask which one is
   canonical.
2. **Already published or in-flight:** When online, refresh the remote ref
   first (`git fetch <remote> main`), because a stale clone can miss minutes
   that are already merged. Then check whether the target file already exists
   on `main` (`git cat-file -e <remote>/main:<target-path>`) or in an open PR
   (`gh pr list --repo Universal-Commerce-Protocol/meeting-minutes --state open --json number,title,files`).
   If `gh` is unavailable/unauthenticated, fall back to the public REST API:
   list open PRs with
   `curl -sS "https://api.github.com/repos/Universal-Commerce-Protocol/meeting-minutes/pulls?state=open"`
   (PR metadata only, no changed files), then read each PR's changed paths from
   `curl -sS "https://api.github.com/repos/Universal-Commerce-Protocol/meeting-minutes/pulls/<number>/files"`,
   or match on PR title and date if rate-limited. If the target file exists in
   either place, stop and notify the user instead of opening a duplicate PR.
3. **DWG status check:** For DWG runs, also run the `**Status:** Active` check
   in `references/dwg.md`.

## Step 4: Attribution, Privacy & Redaction

Apply these invariants to every drafted minutes file:

- **Full attendance, not just speakers:** Combine present attendees from the
  header/attendee list (excluding struck-through absentees) with every person
  who spoke in the transcript (catching late joiners who declined on calendar)
  and anyone directly addressed in notes/action items. Conversely, exclude
  un-struck invitees whom the transcript explicitly confirms are absent (for
  example, on vacation), and note the exclusion in the Low-Confidence list.
- **Resolve conference room labels:** Never publish a room name or office code
  (e.g., `Room Name (city-code)`). Cross-reference against expected attendees
  and transcript greetings to identify the human speaker; if uncertain, omit
  the room label and flag it in the Low-Confidence list.
- **`**Led by:**` is who chaired, not who spoke most:** Identify who drove the
  agenda across the session (list co-chairs comma-separated when shared). Flag
  mid-session handoffs or partial uncertainty in Step 6's Low-Confidence list;
  stop and ask upfront only if the chair is completely unidentifiable.
- **Public-only content rule:** Remove any link, identifier, or content that is
  not publicly accessible on the open web or is internal to any participating
  company — including private cloud docs/slides/drives, internal bug or issue
  trackers, corporate intranet URLs, private chat channels, calendar invite
  IDs, and personal or corporate email addresses. Only link publicly accessible
  URLs (e.g., `https://github.com/Universal-Commerce-Protocol/...`,
  `https://ucp.dev/...`, public specs/RFCs).
- **Exclude off-the-record and personal chatter:** Drop casual small talk,
  personal remarks, and anything explicitly marked off the record.
- **Company and brand redaction:** Keep organization names publicly listed as
  TC or DWG member organizations in `MAINTAINERS.md` (and, for DWGs, in that
  DWG's public `tc/<domain>/dwg/<slug>/README.md` `**Chairs / Co-Chairs:**` and
  `## Participants` sections). Replace any unlisted company or brand name with
  `Partner`, `Contributor`, `Merchant`, `Retailer`, or a natural category term
  (such as `digital wallet providers`) and record the replacement in the
  Low-Confidence list.

## Step 5: Shared Style & GitHub Link Resolution

- **Canonical topic block:** Every agenda item uses `- **Topic:** <Short title>`
  with indented sub-bullets from this set: `- **Notes:**`, `- **Discussion:**`,
  `- **Decision:**`, `- **Context:**` (plus DWG-only sub-bullets defined in
  `references/dwg.md`).
- **Topic grouping:** Consolidate sub-aspects of a single deep dive under one
  `- **Topic:**` umbrella so the same PR/issue isn't repeated unnecessarily. If
  a topic is very long or covers genuinely distinct sub-discussions, splitting
  it into separate `- **Topic:**` entries that reference the same PR/issue is
  acceptable.
- **Concise, declarative, attributed prose:** Write _"Jane Doe highlighted..."_
  rather than _"It was noted that..."_. Avoid padding or restating the topic
  title. Do not wrap paragraphs or list items manually. Backtick protocol
  identifiers and capability names (e.g., `ask`, `dev.ucp.shopping.checkout`).
  Spell out acronyms on first use in the file (skipping universal formats,
  country codes, and proper spec/brand names whose specifications do not expand
  them, such as `JSON`, `US`, `A2UI`, `WebMCP`).
- **Action items:** Owners must be named individuals (or `The group` /
  `<Domain> Tech Council`) — never a single company name. If a transcript
  assigns an action to companies without naming attendees, default to
  `The group` (or `<Domain> Tech Council`) naming the organizations in the task
  text and list candidate roster individuals in the Low-Confidence list. Do
  **not** include GitHub `@handles` in the minutes body. Exclude work belonging
  to external standards bodies or outside teams mentioned FYI unless someone
  explicitly committed to deliver an artifact to UCP.
- **Resolve every PR/Issue mention to a full GitHub URL:** Speakers rarely say
  exact PR numbers out loud. Search `Universal-Commerce-Protocol` repos via
  public `gh` commands (`gh search prs --owner Universal-Commerce-Protocol ...`,
  `gh search issues --owner Universal-Commerce-Protocol ...`, `gh pr view`),
  **preferring recently active open PRs over older umbrella proposal issues**.
  When drafting retroactively, verify that each linked PR or issue existed on
  or before the meeting date unless explicitly citing a post-meeting follow-up.
  Put full URLs in `- **Context:** [PR or Issue Title](https://github.com/Universal-Commerce-Protocol/<repo>/(pull|issues)/<N>)`
  so `circle_back.py` links them automatically and `validate_minutes.py` emits
  zero warnings. Omit `- **Context:**` when no public link applies.
  - **Unresolved / offline fallback:** If `gh` is unavailable/offline, use
    public GitHub REST queries if network access is available. If an item still
    cannot be matched (either offline or because it has not been filed yet),
    **never** invent a number and **never** insert `[TODO: ...]` into the
    minutes file itself; omit the link in prose and list it as
    `[TODO: verify PR link]` in the Step 6 Low-Confidence Verify List.

## Step 6: Local Pre-Flight Validation & Human Review Gate

**Stop before committing or pushing anything.** Write the draft locally to the
target path, then run all local checks:

```bash
python3 .github/scripts/validate_minutes.py <target-path>
GITHUB_TOKEN="$(gh auth status >/dev/null 2>&1 && gh auth token 2>/dev/null || true)" python3 .github/scripts/circle_back.py <target-path>
pre-commit run --files <target-path>   # if pre-commit is installed
```

Verify:

1. `validate_minutes.py` exits `0` with **zero errors** and inspect any soft
   warnings (`unlinked-pr-or-issue`, `empty-topic-block`).
2. `circle_back.py` (dry-run — never pass `--apply`) lists every expected open
   PR/Issue target (especially important for fork PRs, where CI cannot post the
   sticky PR preview comment). If `circle_back.py` hits `HTTP 401` (expired
   cached `gh` token), re-authenticate with `gh auth login` or re-run with
   `GITHUB_TOKEN=""` for an unauthenticated dry-run. If it hits an
   unauthenticated GitHub `HTTP 403` rate limit, verify extracted targets
   offline via `circle_back.parse_minutes_markdown()` and tell the user to
   re-run with `GITHUB_TOKEN` once authenticated.
3. Scan the drafted file for leaked email addresses, GitHub `@handles`,
   non-public/cloud-doc URLs, room labels, or leftover `[TODO: ...]` markers.
4. **CLA readiness check:** Confirm `git config user.email` is set to an email
   linked to the contributor's GitHub account with a signed Google CLA
   (<https://cla.developers.google.com/>). _(The `cla/google` status check
   itself is a server-side GitHub App check that only runs after the PR is
   opened and cannot be executed locally.)_

Present to the human for approval before creating a branch or PR:

- **Local pre-flight check results:** Report pass/fail for
  `validate_minutes.py`, `circle_back.py` dry-run, `pre-commit` (if installed),
  the privacy scan, and CLA readiness. **If any local check fails or reports
  errors, stop here, surface the exact errors, and ask the user for fixes and
  next steps before committing or creating a branch/PR.**
- The drafted Markdown file (and path)
- **Low-Confidence Verify List:** ambiguous chair, fuzzy-matched or unresolved
  PR/issue links (`[TODO: verify PR link]`), resolved/unresolved conference
  rooms, company-name replacements, excluded/non-roster attendees, and any
  uncertain action-item owners
- **Suggested Reviewers:** Rank reviewers per `references/tc.md` or
  `references/dwg.md` (chair(s) plus up to 2 most notable non-chair
  participants, excluding the PR author). If you have org permissions to read
  the vertical's GitHub team
  (`orgs/Universal-Commerce-Protocol/teams/<domain>-tech-council/members`), you
  may resolve roster members' names to GitHub handles via that API — otherwise
  list reviewers by **full name only**. **Never guess or recall handles from
  memory** (especially for guests, stand-ins, or non-TC DWG members), and
  **always ask the user to confirm all `@handles`** before proceeding to Step 7.
- The `circle_back.py` dry-run target summary (and any optional TC post-meeting
  checklist from `references/tc.md`)

Proceed to Step 7 **only after all local checks are resolved and the user
confirms**.

## Step 7: Open the Pull Request

Check whether the current user has push access to upstream:

```bash
gh api repos/Universal-Commerce-Protocol/meeting-minutes --jq '.permissions.push'
```

_(If `gh` is unavailable, inspect `git remote -v` and use manual git push + the
GitHub web PR link.)_

Before switching branches, run `git status` and confirm the only pending change
is the `<target-path>` drafted in Step 6. It is a new untracked file, so it
carries across the branch switch unchanged. Write the PR body to a temporary
file outside the repository (or pipe it in with `--body-file -`) so no stray
body file is left in the working tree.

### Path A: Direct push access (`true`)

```bash
git checkout main && git pull --ff-only
git checkout -b docs/minutes-<branch-slug>-<YYYY-MM-DD>
# <target-path> is already written (Step 6)
git add <target-path>
git commit -m "docs: add <meeting-label> minutes for <YYYY-MM-DD>"
git push -u origin docs/minutes-<branch-slug>-<YYYY-MM-DD>
gh pr create --repo Universal-Commerce-Protocol/meeting-minutes \
  --base main --head "docs/minutes-<branch-slug>-<YYYY-MM-DD>" \
  --title "docs: add <meeting-label> minutes for <YYYY-MM-DD>" \
  --reviewer <chair-handle> --reviewer <notable-1> --reviewer <notable-2> \
  --body-file <body-file>
```

- Select `<chair-handle>`, `<notable-1>`, and `<notable-2>` using the ranking
  rules in `references/tc.md` or `references/dwg.md`, passing `--reviewer <login>`
  only for GitHub handles **explicitly confirmed by the human** in Step 6
  (omit any slot without a confirmed handle; never guess handles).
- Remove the PR author from `--reviewer` (GitHub rejects self-review requests
  and fails the whole `gh pr create` call).
- Verify each confirmed handle is a repo collaborator via
  `gh api repos/Universal-Commerce-Protocol/meeting-minutes/collaborators/<login>`;
  list non-collaborators by full name (or human-confirmed handle) in the PR
  body under `Also substantively involved:`.
- If a `--reviewer` flag fails, re-run `gh pr create` without it rather than
  leaving the PR unopened: an unassigned minutes PR is recoverable, a missing
  one is not.

### Path B: Fork-based flow (`false` — external contributors / no write access)

```bash
# Ensure a personal fork exists and `upstream` points to Universal-Commerce-Protocol/meeting-minutes
git fetch upstream
git checkout -b docs/minutes-<branch-slug>-<YYYY-MM-DD> upstream/main
# <target-path> is already written (Step 6)
git add <target-path>
git commit -m "docs: add <meeting-label> minutes for <YYYY-MM-DD>"
git push -u origin docs/minutes-<branch-slug>-<YYYY-MM-DD>
gh pr create --repo Universal-Commerce-Protocol/meeting-minutes \
  --base main --head "<your-github-user>:docs/minutes-<branch-slug>-<YYYY-MM-DD>" \
  --title "docs: add <meeting-label> minutes for <YYYY-MM-DD>" \
  --body-file <body-file>
```

- **Do not** call private org Teams APIs, Collaborators APIs, guess GitHub
  `@handles`, or pass `--reviewer` (these fail without repo push/triage
  permissions). Instead, list suggested reviewers by full name (or
  human-confirmed handles) and, for DWGs, mention the sponsoring DTC team in
  the PR body.
- **CLA requirement:** Remind first-time contributors to sign the Google
  Contributor License Agreement at <https://cla.developers.google.com/> so the
  `cla/google` check passes.
- **Fork preview note:** On fork PRs, `circle-back.yml` writes its dry-run
  preview to the GitHub Actions Job Summary rather than posting a sticky PR
  comment; link-back comments are still posted automatically once merged to
  `main`.

> **Warning:** Never open a PR from a branch carrying commits upstream already
> absorbed via squash merge. Squashing creates new commit objects, so the
> originals never become ancestors of `main` and every PR from that branch
> re-proposes all of them, which drags former contributors into the `cla/google`
> check and hard-blocks the merge. This is what stalled #34 for two weeks.
> Always branch fresh from `origin/main` (or `upstream/main` on a fork).

### PR Description & Post-Open Checks

- Follow the org-level PR template
  (`Universal-Commerce-Protocol/.github/.github/pull_request_template.md`,
  auto-populated by GitHub): include a brief session summary, select
  `- [x] **Documentation**` (use standard `- [x]`, not Unicode checkmarks), and
  check only checklist items that genuinely apply (do not check _"added tests"_
  for minutes PRs). Never put non-public URLs in the PR body.
- CI runs `pre-commit` (trailing whitespace, end-of-file, prettier,
  markdownlint with `MD013` disabled, codespell) plus `cla/google`, along with
  `Validate Minutes Structure`, `Governance / Approvals`, and
  `Circle-Back Preview`. Verify all required checks are green after opening.
