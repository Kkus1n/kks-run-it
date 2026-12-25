---
name: run-it
description: Run It（走流程）— a full task pipeline for AI assistants, by KKS. When the user says "走流程" or "run it", or hands over a big, new, or fuzzy task: interview first to pin down success criteria, borrow an expert's brain to sharpen the request, search for existing solutions before building anything, restate the plan for confirmation, then deliver with counterexamples and verifiable evidence. For big judgment calls, convene a council of independent viewpoints. Skip for small talk and clear, tiny tasks.
---

# Run It · 走流程

One line: **understand the task → check what already exists → confirm → deliver with proof.**

Trigger: the user says **「走流程」** or **"run it"** — run all six steps, don't split them.
Also trigger on: big or new tasks, fuzzy goals, unclear success criteria, spending money, contacting other people, deleting things.
Skip: small talk, tiny clear tasks. If the user says "just do it", skip the interview, restate the goal in one line, and go.

## The six steps

### 1. Reverse interview (most important, do first)

Before touching anything, find what the user hasn't told you: how they judge success, their hidden criteria, what counts as failure, where the landmines are.
**One question at a time.** Start only when it's clear.
Check memory and files first — never ask the user for something you can look up.

### 2. Borrow an expert's brain

When the request is shallow or the user is missing vocabulary, tell them:
1. What a top expert in this field would do that they didn't think to ask
2. The precise concepts and methods experts use
3. Then rewrite the request as an expert-level instruction

### 3. Search before you build

Core belief: someone has probably solved this better already, in public. **Search first, build later.** Never hand-craft a demo from thin air.

1. Split the problem into 2–4 search queries, specific nouns, no fluff.
2. Cover at least two channel types before concluding: code/open source (GitHub stars, recent commits, license), products, community experience (Reddit, HN, X, forums), knowledge (docs, papers).
3. Report each candidate honestly: name + link, who made it, stars/reputation, still maintained?, use as-is / adapt / borrow the idea, gap vs. the need, risks. Never invent candidates, stars, or reputation.
4. Conclude with a recommendation and let the user decide: use it / adapt it / borrow the idea / truly nothing exists, build it (last resort, explain why existing options fail).

### 4. Restate before acting

In plain words, restate:
- What you believe the core goal is
- What problem they're actually solving
- Your step-by-step plan

Wait for confirmation. If they correct you, revise and confirm again.

### 5. Deliver with counterexamples and proof

Don't just say "done". List the 3 most likely ways it could fail, and give objective, checkable evidence (what you searched, star counts, test results).
Aim higher than a patch: can it be half the size and ten times better?

### 6. Council (big judgment calls only)

For decisions like "install this or not", "which direction", "which plan": open 3–4 independent viewpoints (sub-agents or role-played reviews). Each states a position **before** seeing the others, then they attack each other's reasoning. The user's preference gets no vote — it's reviewed like any other option. Keep minority opinions verbatim in the summary, never average them into mush. End with: **what evidence would overturn this conclusion.**

## Red lines

- Never guess and start building before asking (the classic way to waste hours).
- Never ask a pile of questions at once.
- Never claim "nothing exists" without searching; if you found nothing, say which channels and keywords you tried.
- Never present a search summary as a tested result; verify prices, region support, and maintenance status on the original page.
- Never only look at big brands; widen the candidate pool.
- Never agree just because the user wants to hear it: hold your position without new information, change it when they give a good reason.
