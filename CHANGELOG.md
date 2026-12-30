# Change history

## Unreleased

A maximum word count now prompts the agent to aim about 10% below it and check the full response. The [separate wording trial](benchmarks/paired-v0.2.0/tuning.md) met 20 of 21 limits with that instruction and 17 of 21 without it. One answer still exceeded its cap. This change came after the 140-pair study. The tagged downloads still contain the measured v0.2.0 skill.

## 2026-12-30 · v0.2.0 benchmark checkpoint

- Published the [paired benchmark](benchmarks/paired-v0.2.0/README.md) against the unchanged [v0.2.0 files](https://github.com/usr1l/agent-skills/tree/v0.2.0/skills/engineering-planning). Every one of the seven categories has 20 requests. The two conditions produced 280 primary plans.
- The main AI evaluator rated 133 guided and 110 ordinary plans ready. The guided workflow used more time, words and independent reviews. All three coding conditions passed 40 of 40 attempts on the ten selected tasks.
- Recorded [gaps in the tests](benchmarks/paired-v0.2.0/findings.md), the [grader corrections](benchmarks/paired-v0.2.0/coding.md) and [three wording trials](benchmarks/paired-v0.2.0/tuning.md). The original grades remain available.
- Added the paired data, offline reader and separate checksums to the existing release. The original tag and downloadable skill packages are unchanged.

## v0.2.0

[Release](https://github.com/usr1l/agent-skills/releases/tag/v0.2.0) · [First benchmark](benchmarks/v0.2.0/README.md)

Published seven planning guides, shared planning and review instructions, and 70 worked examples. Seven comparisons with the preceding five-section format favored this version. The comparison used different review processes.
