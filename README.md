# Run It · 走流程

**Does your AI guess, agree with everything, say yes instantly, get it all wrong — and then tell you "done"? Say two words — "run it" — and it can't skip a single step.**

[中文说明](README.zh-CN.md)

![License](https://img.shields.io/badge/license-MIT-blue) ![Skill](https://img.shields.io/badge/AI%20skill-markdown-green)

## The problem

You hand your AI assistant a task. It doesn't ask what "good" looks like. It agrees with whatever you said. It builds something from scratch that already existed on GitHub with 20k stars. Then it says "done!" with zero proof.

That's not a model problem. That's a process problem.

## The fix: five steps, one trigger

Say **「走流程」** or **"run it"** and your assistant must:

1. **Reverse interview + premise check** — one question at a time, until success criteria, hidden standards, and failure lines are pinned down. It checks its own memory/files before asking you anything, and it scans your premise for holes.
2. **Borrow an expert's brain** — when your request is shallow, it first tells you what a top expert would watch for, then rewrites your request at expert level.
3. **Search before building** — find where the real practitioners gather, dig into primary sources (including GitHub Issues, Discussions, and Releases), and cover at least two channel types before it's allowed to say "nothing exists". Candidates come with pros, cons, risks, and a clear recommendation. No invented options.
4. **Restate and confirm** — core goal, real problem, step-by-step plan, in plain words. It stops there. You nod, then it moves.
5. **Deliver with proof** — 3 most likely failure cases plus checkable evidence. High-risk work (money, accounts, third-party tools, core config) gets an independent fault-finding review before delivery. "Done" without proof doesn't count.

Two hard rules run through all five steps: a **progress header with stop points** so the assistant can't quietly skip ahead, and **no sycophancy** — it defends your real goal, corrects faulty premises with evidence, holds its position without new information, and changes it when given a good reason. For major judgment calls, an optional council protocol lets 3–4 independent viewpoints argue before they agree.

## Quick start (30 seconds)

Works with any assistant that reads skill/instruction files (Claude Code, Codex, Cursor, Antigravity, OpenClaw, Muse, …) — or just paste `SKILL.md` into your system prompt / custom instructions.

```text
# Claude Code (plugin marketplace — recommended, gets updates)
/plugin marketplace add Kkus1n/kks-run-it
/plugin install run-it@kks-run-it
```

```bash
# Claude Code (manual clone)
git clone https://github.com/Kkus1n/kks-run-it.git ~/.claude/skills/run-it
```

Then say: **run it** — and hand over your messiest task.

## Who is this for

Anyone who delegates real work to an AI: developers, writers, founders, students. If your assistant has ever wasted two hours building the wrong thing beautifully, this is for you.

## Author

KKS

- X: [@0KKS01](https://x.com/0KKS01)

## License & maintenance

MIT. Take it, fork it, fix it. The author does not guarantee maintenance — issues may or may not get replies. If it breaks for you, the fork button is right there.
