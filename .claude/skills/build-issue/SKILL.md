---
name: build-issue
description: Builder workflow for one GitHub issue - read the issue and spec, build on a branch, verify by running it, open a PR and report on the issue. Use when told "do issue #N", "work on #N", or given an issue link.
---

# build-issue

1. Read the issue, its linked spec in `specs/`, and `AGENTS.md`. If the acceptance criteria
   are unclear, comment a question on the issue and stop. Do not invent scope.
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

7. Move the issue to Review if you can. Never close it and never merge.
