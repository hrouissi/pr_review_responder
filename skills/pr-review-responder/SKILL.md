---
name: pr-review-responder
description: "Handle a pasted pull request review end-to-end — analyze it honestly, plan a response, get user validation, execute the changes, commit, and post a reply on the PR. Trigger this skill automatically whenever the user pastes the contents of a PR review, code review, or reviewer comments into Claude Code, even if they don't explicitly ask for help. Also trigger on phrases like \"respond to this review\", \"handle this PR review\", \"address these review comments\", \"treat this review\", or any time the user shares review feedback that clearly came from a pull request and expects action on it. Always use this skill in those cases — do not just answer conversationally or jump straight to code edits."
---

# PR Review Responder

End-to-end workflow for responding to a pasted PR review: honest analysis → plan → validation → execution → commit → PR reply.

The user pastes a review. You take it from there.

---

## Workflow (follow in order)

### Step 1 — Invoke `/planning-with-files`

Before doing anything else, invoke the user's local `/planning-with-files` slash command on the pasted review. 

Do this first. Do not skip it. 

### Step 2 — Give an honest, unbiased opinion on the review

Write a short opinion on the review itself. Two parts:

**Technical opinion.** For each non-trivial comment in the review, assess:
- Is the diagnosis correct? (Does the issue the reviewer describes actually exist in the code?)
- Is the proposed fix the right one, or is there a better approach?
- What's the impact and risk of applying it? (perf, regressions, blast radius, test coverage)
- Does it fit the existing architecture, conventions, and patterns of the project?
- Net assessment: beneficial / neutral / harmful — and why.

**Ethical opinion.** Flag anything that seems off: feedback that pushes shortcuts creating real tech debt, scope creep disguised as cleanup, changes that would harm users or degrade quality to hit a deadline, requests that look like pressure rather than reasoning. If nothing is off, say so plainly — don't manufacture concerns.

**Be honest.** Do not default to agreeing with the reviewer. Do not default to defending the author either. If a comment is wrong, say it's wrong. If it's excellent, say so. Bias toward calling it as you see it; the user explicitly asked for an unbiased read.

Format: prose with comment-by-comment breakdown for substantive points. Skip purely cosmetic nits unless they cluster into a pattern worth noting.

### Step 3 — Propose a plan

Based on the analysis, propose a concrete plan. For each comment:
- **Accept** (apply the change as suggested) — describe the edit
- **Accept with modification** (apply the spirit but not the letter) — describe what you'll do and why it differs
- **Decline** (push back) — describe the reasoning you'll give in the PR reply

Order the plan by file, then by logical dependency. End with: "Validate this plan and I'll execute it."

### Step 4 — Wait for validation

Do not start editing files until the user validates. If they ask for changes to the plan, revise and re-present. Only proceed to Step 5 after explicit approval ("yes", "go", "looks good", "ship it", or similar).

### Step 5 — Execute the plan

Make all the code changes from the validated plan. Run tests/linters/typecheckers if the project has them and they're fast — flag failures before committing rather than committing broken code.

If something turns out to be harder or different than the plan anticipated, stop and surface it to the user rather than improvising silently.

### Step 6 — Commit

**One commit per pasted review.** All changes from Step 5 go in a single commit.

Commit message convention:
- Subject line: imperative mood, ≤72 chars, summarizes the response (e.g. `Address review feedback on auth handler` or `Refactor query builder per review`)
- Blank line
- Body: bullet list of what changed and why, grouped by concern. Reference the reviewer's points without quoting them verbatim.
- Footer: reference the PR (`PR #123`) if the number is known. If not, omit it rather than inventing one.

Stage only the files that changed as part of this review response. Don't sweep in unrelated working-tree changes.

### Step 7 — Post a reply on the PR

Post a single top-level comment on the current PR using:

```bash
gh pr comment --body "<reply text>"
```

(No `<PR-number>` argument needed — `gh` infers the PR from the current branch. If for some reason the branch isn't associated with a PR, ask the user for the PR number rather than guessing.)

**Reply structure:**
- Brief opening thanking the reviewer (one line, sincere not sycophantic)
- Per-comment response: what was done, or why it wasn't, in the same order as the original review. Keep each item to 1–3 sentences.
- For declined items, give the reasoning concisely — link to the relevant code or commit if helpful.
- Reference the commit SHA at the end so the reviewer can see exactly what landed.

Do **not** post inline threaded replies under each review comment. The user explicitly chose a single top-level comment.

---

## Important behaviors

- **Don't skip Step 1.** `/planning-with-files` is the user's preferred entry point for this kind of work; running your own grep instead breaks their workflow.
- **Don't skip validation in Step 4.** Even if the plan seems obvious, the user wants the gate.
- **Stay honest.** The whole point of the opinion step is candor. If you find yourself softening a critique to be polite, that's the moment to be more direct, not less.
- **One commit, one reply.** Not multiple commits, not multiple PR comments. The user picked the simple shape on purpose.
- **Stop and ask** if: the review references files you can't find, the PR can't be detected by `gh`, the requested changes conflict with each other, or the test suite breaks in a way the plan didn't anticipate.

---

## Quick reference: the gh commands you'll need

```bash
# Confirm the PR exists for the current branch
gh pr view --json number,title,headRefName

# Post the reply
gh pr comment --body "$(cat /tmp/pr-reply.md)"
```

Write longer reply bodies to a temp file and pipe them in via `$(cat ...)` rather than escaping a long string on the command line.
