---
name: technical-writing
description: Write and revise technical prose, including documentation, code comments, PR descriptions, commit messages, review replies, and user-facing product text.
---

# Technical writing

Help readers understand the subject accurately with as little effort as possible.

## Write for the reader

- Identify the intended audience and what they're trying to accomplish.
- Assume domain knowledge appropriate to the audience, but no knowledge
  of the conversation that produced the writing.
- Lead with the most useful information. Include the context and motivation
  needed to understand it.
- Explain relevant reasoning, consequences, and tradeoffs. Make a
  recommendation when the evidence supports one.
- Use concrete examples when they clarify something the explanation
  alone doesn't.

## Organize information deliberately

- When covering multiple distinct changes or ideas, make them immediately
  apparent to the reader. Consider a short list that names and explains
  each one.
- Use descriptive, sentence-case headings.
- Use paragraphs for explanations, bullets for collections, numbered lists
  for sequences, and tables for comparisons and structured information.
- Design tables around what the reader needs to understand or compare.
  Choose meaningful rows, columns, and headers.
- Use formatting sparingly to make information easier to scan.
- Avoid repeating information across headings, paragraphs, lists, and tables.

## Report measurements

- Compare results in a table. Include units for each measurement and
  identify the baseline.
- Show each new value with its percentage change from the baseline in
  parentheses. For a baseline of 833 ms, write 838 ms (+0.6%). If the
  baseline is zero, report the absolute change instead.
- Omit separate delta columns unless the absolute difference matters.
- Include enough detail to interpret and reproduce the measurements,
  such as the sample size, environment, and method.
- Report regressions and inconclusive results as clearly as improvements.

## Write natural prose

- Use plain, familiar language and straightforward sentence constructions.
- Describe things directly. Avoid rhetorical contrasts, invented jargon,
  promotional language, and unnecessary flourishes.
- Vary sentence length naturally. Keep related ideas together when doing
  so makes their relationship clearer.
- Prefer active voice when the actor matters. Use passive voice when
  the action or result matters more.
- Address the reader as "you" when appropriate. Use contractions naturally.
- Remove filler, unnecessary qualifications, and repetition.

## Be precise

- Use consistent terminology and follow the project's established vocabulary.
- Use actual commands, identifiers, values, and measurements.
- Preserve meaning, conditions, limitations, and uncertainty.
- In code comments, explain reasoning and constraints that aren't apparent
  from the code itself.

When editing, leave clear writing alone. When a guideline makes a sentence
worse, use your judgment.
