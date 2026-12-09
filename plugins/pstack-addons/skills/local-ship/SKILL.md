---
name: local-ship
description: Use when a pstack playbook (Feature, Bug fix, Refactoring, Prototype hand-off, Autonomous run) reaches its "Opening a PR", "Babysit" or "Shipping" step in a repo whose rules say no pull requests or merge requests, or when the user says ship locally, merge locally, ส่งงาน, จบงาน, merge เข้า main, ไม่เปิด PR. Replaces gh pr create / glab mr create with a local merge into main.
---

# Local ship

pstack ends every playbook with **Opening a PR**. In a repo with no PRs, this skill is that step. The commit history on `main` is the review record, so each commit carries what a PR body would have carried.

Write `Opening a PR → local-ship (no PR in this repo)` as one line in your reply, then follow the steps.

## Steps

### Part 1: prepare (always, no approval needed)

1. **Find the check command.** Use the one CLAUDE.md names. Otherwise look for `make check`, `composer check`, `npm run check`, or the test commands in the README. Write down the command you will use.
2. **Clean up the diff.** Run `/simplify` over the branch diff if the session has it. It stands in for `/deslop`, which needs Cursor's `cursor-team-kit`.
3. **Bring the branch up to date with main.** If `main` has commits the branch lacks, run `git rebase main` on the branch. Never rebase `main`.
4. **Shape the commits into verifiable units.** Each commit is one change that passes the check by itself, in landing order. For a bug fix, the commit that adds the failing test comes before the commit with the fix. To reshape messy commits, `git reset --soft main`, then stage and commit each unit with `git add -p` or by file. Keep one commit when the change is one unit.
5. **Write each commit message as a PR body.**

   ```
   type(scope): subject naming the real symbol

   Why: <the goal, one or two lines>
   What changed: <the change, in plain words>
   Blast radius: <what else this touches, or "none found">
   Verified: <check command> → <result>; <verify-<app> or manual run, if any>

   Co-Authored-By: <attribution line the session gives, if any>
   ```

6. **Run the check on the branch tip.** Also run the project's `verify-<app>` skill for the feature you touched, if the repo has one. A failing or inconclusive check stops here: report it and do not continue.

### Part 2: the merge gate

7. **Decide whether you hold approval to merge.** You hold it only when the user's own message says to merge or push (for example "merge เข้า main ได้", "push ได้เลย", "ship it to main"). "จบงาน", "finish the playbook", "ไม่ต้องรอผม", or silence is not approval.
   - **No approval:** stop and send the Report below with status `ready to merge`. Leave `main` and the remote untouched.
   - **Approval to merge only:** do steps 8 and 10. Skip step 9.
   - **Approval to merge and push:** do steps 8, 9 and 10.

### Part 3: land (only with approval)

8. **Merge fast-forward only.** `git switch main && git merge --ff-only <branch>`. If it refuses, go back to step 3. Then run the check again on `main`.
9. **Push main.** `git push origin main`. Never `--force`. Never push the feature branch. Never run `gh pr create`, `glab mr create` or any other PR or MR command.
10. **Clean up.** `git branch -d <branch>` (lowercase `-d`, which refuses unmerged work). If the work was in a worktree, `git worktree remove <path>`. Delete a remote copy of the branch only if the user asks.

## Report

Send this shape, in the user's language:

```
Status: ready to merge | merged locally | merged and pushed | stopped: <reason>
Branch: <name> → main (<n> commits, fast-forward)
Commits:
  <sha> <subject>
  ...
Check: <command> → <result> (branch) / <result> (main, after merge)
Not done: <push / branch delete / anything skipped, and why>
Next: <the one thing the user must say to continue, e.g. "พิมพ์ 'merge เข้า main ได้' เพื่อ merge">
```

## Quick reference

| pstack step | In this repo |
|---|---|
| Opening a PR: `gh pr create` | Part 1 and the merge gate |
| PR title and body | Commit subject and the Why / What changed / Blast radius / Verified body |
| `/deslop` | `/simplify` |
| Babysit (CI, threads) | Run the check locally. There are no review threads |
| Shipping: `gh pr merge --squash` | Steps 8 to 10: fast-forward merge, keeping the verifiable units |
| Stacked PRs | Commits in landing order on one branch, or branches merged one at a time from the bottom |

## Common mistakes

| Mistake | Do instead |
|---|---|
| `git merge --squash` into main | Fast-forward merge. A squash merges away the failing-test-then-fix order and leaves the branch looking unmerged |
| Making a `backup/...` branch before reshaping | Not needed. `git reflog` holds the old commits |
| Pushing because the user said "จบงาน" or went away | Stop at the merge gate with status `ready to merge` |
| Running the check only on the branch | Run it again on `main` after the merge |
