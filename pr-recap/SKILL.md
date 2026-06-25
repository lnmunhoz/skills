---
name: pr-recap
description: >-
  Turn a branch/PR diff into a GitHub-native Markdown PR description: narrative,
  mermaid flow, schema/API tables, a linked file map, and key changes shown as
  GitHub permalink code embeds + ```diff blocks. Sets the PR body with `gh`. Use
  when the user wants to recap a branch/PR for review directly in GitHub.
  Triggers: "recap this PR", "PR description from this branch", "/pr-recap".
metadata:
  visibility: exported
---

# PR Recap

Build a **Markdown PR description** that maps a diff to structured, scannable
sections so a reviewer sees the *shape* of the change before reading raw lines.
Everything renders natively on GitHub. The deliverable is the PR body — plain
Markdown, set with `gh`. No external tooling, no hosted plan, no localhost
server.

## When to use

Use it when a PR/branch is large, multi-file, or touches schema, API contracts,
or architecture, and a reviewer benefits from a map before the diff. Skip it for
small, single-file, or obvious changes — those review faster as plain diff, and a
recap is overhead.

## Scope: the whole work unit

Recap the entire branch, not just the latest commit. The net diff
`git diff <base>...HEAD` (base usually `main`) is the source of truth — it spans
every commit and shows the *landed* design, so reworked/abandoned intermediate
approaches never leak in. Include later fixes, tests, and any review findings
worth flagging. Confirm the floor with `git merge-base main HEAD`. If scope is
ambiguous (unrelated dirty work on the branch), state the assumption or ask.

## Core rules

- **Markdown only.** The output is the PR description. No MDX, no plan database.
- **Pin every link to the head commit SHA**, never a branch ref — permalinks
  auto-embed and never drift. `git rev-parse HEAD`.
- **Don't push the branch.** Setting a PR description is outward-facing: do it
  only when the user asks, with `gh pr edit <N> --body-file <file>`. Never open a
  PR or push without an explicit go-ahead.
- **No visible line-number references** in prose or link text (no `L77-L95`, no
  "(L121)"). The embedded code already shows the lines. Keep `#Lx-Ly` *inside* the
  URL so clicks still jump — never as label text.
- **Concise, reviewer-first prose.** One line per key symbol: what it does and why
  it matters for review, not a restatement of the code.
- **Redact secrets** — tokens, keys, webhook URLs, `.env` values → placeholders
  (`sk-•••`, `<redacted>`). Never transcribe a real secret into any block.
- **Lean, not thin, and never boilerplate.** Drop intro/disclaimer/provenance
  prose ("this is an aid", file counts, "still review the diff"). Add prose only
  when it tells the reviewer something the structure doesn't: the objective, a
  real compatibility risk, a decision visible in the diff, a grounded review note.

## Gather

```sh
git rev-parse HEAD                       # SHA to pin links to
git merge-base main HEAD                 # confirm the branch floor
gh pr view --json number,url             # PR number (may not exist yet)
git remote -v                            # owner/repo for URLs
git diff --stat main...HEAD              # footprint
git diff main...HEAD -- <file>           # real hunks (grounding)
```

GitHub's per-file diff anchor is `diff-` + **sha256 of the file path** (hex):

```sh
printf '%s' "<path>" | shasum -a 256 | cut -d' ' -f1   # -> diff-<hash>
```

For key symbols, get exact line ranges from the on-disk file (working tree ==
HEAD when clean): `grep -n` the start, `awk`/read the closing brace for the end.

## GitHub rendering toolkit

Map each kind of change to the GitHub-native primitive that renders it. Build
every structured element **mechanically from the real diff** — real paths,
fields, method/path, before/after text. Prose is the only thing written freely.

- **New code (a brand-new file or a substantial added function)** → a **bare SHA
  permalink, alone on its own line**, with a line range:
  `https://github.com/<owner>/<repo>/blob/<SHA>/<path>#L77-L95`
  GitHub auto-expands it into a syntax-highlighted, line-numbered code card —
  **only** when (a) it's a SHA permalink, (b) has `#Lx-Ly`, (c) sits alone as a
  bare URL (not `[text](url)`, no `<>`), (d) renders in a PR/issue/comment.
  Precede each with a one-line plain-text description on a separate line.
- **Before/after change or removal** → a fenced ` ```diff ` block with the real
  `+`/`-` hunk. A permalink shows only the *current* file, so deletions need the
  diff block to show what was removed. Give it a one-line lead-in saying what the
  hunk changes and why.
- **Per-file "view diff" link** → `…/pull/<N>/files#diff-<sha256(path)>` (or
  `…/compare/<base>...<head>#diff-<hash>` before the PR exists — the `#diff-` hash
  is identical, so swap `compare/<base>...<head>` → `pull/<N>/files` later).
- **Schema / migration** → a Markdown **table** (field, type, note, change flag:
  added/modified/removed/renamed). For a changed type, note the old value.
- **API / route** → a short spec per endpoint: method, path, auth, body,
  responses, plus links to the route + service. Keep each example a single valid
  JSON value. Mark removed routes as deprecated and explain in prose.
- **Architecture / data-flow** → a ` ```mermaid ` `sequenceDiagram` or
  `flowchart`. Use a 2-D layout; don't reduce a structural change to a chain.
- **File map** → a Markdown table `File | Change | Note | Links`, one row per
  changed file, each with a 📄 (file at SHA) and 🔀 (diff anchor) link and a short
  note. This carries the footprint at a glance.

## UI changes need wireframes

When the diff changes rendered UI, layout, controls, menus, dialogs, navigation,
or visual state, show it — prose and code are not a substitute. Do a coverage
pass from the diff first: the **entry surface** (header, row, toolbar, trigger),
the **interaction surface** that opens (popover, dialog, tab, sheet), and the
**resulting state** (destination page, empty/error/loading/permission state).
Show role/access variants when permissions change.

In a Markdown PR, render wireframes as **ASCII sketches** (fenced code blocks):

- Show the entry point, the changed surface, and the resulting state — not just
  the first affordance — so the reviewer can trace the user path.
- Use **before/after** side-by-side when a direct comparison clarifies (a removed
  or added control, changed state, density); after-only when the change is purely
  additive.
- Ground every label, count, and button text in the real component/diff. If a
  detail is inferred rather than read from the code, say so in a caption.
- Keep it to the smallest surface that makes the change clear — a popover, not a
  whole page, unless placement in the page is itself the change.

(If an ASCII sketch can't carry the change, attach a real screenshot via
`![alt](url)` instead — but never invent pixels.)

## Shape (top to bottom)

1. **Title + one-paragraph brief**, with a "View all changes" link to the PR files
   tab (or compare view before the PR exists).
2. **What changed** — narrative: the objective the diff served, key decisions, and
   a `> ⚠️ Compatibility` blockquote for any breaking change.
3. **UI surfaces** — ASCII wireframes when the diff changed rendered UI.
4. **Flow** — mermaid diagram of the new control/data flow.
5. **Data model / API** — tables for schema and contracts.
6. **Files touched** — the linked file map. Legend kept to exactly
   `📄 = view file · 🔀 = view diff` — nothing about anchor mechanics.
7. **Key changes — review in this order** — 3-8 entries. Each: a `###` heading with
   a `· [full diff 🔀](…)` link, a concise description line, then the permalink
   embed (new code) or a ` ```diff ` block (before/after). Order by what the
   reviewer should read first. Keep each excerpt focused (< ~150 lines).
8. **Review notes** — grounded risks/decisions worth flagging, linking the
   relevant lines via URL fragment (not visible LOC text).

Budgets: 3-8 key-change entries (fewer under-serves a big change; more stops being
a summary). Title ≤ ~70 chars; brief 1-3 sentences.

## Grounding

Tables, file map, API specs, and ` ```diff ` blocks must come straight from the
diff — never inferred, rounded, or invented. A confidently wrong recap is
dangerous in review: a reviewer who trusts the summary may skip the very line it
got wrong. When the diff doesn't contain a fact, leave it out; mark anything
inferred (not extracted) as inferred in prose.

## Publish

1. Write the body to a Markdown file (repo root or a scratch dir — untracked
   unless the user wants it checked in).
2. If a PR exists: swap `compare/<base>...<head>` → `pull/<N>/files` throughout
   (one `sed`), strip any pre-PR scaffolding notes, then
   `gh pr edit <N> --body-file <file>`. Verify with `gh pr view <N> --json url,body`.
3. If no PR exists: hand over the file and offer to open one (`gh pr create`) —
   do not push the branch or open the PR without an explicit go-ahead.
4. Remind the user the permalink embeds only render on github.com — a local `.md`
   preview shows plain links — so they should confirm in the PR, and tell them
   which embed to re-check if a line didn't stay a bare URL.

## Security

A PR recap can expose unreleased schema, internal endpoints, and architecture —
treat it like the source it summarizes. For a private repo the PR is already
access-gated; don't paste the recap anywhere public. Never transcribe secrets
(see redaction rule above).
