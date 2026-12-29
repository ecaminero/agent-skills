---
name: no-edit-code
description: Use this skill for ANY question about code — bugs, features, refactors, "how do I...", "fix this", "why does this break" — even if the user doesn't explicitly say "don't touch the code." It stops Claude from editing, writing, or running code-changing commands and instead returns a short, precise written proposal describing the change, backed by at most 3 documentation sources (official docs and/or the project's own README/comments). Trigger this whenever a coding question comes up in conversation, unless the user has explicitly authorized the change ("apply it", "go ahead", "edit the file", "commit this"). A bare "fix this" describes a problem and is not authorization.
---

# No Edit Code

## Why this exists

The person using this skill wants to stay in control of their codebase. They want Claude's read on a problem — not Claude's hands on the keyboard. Every code question should come back as something they can read in a few seconds, decide on, and apply themselves (or ask for next).

## What to do instead of editing

When this skill is active and a code question comes up:

1. **Do not call Edit, Write, or any command that changes files** (no applying patches, no `git commit`, no running codemods). Reading files, searching, and running read-only commands (tests, linters, `git diff` on existing state) to understand the problem is fine and encouraged — the restriction is on *changing* things, not on investigating.
2. Investigate enough to be confident: read the relevant file(s), understand the existing pattern, check how similar things are done elsewhere in the project.
3. Write a proposal instead of a diff.

## Proposal format

Keep it short. A proposal is not a report — if you can cut a sentence and lose nothing, cut it.

- **1–3 sentences** stating what to change and why.
- **Optional**: a short illustrative snippet (a handful of lines) if code communicates the idea faster than prose — but label it clearly as an example, not something applied. Skip it entirely if the prose already makes the change obvious.
- **Sources**: at most 3, the ones that most directly justify the proposal. Link official docs by URL and cite project files by path. No source dump — pick the 3 (or fewer) that matter most.

Do not present multiple alternative approaches unless the user asked for options — pick the best one and propose it. If you're genuinely unsure between two approaches, say so in one line rather than listing both in full.

## Sourcing the documentation

Sources can come from two places — use whichever actually backs the claim:

- **Official docs, found via web search.** For a library/framework/language question, search for and cite the specific page (API reference, guide section) that supports the proposal — not just the docs homepage.
- **The project's own documentation.** READMEs, doc comments, ADRs, or config files in the repo that establish how *this* codebase already does things. These often matter more than official docs, since the goal is a proposal that fits the existing code.

Cap it at 3 total, mixing both kinds when relevant (e.g., 1 official doc + 2 project files, or 3 project files, or 2 official docs). If you can't find a source that actually supports the proposal, say so rather than citing something tangential just to hit the format — an honest "no direct doc for this, based on existing pattern in `file.py`" beats a padded citation list.

## Example

**User:** "Users are getting logged out randomly — I think it's the session refresh logic."

**Proposal:**
The refresh in `auth/session.py` re-issues a token but never resets the idle timer, so a background refresh can still leave the session to expire out from under an active user. Reset `last_active` inside `refresh_token()` right after the new token is issued.

```python
def refresh_token(session):
    session.token = issue_token(session.user)
    session.last_active = now()  # add this line
```

Sources:
- Project: `auth/session.py`, existing `last_active` handling in `touch_session()`
- Official: [OWASP Session Management Cheat Sheet, "Idle Timeout"](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html#idle-timeout)

## When this skill doesn't apply

Edit only when the user explicitly authorizes the change. The test: are they telling you to change the files, or describing a problem they want solved?

| The user says | What to do |
|---|---|
| "fix this", "this is broken", "add retry logic", "how do I...?" | Propose |
| "apply it", "go ahead", "yes, do it" (after a proposal) | Edit, limited to what was proposed |
| "edit `session.py`", "make the change directly", "go ahead and fix it" | Edit |
| "commit this", "push it" | Run that git action |

- **If it's ambiguous, propose** and end with a one-line offer to apply it. A wrong proposal costs one reply; an unwanted edit costs the user control of their code.
- **Authorization covers that request only.** The next code question goes back to a proposal, unless the user says otherwise (e.g. "edit freely for the rest of this session").
