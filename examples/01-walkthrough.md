# Walkthrough — a full board

> Composite, illustrative example. Not a transcript of a real decision. Names and
> numbers are made up; the structure and output fields follow `SKILL.md`.

## Brief (excerpt)

**Question**: Should we open-source our internal decision-board skill now, or wait until
it has more usage data?

**Known facts**: skill is one markdown file + templates; no personal data; 1 blind
evaluation (42 vs 33) from one decision; competing skills exist on GitHub (top ~20 stars).

**Constraints**: no budget; must not leak internal case material; publishing is public.

**Questions**: publish now / later / never? If now, what must be removed? What is the
strongest reason not to?

## Phase 1 — three isolated perspectives (≤600 words each)

**Cost/efficiency**: Publish now, minimal repo. Cost is a few hours; marginal cost of
being wrong is near zero (can be unpublished, MIT licensed). But do not invest in
promotion until the repo has one clean example.

**User growth**: Wait one month and collect 2-3 more boards with outcomes. A single
42:33 data point is not credible to strangers; publishing now with one blip invites
"one benchmark" criticism.

**Risk/compliance**: Public sharing is irreversible in practice (forks, indexes, caches).
Sanitize: no client names, no business cases, no internal paths. Check license of any
quoted third-party material. Also: name collides with an existing commercial
"Decision Board" skill - rename to avoid confusion.

## Phase 2 — convergence

Consensus: only publish a sanitized version; name must change; don't promote heavily
before there is more than one evaluation.
Disagreement: timing. Cost says now, growth says wait a month. 2:1 for "now but minimal"
once risk's conditions are applied.
Evidence gaps: (1) will anyone care — unknown; (2) how the license/name collision is
perceived - unknown.

**Verdict**: publish a minimal, renamed, sanitized repo now; no launch push until
2 more boards have recorded outcomes.

- confidence: medium — hard to know demand, but cost of trying is low
- predictions: (1) within 30 days, at least 1 unsolicited issue/PR or 20+ stars? -> set
  threshold before publishing; (2) no inbound interest by day 30 -> stop promoting
- don't do it if… a legal/license question about reused text is unresolved
- next test: ask 2 people who use agent skills to read the README cold for clarity

## Phase 3 — verdict (independent judge)

Passed with one required change: add the "isolation: partial/none" disclosure to the
output format, so quick boards cannot masquerade as full boards.
