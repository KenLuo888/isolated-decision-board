---
name: isolated-decision-board
description: Three-phase decision board for expensive, irreversible, or contested decisions - isolated diverging sub-sessions, structured convergence, and an independent verdict, with falsifiable predictions and a calibration ledger. Built for multi-agent setups (OpenClaw); falls back to Quick Board where isolated sub-sessions are unavailable.
---

# Isolated Decision Board

A decision procedure that tries to raise **decision quality**, not meeting efficiency.
Core bet: real isolation (separate contexts that never see each other) plus falsifiable
outputs beats one long answer from one context.

## When to use

Use only if at least one of these is true; otherwise decide alone and move on:
1. **Money**: one-off spend > the threshold you set (e.g. ¥500), or a recurring monthly change.
2. **Irreversible**: publishing, pricing, shipping, deleting production data, changing
   domains/certs/accounts, or anything that cannot be undone in 10 minutes without harm.
3. **Real disagreement**: two or more defensible positions held by different parties.

**False-disagreement check**: if option A is "do the cheap thing now" and option B is
"gather more information", they can be serial, cost nothing, and reverse in 10 minutes.
That is not a disagreement - just do A.

## Risk tiers

- **Quick Board**: reversible, low cost, but you still want a second opinion.
  Single thread, fill the output format below, at most one page, no sub-sessions.
- **Full Board**: any trigger above fires. Run the three phases.

## Phase 1 - Diverge (isolated)

- Write the brief to `decisions/<date>-<slug>/brief.md`: problem, constraints, known
  facts, what must be answered. **No opinions from the moderator.**
- Spawn **3 isolated sub-sessions** (no shared history), each with only the brief and
  one perspective card: cost/efficiency, user growth, risk/compliance.
  - Instruct them: do not read other files, do not talk to anyone, answer directly.
  - Output ≤ 600 words: one-sentence conclusion / three reasons with evidence /
    biggest uncertainty / where I could be wrong.
- Wait for all three (`agents_wait`), **then** persist them as `a.md`, `b.md`, `c.md`.
  Nothing is written before all return (prevents peeking).

If the tool has **no isolated sub-sessions** (e.g. a single-context skill runner):
declare that isolation is unavailable and downgrade to Quick Board or sequential
single-context role prompts, and say so in the output. Do not pretend isolation happened.

## Phase 2 - Converge (moderator)

- Three columns: consensus / disagreement / evidence gaps.
- Tag every claim: **fact / assumption / guess / opinion** (facts need a source).
- Conflict map: who claims what, with what evidence, one-line rebuttal.
- Hard disagreement → spawn at most **one** devil's advocate sub-session defending the
  losing option; alternatively have it attack the single most critical assumption.
- Write `convergence.md`.

## Phase 3 - Verdict (someone else)

- Judge ≠ author: code → test/CI gate; cloud → ops owner; business → an independent
  sub-session scoring against the brief; irreversible → the human owner.
- Write `verdict.md`: accept / amend / reject + reasons.
- Backfill `actual.md` 30 days later: what happened vs what was predicted.

## Output format (verdict.md and Quick Board)

Verdict first, always:

1. **verdict** - conclusion + conditions + **confidence (high/medium/low + one line why)**
2. **panel** - who sat on the board
3. **independent first judgments** - one line each
4. **assumption check** - fact / assumption / guess / opinion
5. **conflict map** - disagreement × claimant × evidence
6. **risk / pre-mortem** - how this most likely fails
7. **options comparison** - table or decision matrix (may be empty for Quick Board)
8. **silent vote** - each member states before seeing the others
9. **minority report** - strongest dissent + "when it would turn out to be right"
10. **don't do it if… / next test** - kill conditions; smallest next verification
11. optional **decision record** for your knowledge base
12. backfill `actual.md` after 30 days

## Calibration (the part that makes quality verifiable)

- Every verdict carries **2-4 falsifiable predictions**: event + threshold + review date.
- Log it in `decisions/LEDGER.md`: date / decision / verdict / confidence /
  predictions / review date / outcome.
- At review time mark hit / miss / unjudgeable, then check the hit rate per confidence
  tier. Large deviation → adjust the tiers.
- A board without falsifiable predictions is just a longer opinion and does not pass.
- Record "what we did not know": each gap becomes a next test.

## Sub-session prompt template

```
You are an independent perspective reviewer. You only see the brief below.
Do not read any other files. Do not communicate with other sessions.

[brief]
<full brief>

[your perspective] <cost/efficiency | user growth | risk/compliance>
<two or three sentences describing the lens>

Answer (≤600 words):
1. Conclusion (one sentence)
2. Three reasons (each with evidence or source)
3. Biggest uncertainty
4. If I am wrong, where am I most likely wrong
```

## Cost limits
- Per decision: 3 diverging sessions + at most 1 devil's advocate, one round each.
- Routine work (checks, bug fixes, copy edits) never runs this.

## Changelog
- v1.0 (2026-12-15) - frozen. Added output format, risk tiers, false-disagreement
  check, falsifiable predictions + ledger calibration. First blind evaluation: 42 vs 33.
