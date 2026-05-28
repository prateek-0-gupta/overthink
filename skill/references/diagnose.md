# Diagnose

## Core move

Turn symptoms into competing cause hypotheses. Find what evidence distinguishes them.

Use `verify` when claims, logs, tests, sources need checking.

## Build diagnostic frame

Clarify:

- expected behavior
- observed behavior
- difference
- first bad case, last good case (if known)
- recent changes
- scope: who, where, when, how often
- dependencies, environment, inputs, state, timing, interfaces
- what already tried

## Generate hypotheses

Prefer several competing mechanisms over one confident story.

Hypothesis families:

- state mismatch
- boundary/off-by-one case
- environment/version mismatch
- timing, race, ordering, caching
- hidden dependency
- invalid assumption about input/user/system/service
- measurement or observation error
- interaction between individually harmless parts

## Discriminate

For each plausible cause:

- What observe if true?
- What rule it out?
- What separates from nearest alternative?
- Cheapest check that changes confidence?
- Would fix remove cause or just mask symptom?

When hypothesis needs external evidence, use `verify` not internal reasoning.

## Fail checks

Watch for:

- explaining symptom with renamed symptom
- anchoring on first plausible cause
- ignoring base rates, recent changes, environment
- correlation treated as cause
- proposing fix before naming mechanism
- gathering evidence without knowing what it distinguishes

## Done when

Leading causes, discriminating evidence, next check/fix are clear.

Carry forward: top hypotheses, distinguishing evidence needed, next check or fix.
