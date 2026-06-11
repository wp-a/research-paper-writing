---
name: research-paper-writing
description: Improve academic paper writing quality for ML/CV/NLP-style papers with clear section structure, paragraph flow, and reviewer-facing presentation. Use when drafting or revising Abstract, Introduction, Related Work, Method, Experiments, or Conclusion; polishing figures/tables; checking claim-support alignment; or performing self-review before submission.
---
# Research Paper Writing

## Overview

Use this skill to rewrite a research paper into a reviewer-friendly, high-clarity draft.
Prioritize first-impression quality (figures/tables/layout), logical flow, and evidence-backed claims.

## Core Workflow

1. Clarify the paper story before sentence-level edits.
2. Use section-specific guidance in `references/`.
3. Rewrite paragraph-by-paragraph with one message per paragraph.
4. Run reverse outlining after writing each section.
5. Check every major claim in Abstract/Introduction against experimental evidence.
6. Run final-paper adversarial review with `references/paper-review.md`.

## Global Principles

1. Keep one paragraph for one message only.
2. State the paragraph message in the first sentence.
3. Make nouns self-contained; define new terms before reusing them.
4. Maintain sentence-to-sentence flow (cause, contrast, consequence, or refinement).
5. Iterate with adversarial self-review: read as a skeptical reviewer.
6. Treat visual quality as core content, not decoration.
7. Use a clean teaser and pipeline figure.
8. Use readable, minimal-ink tables.
9. Keep formatting consistent and tidy.

## Figure and Table Finish Pass

When a paper is near submission, run a dedicated figure/table pass instead of treating visuals as a cosmetic afterthought.

**REQUIRED COMPANION SKILL:** Use `paper-figure-polish` when the task is specifically about polishing manuscript figures, tables, captions, or journal-facing visual quality.

Minimum rules for the final manuscript:
- Prefer vector output (`pdf`, `eps`, or `svg`) for plots, diagrams, and line art; use raster only for photographs or image-heavy panels.
- Size figures intentionally for the target venue (`single-column` vs `double-column`) rather than relying on ad hoc scaling in LaTeX.
- Check final-print readability: axis labels, tick labels, legends, panel labels, and table fonts must remain readable at submission size.
- Check accessibility: figures should remain interpretable in grayscale and avoid fragile red/green distinctions.
- Ensure captions state the experimental object clearly and define uncertainty markers, significance symbols, abbreviations, and any non-obvious metrics.
- Keep multi-panel figures and tables stylistically consistent: matching fonts, line weights, spacing, and panel-label conventions.

## Paragraph Clarity Check (Important)

Use this quick test whenever the user asks whether a paragraph "flows" or is clear.

1. Read as an external reader:
   - Does this paragraph have one explicit message?
   - Does the first sentence state what this paragraph will do?
   - Are all key nouns/terms readable without hidden context?
   - Does each sentence connect to the previous one with a clear relation (cause, contrast, consequence, refinement, example)?
2. Run reverse outlining for the current section:
   - Write down thesis/main claim.
   - Write down each paragraph topic sentence.
   - Write down the evidence/explanation points under each paragraph.
   - Check mapping: topic sentence -> thesis, and evidence -> topic sentence.
   - Revise or remove any paragraph that cannot be mapped cleanly.
3. If flow is still weak, add temporary section headers and explicit transition phrases during revision, then remove unnecessary headers before finalizing.

Source reference for this check:

- `references/does-my-writing-flow-source.md`

## Section Guides

Load only the needed section file:

- Introduction: `references/introduction.md`
- Abstract: `references/abstract.md`
- Related Work: `references/related-work.md`
- Method: `references/method.md`
- Experiments: `references/experiments.md`
- Conclusion: `references/conclusion.md`
- Paper review (Paper Rview): `references/paper-review.md`
- Paragraph clarity source: `references/does-my-writing-flow-source.md`
- Example bank index: `references/examples/index.md`

## Paper Review Core Points

Use `references/paper-review.md` for the full checklist and workflow.

1. Add an end-of-draft self-review question list in five dimensions:
   - contribution,
   - writing clarity,
   - experimental strength,
   - evaluation completeness,
   - method design soundness.
2. Treat claim-evidence alignment as a hard constraint, especially for Abstract and Introduction.
3. Perform adversarial writing: review as a skeptical reviewer and resolve every high-risk question.
4. Revise until major rejection risks are explicitly addressed.

## Reviewer-Facing Self-Review Questions

Before treating a draft as submission-ready, answer these questions explicitly:

- Does every contribution claimed in the Introduction reappear as evidence in Experiments or Analysis?
- Are core terms and abbreviations stable across Abstract, Introduction, Method, and Experiments?
- Does every strong conclusion have direct quantitative or qualitative support?
- Is the baseline set strong enough and fair enough for the paper's claim?
- Does the ablation study isolate the role of each load-bearing module or design choice?

If any answer is "no" or "unclear," weaken the claim or revise the evidence chain before polishing sentences.

## Citation Traceability Hard Gate

Never treat citations as decorative support.

Minimum requirements:
- Do not invent references, venues, years, author lists, or experimental numbers.
- Prefer primary or official sources when making technical or reviewer-sensitive claims.
- If a citation is load-bearing for motivation, novelty, fairness, or reproduction, verify that the cited paper actually supports that role.
- If a source cannot be verified, omit it or rewrite the claim so it no longer depends on that citation.

For literature-review tasks, use verified, traceable sources only; unsupported citations are a hard failure, not a style issue.

## Paper Verification Gate

Do not claim a paper section, citation set, figure/table package, or LaTeX draft is "ready" without evidence.

Before making a completion claim:
- run the relevant compile or formatting check,
- verify that required files or outputs actually exist,
- confirm that citation and reference checks passed,
- confirm that key figure/table edits are reflected in the rendered PDF when layout matters.

Evidence before assertions:
- "should be fine" is not verification,
- "looks correct" is not verification,
- partial checks do not justify a submission-ready claim.

## Execution Rules

1. Build a mini-outline before drafting prose.
2. For each subsection, explicitly include motivation, design, and technical advantage when applicable.
3. Avoid writing style that looks like incremental patching of a naive baseline.
4. Keep terminology stable across the full paper.
5. If a claim cannot be supported by results, weaken or remove the claim.
6. Before finalizing, append and answer a five-dimension self-review question list, then revise the paper based on unresolved items.
7. Do not load all section references (Introduction/Abstract/Related Work/Method/Experiments/Conclusion) at once; load only the specific section guide needed for the current edit target.

## Output Contract

When asked to rewrite or draft sections, return:

1. A compact section outline (3-7 bullets).
2. Revised paragraphs with explicit paragraph roles (opening/challenge/method/advantage/evidence/limitation).
3. A short self-review checklist covering clarity, flow, terminology consistency, unsupported claims, and missing evidence.
4. A claim-evidence map for each major claim in the revised text using `Claim: ... | Evidence: ... | Status: supported/needs evidence`.
