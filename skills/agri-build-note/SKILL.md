---
name: agri-build-note
description: Summarize changes since the previous version bump and prepend the confirmed entry to CHANGELOG.md.
disable-model-invocation: true
metadata:
  author: Tuvix Shih
  version: "2026.12.08"
---

## Anchor and precondition

This skill compares the **previous version bump** with the **current one**. The anchor is the commit where the project's version string last changed — not a git tag or public release.

**Precondition:** run after all code changes for the bump are committed and the version file already holds the new version. Only the version file bump may remain uncommitted; uncommitted code changes are excluded because the range ends at `HEAD`. Running before bumping shifts the anchor back one bump.

## Locate the version anchor

1. **Identify the version file.** Use the file the user names, or the first tier below containing a valid version file:
   - `config/version.yaml` or `config/version.yml` (`ninthday/version`, Laravel default)
   - `pyproject.toml` → `[project].version` or `[tool.poetry].version`
   - `package.json` → `.version`
   - `Cargo.toml` → `[package].version`
   - `SEMVERSION`, `VERSION`, or `version.txt` → whole-file string (`SEMVERSION` is used in shell script projects, e.g. `1.3.2`)

   Ignore `composer.json` (Laravel projects typically omit `version`). Cross-tier coexistence resolves by tier order; stop and ask only when no tier matches or two files in the **same tier** disagree.
2. **Read `V_current` from the working tree** using the Read tool (so an uncommitted bump still counts) and normalize it by stripping any leading `v` or `V` (e.g., `v1.3.3` → `1.3.3`):
   - `ninthday/version`: assemble `"{label}{major}.{minor}.{patch}"` from the `current` block only (`label` is optional), then strip any leading `v`/`V`. Ignore all other fields (`build.number`, `build.git-local`, `cache`, `format`, etc.).
   - Other formats: parse their single version field and strip any leading `v`/`V`.
3. **Find anchor commit `A`.** List commits touching the version file, newest first: `git log --format=%H -- <file>`. Walk newest → oldest, reading each commit `C` with `git show C:<file>` and deriving its normalized version with the step 2 rule. The first `C` whose version differs from `V_current` is `A`. If no such commit exists, use the complete history as the range without adding a first-bump note.
4. **Verify non-empty range:** run `git rev-list --count --no-merges <A>..HEAD` (or `HEAD` without an anchor). If `0`, stop and follow **Empty range**.
5. **List commits:** `git log <A>..HEAD --no-merges --pretty=format:"%h %s"` (omit `<A>..` without an anchor).
6. **Inspect details only for ambiguous subjects.** Start with `git show --stat <commit>` or `git diff --stat`, reading full diffs only for files needed to judge the change. When reverts appear, check `git diff <A>..HEAD -- <path>` (or `--stat`) to verify whether any net change remains.

## Curate changes

Keep meaningful internal changes (refactors, tooling, dependencies, CI, infrastructure). Drop:

- Bump-only commits touching only the version file and/or `CHANGELOG.md` (keep real code changes from mixed commits).
- Changes reverted within the range that leave no net diff in `git diff <A>..HEAD`.
- Trivial churn (whitespace/formatting-only commits, lockfile-only noise), unless the user asks to keep them.

If zero qualifying changes remain, stop and follow **Empty range**.

Merge duplicate or related commits into a single outcome and classify each using [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/), rendered in this order:

1. `Added` - new capability, module, or endpoint.
2. `Changed` - changed behavior of something existing.
3. `Deprecated` - marked for future removal.
4. `Removed` - removed capability.
5. `Fixed` - repaired incorrect behavior.
6. `Security` - security repair.
7. `Internal` - refactors, tooling, dependencies, CI, and other changes with no outward behavior change (internal-diff extension, not part of Keep a Changelog; omit when empty).

`Security` takes precedence over `Fixed` when classifying an outcome; for all other overlaps, pick the earliest matching category (`Internal` last resort). Rendered headings follow the display order above (`Fixed` before `Security`).

Mark a breaking change by prefixing its bullet with `**Breaking:**` inside its matching category.

## Draft the entry

### Writing rules

- Write one line per bullet describing the change and its effect rather than line-level implementation details.
- Omit commit hashes and author names; include PR numbers only if the existing `CHANGELOG.md` uses them.

### Output language

Resolve the output language in this order:

1. The language the user explicitly requests.
2. The language of an existing `CHANGELOG.md` if present.
3. English.

Keep category headings (`Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`, `Internal`) and `**Breaking:**` in English; write bullets and the empty-range message in the resolved language.

### Empty range

Leave `CHANGELOG.md` untouched (do not create or edit it) and reply with a single plain-text line in the resolved language — e.g., English: `No changes since the previous bump (v<V_current>).` or Traditional Chinese: `自上次版本 bump 以來沒有變更（v<V_current>）。`. Stop here.

### Draft format and confirmation gate

Format the entry with a single version-and-date heading (`<YYYY-MM-DD>` is today's ISO 8601 date; anchor `A` is not shown), followed only by non-empty category headings in display order:

```markdown
## `v<V_current>` (<YYYY-MM-DD>)

### Added
- One change

### Changed
- One change

### Fixed
- One change

### Internal
- One change
```

Present the drafted entry in a single fenced Markdown code block, state whether `CHANGELOG.md` will be updated or created, and ask the user to confirm before writing.

**Stop here and wait for confirmation.** Revise and re-confirm if the user requests edits; if the user declines writing, stop without modifying `CHANGELOG.md`.

## Write to CHANGELOG.md

Run this phase only after explicit user confirmation. Target `<repo-root>/CHANGELOG.md` unless the user specifies another path.

When a new top-level heading is needed, derive `<Repo-name>` from `git remote get-url origin` (strip the URL/path prefix and trailing `.git`, preserving original casing); if no `origin` remote exists, fall back to `basename "$(git rev-parse --show-toplevel)"`.

1. **If `CHANGELOG.md` does not exist:** create it with `# <Repo-name> Changelog`, a blank line, and the confirmed entry (ending with a newline).
2. **If `CHANGELOG.md` exists:**
   - **Duplicate version check:** scan for an existing `## ` heading matching `v<V_current>` (such as ``## `v1.3.3` ``, `## [1.3.3]`, `## v1.3.3`, or `## 1.3.3`). If found, stop and ask the user whether to replace that version section (from its `## ` heading up to, not including, the next `## ` heading or EOF) or abort; act only on their choice.
   - **Insertion position:** find the first level-1 ATX heading (`^# `). Insert the confirmed entry strictly after that heading line, separated by one blank line before and one blank line after (before any following content).
   - **Missing `# ` heading:** prepend `# <Repo-name> Changelog`, a blank line, the confirmed entry, and a blank line before the existing content (if the file is empty or whitespace-only, write the same content as step 1).
3. **Verify and report:** confirm `CHANGELOG.md` contains the exact confirmed entry in the expected position, then reply concisely with the updated file path and version (`v<V_current>`).
