# Six Construction Passes

**A rigor add-on for agentic prompts.**

> Most agent prompts describe what success looks like. Six Construction Passes also defines what fake success looks like.

Six Construction Passes is a model-agnostic framework for turning ambitious prompts into falsifiable execution contracts. It adds explicit definitions, rejected near-misses, independent alternatives, artifact requirements, named-failure audits, and honest stop conditions to an existing prompt.

It is designed for long-running coding, research, analysis, release-engineering, and multi-agent work where an output can look finished without actually satisfying the task.

## The six passes

| Pass | Purpose |
| --- | --- |
| 1. Define load-bearing terms | Remove ambiguity that would materially change the deliverable. |
| 2. Write the reject list | Name concrete near-misses that must not be presented as completion. |
| 3. Preserve independent alternatives | Develop genuinely different approaches before converging. |
| 4. Audit named failures | Turn likely failure modes into yes-or-no pre-return checks. |
| 5. Require artifact currency | Make the deliverable itself—not narration about it—the unit of completion. |
| 6. Set stop conditions and an honest exit | Define finished precisely and report verified partial results without pretending they are complete. |

## How to use it

1. Draft the core prompt with the task, context, and constraints.
2. Apply the six passes after the draft.
3. Customize every reject-list and audit item to the actual task.
4. Scale the framework: use the compressed form for ordinary work and the full protocol for deep or high-stakes work.

The framework is an add-on, not a universal mega-prompt. It should sharpen the task without becoming larger than the task itself.

**[Read the full framework](./SIX_CONSTRUCTION_PASSES.md)**

## What it is—and is not

It is:

- A composable rigor layer for existing prompts.
- A method for making completion independently checkable.
- A reusable protocol for deep, agentic, or multi-hour work.

It is not:

- A guarantee that an agent's output is correct.
- A replacement for tests, human review, or external verification.
- An instruction to continue indefinitely or fabricate success.
- An OpenAI product or officially endorsed methodology.

## Lineage

This framework was inspired in part by the search discipline in OpenAI's publicly released [Cycle Double Cover prompt](https://cdn.openai.com/pdf/04d1d1e4-bc75-476a-97cf-49055cd98d31/cdc_prompt.pdf). It generalizes several useful ideas—precise definitions, rejected substitutes, independent approaches, adversarial review, concrete artifacts, and resistance to premature convergence—into a task-agnostic prompt-construction method.

This is an independent project and is not affiliated with or endorsed by OpenAI.

## Limitations

The framework can make requirements clearer and failures easier to detect, but it cannot supply a missing verifier, guarantee truthful reasoning, or turn an underspecified objective into a valid one automatically. High-stakes outputs still require appropriate testing and expert review.

## Feedback

Try the framework on a real task and open an issue with:

- The task category and model used.
- Which passes materially changed the result.
- Where the framework felt too heavy or remained ambiguous.
- Any near-miss it failed to catch.

Please do not post secrets, private prompts, credentials, or confidential project material.

## License

Licensed under [Creative Commons Attribution 4.0 International](./LICENSE).
