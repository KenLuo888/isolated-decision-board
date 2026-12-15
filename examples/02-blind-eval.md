# Blind evaluation — protocol and first result

## Why

A decision board can feel better because it is longer and more structured. To test
quality, compare **answers**, not process satisfaction.

## Protocol

1. Pick one real pending decision. Write a neutral brief (facts, constraints, questions,
   no moderator opinion).
2. **Arm A (single thread)**: one normal answer from the assistant, no sub-sessions.
3. **Arm B (board)**: 3 isolated perspectives → convergence → (if hard split) 1 devil's
   advocate → board answer.
4. Force both answers into the same four-part shape (conclusion, reasons, biggest
   risk/verification, key assumption) so format cannot dominate.
5. Shuffle them into X and Y (random).
6. Spawn an isolated judge who does not know the mapping and is told: "length is not
   quality, confidence is not correctness". Judge scores 0-10 on five dimensions:
   conclusion clarity, reasoning/evidence strength, risk & uncertainty coverage,
   actionability, resistance to rebuttal. Also names each side's most fatal weakness.

## First result (2026-12-15, sanitized)

- Decision: an internal product-timing call (details omitted).
- Arm B (board) 42 vs Arm A (single thread) 33.
- Judge's main criticism of single thread: ignored a premise in the brief (a channel
  was not yet decided), asserted an unsourced number, no concrete next step.
- Judge's main criticism of the board: attaching the decision to "first settle the
  channel" could slide into procrastination; its stop threshold had no basis.
- What the board added: named the real root of disagreement, raised a privacy leak in
  the draft, gave a pre-committed review date and a 10-minute next test.

## Fairness caveats

- Arm A was a first draft (one generation); Arm B used 3+1 sub-sessions plus
  convergence. Not equal effort.
- The judge saw both answers in the same shape, but the board's fields (confidence,
  predictions, don't-do-it-if) were also folded into the board answer.
- n = 1. One result is an anecdote.

Next time: give the single-thread arm the same number of attempts (best of 3), or use
an identical two-round budget for both.
