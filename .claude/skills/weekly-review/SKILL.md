---
name: weekly-review
description: Weekly status across all projects from the hq hub - what moved, what's stuck, what needs the owner, tidy-up of the hub and repos, and once a month a scan for newer and better agents, models, skills and plans. Use when the owner says "weekly review", "what's next", "status", "tidy up", or "are we using the best tools".
---

# weekly-review

Run from the `hq` repo.

1. **Gather.** Read `projects.yaml`. For each `active` project, from GitHub (`gh`): PRs merged
   and opened this week, open issues by stage, anything labelled `needs-you`, last commit. Stages come from `stage:` labels
   (the "Akib HQ" board is an optional view of the same). Ask the owner for work
   that left no trace and any quota or spend that was hit.
2. **Write `reviews/YYYY-MM-DD.md`:**
   - **Needs you:** decisions, approvals, UAT waiting. The owner's to-do list, first.
   - **Moved:** one line per project.
   - **Stuck:** no movement for two weeks → suggest unblock, pause or freeze.
   - **Focus check:** more than two active projects plus one hobby means too much switching;
     propose what to pause. New ideas since last week: weigh them against current goals,
     don't let them silently replace current work.
   - **Lessons:** anything finished this week → what to repeat, what to avoid (one line each).
   - **Agents:** who did what, how often it needed fixes; adjust routing if the data says so.
   - **Next week:** at most three priorities.
3. **Tidy (keep the hub clean).** Propose, don't apply without a yes:
   ideas with no movement for 30 days → `ideas/archive/`; reviews older than 3 months →
   `reviews/archive/`; finished portfolio pieces → `status: frozen`; stray files in the hub
   root or in project repos that nothing uses. The hub root should only hold `AGENTS.md`,
   `CLAUDE.md`, `README.md`, `projects.yaml`, `bootstrap.sh` and the five folders.
4. **Monthly (first review of the month): tool scan.** Research what changed in coding agents,
   models, agent skills, free tiers and plan prices since the last scan. Compare with the
   routing table in `kit/AGENTS.base.md`. Propose at most three changes, each with evidence and
   cost. Rule: one in, one out. A new skill or tool replaces something or isn't added. Record
   the outcome in the review.
5. Commit on a branch and open a PR in `hq`. If the owner approves kit changes, edit `kit/`
   and run `kit/sync.sh --all`.
