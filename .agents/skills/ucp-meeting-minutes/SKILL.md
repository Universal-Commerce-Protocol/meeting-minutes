---
name: ucp-meeting-minutes
description: >-
  Draft and validate Domain Tech Council (DTC) and Domain Working Group (DWG)
  meeting minutes for Universal-Commerce-Protocol/meeting-minutes from any
  transcript or notes. Use when formatting, validating, or logging cancelled
  UCP TC or DWG meeting minutes.
---

# UCP Meeting Minutes

Turn a meeting transcript or set of notes into compliant public Markdown minutes for `Universal-Commerce-Protocol/meeting-minutes` and validate them locally before committing.

## 1. Target Path & Template

- **DTC minutes:** `tc/<domain>/<YYYY>/<YYYY-MM-DD>.md`. Start from [`tc/template.md`](../../../tc/template.md) and match the conventions of recent minutes in `tc/<domain>/<YYYY>/`.
- **DWG minutes:** `tc/<domain>/dwg/<slug>/<YYYY>/<YYYY-MM-DD>.md`. Start from [`tc/dwg-template.md`](../../../tc/dwg-template.md), read `tc/<domain>/dwg/<slug>/README.md` for charter, roster, and deliverables, and match recent minutes in that DWG directory. Stop if the DWG `README.md` marks the group as inactive or concluded.
- **No duplicates:** Check that minutes for the target date do not already exist before creating a file.
- **Cancelled sessions:** Only create a cancelled stub when the user explicitly confirms cancellation (never assume cancellation because no transcript was supplied). Use `**Led by:** N/A (Meeting cancelled)`, `- **Present:** None`, a single `- **Topic:** Session Status` entry stating the reason, and `- None recorded.` under action items.

## 2. Synthesis & Continuity

- **Tool-agnostic input:** Accept any transcript, notes, or pasted text regardless of meeting tool or file format. When both a raw transcript and an AI-generated summary are present, treat the raw transcript as ground truth.
- **Attendance and chair:** List all present attendees (from the attendee list plus anyone who spoke), not only speakers. Set `**Led by:**` to whoever chaired the session, not whoever spoke most.
- **Style:** Write concise, declarative, attributed prose. Backtick protocol identifiers and capability names, and spell out acronyms on first use (skipping universal formats or specs such as `JSON`).
- **Action items:** Assign owners to named individuals (or `The group` / `<Domain> Tech Council`), never a company name or GitHub `@handle`. Default due dates to the next scheduled session unless specified otherwise.
- **DWG carry-forward:** For held DWG sessions, carry forward open action items, unresolved DTC questions, and deliverable statuses from the most recent _held_ session (skipping cancelled stubs).

## 3. Public-Only & Redaction

- Remove any non-public or company-internal links (private docs, internal issue trackers, private chat channels), email addresses, GitHub `@handles` in the minutes body, off-the-record remarks, and unfinished `[TODO: ...]` markers.
- Keep organization names publicly listed in [`MAINTAINERS.md`](https://raw.githubusercontent.com/Universal-Commerce-Protocol/.github/main/MAINTAINERS.md) or the DWG `README.md`. Replace unlisted company or brand names with a generic term (such as `Partner`, `Merchant`, or `Contributor`).

## 4. Topic Blocks & GitHub Links

- Place each agenda item under a canonical `- **Topic:** <Short title>` entry with indented sub-bullets (`- **Notes:**`, `- **Discussion:**`, `- **Decision:**` or `- **Working Group Position:**`, `- **Context:**`).
- Resolve spoken PR and issue mentions across `Universal-Commerce-Protocol` repositories to full GitHub URLs inside `- **Context:**` (for example, `[Title](https://github.com/Universal-Commerce-Protocol/ucp/pull/123)`) so `circle_back.py` links them on merge and `validate_minutes.py` emits zero unlinked-reference warnings. Never invent a PR or issue number; flag unresolved references for the user instead.

## 5. Validate & Review

Run local checks before committing or opening a pull request:

```bash
python3 .github/scripts/validate_minutes.py <target-path>
python3 .github/scripts/circle_back.py <target-path>
pre-commit run --files <target-path>   # if pre-commit is installed
```

- `validate_minutes.py` must pass with zero errors (and review any warnings). Keep `circle_back.py` in dry-run mode (never pass `--apply`).
- Surface any low-confidence items (uncertain chair, unresolved PR/issue links, redacted company names, uncertain action-item owners) for human review before publishing.
- Follow [`CONTRIBUTING.md`](https://github.com/Universal-Commerce-Protocol/.github/blob/main/CONTRIBUTING.md) when opening a PR: use a Conventional Commits title (`docs: add <council or DWG> minutes for <YYYY-MM-DD>`), select **Documentation** in the PR template, and suggest the chair plus 1 to 2 active participants as reviewers (for DWG minutes, include at least one member of the sponsoring DTC per [`meeting-minutes-rules.yml`](https://github.com/Universal-Commerce-Protocol/.github/blob/main/org-tools/governance/rules/meeting-minutes-rules.yml)).
