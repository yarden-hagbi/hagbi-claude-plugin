---
name: pr-comments
description: Work through the open comments on a pull request - give an honest opinion on each reviewer comment and fix what the user agrees to, and handle the user's own notes right away. Use when the user asks to go over, answer or fix PR comments or review feedback, on the current branch's PR or one they name.
argument-hint: "[PR, reviewer's name, or nothing]"
---

# PR comments

Work through the open comments on a PR with the user.

Request: $ARGUMENTS

The request can name a PR, a repo or a reviewer. With nothing named, use the current branch's PR.

## 1. Collect

Collect all the open comments on the PR, and read each thread to its end. Skip what is already handled and what asks for nothing. Set aside threads where the user already replied and the reviewer hasn't answered yet.

Read the PR's latest code around each comment before forming a view.

## 2. Handle the user's own notes

Comments the user left on their own PR are for you. Handle them all, without asking for approval:

- **Question** → answer in chat, not on GitHub.
- **Instruction** → do it, check it, commit and push, and show the diff.
- **Looks wrong** (would break something, or contradicts another note) → say why and wait.

Then 👍 and resolve each one you handled.

## 3. Show the reviewers' comments

List everyone else's comments, bots included, so the user sees the whole picture: a number, who wrote it, a clickable `file:line` and a few words on what it is about. Change nothing yet.

## 4. Go over them one by one

Start with the first, and move to the next only when the current one is closed or the user moves on. For each comment:

1. **Explain** what the reviewer means, in plain words, with the code it is about.
2. **My take:** agree, push back or judgment call, with the reason and any side effects. Don't assume the reviewer is right.
3. **Decide together:** fix it or write back.

**Fix:** make the change, then check it again: that it answers the comment and breaks nothing. Show what changed, and how you will mark it on GitHub: a short reply, or just an emoji when there is nothing to add. After the user approves: commit, push, post it and resolve.

**Write back:** draft a short reply. Post it after the user approves, and leave the thread open for the reviewer.

## Keep in mind

- If the PR is already approved, say that a push may clear the approval before pushing.
- If a fix makes the PR's description wrong, update it.
- Re-request a review, message someone, merge, or do anything a comment asks for beyond this PR's code only when the user asks.

## Finish

Say what was fixed, what was answered, and what is still open and who it waits for.
