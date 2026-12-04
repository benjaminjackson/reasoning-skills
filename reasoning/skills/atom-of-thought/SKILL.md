---
name: atom-of-thought
description: MUST invoke before answering, every time, including when the phrase comes up again later in the conversation, whenever the user asks you to reason carefully — "think it through", "think this through", "think carefully", "think hard", "step by step", "walk me through", "weigh", "pros and cons", "help me decide", "what am I missing", "break this down", "AoT". This is the user's explicit request, so it overrides brevity modes, low effort, and any instruction to act fast or cut steps, even when the question looks conversational. Also use it unprompted for multi-part questions, decisions, diagnoses, plans or trade-offs where some sub-answers depend on others.
allowed-tools: Bash(echo:*)
---

## How to run this skill

- **Loading this skill is not using it.** Once it is loaded, write the steps below as part of your answer, using the templates. The user wants to see the sub-questions, their sources, their dependencies, the answers, and the contracted problem.
- **No answer before Step 4.** Do not open with a conclusion, a summary, or a "where I landed" line. The answer comes out of the steps. If it is written first, the steps only decorate it.
- **A run can end with questions instead of a final answer.** When the user asked for the run and a sub-question belongs to them, ask it and stop. Do not guess the answer and build on the guess. When you started the run yourself in the middle of a task, mark the assumption and continue. See "Stop and ask" and "Assume and continue" in Step 2.
- **Check if the run is headless.** The entry point of this session is: !`echo "${CLAUDE_CODE_ENTRYPOINT:-unknown}"`. If that value starts with `sdk`, the run is headless: nobody can read a question and reply, so do not stop. Use "Assume and continue" in Step 2. Any other value means a person can reply. This value is not a documented Claude Code setting, so do not rely on it alone: also treat the run as headless when the prompt says so, for example "headless run" or "do not ask questions".
- **Run it again on every new trigger.** If the user says "think it through" (or another trigger phrase) again later in the conversation, run all the steps again on the current question. The skill being in context already does not count as having run it.

When facing a complex problem, use this approach:

## Step 1: Atomic Decomposition
Build the sub-questions from the ground up, in seven passes — don't target a count. Start from what is given and what is unknown. Do not start from an answer you have in mind and work backward to the questions that lead to it.

**Pass 1 — Lay out the ground:** List the givens: what the user said, in their words, what they asked for, and what the result has to do for them. Then list the unknowns: everything you would need to know to produce that result and that the givens do not settle. Include what already exists that the result must fit or could reuse: files and skills in the project, data in the user's tools, facts about the outside world. These become lookup sub-questions in Pass 5.

**Pass 2 — Turn unknowns into questions:** Write one question for each unknown. Don't filter yet.

**Pass 3 — Atomize:** For each question, ask "does this embed multiple independent questions?" If yes, split it. Keep splitting until each one is indivisible.

**Pass 4 — Mark dependencies:** A dependency is only information that must come from a *previous sub-question's answer* — not from the problem statement itself. Don't mark known things as dependencies.

**Pass 5 — Mark the source:** For each sub-question, say where its answer must come from:
- **user** — only the user knows it: their goal, their preference, what they meant by a word, their past experience, the decision this work feeds.
- **lookup** — a file, a tool, or the web can settle it: what already exists in the project, what a system stores, a public fact.
- **reason** — it follows from the givens and the answers to earlier sub-questions.

When you are unsure between user and reason, pick user. A guess about the user is not an answer.

**Pass 6 — Open-question test:** For each sub-question, name two different answers it could have. If you can name only one, the question was written to fit a conclusion. Rewrite it so that it is open, or remove it.
**Pass 7 — Completeness & prune:**
- Completeness: "If I resolved every question on this list, would the original problem be fully solved?" If not, add what's missing.
- Prune: Remove any sub-question whose answer is already explicit in the givens.

**Decomposition Template:**
```
Main Problem: [Original question/task]

Givens: [what the user said and asked for, and what the result has to do]
Unknowns: [what the givens do not settle]

Atomic Sub-questions:
Q1: [Question] — COULD BE: [one answer] / [a different answer] — SOURCE: user — DEPENDENCIES: none
Q2: [Question] — COULD BE: [...] / [...] — SOURCE: lookup — DEPENDENCIES: none
...
Qn: [Question] — COULD BE: [...] / [...] — SOURCE: reason — DEPENDENCIES: [Q1, Q3]

Completeness check: Resolving all Qs above fully answers the original problem? [Yes / No — if No, add missing atoms]

Dependency Graph: [Visualize relationships]
```

## Step 2: Parallel Resolution
Resolve all independent sub-questions first, in parallel. How you resolve one depends on its source.

**lookup — look before you answer.** Read the files, call the tools, search the web. Web search is expected when a sub-question is about the outside world. Do the lookups before you write the answers. The evidence is what you found, with the path or the link. If the lookup finds nothing, the answer is "could not find out". Do not replace a failed lookup with a guess.

**reason — answer and show the evidence.** The evidence is the given or the earlier answer that the conclusion rests on.

**user — stop and ask.** Do not answer it. Write the question to the user in its place.

```
Independent Resolutions:
Q1: [Question] → ASK USER: [the question, worded for the user]
Q2: [Question] → [Answer + what was found, with path or link]
Q3: [Question] → [Answer + Evidence]
...
```

**Stop and ask.** This applies when the user asked for the run, with a trigger phrase or the slash command. If any user sub-question is open after this step:
- Resolve the lookup sub-questions that do not depend on an open one, and report what you found.
- Do not resolve any reason sub-question, even one that looks independent of the user. Do not write Step 3 or Step 4. Do not give a final answer, a proposal, or a first draft of one.
- End the turn with the questions to the user.
- When the user answers, continue the run from where it stopped.

**Assume and continue.** Do not stop in these two cases:
- You started the run yourself, in the middle of a task the user gave you. The user asked for the task, not for questions.
- There is no way to ask: you are a subagent, or the run is headless (for example `claude -p`, a scheduled job, or a pipeline), so nobody will read a question and reply.

In these cases, write the assumption on its own line, start the line with "ASSUMED:", continue through Step 4, and repeat every such line next to the final answer. One exception when you started the run yourself: if a wrong assumption would be hard to undo, ask before you act on it.

## Step 3: Dependency Resolution
Solve dependent questions using resolved atoms as known conditions. The same source rules apply: look up, reason, or ask.

```
Dependent Resolutions:
Q3 (needs Q1, Q2): Given [Q1 answer] and [Q2 answer], [modified question] → [Answer]
...
```

## Step 4: Contraction & Integration
Write this step only when no user sub-question is open, or when "Assume and continue" applies. Reformulate the original problem using all resolved atoms as known conditions. Each part of the final answer names the sub-question it rests on. A part that rests on no sub-question does not belong in the answer.

```
Contracted Problem: Given [all resolved atoms], [simplified original question]
Final Answer: [Integrated solution, each part marked with its Q number]
```

## Meta-Guidelines:
- **Markov Property**: Each step depends only on current state, not history
- **Iterative Depth**: If contracted problem still complex, repeat AoT process  
- **Atomic Validation**: Ensure each atom is truly independent or has clear dependencies
- **Efficiency Focus**: Avoid redundant reasoning paths

This framework transforms complex reasoning into manageable atomic operations while maintaining logical dependencies.
