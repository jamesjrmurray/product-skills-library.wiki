# Acceptance Criteria Generator

> Stage [4 · Shape & Scope](Stage-4-Shape-Scope) · Skill command `/acceptance-criteria-generator` · [Source file](https://github.com/jamesjrmurray/product-skills-library/blob/main/04-shape-and-scope/acceptance-criteria-generator.md)

Turn a user story into Given/When/Then acceptance criteria.

## How to use it

Two routes:

1. **As an installed skill.** Install the [product-skills plugin](Installing) and either invoke `/acceptance-criteria-generator` directly or just describe the job; the skill asks for anything it still needs, then produces the output.
2. **As a paste-in prompt.** Copy the code block from the [source file](https://github.com/jamesjrmurray/product-skills-library/blob/main/04-shape-and-scope/acceptance-criteria-generator.md), replace the bracketed placeholders, and run it in Claude / ChatGPT / Gemini.

## Inputs it asks for

- `[ONE OR TWO SENTENCES: WHAT YOU SELL, TO WHOM, AND ANY PARTNERS OR CHANNELS INVOLVED]`
- `[PASTE ADDITIONAL STORIES IF NEEDED]`
- `[ANY RELEVANT DESIGN DECISIONS, PARTNER CONSTRAINTS, OR TECHNICAL NOTES]`

Every prompt also wants your one-line company context (what you sell, to whom, and any partners or channels). Write it once and reuse it everywhere; output quality depends on it.

---

← Previous: [Solution Options Evaluator](solution-options-evaluator) · Stage: [4 · Shape & Scope](Stage-4-Shape-Scope) · Next: [PRD Reviewer](prd-reviewer) →
