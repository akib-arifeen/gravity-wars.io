---
name: portfolio-finish
description: Take a project to portfolio-ready - working live demo, clear README, short case study, screenshots - then freeze it. Use when the owner says "finish X for my portfolio", "make X portfolio ready", or "present X".
---

# portfolio-finish

Done means: someone who has never seen the project understands it in two minutes and can try it.

1. **Audit.** Does it run from a fresh clone with the README's steps? Is there a live demo?
   What is broken or half-built? Write the findings as a short list and agree the cut with the
   owner: finish small, hide or remove the rest. No new features.
2. **Demo.** Deploy to a free host that fits the stack (Vercel, Netlify, Cloudflare Pages,
   GitHub Pages). No paid services without asking. If it needs an LLM, use a free tier with
   tight per-user limits, or a recorded demo instead.
3. **README.** Top of the file: one-line what and why, live link, one screenshot or GIF.
   Then: features, stack, how to run, what the owner built vs. used, status.
4. **Case study** (`docs/case-study.md`, about 500 words): the problem, constraints, key
   decisions and trade-offs, what was hard, what the owner would do next. Write it with the
   owner's own reasons; ask rather than invent.
5. **Visuals.** 2-4 screenshots in `docs/` at a consistent size.
6. **Lessons.** Add 3-5 lines to the case study: what to repeat, what to avoid next time.
7. Open the PR. After the owner merges, offer to mark it done in `hq/projects.yaml` and add the
   project to the `portfolio` site if it is not there.
