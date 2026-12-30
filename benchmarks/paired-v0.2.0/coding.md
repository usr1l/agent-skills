# Did a better plan produce better code?

[Overview](README.md) · [Planning results](planning.md) · [Test design and tasks](methods.md)

**We found no improvement in implementation correctness on these tasks.** Each condition passed all 40 attempts after we checked a test-count warning. The tasks left no room to separate the approaches on pass rate. These results cannot establish how planning affects harder changes or long-term maintenance.

## What the coding agent received

The direct agent received the request and starter project. The raw-plan and guided-plan agents received the same materials plus one earlier plan. They could use or question its advice. A fresh coding session implemented each attempt. All agents could reason, inspect code and add tests. None had the planning skill available during implementation.

We used two models, `gpt-6.3-astra` and `gpt-6.2-sol`, at medium effort. Each model tried each condition twice per task. One planning pair therefore supplied four matched implementation groups. The 120 runs represent **ten distinct engineering tasks**. Each condition had 20 attempts from each model.

| Full passes | Request alone | Raw plan | Guided plan |
| --- | ---: | ---: | ---: |
| Seven Python projects | 28 / 28 | 28 / 28 | 28 / 28 |
| Three existing libraries, after checking test identities | 12 / 12 | 12 / 12 | 12 / 12 |
| Total | 40 / 40 | 40 / 40 | 40 / 40 |

Both models passed 14 of 14 pilot and six of six library attempts per condition. There were no matched groups in which only one approach passed. We kept all attempts. The [pilot records](coding.csv) give the exact checks, timings and file hashes. The [library records](library-verified.csv) show both the original count decisions and the verified results.

## What the passes mean

The pilot used seven preselected requests from the planning study. Both readers had preferred the guided plans for [CSV export](cases/F12.md) and [SQLite migration](cases/M12.md). Only the primary reader preferred it for [the expense splitter](cases/N08.md). The other four comparisons tied for both readers. The implementation checks found no advantage in either group.

- In [the event-log refactor](cases/R12.md), all 12 submissions moved the heap refill into a helper used by the generator. The direct and guided submissions in K12 produced identical module files.
- In [the interval counter](cases/O12.md), all 12 sorted starts and ends separately and explained the resulting complexity. Every three-run median on 100,000 prepared intervals was below 0.08 seconds, far inside the two-second target.
- In [the dispatch audit](cases/I12.md), all 12 documented the limits of what the two extracts could establish. A recorded scan cannot by itself verify delivery to an intended recipient.

For the three [existing-library assignments](checks/libraries.md), both readers had tied all three pairs of plans. All implementations passed the applicable Python, Node or TypeScript checks. The Node tests covered the requested behavior and two existing-use smoke cases. We did not run p-limit's upstream AVA suite.

**Count warning resolved.** The [original count rule](library.csv) recorded 8 of 12 full passes in each condition. Each of the twelve more-itertools submissions introduced one passing documentation test, `more_itertools.more.peekable.checkpoint`. The runner expected 859 tests and discovered 860. We reran all 24 Python library submissions and compared individual test IDs and skip lists against each original library. Every original test was present, the same version-specific test was skipped and the additional examples passed. The count warning affected all three conditions equally.

**Separate follow-up.** After seeing the ceiling, three new test authors each received a library request and its unmodified source, without the plans, submissions or earlier grades. Each wrote five more behavioral tests. The unchanged libraries failed these checks and the references passed. The same 36 library submissions all passed their five extra tests, including interactions between expiration and eviction, nested rollback after a partial read, and cancellation with a shared signal. These [15 follow-up tests](behavior.csv) did not change the original score.

## Did the agents write more useful tests?

We planted two specific defects in a separate reference solution for each pilot task. For example, a framed reader could reject a legal maximum-size payload. We counted a detection only if an added test passed on both the submitted code and the clean reference, then failed on the defective reference. These optional tests had no effect on implementation grades.

| Pilot test measure | Request alone | Raw plan | Guided plan |
| --- | ---: | ---: | ---: |
| Attempts with eligible added tests | 24 / 28 | 28 / 28 | 28 / 28 |
| Detections across all assignments | 46 / 56 | 51 / 56 | 52 / 56 |
| Detections when an eligible suite existed | 46 / 48 | 51 / 56 | 52 / 56 |
| Attempts detecting both defects | 22 | 23 | 24 |

The guided and raw suites detected the same number in 27 of 28 matched groups. The only difference, K24, came from test portability. Both tested Boolean endpoints. The raw test also required an exact error message absent from the reference, so it was ineligible. The guided test checked the exception type. This provides little evidence of better test design. All four attempts without saved additional tests were direct runs of the second coding model.

**Test setup correction.** Our first run made the project the read-only working directory. Sixteen submissions tried to create temporary folders there. The initial detections were 42, 41 and 38 across the three conditions. We repeated the exercise for all 84 submissions with a separate writable working directory, keeping the source read-only and network disabled. The 16 suites ran successfully. Previously eligible detection counts stayed the same. Of 383 added tests passing on their own code, 330 also passed on the reference. Some assumed exact error messages or different CSV header handling. The [test results](test-sensitivity.csv) include both arrangements.

## Time and cost

| Median seconds | Request alone | Raw plan | Guided plan |
| --- | ---: | ---: | ---: |
| Pilot coding | 58.2 | 62.5 | 59.3 |
| Pilot with planning | 58.2 | 80.6 | 93.1 |
| Library coding | 72.4 | 96.7 | 90.2 |
| Library with planning | 72.4 | 145.4 | 154.4 |

The combined rows add each earlier planning duration to the implementation time before taking medians. This estimates the cost of starting from scratch. The runs reused plans, so it would overstate total elapsed time to sum those combined figures. One direct expense-splitter run reported a provider capacity delay and finished after 470.95 seconds. We retained it. Timing includes model and tool waits.

For work like these bounded coding tasks, a separate plan added time without a measured correctness benefit. The planning results support using the skill when a person needs to review scope, trade-offs and safeguards before committing to a change. These exercises cannot establish whether that review prevents mistakes in a real deployment.
