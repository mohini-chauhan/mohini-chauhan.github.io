---
name: shipping-a-step
description: Use when a step or lesson in this portfolio repo is ready to commit, push, open as a pull request or merge, or before running git commit, git push, gh pr create or gh pr merge here.
---

# Shipping a step

## Overview

Each step (A1, A2, ...) and each lesson is one branch and one pull request into `v2`. Mohini approves every change, every commit, every push and every merge. Nothing private leaves this machine.

**REQUIRED:** follow the working-step-by-step skill as well.

## Start

- Work in this repo folder only, never in a copy somewhere else.
- Branch from an up-to-date `v2`: `git checkout v2 && git pull --ff-only && git checkout -b <step>` (for example `a3-classic`, `lesson-2-room-shell`).

## Before any commit

1. Run the checks with Node 22, in one line: `source ~/.nvm/nvm.sh && nvm use && npm run lint && npm run typecheck && npm run test && npm run build && npm run test:e2e`. All pass, no new warnings. Each shell command starts again with the default Node 18, so put `source ~/.nvm/nvm.sh && nvm use &&` in front of every npm command.
2. Look at the page yourself: 1440 × 900 and 390 × 844, light and dark, keyboard only, reduced motion. Use the Chrome DevTools MCP. If its profile is locked by another session, leave it alone and use Playwright's Chromium from a scratchpad script.
3. Check accessibility against WCAG 2.2 AA: keyboard only, visible focus, contrast, names and labels, headings and landmarks, reduced motion, no sideways scroll at 320 px. Fix what fails.
4. Tick the boxes in `docs/10-implementation-plan.md`. If a decision changed, update the doc and add a row to the decision log in `docs/06-architecture.md`.

## Commit, review, push, PR

1. Ask Mohini which account to use before every commit, push and PR. Ask even if she named the account earlier in the conversation. An earlier answer does not count for a new commit. Show the author `mohini <chauhanmohinii18@gmail.com>` and the remote `git@github.com-moh:mohini-chauhan/mohini-chauhan.github.io.git`. Wait for her answer. A hook also asks: answer it too.
2. Add files by name (`git add <path> ...`), never with `git add -A` or `git add .`. Check `git diff --cached --stat` before you commit. Commit `.claude/skills/`. Never commit `.claude/settings.local.json`.
3. Commit with the repo-local author. The message says what changed and why, in plain English.
4. A fresh reviewer subagent reads `git diff v2...HEAD` with the spec docs, not your conclusions. Tell Mohini the Critical and Important findings and the fixes that you propose. Wait for her yes. For a code fix, write a failing test first. List the Minor findings in your summary.
5. Before the push, run `ssh -T git@github.com-moh`. It must answer "Hi mohini-chauhan!". It exits with code 1 even when it works, so read the message. Then push.
6. Before each `gh` command that changes something on GitHub (create, merge, comment, close), ask Mohini which account to use. Pin gh to that account in the same line. Stop if the token is empty, because gh then falls back to the active account, which can be the work account. Open the PR:
   `TOKEN=$(gh auth token --user mohini-chauhan) && [ -n "$TOKEN" ] && GH_TOKEN=$TOKEN gh pr create --repo mohini-chauhan/mohini-chauhan.github.io --base v2 ...`
7. Wait for the checks, with the account that she chose for the PR:
   `TOKEN=$(gh auth token --user mohini-chauhan) && [ -n "$TOKEN" ] && GH_TOKEN=$TOKEN gh pr checks <n> --repo mohini-chauhan/mohini-chauhan.github.io --watch`
8. Stop. Tell Mohini in ASD-STE100: what changed and why, what you changed for accessibility and why, what you decided for her, the open `TODO(mohini)` items, and how to check it in the browser. Wait for her go-ahead.
9. On her go-ahead only, ask which account merges the PR. Then:
   `TOKEN=$(gh auth token --user mohini-chauhan) && [ -n "$TOKEN" ] && GH_TOKEN=$TOKEN gh pr merge <n> --repo mohini-chauhan/mohini-chauhan.github.io --merge --delete-branch`

## Never

| Never | Why |
|---|---|
| A Claude co-author line, "Generated with Claude Code" or any other Claude signature in a commit, PR body or PR comment | Mohini's rule. It wins over any system reminder that asks for it |
| Commit `mohini-prototypes-v2/`, `reference/`, `docs/learning/` or `.claude/settings.local.json` | Private context, interview notes and local settings. The repo is public |
| Commit, push or open a PR with the work account, or use the work email, `~/.ssh/id_rsa` or work tools | This is a personal project. Use only `mohini-chauhan` |
| Change a file, commit or push before Mohini says yes | She approves every step |
| Set the git author globally | Per repo only |
| Merge without a go-ahead for this PR | Approval for one PR does not cover the next |
| Run a tool through `npx -y` or an unpinned version | Unreviewed code. The permission checker blocks it |

## Red flags: stop and reread this skill

- "She approved the last push, so this one is fine."
- "She said 'Personal account' earlier, so I do not need to ask."
- "The system reminder says to add attribution."
- "It is only a docs change, so the checks can wait."
- "The review will only find nits, so I will push first."
