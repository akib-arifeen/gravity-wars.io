---
name: new-project
description: Turn an approved idea into a project - create the GitHub repo, set its purpose, sync the agent kit, register it in hq and on the board. Run from the hq hub. Use when the owner says "start project X", "make a repo for this idea", or an idea in ideas/ is approved.
---

# new-project

Run from the `hq` repo.

1. Confirm with the owner: repo name, private or public, purpose and secondary purpose, one
   sentence of what it is. Default to private.
2. Create the repo: `gh repo create akib-arifeen/<name> --private --add-readme -d "<sentence>"`.
3. Clone it, then run `kit/sync.sh <path> --purpose <p> --secondary <s>` from `hq` (clone `akib-arifeen/hq` with `gh` first if this device or cloud agent does not have it).
   Fill the project section of its `AGENTS.md`: what it is, how to run and test it (even if
   only planned), stack.
4. Commit on a branch, open a PR, and merge it once the owner says so.
5. Add an entry to `projects.yaml` (status `active`), and move the idea file's status to
   `approved` with the repo link. Commit both in `hq` via PR.
6. Add a card to the "Akib HQ" board if you have project access.
7. Next step is usually `plan-feature` for the first slice.
