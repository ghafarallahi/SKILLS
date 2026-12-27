---
name: research
description: Answer a question you do not already know. Use the source that originates the fact, seek independent corroboration for the claims the answer depends on, and label each claim verified, inferred, or unknown. Set a research budget and stop at it. Use for "research this", "find out", "look into", "is this still true", "what is the current", and before you state a current fact or a version-specific fact.
---

# Research

An answer from memory may be out of date, and you often cannot cite a source for it. This
skill answers a question as claims you can check, or marks what stays unknown. Each claim
gets a label for how you know it, and each claim the answer depends on gets a corroboration
note.

A claim is one statement the answer makes. You label claims, not the whole answer, so a
verified claim and an unknown claim can appear in the same answer.

## 1. State the question before you search

- Name what you need to learn, and the decision or answer that needs it.
- Name the facts the answer depends on. Search for those first; research can find more. If
  you hold a provisional answer, name what would change it.
- A request can include more than one question. Address each within its share of the
  section-5 budget, and report any you cannot answer.

## 2. Use the source that originates the fact

Rank the sources. Read the source that originates the fact. The first source that mentions
it may only repeat it.

- A primary source originates the fact. Examples:
  - a specification, such as a published RFC;
  - vendor documentation for the exact version;
  - the installed system;
  - the primary dataset.
- A secondary source reports or interprets a primary source. Find the primary source it
  reports. If only secondary reporting supports a claim, that claim is unknown.
- Your memory comes last. Do not state a current or version-specific fact from memory. Use
  the source.

A source is primary or secondary for a given claim, not in general.

Search for the primary source first, then read it.
[context-budget](../context-budget/SKILL.md) governs the token cost of that reading.

Check that a source applies before you use it:

- the right version;
- the right date;
- the right scope.

When applicable sources disagree, prefer a primary source to a secondary one. If that does
not resolve the conflict, the claim is unknown.

## 3. Cross-check the claims the answer depends on

For a claim the answer depends on, look for a second, independent source. A claim that does
not change the answer does not need one.

- Independence depends on the evidence, not the publication. Two reports that use the same
  evidence are one source for a claim about that evidence, no matter how many authors they
  have.
- Count a second source only when its own evidence supports the claim without the evidence
  you already counted.
- Two independent analyses that agree corroborate a calculation on a dataset, not the
  observations in it.
- Confirm a number at the primary source, not at a summary. For a number you calculate,
  confirm the inputs and the calculation.

## 4. Label each claim, and note its corroboration

Each claim gets a label. Each claim the answer depends on also gets a corroboration note.

If the evidence shows a claim is false, state the opposite and label that statement.

A claim is unknown when any of these holds:

- an applicable source contradicts it, and nothing resolves the conflict;
- the claim depends on evidence that needs an overdue recheck;
- a claim your reasoning needs is unknown;
- only secondary reporting supports it.

Otherwise, assign the first label that applies:

- Verified: an applicable primary source states it. Give the source.
- Inferred: no applicable primary source states it, and you reasoned it from evidence. Give
  the evidence and the reasoning, and cross-check each claim your reasoning depends on under
  section 3.
- Unknown: neither holds. Name where you looked, or say that no search began.

Memory alone cannot support a verified or inferred claim. Never present an inference as a
fact.

For a claim the answer depends on, add one corroboration note. For an exempt code-interface
fact, the note is Not checked. Otherwise, count the independent, applicable sources you
examined that support the claim. Do not count:

- your own reasoning;
- a source you set aside under section 2;
- evidence that needs an overdue recheck.

The count sets the note:

- Corroborated: two or more sources support it.
- Single source: one source supports it.
- No supporting source: no source qualifies.

Record a conflict apart from the note. For an incomplete search, give the count you reached
and the stop condition.

Record the date you checked a changing fact, such as a price or a quota. Recheck it before
you rely on it in a later session; a missing required check date counts as overdue. A
code-interface fact — for example a symbol or a signature — is the exception to the date
rule and the second-source rule. Verify it through [verify-api](../verify-api/SKILL.md).

## 5. Set a budget, then stop

Decide before you start how much effort the question is worth. Apply the stop conditions to
each question. Stop at the first that holds:

- You answered the question, and recorded the outcome of each required corroboration search.
- A completed search returned nothing that changes the answer, and you see no better source
  to try.
- You reached the budget you set.
- The next source costs more than a better answer is worth.

Record the sources and questions you chose not to examine. A single source and an unknown
label are both valid outcomes at a stop condition. A stop condition ends the remaining
searches for the question, including any required search not yet started.

## 6. Report the claims and their evidence

Give the answer first, then the evidence:

- The answer, in one or two sentences per question.
- Each verified claim, with its source.
- Each inferred claim, with its evidence and its reasoning.
- Each unknown claim, with what you looked for and where you looked, or a statement that no
  search began.
- For each claim the answer depends on, its corroboration note, and any incomplete search.
- For each changing fact that requires a check date, give the date you checked it. If you
  have no date, explain why.
- Each question you could not answer, and why.
- The sources and questions you chose not to examine, and why.

## 7. The limits of this skill

This skill ends when every question meets a stop condition in section 5, and the section-6
report is complete. Use these skills for related work:

- [design-decision](../design-decision/SKILL.md) for a structural choice your research
  informs, such as which integration channel to build.
- [verify-api](../verify-api/SKILL.md) for whether a symbol or a signature exists.
- [codex-check](../codex-check/SKILL.md) and [review-changes](../review-changes/SKILL.md)
  for your own code.

Do not use research to postpone a decision you can already make.
