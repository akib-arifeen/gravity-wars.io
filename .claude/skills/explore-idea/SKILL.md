---
name: explore-idea
description: Research and question a new idea before anything is planned or built - current state of the art, the whys, fit with each purpose (sell, portfolio, hobby, personal need, helping), goal and success indicator, users and buyers, UX journey, features, risks and cost - then suggest improvements and a verdict. Use whenever the owner says "I have an idea", "what about building X", "should I do X", or starts something new from the hq hub.
---

# explore-idea

Research first, then ask why, then shape. Output goes in the hub as `ideas/<slug>.md`
(follow `ideas/_template.md`).

This is a brainstorm with the owner, not an interview. Take as many rounds as the idea needs,
but every round brings something: findings, an angle, a rough journey, a draft of the idea
file, options with a recommendation. Ask related questions together and build on the answers.
Update the idea file as you go so progress is visible, and stop when the plan is solid enough
to decide.

1. **Research the current landscape** (web search, before giving opinions): existing
   products and open-source projects doing this, what users say about them, the newest
   tools, models or APIs that make it easier or cheaper now, rough prices. Cite links.
2. **Ask the whys.** Why this, why now, why the owner. Keep asking "why" until the real
   motive is clear (money, a portfolio gap, a personal itch, helping someone, learning).
3. **Purpose fit.** Score each lens 0-3 with one line of reasoning:
   - Sell: is there a buyer with a painful, frequent problem who pays for alternatives today?
   - Impact: would people use it repeatedly for free?
   - Portfolio: would it look strong to the roles the owner wants? What does it demonstrate?
   - Hobby: will the owner enjoy building it?
   - Need: does it solve something in the owner's own life or work?
   Pick the primary and secondary purpose from the scores; say if it fits none well.
4. **Goal and success indicator.** One product goal and a measurable indicator that fits the
   purpose (paying users, weekly use, a live demo plus case study, hours saved).
5. **People.** Who uses it, who pays or decides (often not the same), who else is affected.
   For Sell or Impact: how would the first 10 users be found?
6. **Experience.** The user journey in 5-8 steps from first contact to the moment of value,
   and where people are likely to get confused or drop off.
7. **Features.** Must / should / could / won't for the first usable version. Keep the must
   list short enough to build in a few weeks.
8. **Risks and cost.** Biggest unknowns (technical, user, legal or terms of service, AI
   output quality) and running cost per user per month if it uses paid APIs.
9. **Suggest.** Offer 2-3 concrete improvements, sharper angles or simpler alternatives the
   owner may not have considered, including reusing an existing project.
10. **Verdict.** Recommend: approve (→ `new-project` or `plan-feature`), park, or drop, with
    the reason. The owner decides. Also check it against current active work: starting this
    pauses what?
