# Domain Working Group (DWG) Minutes Reference

Load this file **only** when `meeting_type == dwg`. All shared ingestion,
attribution, privacy, validation, and PR rules live in `SKILL.md`.

## Target Path, Stop Condition & Dynamic Sources

- **File path:** `tc/<domain>/dwg/<slug>/<YYYY>/<YYYY-MM-DD>.md`
  - Example: `tc/shopping/dwg/bulk-product-discovery/2026/2026-11-18.md`.
- **Branch slug:** `dwg-<slug>` (e.g., `docs/minutes-dwg-bulk-product-discovery-2026-11-18`).
- **Meeting label (for commits/PR titles):** `<DWG Name> DWG` (e.g.,
  `docs: add Bulk Product Discovery DWG minutes for 2026-11-18`, or
  `docs: add Bulk Product Discovery DWG minutes for 2026-11-25 (cancelled)` for
  cancelled sessions).
- **Extra stop condition (DWG Active check):** Read
  `tc/<domain>/dwg/<slug>/README.md` on `main`. If `**Status:**` is not
  `Active`, stop immediately without creating files or branches.
- **Dynamic sources:**
  1. `tc/<domain>/dwg/<slug>/README.md` — official DWG name, sponsoring DTC,
     charter issue link, chairs/co-chairs, `## Participants` roster, and
     `## Key Deliverables` list.
  2. [`MAINTAINERS.md`](https://raw.githubusercontent.com/Universal-Commerce-Protocol/.github/main/MAINTAINERS.md) — sponsoring DTC members (needed for governance review routing).
  3. **Public member organizations** for brand redaction = union of organizations
     listed in `MAINTAINERS.md` and `tc/<domain>/dwg/<slug>/README.md`
     (`**Chairs / Co-Chairs:**` and `## Participants`).
  - Do **not** read `tc/dwg-template.md` or edit `README.md`; follow the
    canonical format below.

## Carry-Forward Continuity (Skip Cancelled Stubs)

Before drafting a held DWG session, locate the **most recent held** DWG minutes
file under `tc/<domain>/dwg/<slug>/<YYYY>/` (checking `<YYYY - 1>/` in January,
and checking open PR branches when backfilling sequentially):

- **Skip any cancelled-session stub** (a file whose `**Led by:**` contains
  `cancelled` or whose only topic is `Session Status`) so a cancelled week never
  wipes out continuity.
- Carry forward from that prior held session:
  1. All open action items (updating each to `Done`, `In progress`, or
     `Not recorded` based on the new session's record; mark superseded or
     duplicate items `Done` with a brief rationale, especially in wrap-up
     sessions).
  2. Unresolved items in `## 3. Open Questions & Items for DTC`.
  3. Latest status for each deliverable in `## 4. Deliverable Status` (aligned
     with `tc/<domain>/dwg/<slug>/README.md` `## Key Deliverables`).

## Canonical Format (Held DWG Session)

Follow the format below (5 sections):

<!-- prettier-ignore -->
```markdown
# UCP <DWG Name> Domain Working Group (DWG) Meeting - YYYY-MM-DD

- **Sponsoring DTC:** <Domain> Tech Council
- **Charter:** [<Charter Title>](<charter-issue-url>)
- **Led by:** <Name(s)> (co-chair / co-chairs)

> <Optional one-paragraph executive summary of the session's focus and key outcomes.>

## Attendance

Names and organizations follow the [approved member roster](<approved-roster-url>) rather than the meeting record's transcription of spoken names. Corrections welcome inline.

- **Present:** <Alphabetical list of Name (Organization)>

## 1. Review of Action Items from previous meeting

- [x] <Full Name of Owner>: <Action item text.> - _Status: Done_ - <Evidence or PR/issue link>.
- [ ] <Full Name of Owner>: <Action item text.> - _Status: In progress_ - <Brief update>.
- [ ] <Full Name of Owner>: <Action item text.> - _Status: Not recorded_.

## 2. Technical Discussions & Working Group Consensus

- **Topic:** <Short noun phrase>
  - **Discussion:** <Attributed positions and debate across participants.>
  - **Working Group Position:** <Consensus reached, or explicit "No decision" with next steps.>
  - **Context:** [<PR or issue title>](<full-github-url>)

> **Note:** DWGs operate under DTC oversight. Positions recorded in these minutes are working
> group recommendations; all DWG artifacts require DTC review and approval.

## 3. Open Questions & Items for DTC

- **Topic:** <Question or issue title>
  - **Notes:** <Status, context, and assigned owner.>
  - **Needs DTC input:** <Yes/No: brief explanation.>

## 4. Deliverable Status

- **<Deliverable from DWG README>:** <Status and summary>

## 5. New Action Items

- [ ] <Full Name of Owner>: <Imperative task description.> (Due: YYYY-MM-DD)
```

DWG-specific rules:

- **Attendance roster note:** Include the `Names and organizations follow the [approved member roster](<approved-roster-url>) rather than the meeting record's transcription of spoken names. Corrections welcome inline.` line under `## Attendance`, linking to the approved member roster URL cited in `tc/<domain>/dwg/<slug>/README.md` `## Participants` (for example, `https://github.com/Universal-Commerce-Protocol/ucp/issues/682#issuecomment-5376312142` for Bulk Product Discovery; if a DWG README has no separate charter roster link, link to its participants section with the relative path `../README.md#participants`, since minutes live one directory below the README, in `<YYYY>/`).
- **Attendance variant:** Default to `- **Present:** Name (Organization), ...`
  (works across all meeting tools). When full invitee attendance metadata with
  strikethrough is available (e.g., from a `.docx` Meet export) and the DWG's
  prior minutes use it, you may use
  `- **Invited** (~~struck through~~ = did not attend): <Present alphabetically>, ~~<Absent alphabetically>~~`.
- Normalize names and organizations against the DWG `README.md`
  `## Participants` table rather than noisy speech-to-text transcriptions.
- Default `(Due: YYYY-MM-DD)` in Section 5 to the next scheduled DWG session
  date (+7 days for weekly series) unless the record specifies another date.
- Do **not** add an action item for publishing the meeting minutes themselves.

## Cancelled DWG Session Format

Use this format **only** when cancellation is explicitly confirmed:

<!-- prettier-ignore -->
```markdown
# UCP <DWG Name> Domain Working Group (DWG) Meeting - YYYY-MM-DD

- **Sponsoring DTC:** <Domain> Tech Council
- **Charter:** [<Charter Title>](<charter-issue-url>)
- **Led by:** N/A (Meeting cancelled)

## Attendance

- **Present:** None

## Agenda & Discussion

- **Topic:** Session Status
  - **Notes:** Meeting cancelled due to <reason>. Next session scheduled for <YYYY-MM-DD, if known>.

## Action Items

- None recorded.
```

## Reviewer Selection & Sponsoring-DTC Approval Rule

Most DWG participants are external industry contributors who do **not** sit on
a Tech Council. However, because DWG minutes live under `tc/<domain>/dwg/...`,
`meeting-minutes-rules.yml` requires **at least 1 approval from the sponsoring
DTC** (`<domain>-tech-council`) or above — an approval from a non-TC DWG member
alone will not unblock merge.

1. Start with the session chair(s) from `**Led by:**` (or co-chairs from the
   DWG `README.md` if cancelled).
2. Add up to 2 most notable non-chair participants (ranked by distinct topics
   with a position, tie-breaking on working group positions, action items, and
   earlier first substantive contribution).
3. **Ensure sponsoring-DTC coverage:** Include at least one co-chair or active
   participant who sits on the sponsoring DTC (`MAINTAINERS.md`). If opening
   from a fork (Path B) or if no DTC member can be requested directly, mention
   `@Universal-Commerce-Protocol/<domain>-tech-council` in the PR description so
   a sponsoring DTC member reviews and approves.
4. **Name → GitHub handle resolution:** If the caller has GitHub org
   permissions to read the sponsoring DTC team
   (`gh api orgs/Universal-Commerce-Protocol/teams/<domain>-tech-council/members --jq '.[].login'`
   and `gh api users/<login> --jq '.name'`), you may resolve sponsoring-DTC
   members' handles via that API. Most non-TC DWG participants will not appear
   on that team — **never guess a handle**. If Teams API access is unavailable,
   list reviewers by **full name only**. In **all** cases, present proposed
   reviewers and any resolved `@handles` in Step 6 and obtain explicit human
   confirmation before Step 7, drop the PR author, and follow Path A vs. Path B
   in `SKILL.md` Step 7.
