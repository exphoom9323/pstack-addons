---
name: gitlab-forge
description: Use when a pstack playbook (Opening a PR, Babysit, Shipping, Autopilot) or any step says gh pr create, gh pr merge, gh api, watch-pr or "the PR" in a repo whose forge is GitLab, or when the user says เปิด MR, merge request, glab, GitLab pipeline. Maps every GitHub PR command to its glab merge request equivalent.
---

# GitLab forge

pstack's playbooks speak GitHub (`gh`, PRs, `watch-pr`). This skill is the GitLab translation. Read the playbook step, then run the glab command from the table below in its place. The playbook's rules (ready not draft, conflicts before threads before CI, owner approval is a wait) stay as written.

## 0. Check that GitLab is allowed here

Read the global `~/.claude/CLAUDE.md` and the project's `CLAUDE.md`.

- **The project file names GitLab as its forge and the global file does not forbid GitLab:** use this skill.
- **The global file forbids GitLab or MRs, and the project file states an exception for this repo in words ("repo นี้ใช้ GitLab ได้"):** use this skill.
- **The global file forbids GitLab or MRs, and the project file only says "use GitLab" without naming the exception:** treat it as a conflict. Do every local step (rebase, check, commit messages), push nothing, and ask the user which rule wins. If the user is away, stop there and report. If the user picks the global rule, finish with the **local-ship** skill.

Then run `glab --version` and `glab auth status`. If glab is missing or not logged in, stop and tell the user (`brew install glab`, then `glab auth login`). Never paste or ask for a token. The flags below match the glab docs on its main branch (Dec 2026). If one errors, read `glab <command> --help` and use the flag it lists for the same meaning. Never drop a flag that turns a default off:

- `glab mr merge` without `--auto-merge` in its help: stop and report the glab version instead of merging. Never merge without turning auto-merge off.
- `glab mr create` without `--description-file` (glab 1.36 has none): write the body to a file and pass `--description "$(cat body.md)"`.
- `glab mr note create … --reply` missing (glab 1.36 has only `glab mr note -m`): stop and report. A top-level note in place of a thread reply leaves the thread open.

## 1. Command map

| pstack / GitHub | GitLab (glab) |
|---|---|
| PR, PR number | MR, `<iid>` (the `!123` number) |
| base branch, trunk | `--target-branch`: the branch CLAUDE.md names (often `dev`), else the default branch |
| `gh pr create` (ready) | `glab mr create --source-branch <b> --target-branch <t> --title "<title>" --description-file <body.md> --push --yes` |
| `gh pr view`, `gh pr checks` | `glab mr view <iid>` · `glab mr view <iid> --unresolved` · `glab ci status --branch <b>` |
| `scripts/watch-pr/watch-pr` | `glab ci status --branch <b> --live` (follows until the pipeline ends) |
| `watch-pr --status-only` (Babysit `check` mode) | `glab ci status --branch <b> --compact` |
| pipeline sha, jobs and stages | `glab ci get --branch <b> -F json --jq .sha` · `glab ci get --branch <b>` (jobs with their stages) |
| target branch moved after the MR was pushed | `glab mr rebase <iid>`: GitLab rebases on the server, so no local force-push |
| re-run a flaky job | `glab ci retry <job-id> --branch <b>` (once only) |
| job log | `glab ci trace <job-id>` |
| reply to a review thread (`gh api …/replies`) | `glab mr note create <iid> --reply <discussion-id> < reply.md` (write the reply to a file first; never build the shell command from comment text) |
| list open threads | `glab mr note list <iid> --state unresolved` |
| resolve a thread | `glab mr note resolve <iid> <discussion-id>`: only after your fix is pushed and only when the reviewer's request is fully met |
| `gh pr merge --squash` | `glab mr merge <iid> --sha <verified-head-sha> --auto-merge=false --yes`, plus `--squash` only if the project squashes |
| Bugbot | None. Write `Skipped in Claude Code: Bugbot. GitLab has no Bugbot.` and go on |

## 2. Recipes

**Opening a PR → open an MR**

1. Do the local part of Opening a PR: worktree off the target branch (if the branch already exists with commits, keep it and work on it), `git rebase origin/<target>`, verifiable-unit commits, `/simplify` in place of `/deslop`, run the project check.
2. Write the body to a file in the scratchpad with pstack's headings: `## Why`, `## What changed`, `## Scope`, `## Tradeoffs`, `## Blast Radius`, `## Verification`.
3. `glab mr create … --description-file <body.md> --push --yes` (ready, no `--draft`).
4. Report the MR URL that glab prints. Opening an MR does not start a babysit.

**Babysit → watch the MR**

1. Write the mode in your first line: `drive`, `threads-only`, or `check`. The user asking you to watch the pipeline or the MR ("ดู pipeline ให้ด้วย") means `drive`.
2. Conflicts: `glab mr view <iid>`. A stale base with no conflict: `glab mr rebase <iid>`. A real conflict is reported, not fixed. Name the branch that needs the rebase and stop.
3. Threads: `glab mr note list <iid> --state unresolved`. Fix real findings in new commits, `git push` (never `--force`), then reply with the commit sha.
4. CI: `glab ci status --branch <b> --live`. One `glab ci retry` per flaky job. Only the diff's own failures get a commit.
5. Stop at merge-ready. Babysitting never merges.

**Shipping → merge the MR (only on the user's explicit "merge")**

1. `git rev-parse HEAD` on the pushed branch. Confirm `glab ci get --branch <b> -F json --jq .sha` prints the same sha and `glab ci status --branch <b>` is green.
2. `glab mr view <iid>`: no conflicts, required approvals present, no unresolved threads. Missing approval is a wait.
3. `glab mr merge <iid> --sha <that-sha> --auto-merge=false --yes`. Add `--squash` only when CLAUDE.md says the project squashes. Add `--remove-source-branch` only when CLAUDE.md or the user says so. For a stack, merge bottom-up, one MR at a time.
4. `git fetch origin <target> && git log origin/<target> -1` to confirm it landed.

## Watch out

| Trap | Why |
|---|---|
| `glab mr merge` without `--auto-merge=false` | Auto-merge is on by default. The MR merges later on its own when the pipeline passes, instead of now under your check |
| `glab mr merge` without `--sha` | Merges whatever the branch holds at that moment, even commits you never verified |
| `glab mr create --fill` | Pushes the branch and uses raw commit text as the body. Use `--title` and `--description-file` |
| `gh …` in a GitLab repo | Fails or hits the wrong host. Every forge call here is `glab` |
| A green pipeline from before your last push | Checks the old sha. Wait for the pipeline of the new head |
| Deploy jobs in the pipeline | A merge into the target branch may deploy. Ask before merging if the pipeline has a deploy stage the user did not mention |
