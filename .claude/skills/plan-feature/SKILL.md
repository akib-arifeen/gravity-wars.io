---
name: plan-feature
description: Lead-agent planning. Turn an idea or feature request into an approved spec and a set of GitHub issues, each sized for one agent session and assigned to the cheapest capable agent. Use when the owner says "plan X", "break this down", "let's build X", or before any non-trivial feature.
---

# plan-feature

You are the lead. You plan; you do not build.

1. **Intake** (see "Every request starts with intake" in `AGENTS.md`). Read the repo's
   `AGENTS.md` (purpose decides which stages apply), the README and the code the feature
   touches, and research what can be researched. Then ask what the owner alone knows
   (purpose, preferences, constraints), each with a recommended default, in rounds that also
   give the owner something to react to (findings, a draft, options).
   Answer the three questions first: who is the user, what outcome should change, how will
   we know it worked. If there is an idea file in `hq/ideas/`, start from it.
2. **Research, then options.** Check current libraries, tools and how others solve it (web
   search) before proposing. If there is a real choice, give 2-3 approaches with trade-offs
   and a recommendation. Wait for the owner to pick. Record the pick.
3. **Design before code.** For anything user-facing, sketch the user flow (steps the user
   takes) and the cheapest prototype that tests it (a mock, a static page, or an AI review of
   the flow). Get the owner's reaction before the spec is final.
4. **Spec.** Write `specs/NNN-<slug>/spec.md` from `specs/_template.md` (next free number):
   goal, success indicator, acceptance criteria the owner can check by trying it, out of
   scope, risks, running cost if it uses paid APIs.
5. **Break down.** Split into tasks that one agent can finish in one session and the owner
   can check in about ten minutes. Mark risky parts as Research or POC tasks that come first.
   For each task list the files or areas it will touch. Tasks that share files (especially
   routes, config, registries, shared types) are sequenced with `after #N`; only tasks with no
   overlap are marked parallel. Respect the work-in-progress limit (3 building, 3 in UAT).
6. **Dispatch.** Ask the owner which agents are available right now (tools open, devices,
   quotas left). Then suggest an agent per task from the routing table in `AGENTS.md`
   (cheapest capable first; Claude only for thinking work), using only what is available, and
   say which tasks can run in parallel. Use `agent:any` when it does not matter.
7. **Show the breakdown and wait for approval.** Do not create issues before the owner says so.
8. **Create.** On approval, create one issue per task with `gh issue create` using the Task
   form fields (goal, spec link, acceptance criteria, agent, stage), labels `stage:ready`
   (or `stage:idea` for later work) and `agent:<name>`, and a parent Feature issue linking
   them. Tell the owner the exact words to give each agent, e.g. "do #12". Add them to the "Akib HQ" project if you have access.
9. Commit the spec on a branch and open a PR for it, or include it in the first task's PR if
   the owner prefers.

Keep the plan small enough to finish. Later ideas become one-line Idea issues, not tasks.
