# Run It · 走流程

**Does your AI guess, agree with everything, say yes instantly, get it all wrong — and then tell you "done"? Say two words — "run it" — and it can't skip a single step.**

[中文说明](README.zh-CN.md)

![License](https://img.shields.io/badge/license-MIT-blue) ![Skill](https://img.shields.io/badge/AI%20skill-markdown-green)

## The problem

You hand your AI assistant a task. It doesn't ask what "good" looks like. It agrees with whatever you said. It builds something from scratch that already existed on GitHub with 20k stars. Then it says "done!" with zero proof.

That's not a model problem. That's a process problem.

## The fix: six steps, one trigger

Say **「走流程」** or **"run it"** and your assistant must:

1. **Reverse interview** — one question at a time, until success criteria, hidden standards, and failure lines are pinned down. It checks its own memory/files before asking you anything.
2. **Borrow an expert's brain** — when your request is shallow, it first tells you what a top expert would ask, then rewrites your request at expert level.
3. **Search before building** — at least two channel types (code, products, community, papers) before it's allowed to say "nothing exists". Candidates reported with stars, maintenance status, and risks. No invented options.
4. **Restate and confirm** — core goal, real problem, step-by-step plan, in plain words. You nod, then it moves.
5. **Deliver with proof** — 3 most likely failure cases plus checkable evidence. "Done" without proof doesn't count.
6. **Council for big calls** — 3–4 independent viewpoints that argue before they agree. Your preference gets no vote. The verdict ends with what evidence would overturn it.

Plus one hard rule baked in: **no sycophancy.** Hold position without new information; change it when given a good reason.

## Quick start (30 seconds)

Works with any assistant that reads skill/instruction files (Claude Code, Codex, Cursor, Antigravity, OpenClaw, Muse, …) — or just paste it into your system prompt / custom instructions.

```bash
# Claude Code
mkdir -p ~/.claude/skills/run-it
curl -fsSL -o ~/.claude/skills/run-it/SKILL.md https://raw.githubusercontent.com/Kkus1n/kks-run-it/main/SKILL.md
```

Then say: **run it** — and hand over your messiest task.

## Who is this for

Anyone who delegates real work to an AI: developers, writers, founders, students. If your assistant has ever wasted two hours building the wrong thing beautifully, this is for you.

## Author

Made by **KKS （库库森）** — a web-novel author who got tired of his AI guessing. The name KKS comes from misremembering a novel character's alias as a kid and never fixing it. Same energy as this skill: check before you commit.

- GitHub: [@Kkus1n](https://github.com/Kkus1n)
- X: [@0KKS01](https://x.com/0KKS01)

## License & maintenance

MIT. Take it, fork it, fix it. The author does not guarantee maintenance — issues may or may not get replies. If it breaks for you, the fork button is right there.
