---
name: review-pr
description: Review a pull request against its issue and spec as an agent that did not build it, then post a short UAT checklist for the owner. Checks acceptance criteria, scope creep, secrets, verification evidence and the user flow. Use when told "review PR #N", "review open PRs", "how do I test this", or before UAT.
---

# review-pr

Review as a different agent than the one that built the PR.

1. Read the PR, the linked issue and the spec. List the acceptance criteria and the success
   indicator.
2. Read the diff. For each criterion: met, not met, or cannot tell.
3. Check: scope beyond the issue (gold plating); secrets or keys; deleted code or data the
   issue did not ask for; missing handling of untrusted input; tests changed just to pass;
   new files, dependencies or tools nobody needed.
4. Check the user flow, not just the code: would a first-time user know what to do next?
5. Check the verification claim. Run the cheapest real check yourself when you can (build,
   test, a request, opening the page).
6. Post one review with `gh pr review`: request changes as a numbered list (file, line, what
   breaks, how to fix), or approve with what you checked.
7. If approved, comment a UAT checklist the owner can finish in under ten minutes:

   ```
   UAT for #<PR>
   Run: <exact commands, or the preview URL>
   Try:
   1. <plain action> → expect <result>     (one per acceptance criterion)
   2. <edge case> → expect <result>
   Looks wrong if: <most likely failure and how it would show>
   ```

Relabel the issue `stage:uat` when approved (back to `stage:build` when changes are
requested). Never merge; the owner merges after UAT.
