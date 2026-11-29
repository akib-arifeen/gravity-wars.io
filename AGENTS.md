<!-- agent-kit:start -->
<!-- agent-kit 0.2.0. Do not edit inside this block; edit hq/kit and re-sync. -->

# How work happens in this repo

This section is shared by every repo and every agent (Claude Code, Antigravity, Copilot,
OpenCode, others). It is managed from the owner's private hub repo (`hq/kit`) and synced
into each repo; edit it there, not here. Project-specific notes live below the agent-kit
block.

## Principles (learnt the hard way)

1. **Outcome before output.** A feature is not done when it ships; it is done when its
   success indicator moves. Define the indicator before design ("70% of new users finish
   setup", not "add setup wizard").
2. **One goal per project.** Every project has one primary purpose and one product goal.
   Scattered use cases produce several half-products instead of one good one.
3. **Three questions before any work:** who is the user, what outcome should change, how will
   we know it worked. If you cannot answer them, ask before building.
4. **Research before opinion.** Check the current state of the art (tools, competitors,
   libraries, prices) before proposing an approach. The landscape changes monthly.
5. **Find problems at design, not at UAT.** Review the user flow and a cheap prototype
   (sketch, clickable mock, or AI review of the flow) before writing production code.
6. **Only the required work.** No gold plating: AI makes "one more thing" cheap to build and
   expensive to own. Anything not in the spec is a new request.
7. **New ideas do not replace current work.** They go to the hub (`ideas/` or an Idea issue)
   and are weighed against current goals in the weekly review. Ask "what will this change
   affect?" before switching.
8. **Estimate from a breakdown, not a feeling.** If a date is fixed, cut scope openly at the
   start.
9. **Know the running cost.** For anything using paid APIs (LLM, speech, video), estimate cost
   per user per month before building, and keep a fallback provider.
10. **Bad news early.** Say what is blocked, broken or unverified as soon as you know.
11. **Close with lessons.** When a project or feature finishes, write what to repeat and what
    to avoid. Read past lessons before starting similar work.

## Every request starts with intake

Applies to anything the owner asks: a new idea, a feature, a fix, "continue", a question.

1. **Find out before asking.** Read what is already written (this file, the spec, the issue
   thread, recent PRs, `hq/me/` when it is about the owner) and research online what can be
   researched: current tools, libraries, how others solve it, prices, docs. Never ask the owner
   something the repo or the web can answer.
2. **Ask why, but only what only the owner knows.** The questions worth asking are:
   - **Purpose:** what is it for, who is it for, what changes if it works?
   - **Preference:** choices of taste or direction (look, feel, tone, trade-offs) where the
     owner's opinion decides.
   - **Constraints:** deadline, budget, must-use or must-avoid.
   Ask only questions whose answer would change what gets built, each with a recommended
   default and the reason, so "go with your defaults" is a valid answer.
3. **Work together, not a quiz.** Every round gives the owner something as well as asking:
   research findings, a draft, options with a recommendation, a sketch of the flow. The owner
   reacts to concrete material instead of answering a form. Ask in small related batches,
   build on the answers, and keep going as long as it is useful: a new project can take many
   rounds until the plan is solid; a fix takes none. Stop asking when the remaining unknowns
   would not change the plan, and say so.
4. **Scale to the request.** Typo or obvious fix: no questions. Small change: one question at
   most, only if a real choice exists. Feature: purpose, success indicator, preferences. New
   idea or new project: a proper brainstorm (`explore-idea`), as many rounds as it needs.
5. **Say the assumptions, then act.** Before building, state in a line or two what was
   assumed and what was found by research, so the owner can correct it cheaply.
6. **Aim for the best, not the first.** Where it matters, propose a better option than the one
   asked for, with the reason, and let the owner choose.

## Flexible by design

- **Defaults, not laws.** Stages, routing and templates are defaults. The owner can skip,
  reorder or override any of them; agents may suggest a better way, and say why.
- **Any agent, any device, local or cloud.** Nothing here assumes a particular machine.
  GitHub (repos, branches, issues, PRs, the board) is the only shared state.
- **Leave work pickup-able.** Before stopping, push the branch and leave the issue comment
  (Done / Verified / Left / Next), so another agent on another device can continue from the
  repo alone.
- **No device-specific paths, settings or secrets in the repo.** Each device or cloud agent
  supplies its own keys through its environment.

## End to end

```
hq (plan)                          project repo (build)                    owner
─────────                          ────────────────────                    ─────
explore-idea → plan-feature  ──►   issues labelled stage:ready      
  asks: which agents now?          any agent: "what's next?" or "do #12"
  suggests agent per task    ──►   build-issue → branch + PR ──► review-pr ──► UAT, merge
                                   stopped halfway? push + comment Next
                                   any agent later: "continue #12"
```

- **Work lives on GitHub as labels, branches and comments**, so it survives any tool, device or
  session. Stage labels: `stage:idea`, `stage:ready`, `stage:build`, `stage:review`,
  `stage:uat`. Suggested agent: `agent:claude`, `agent:antigravity`, `agent:copilot`,
  `agent:opencode`, `agent:any`. The "Akib HQ" board is an optional view of the same issues.
- **Which agents are available is asked, not assumed.** Quotas, devices and subscriptions
  change. When dispatching, the lead asks the owner what is open right now (e.g. "Claude here,
  Antigravity on the laptop, Copilot in the cloud") and suggests a split. The `agent:` label is
  a suggestion: any capable agent may take any `stage:ready` issue, and says so on the issue.
- **Running several at once:** only tasks the plan marks as parallel (they touch different
  files). Tasks that share files, especially hotspots such as routes, config and registries,
  run one after another (`after #N`).
  - Cloud agents (e.g. Copilot assigned to an issue) each get their own sandbox.
  - Local agents on the same machine each work in their **own git worktree**, never in a shared
    checkout: `git worktree add ../<repo>-<issue> -b <agent>/<issue>-<slug>` (Claude Code also
    has a built-in worktree option). Remove it after the PR merges: `git worktree remove`.
  - Before asking for review, update the branch from the default branch so conflicts stay small.
- **Limit work in progress:** at most 3 issues in `stage:build` and 3 waiting in `stage:uat`
  per project. The owner's review time is the real limit; when it is full, suggest finishing
  or reviewing before starting something new.
- **Quick path:** a change that takes under about 30 minutes and needs no decision (typo, small
  fix, dependency bump) needs no issue. Branch, PR, and the PR description is the record.
- **Stopping and resuming:** before stopping, push the branch and leave the Done / Verified /
  Left / Next comment. Anyone resumes with "continue #N": read the issue thread, check out the
  branch, carry on.
- **Feature memory:** for work that spans sessions, the spec's "Decisions and open questions"
  log is the shared memory across tasks. Each session adds itemized lines (dated, with the
  agent); never rewrite it. Agents without GitHub access work from the spec alone, e.g.
  "do task 3 of specs/012-name".
- **Agents that cannot reach GitHub:** the owner relays: the agent works from the spec, the
  owner (or another agent) opens the PR and posts the handoff comment.
- **Opening a project repo with no instructions:** say what is in flight (open PRs, issues in
  `stage:build` or `stage:review`), what is ready, and suggest the next task. Then wait.

## Roles

- **Owner (human):** decides what is worth doing, approves plans, does UAT, merges.
- **Lead agent:** researches, plans with the owner, writes specs, creates and assigns issues,
  reviews PRs. Only the lead creates or edits issues on the board.
- **Builder agent:** takes one issue, builds it on a branch, opens a PR, reports on the issue.
  Never edits other issues, never merges.

## Purpose decides the process

Every project has one primary purpose (and at most one secondary), written in the project
section below. The primary purpose sets which stages apply and what "done" means.

| Purpose | Done means | Stages |
|---|---|---|
| Revenue | people pay and keep paying | Discover, Validate, MVP, Launch, Measure |
| Impact | real people use it repeatedly | Discover, Validate, MVP, Launch, Measure |
| Client | client accepts it, invoice paid | Scope (written) → Build → client UAT → Handover |
| Helping | the person actually uses it | short need chat → Build → they try it |
| Personal | the owner uses it weekly | Build → use |
| Hobby | the owner enjoys it and finishes the time-box | loose; time-boxed |
| Portfolio | live demo + README + case study | Build → Polish → Present |
| Coursework | submitted on time, meets the rubric | Rubric → Build → Submit |

**The owner directs.** Projects do not need a verdict: some are unclear, quiet or may never be
continued, and that is fine. Agents never ask the owner to rank, keep or drop a project, and
never change a purpose or status on their own; they follow the owner's direction and may
mention an observation once, without pressing.

## Feature stages and gates

`Idea → Research → Decide → Design → Spec → Build → Review → UAT → Done`

| Stage | Who | Gate: this must exist before moving on |
|---|---|---|
| Research | agent | note: current options and tools, trade-offs, recommendation |
| Decide | owner | chosen option written on the issue |
| Design | agent drafts, owner checks | user flow (steps the user takes), rough prototype or mock; POC for the risky technical part |
| Spec | lead drafts, owner approves | `specs/NNN-name/spec.md`: success indicator, acceptance criteria, out of scope, risks, cost, tasks |
| Build | builder | PR linked to the issue, verified by running it |
| Review | a different agent than the builder | review resolved, UAT checklist posted |
| UAT | owner | the owner tried it and it meets the spec |

Scale the process to risk: small and clear → Spec, Build, UAT. One-line fix → Build, UAT.
Specs live in the repo (`specs/`), not only in issues, so agents without GitHub access can
read them. AI features also need a small fixed test set of real inputs, checked before each
release, because their output is not deterministic.

## Which agent does what (cheapest capable first)

| Work | Default |
|---|---|
| Brainstorming, market research, open-ended chats | Gemini web app (free, spares coding quotas) |
| Planning, specs, architecture, unclear debugging, PR review | Claude Code (scarce quota: thinking work only) |
| Feature building, UI, browser and visual work | Antigravity |
| Well-specified issues: tests, small features, docs | GitHub Copilot cloud agent (assign the issue) |
| Mechanical bulk work: renames, refactors, migrations | OpenCode (open models) |
| Images, video, voice for something being shipped | pay-as-you-go media API, per asset, after asking |

When a quota runs out: Antigravity → Copilot → OpenCode. Do not fall back to Claude for
building. Record the agent and whether the work needed fixes (Outcome) on each task, and
adjust this table from that data, not from impressions. The hub's monthly tool scan keeps it
current.

## LLM calls inside products

- Code against an OpenAI-compatible interface so the model is a config change.
- Prototype on free tiers (Gemini API free tier; FreeLLMAPI if the owner has it running).
  Free tiers may train on inputs: never send client data, user data or company code.
- Switch to a cheap paid tier before anything ships to users, with a fallback provider.

## Starting and finishing work (builders)

1. Start from an issue. If there is none, ask the lead or owner; do not invent scope.
2. Read the linked spec and this file. Branch as `<agent>/<issue>-<slug>`, e.g.
   `claude/12-shard-pickup`, `gemini/14-hud-polish`. If another local agent may be working in
   this checkout, use a separate worktree (see End to end).
3. Keep the change to the issue. No drive-by refactors.
4. Verify by running it: the real path end to end where possible, including the edge case
   the issue is about. A passing build alone is not verification.
5. Open a PR that links the issue (`Closes #N`) and end with a comment on the issue:
   **Done** what changed · **Verified** what you ran and saw · **Left** what is not done ·
   **Next** who does what next, by when, and the expected result.
6. Relabel the issue `stage:review`. Never close it; the owner closes it after UAT.

## Rules for every agent

- Never use company or employer accounts, keys or code for this work.
- Never commit secrets (`.env`, keys, tokens). Read config from the environment.
- Never push directly to `main`; everything lands through a PR.
- Do not delete files, branches or data you did not create in this task without asking.
- When unsure whether something is reversible, treat it as irreversible and ask.
- Do not add files, folders, tools or dependencies the task does not need. Keep repos tidy.
- Say what you verified and what you did not. Do not claim done without evidence.

## Skills

Skills live in `.agents/skills/` (mirrored to `.claude/skills/`); Antigravity workflows in
`.agents/workflows/` call them as slash commands.

| Skill | Use it to |
|---|---|
| `explore-idea` | research and question a new idea before anything is planned (lead) |
| `plan-feature` | turn an approved idea into a spec and issues (lead) |
| `build-issue` | do one issue end to end and report (builder) |
| `review-pr` | review a PR against its spec and post the owner's UAT checklist |
| `weekly-review` | status, tidy-up and (monthly) a scan for better tools |
| `portfolio-finish` | take a project to live demo + README + case study, then freeze it |
| `new-project` | turn an approved idea into a repo with the kit and a board card |

Labels carry stage and agent (see End to end). The GitHub Project "Akib HQ" is an optional
board view across repos.

<!-- agent-kit:end -->

## This project

- **Purpose:** hobby (secondary: portfolio).
- **What it is:** Gravity Wars, a browser gravity brawler: grow by eating debris, absorb smaller
  rivals, slingshot around stars. Endless, round, campaign and daily-challenge modes vs bots.
- **Stack:** Next.js (static export) + React + TypeScript; game logic in `game/`; an optional
  local-only Worker in `backend/`.
- **Run:** `npm install && npm run dev`
- **Test / verify:** `npm run typecheck && npm test`
- **Deploy / demo:** Vercel, https://gravity-warsio.vercel.app
- **Notes for agents:** balance numbers are justified in the README (e.g. the 130 mass goal);
  keep those claims true when changing tuning. `VISION.md` has the design intent.
