# Feature Sunset Evaluator

> Stage [7 · Post Go-Live](Stage-7-Post-Go-Live) · Skill command `/feature-sunset-evaluator` · [Source file](https://github.com/jamesjrmurray/product-skills-library/blob/main/07-post-go-live/feature-sunset-evaluator.md)

Assess whether a feature should be kept, improved or retired.

## How to use it

Two routes:

1. **As an installed skill.** Install the [product-skills plugin](Installing) and either invoke `/feature-sunset-evaluator` directly or just describe the job; the skill asks for anything it still needs, then produces the output.
2. **As a paste-in prompt.** Copy the code block from the [source file](https://github.com/jamesjrmurray/product-skills-library/blob/main/07-post-go-live/feature-sunset-evaluator.md), replace the bracketed placeholders, and run it in Claude / ChatGPT / Gemini.

## Inputs it asks for

- `[ONE OR TWO SENTENCES: WHAT YOU SELL, TO WHOM, AND ANY PARTNERS OR CHANNELS INVOLVED]`
- `[DESCRIBE THE FEATURE]`
- `[ENGINEERING TIME, SUPPORT TICKETS, PARTNER OVERHEAD]`

Every prompt also wants your one-line company context (what you sell, to whom, and any partners or channels). Write it once and reuse it everywhere; output quality depends on it.

---

← Previous: [Release Notes Drafter](release-notes-drafter) · Stage: [7 · Post Go-Live](Stage-7-Post-Go-Live) · Next: [OKR Review Summariser](okr-review-summariser) →
