---
name: build-issue
description: Builder workflow for one GitHub issue - read the issue and spec, build on a branch, verify by running it, open a PR and report on the issue. Use when told "do issue #N", "work on #N", or given an issue link.
---

# build-issue

0. **No issue given?** List open PRs and issues labelled `stage:build`, `stage:review` and
   `stage:ready` (`gh issue list -l stage:ready`). Report what is in flight and suggest the
   next ready issue for this agent. Wait for a go. **"continue #N"?** Read the whole issue
   thread, check out the branch named in the last comment, and resume from its Next line.
1. Read the issue, its linked spec in `specs/`, and `AGENTS.md`. If the acceptance criteria
   are unclear, comment a question on the issue and stop. Do not invent scope.
   Label the issue `stage:build` and comment that you are taking it (agent and device), so
   nobody else starts it.
2. Branch from the default branch as `<agent>/<issue>-<slug>` (e.g. `claude/12-shard-pickup`).
3. Build only what the issue asks. No drive-by refactors or renames.
4. Verify by running it: the real path end to end where possible, plus the edge case the issue
   is about. Tests or a build passing alone is not verification. If you cannot run it, say
   UNVERIFIED, why, and the exact steps the owner should run.
5. Open a PR: title from the issue, body with `Closes #N`, what changed, how it was verified.
6. Comment on the issue:

   ```
   Done: <what changed>
   Verified: <what you ran and what you saw>
   Left: <anything not done, follow-ups>
   Agent: <tool and model>
   ```

7. Relabel the issue `stage:review`. Never close it and never merge. If you stop before the
   PR, push the branch anyway and leave the comment with a precise Next line.
