# Test Case Generator

> Stage [5 · Build & Test](Stage-5-Build-Test) · Skill command `/test-case-generator` · [Source file](https://github.com/jamesjrmurray/product-skills-library/blob/main/05-build-and-test/test-case-generator.md)

Generate test cases, including edge cases, from a story or spec.

## How to use it

Two routes:

1. **As an installed skill.** Install the [product-skills plugin](Installing) and either invoke `/test-case-generator` directly or just describe the job; the skill asks for anything it still needs, then produces the output.
2. **As a paste-in prompt.** Copy the code block from the [source file](https://github.com/jamesjrmurray/product-skills-library/blob/main/05-build-and-test/test-case-generator.md), replace the bracketed placeholders, and run it in Claude / ChatGPT / Gemini.

## Inputs it asks for

- `[ONE OR TWO SENTENCES: WHAT YOU SELL, TO WHOM, AND ANY PARTNERS OR CHANNELS INVOLVED]`
- `[DESCRIBE THE FEATURE]`
- `[PASTE RELEVANT STORIES AND AC]`

Every prompt also wants your one-line company context (what you sell, to whom, and any partners or channels). Write it once and reuse it everywhere; output quality depends on it.

---

← Previous: [Bug Report Improver](bug-report-improver) · Stage: [5 · Build & Test](Stage-5-Build-Test) · Next: [GTM Checklist Generator](gtm-checklist-generator) →
