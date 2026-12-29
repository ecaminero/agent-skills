---
name: commit-convention
description: Write or fix git commit messages using Edwin's commit convention (capitalized imperative summary, no type prefix, 50/72 wrapping, atomic commits) plus Conventional Commits' BREAKING CHANGE footer. Use whenever the user asks for a commit message, is about to commit or amend, reviews staged changes or a diff for a commit, asks to validate or rewrite a commit message, or mentions commit format, changelogs or semantic versioning.
---

# Commit convention

Human-readable history first. Full reference with examples: `references/commit-naming-convention.md` (read it when writing or reviewing a message).

## Format

```
Summary line

Optional body explaining why.

Optional footers
```

## Rules

1. **No `type:` prefix** (no `feat:`, `fix:`, scope). Plain text summary.
2. Imperative present tense, **capitalized** first letter: "Add", not "Added". It must complete "This commit will...".
3. No trailing period on the first line; ideally ≤50 chars.
4. Blank line after the summary; body wrapped at 72 chars, explaining *why* (bullets OK).
5. Footers: `Fixes #123`, `Closes #456`, `Co-authored-by: Name <email>`.
6. **Breaking changes** (optional, from Conventional Commits): only when the change breaks backward compatibility, add a footer `BREAKING CHANGE: <description>` (uppercase). Omit it otherwise. Don't use the `!` marker, since it requires a type prefix.
7. Atomic commits: one logical change each. If the diff mixes concerns, suggest splitting.
8. Don't use commits as a save button: prefer fixup + `git rebase -i` over piling up "address review" commits.

## Workflow

1. Read `git diff --staged` or the user's description.
2. Output the message in a code block. Skip body/footers unless they add real information.
3. When validating a message, name the broken rule and give the corrected version.
4. Only run `git commit` if the user explicitly asks.

## Example

```
Resolve login timeout issue

The authentication service timed out after 30 seconds when
connecting to the OAuth provider. Increase the timeout to 60
seconds and add retry logic.

Fixes #123
```

Only when it breaks compatibility, add:

```
BREAKING CHANGE: login() now throws AuthTimeoutError instead of
returning null.
```
