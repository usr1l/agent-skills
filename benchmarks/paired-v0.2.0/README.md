# Does Engineering Planning improve a coding agent's work?

We tested [Engineering Planning v0.2.0](https://github.com/usr1l/agent-skills/releases/tag/v0.2.0) on 140 software requests. Every request went to two fresh sessions of the same agent. One wrote a plan using its normal instructions. The other also used the skill.

**The skill helped the agent cover requirements, especially on complex requests.** Both approaches stayed on task. The extra guidance cost time and words. When separate agents implemented ten tasks, all three conditions passed the same tests. We found no coding advantage in this sample.

[Browse all 140 requests](cases.md) · [Planning findings](planning.md) · [Coding findings](coding.md) · [How we tested](methods.md)

[Download the offline comparison](https://github.com/usr1l/agent-skills/releases/download/v0.2.0/engineering-planning-paired-v0.2.0.html) · [Download the full study](https://github.com/usr1l/agent-skills/releases/download/v0.2.0/engineering-planning-paired-v0.2.0.zip) · [Verify downloads](https://github.com/usr1l/agent-skills/releases/download/v0.2.0/engineering-planning-paired-v0.2.0.sha256)

Use the HTML file to read plans side by side and reveal the ratings. The ZIP includes prompts, ratings, all submitted implementations, tests, controls, upstream licenses and instructions for checking the results. Open `methods/REPRODUCE.md` after extraction. The [follow-up observations](findings.md) in this repository were written after the archive was frozen.

## Models and versions

The tested skill was [v0.2.0 at `5345adc`](https://github.com/usr1l/agent-skills/tree/5345adcb940fd3e76b97f9d1d59648864f35a5a7/skills/engineering-planning). The runner requested medium reasoning effort in Codex CLI 0.179.0 for each role.

| Role | Requested model |
|---|---|
| Both planning conditions | `gpt-6.3-astra` |
| Primary evaluation and order check | `gpt-6.2-astra` |
| Independent evaluation in the opposite order | `gpt-6.3-astra` |
| Implementations, each in a new session | `gpt-6.3-astra` and `gpt-6.2-sol` |

The two planning conditions could each request an independent review. Guided sessions used 89 reviews and the comparison sessions used none. The study measures the entire workflow. It cannot tell us how much of the difference comes from additional review, longer answers or the instructions themselves.

## How much did planning improve?

| Primary evaluator | With skill | Raw |
| --- | ---: | ---: |
| Ready to use | 133 of 140 (95.0%) | 110 of 140 (78.6%) |
| Stayed within scope and format | 138 | 137 |
| Gave useful next steps | 137 | 131 |
| Covered the requirements | 140 | 123 |
| Accurate against the supplied facts | 136 | 130 |
| Ready on the highest six levels per category | 40 of 42 | 28 of 42 |
| Median elapsed time | 56 s | 22 s |
| Median words | 841 | 583 |

The primary reader preferred the guided plan **58** times, called **71** ties and preferred the raw plan **11** times. The second reader recorded 63, 75 and 2. Both judged the guided plans ready more often, with readiness gaps of 16.4 and 9.3 percentage points. Both were AI evaluators. Reversing response order sometimes changed their judgments. [See the order check and disagreements](planning.md).

In the full sample, guided answers used 47.6% more words. Under a separate 300-word cap, the primary reader rated nine plans ready on each side out of 14. The guided replies exceeded the cap five times. The tested release works best here when there is room to explain consequential constraints.

## Compare the actual decisions

- [Workshop bookings](cases/N13.md) shows how a delayed second click could undo a cancellation. Both readers favored the guided plan.
- [Voucher retries](cases/B13.md) shows a race involving reuse of the same identifier. Both readers favored the raw plan.
- [Interval counts](cases/O12.md) shows a tie. Both plans gave the same practical algorithm and a way to measure it.
- [A migration with conflicting requirements](cases/M09.md) shows when a decision from the user is enough to count as a complete answer.

## Did the code change?

We ran the original request alone, with the raw plan and with the guided plan. Two coding models made two independent attempts per condition and task. The seven Python exercises and three open-source library assignments produced **120 implementations**. Each condition passed 40 of 40 after an extra passing documentation test was verified. The written plans did not improve pass rates here. The tests could not separate the approaches at that level.

The coding agents' own tests detected 46, 51 and 52 planted defects out of 56 opportunities. A single test's dependence on an exact error message explains the difference between the two plan conditions. The [coding report](coding.md) shows task selection, the test-count issue, the temporary-directory correction and the cost of planning.

## What we would keep

Three one-sentence changes were tried independently. Only the reminder to leave space below a word maximum met the criteria for retention. It improved compliance from 17 to 20 of 21 capped requests in fresh comparisons. The trials on repetition and migration assumptions did not show a consistent benefit. These are [separate wording experiments](tuning.md). All headline results describe the unchanged release.

We also checked [how the skill handles outside documents and when an installed agent chooses it](supplement.md). The agent selected it for 14 of 14 relevant requests and none of seven nearby tasks. This was a small test with one installed custom skill.

## Inspect the evidence

The seven categories each contain ten requests from the [original study](https://github.com/usr1l/agent-skills/blob/v0.2.0/benchmarks/v0.2.0/README.md) and ten new ones. We generated new plans for all of them. The two studies have different comparison designs. The earlier 70-of-70 result cannot be carried forward as the readiness score of the new plans.

Read the [case index](cases.md) for each prompt, both answers and the reasons for each judgment. The [assessment data](assessments.csv), [reversed readings](reversed.csv), [pilot runs](coding.csv), [verified library results](library-verified.csv) and [test sensitivity data](test-sensitivity.csv) are available as CSV files. The [methods](methods.md) explain the assignment, review and checks.

These are selected engineering scenarios, related AI readers and ten implementation tasks. The findings support a planning aid for reviewing requirements. They cannot guarantee accuracy on a real project, predict productivity for another model or establish a reduction in production bugs.
