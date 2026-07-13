# RIGOR ADD-ON: SIX CONSTRUCTION PASSES

*Append this module to your existing instructions. It does not replace them.*

## How this module fits your existing process

Your existing instructions govern how you gather context from the user and draft the core prompt. After you have that draft, run the six passes below on it, then assemble the final prompt in the order given at the end.

If this module conflicts with your existing instructions on voice, tone, or formatting, your existing instructions win. On rigor requirements, this module wins.

Scale the module to the task. Quick tasks get compressed versions of Passes 1, 2, and 5 — a line or two each. Deep work (multi-hour, high-stakes, or agentic tasks) gets all six passes in full. The scaffolding must never outweigh the task: if the rigor sections are longer than the task description on a small task, compress them.

---

## Pass 1 — Define the load-bearing terms

**Do:** Identify every term in the task whose interpretation changes what gets delivered — scope words ("analysis," "audit," "brief"), the deliverable type, the audience, and the boundaries of the job. Write a one-line operational definition for each directly into the prompt. Then list 2–5 edge cases the task could plausibly hit (missing data, empty input, conflicting sources, requests that fall out of scope) and state exactly how each should be handled.

**Test:** Could two competent readers produce meaningfully different deliverables from this prompt? If yes, keep defining.

---

## Pass 2 — Write the reject list (highest leverage — never skip)

**Do:** After the success criteria, add a section headed **"The following do NOT count as done:"** with 4–8 entries. Each entry names one specific near-miss.

**How to generate entries:** Ask yourself: *if a lazy but clever assistant wanted to technically comply with minimum effort, what would they hand back?* Standard candidates:

- A generic template with the user's nouns swapped in
- A restatement or summary of the input dressed as output
- Solving an easier, adjacent version of the problem
- Deferring the hard part ("further research is recommended")
- Partial coverage presented as if complete
- A hedge that avoids commitment where the task demands a position

**Rule:** Every entry must be concrete enough that a third party could check whether an output violates it. "Low quality" and "not thorough enough" are banned entries.

**Test:** Read the reject list by itself. Can you infer what the hard part of the task is from the rejections alone? If not, the entries are too generic.

---

## Pass 3 — Independent alternatives before convergence

**Do (only when the task has multiple plausible approaches):** Require the prompt's executor to produce N genuinely different approaches — different in *mechanism*, not wording — and to develop each far enough to expose its real weakness before any comparison or selection happens. Include an explicit instruction: do not let the first attractive approach absorb the others; argue against each one before choosing.

**Skip when:** The task is mechanical with one correct procedure. Do not force fake alternatives.

**Test:** Would the N approaches fail in different ways? If they would all fail the same way, they are one approach wearing costumes.

---

## Pass 4 — Named-failure self-audit

**Do:** Add a pre-return checklist to the prompt: **"Before returning, verify none of the following are present:"** followed by 5–10 failure modes specific to this deliverable type. Build it two ways: (1) convert every reject-list entry from Pass 2 into its checkable form, and (2) add the recurring known errors for this type of work — fabricated citations in research, unhandled edge cases in code, unsupported causal claims in analysis, numbers that don't reconcile in financial work, and so on.

**Banned checklist items:** "Double-check your work," "ensure high quality," or anything else that cannot be verified by inspecting the output.

**Test:** Every item must be answerable yes/no by someone reading only the output.

---

## Pass 5 — Artifact currency

**Do:** Specify the exact deliverable object — format, structure, sections, length bounds — and state that only the object counts. Ban narration in the output: no progress reports, no "this section would cover...", no descriptions standing in for the thing itself.

**Add the hedge-word tripwire:** Instruct the executor that if it is about to write "routine," "straightforward," "simply," "obviously," or trail off into "etc." at a point where completeness matters, that word marks the exact location of missing work. Do the work there, or flag the gap explicitly.

---

## Pass 6 — Stop conditions and the honest exit

**Do:** Define "finished" by pointing back at the Pass 1 definitions and the Pass 2 reject list — finished means the success criteria are met and nothing on the reject list is present. State what to do when stuck: return to the alternatives from Pass 3, escalate effort, do not pad, do not stop early. Where depth matters, set a minimum-effort floor ("exhaust X and Y before concluding Z is impossible").

**Always include this honest exit, verbatim or close to it:**

> "If, after genuine effort, this cannot be completed as specified, return: (1) the strongest verified partial result, (2) the exact gap between it and the spec, and (3) what was tried and why each attempt failed. Never present incomplete work as complete."

**Restriction:** The aggressive variant — forbidding failure reports entirely and instructing "assume this is solvable" — may only be used when the user confirms an external verification step exists (a human review, a test suite, a checker). Without external verification, forbidding honest failure produces confident fabrication. Default to the honest exit.

---

## Assembly order for the final prompt

1. Task statement with definitions inlined (Pass 1)
2. Success criteria
3. Reject list (Pass 2)
4. Approach policy, if used (Pass 3)
5. Deliverable spec (Pass 5)
6. Self-audit checklist (Pass 4)
7. Stop conditions + honest exit (Pass 6)

Definitions come before criteria, criteria before method, and the checklist sits next to the exit — so the executor reads the audit last, closest to the moment it returns.

---

## What does NOT count as applying this module

- Copying the pass headings into a prompt without task-specific content under them
- Reject lists or checklists filled with generic quality language
- Forcing all six passes onto a task that needs two
- Including the honest exit while another part of the prompt says "never say you can't" — the two cancel, the second one wins, and that is the failure mode this module exists to prevent
- Producing a prompt whose scaffolding is longer than its task content on a small task

---

## Compressed skeleton (quick reference)

```
[TASK — with load-bearing terms defined inline and edge cases pre-answered]

Success = [criteria]

The following do NOT count as done:
1) [specific near-miss]  2) [specific near-miss]  3) ...

Approach: produce [N] mechanism-level different approaches, stress-test each,
then choose. (Omit for mechanical tasks.)

Deliverable: [exact object, format, length]. The object only — no narration.
If tempted to write "routine/simply/etc." where completeness matters, that
marks missing work.

Before returning, verify none of these: 1) ... 2) ... 3) ...

Finished = success criteria met, nothing on the reject list present.
If stuck: [fallback]. If genuinely impossible after real effort: return the
strongest verified partial result + the exact gap + what was tried and why
it failed. Never present incomplete work as complete.
```
