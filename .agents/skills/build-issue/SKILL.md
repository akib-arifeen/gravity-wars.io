---
name: build-issue
description: Builder workflow for one GitHub issue - read the issue and spec, build on a branch, verify by running it, open a PR and report on the issue. Use when told "do issue #N", "work on #N", or given an issue link.
---

# build-issue

0. **No issue given?** List open PRs and issues labelled `stage:build`, `stage:review` and
   `stage:ready` (`gh issue list -l stage:ready`). Report what is in flight and suggest the
   next ready issue for this agent. Wait for a go. **"continue #N"?** Read the whole issue
   thread, check out the branch named in the last comment, and resume from its Next line.
1. Read the issue, its linked spec in `specs/`, and `AGENTS.md`. Research anything technical
   you are unsure of before asking. If the acceptance criteria still leave a choice only the
   owner can make, ask it (with your recommended default) on the issue or in chat, and stop
   until answered. Do not invent scope.
   Label the issue `stage:build` and comment that you are taking it (agent and device), so
   nobody else starts it.
2. Branch from the default branch as `<agent>/<issue>-<slug>` (e.g. `claude/12-shard-pickup`).
   If another local agent may use this checkout, work in your own worktree:
   `git worktree add ../<repo>-<issue> -b <branch>`. If the issue says `after #N` and #N is not
   merged, stop and say so.
3. Build only what the issue asks. No drive-by refactors or renames.
4. Verify by running it: the real path end to end where possible, plus the edge case the issue
   is about. Tests or a build passing alone is not verification. If you cannot run it, say
   UNVERIFIED, why, and the exact steps the owner should run.
5. Update the branch from the default branch and re-run your checks, then open a PR: title
   from the issue, body with `Closes #N`, what changed, how it was verified.
   If this work made a decision or raised a question that matters beyond this task, add a
   dated line to the spec's "Decisions and open questions" log.
6. Comment on the issue:

   ```
   Done: <what changed>
   Verified: <what you ran and what you saw>
   Left: <anything not done, follow-ups>
   Agent: <tool and model>
   ```

7. Relabel the issue `stage:review`. Never close it and never merge. If you stop before the
   PR, push the branch anyway and leave the comment with a precise Next line.
