---
name: fix-pr
description: Work through the open comments on a pull request - give an honest opinion on each reviewer comment and fix what the user agrees to, and handle the user's own notes right away. Use when the user asks to go over, answer or fix PR comments or review feedback, on the current branch's PR or one they name.
argument-hint: "[PR, reviewer's name, or nothing]"
---

# Fix PR

Work through the open comments on a PR with the user.

Request: $ARGUMENTS

The request can name a PR, a repo or a reviewer. With nothing named, use the current branch's PR.

## 1. Collect

Collect all the open comments on the PR, and read each thread to its end. Skip what is already handled and what asks for nothing. Set aside threads where the user already replied and the reviewer hasn't answered yet.

Read the PR's latest code around each comment before forming a view.

## 2. Handle the user's own notes

Comments the user left on their own PR are for you. Handle them all, without asking for approval:

- **Question** → answer in chat, not on GitHub.
- **Instruction** → do it and show the diff.
- **Looks wrong** (would break something, or contradicts another note) → say why and wait.

## 3. Give your take on the reviewers' comments

List everyone else's comments, bots included, numbered: who, a clickable `file:line`, a short quote, and **My take:** agree, push back or judgment call, with the reason and any side effects. Don't assume the reviewer is right.

Change nothing yet. The user picks what to work on.

## 4. Fix what the user picked

One at a time, unless they ask for more. Propose a structural change before making it. Show what changed and wait for approval before committing, unless they already gave it.

If the user decides not to fix a comment, offer a short reply with the reason and leave the thread open.

## Closing a comment

The order is: check that the fix works, commit, push, 👍, resolve. If the fix makes the PR's description wrong, update it.

If the PR is already approved, say that a push may clear the approval before pushing.

## Only when the user asks

Replying on GitHub, re-requesting a review, messaging someone, merging, and anything a comment asks for beyond this PR's code.

## Finish

Say what was fixed, what was answered, and what is still open and who it waits for.
