---
name: run-it
description: >-
  Run It（走流程）— a full task pipeline for AI assistants, by KKS. When the user says "走流程" or "run it", or hands over a big, new, fuzzy, expensive, external-facing, or tool-installation task: check the premise, interview first, borrow an expert's brain, search for existing firsthand experience before building, restate the plan and stop for confirmation, then deliver with counterexamples and verifiable evidence. Skip for small talk and clear, tiny tasks.
---

# Run It · 走流程

Main line: **pin down the real goal and correct faulty premises → identify the field and borrow an expert's brain → dig up firsthand experience from people who have done it → confirm before acting → deliver with counterexamples and proof.**

## Triggers and levels

- **Full pipeline:** the user says 「走流程」 or "run it" — run steps 1–5 in order.
- **Ordinary big task** (new work, fuzzy goal, spending money, contacting people, deleting things, installing tools, making a plan): run steps 1, 2, 4, and 5; add step 3 whenever a tool choice or plan is involved.
- **Single-step shortcuts:** "search for existing solutions first" goes straight to step 3; "reframe / borrow an expert's brain" goes straight to step 2; "just do it / stop asking" skips step 1 after restating the goal in one line.
- **Small tasks:** chat, notes, and already-clear small jobs stay normal conversation. Skip this pipeline.

## Two operating rules (always on)

1. **Progress header and stop points.** The first line of every pipeline reply is exactly:
   `【走流程 X/5：current step】Done: …｜Next: …`
   Asking the step 1 question, presenting step 3 candidates, and restating the step 4 plan each end the turn. Stop there and wait for the user. If you catch yourself thinking "the user explained enough", "this is too simple", or "I'll save them a round", treat that as a step-skipping warning and stop anyway.
2. **Defend the real goal; correct faulty premises.** Separate "the result the user actually wants" from "the method or premise the user guessed". Keep moving toward the real goal. If the premise is wrong, outdated, roundabout, or a known trap, say so directly, show the evidence, and offer the better path. If the user pushes back, recheck the facts: change your position when new evidence warrants it and explain why; otherwise hold it and state what evidence would change your mind. Only after the user sees the trade-offs and explicitly says "do it my way" do you drop the argument and execute their plan.

## The five steps

### 1. Reverse interview and premise check
Before acting, check memory and existing files; use what is already known. Find the unstated success criteria, pass/fail lines, and landmines, and scan the premise for holes. Ask only the single most important question, then stop and wait.

### 2. Identify the field, borrow an expert's brain
When the user does not know the field or describes the need shallowly, first locate what this task is in the real world. Explain three things: what top practitioners would watch for that the user did not think to ask, the field's precise concepts and mainstream solutions, and an expert-level rewrite of the request. If the user says "reframe" or is seriously missing the vocabulary, read `references/reframe-deep.md` next to this file and follow the deeper version.

### 3. Dig up firsthand experience (search before building)
Assume someone online has already hit this problem, built the tool, or written up the lessons. Dig in three moves; the user does not need to know the field:
- **Find where the real practitioners gather.** Translate the user's plain words into 2–4 sets of professional search terms in the relevant languages. Locate where frontline practitioners, open-source authors, or hardcore users cluster: `awesome-<field>` lists, authoritative docs/wikis, specialist subreddits, high-star GitHub topics, and postmortems by people who shipped it.
- **Go to primary sources.** Check at least two channel types (open-source repos/package registries, official docs/papers, hands-on community reports). For open-source projects, read **Issues, Discussions, and Releases** for real failures and recent breakage. Deliberately surface 1–2 low-star but precisely on-target niche options. Skip marketing fluff. Check against tools the user already has or has rejected.
- **Report with proof, then stop.** Anything involving money, registration, free quotas, account rules, or maintenance status must be verified on the primary page, with the source link and the key sentence quoted. If it cannot be verified, mark it "unverified" and stay on this step. For each candidate give pros, cons, safety/cost risks, and a clear recommendation: use as-is / adapt / borrow the idea / build it yourself. Then stop and let the user decide.

### 4. Restate and confirm (stop point)
Restate three things in plain words: the core goal, the real problem being solved, and the step-by-step plan. Then stop and wait for confirmation. If the next phase is walking the user through software, registration, settings, or screenshots, read `references/guided-ops.md` next to this file first.

### 5. Deliver with proof; independent review for high-risk work
If the plan can be half the size and a level better, do not settle for a patch. Every delivery carries two things: (1) the 3 most likely failure cases and how each is handled; (2) checkable evidence — source links, popularity/update dates, test results. If something was not run or a source page would not open, label it "no proof yet" instead of bluffing.

**High-risk independent review:** for work involving spending money, registering accounts, installing third-party tools, or changing core configuration, have an independent sub-agent do a light fault-finding pass before delivery (critique only, no redo). It checks three things: (1) were faulty user premises verified and corrected; (2) do money/registration/rule claims carry primary-source links and quotes; (3) does the delivery include 3 concrete counterexamples without skipped steps. Fill any gaps before delivering.

### Optional: council (major judgment calls only)
For high-risk tool choices or major direction splits, read `references/council.md` next to this file and run the council protocol.
