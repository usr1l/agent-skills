# How the comparison works

[Overview](README.md) · [Requests and plans](cases.md) · [Planning findings](planning.md) · [Code and tests](coding.md)

## The question

When the same coding agent gets the same request, does invoking [Engineering Planning v0.2.0](https://github.com/usr1l/agent-skills/blob/v0.2.0/skills/engineering-planning/SKILL.md) improve its plan? A separate experiment asks whether passing the resulting plan to a fresh coding agent improves a tested implementation.

## Planning

Each category contains 20 fictional requests in intended order of increasing complexity. Odd levels reproduce the [previous study's 70 requests](https://github.com/usr1l/agent-skills/blob/v0.2.0/benchmarks/v0.2.0/README.md#all-70-cases). Even levels add 70 more. All plans and assessments were generated afresh. Individual levels vary in subject and constraints. Complexity is a way of organizing this sample.

A fresh `gpt-6.3-astra` session at medium effort wrote each response using Codex CLI 0.179.0. Authors ran one at a time, with both plans for one request completed before the next request. The raw session had an empty project. The guided session had the released skill and an instruction to open it. Both received the same original request, could ask a necessary question and could request one fresh read-only review. The project was otherwise self-contained. Neither saw any assessment, expected answer, previous attempt or implementation. They had no permission to implement, experiment, search the web or modify the project.

The runner used isolated homes and disabled personal configuration, memory, plugins, apps and web search. The release and request assignments were fixed locally before generation. Seed 20261230 balanced which condition went first and which was shown as A within each category and request source. Earlier prompts may reflect what the authors of the skill already knew. Separate results for the new requests help check this limitation.

## What counted as a better answer

Two new model sessions read each pair. They received the request, a short case note describing what to check and the two responses labeled A and B. The request took priority over the note. The first reader used `gpt-6.2-astra`. The second used `gpt-6.3-astra` with the order reversed. Both ran at medium effort. We masked explicit mentions of the skill and local filesystem provenance. Length, headings and writing style remained visible, so a reader might still infer the condition.

Each reader checked four things.

- **Focus** covers the requested scope, format and constraints.
- **Usefulness** asks whether the next action or decision is concrete and feasible.
- **Coverage** asks whether the plan deals with the requested outcomes and consequential failure cases.
- **Accuracy** checks factual claims, examples and assumptions against the supplied evidence.

Each dimension receives met, partial or miss. **Ready** means usable as requested. **Revise** calls for a specific local correction. **Rework** calls for a change of direction. A justified pause or a conditional plan can be ready. A tie means the reader found no meaningful difference for the user. Two ready plans may still differ in value. Neither length nor matching a template earns credit.

The first reader defines the main result. The second checks how sensitive it is to a different model and presentation order. These changes occur together, so their separate effects cannot be estimated. The second reader shares the author's model family. The model assessments are fallible, even where they agree. We retained disagreements. [Each case](cases.md) shows the actual responses, reasons and proposed corrections.

## Interpreting the numbers

Count each request once in the main comparison. Subtract raw preferences from guided preferences and divide by all 140 requests to measure the net preference in percentage points. Use the same calculation for the difference in readiness, counting the pairs where only one response was ready. The descriptive 95% intervals resample whole pairs within each category 10,000 times with seed 37751. The two-sided exact sign test compares the two directions among non-ties only. Prompt selection and correlated model behavior limit what any of these numbers say about future users. Category and difficulty breakdowns are descriptive.

Word counts use whitespace splitting. Times reflect the individual author calls, including tool waits. The CLI reports token counts that can include cache hits and omit work done by a reviewer. These are cost indicators. No dollar estimate or equal compute budget was imposed. One original raw response, N19, completed after its logging wrapper stopped. The recorded final message and completed turn matched. We kept the answer and estimated its duration from local file times. We did not regenerate the plan.

## Follow-up checks

The following estimates stay separate from the 140 main comparisons.

- **Presentation order.** After seeing different readiness gaps in the two halves of the main study, we repeated all 140 comparisons using fresh sessions of the primary model. Each saw exactly the input the second reader received, with A and B swapped from the primary reading. Regenerating a rating introduces sampling variation. This extra check cannot isolate the effect on an individual case.
- **Independent review.** On levels 8, 13, 18 and 19 in every category, a fresh guided author planned without review. A new primary reader compared that plan with the raw response, regenerating the raw response without review only if it had delegated. This combines a new sample and a change in review availability.
- **Length.** On levels 13 and 16, both conditions received the same 300-word maximum. Both were regenerated. The judges received word counts. Exceeding the cap did not trigger a retry. A word cap changes the request and can still leave the two answers at different lengths.
- **Response format.** We separately examined requests with a specific word, sentence, line, bullet or paragraph count. This describes one part of focus. It leaves the original verdicts unchanged.
- **Discovery and document use.** An installed-skill check omits the skill name. A separate paired check supplies project guidance and third-party material. See [the additional checks](supplement.md).
- **Editing the skill.** Three independent [wording tests](tuning.md) each compare a one-sentence change with fresh plans generated using the release. These tests followed patterns in early results. Each had separate criteria fixed before generating its first plan.
- **Coding.** The [implementation study](coding.md) reuses seven prespecified planning cases. Three additional maintenance tasks involve actual open-source code. Each new coding agent received the project and request alone or with one previous plan. External checks determined the outcome. Repeated attempts on the same request are related observations.

## Implementation checks

The coding agent saw the original request, a starter project, its public contract and examples. We supplied one of three contexts. The first contained only those materials. The other two included a previous raw or guided plan as advice. All three agents were free to reason through the problem, so the comparison tests the value of handing off a written plan. It cannot compare reasoning with no reasoning.

The same task, coding model and repetition number define a matched group of three attempts. Two models and two repetitions give four groups per task. The order of the three attempts was randomized. Each implementation used a fresh workspace. A single raw and a single guided plan per task were shared across that task's groups. The independent units for judging breadth are seven pilot tasks and three existing-library tasks. The 120 attempts sample those ten tasks.

### The seven pilot tasks

Each pilot used Python 3.10 and the standard library. The checks count shown below combines supplied examples and hidden tests. The last column describes two additional mistakes used to see what the agent's own tests would catch.

| Request | Checks | Examples of what we checked | Faults planted for the separate test exercise |
| --- | ---: | --- | --- |
| [N08](cases/N08.md) | 11 | Signed expense remainders, exact cancellation on refunds, participant IDs | Accept a Boolean amount, distribute a refund with the wrong sign |
| [F12](cases/F12.md) | 11 | Column access before reading, CSV quoting, streaming, recovery from failure | Miss a formula after whitespace, accept a duplicate column |
| [B12](cases/B12.md) | 10 | Partial frames, error timing, bounded memory with large chunks | Reject a legal maximum frame, ignore truncated input |
| [R12](cases/R12.md) | 8 | A helper runs on the merge path, events retain identity, iteration remains lazy | Copy an event, advance a source early |
| [M12](cases/M12.md) | 9 | Exact URL equality, foreign keys, downgrade with edits, rollback on a write error | Reject a repeated migration, replace a null label with an empty string |
| [O12](cases/O12.md) | 9 | Half-open ranges, duplicates, invalid inputs, 100,000 prepared intervals | Accept a Boolean endpoint, collapse repeated intervals |
| [I12](cases/I12.md) | 7 | Dispatch and scan counts, identifiers, multiline records, precise error locations | Trim IDs, count transit as delivery |

The reference solutions passed all 65 checks. Every starter failed at least one. Each of the 14 planted mistakes passed the visible examples and failed at least one hidden check. We kept the starter tests fixed when grading solutions. Tests the agents added could only affect the separate test exercise.

For O12 the median of three timings had to stay below two seconds for each of two inputs, dense and mixed. Input preparation was excluded. The hidden F12 test required under 9 MiB of traced allocations while exporting more than 24 million bytes. B12 had a 2 MiB bound under its large-chunk test. These are checks for the selected datasets on the test machine. They cannot prove asymptotic behavior. The R12 starter already worked, so the tests also traced the running refactor to distinguish an active helper from an unused one.

### Existing code

See [the new assignments and both plans for each library](checks/libraries.md). The requests are hypothetical exercises using MIT-licensed source snapshots. They have no upstream affiliation. Planners could inspect the projects and their constraints. Only the requested runtime or declaration files were substituted into clean snapshots for grading.

- [cachetools 6.2.4](https://github.com/tkem/cachetools/tree/9983ef8bd76758707ab9d197d4bd9fa47b4fb8bd) contributed 220 existing tests. Eight new checks covered resizing, policy order, expiration and failures.
- [more-itertools 10.8.0](https://github.com/more-itertools/more-itertools/tree/8c1a6ef241b51ff055e89219f050ccf4f15f37f6) contributed 859 discovered tests. One was skipped with this interpreter. Nine new checks exercised nested checkpoints, restoring lookahead, object identity and errors.
- [p-limit 7.3.3](https://github.com/sindresorhus/p-limit/tree/4d4ec71803d8736567249c3dde06ea82795ae7c7) ran on Node 22 with [yocto-queue 1.2.2](https://github.com/sindresorhus/yocto-queue/tree/b07eac099753833b29d06c614149904445739776). Two local smoke tests covered existing behavior. Nine new checks covered cancellation and scheduling. A separate strict TypeScript 5.9.3 compilation checked the public interface. The upstream AVA suite was excluded.

All three unmodified releases passed their respective existing behavior checks and failed the new requirements. All three local reference changes passed both. We ran the graded code under Bubblewrap with no network access, read-only project files and temporary scratch space. Each attempt had to pass all applicable checks. The [coding results](coding.md) report full passes and the differences within matched groups.

## Verification and follow-up scoring

The recorded CLI runs used 1,214 distinct top-level conversations and 193 separate reviewer identifiers. These totals include the readers, control comparisons, wording trials and coding agents. All 1,214 had a completed turn. No top-level identifier was shared with a reviewer. The main 280 authors ran in their assigned order. The logs showed no simultaneous planning authors at one-second resolution. In five trial calls a reviewer finished before the author returned the plan without a separate recorded wait operation. Each had a completion event before delivery. The counts exclude the three subsequent test authors.

We checked response and implementation digests, session identifiers and assignments against the saved records. The model names identify what the runner requested. The logs do not independently verify backend model identity. The separate evidence package omits machine paths, local profiles, conversation identifiers and raw event logs. It includes aggregate run checks, prompts, plans, recorded assessments, analysis scripts, snapshots, submissions, tests and replay instructions.

The [coding report](coding.md) distinguishes the original test-count rule from verification by individual test IDs, and the first optional test run from a repeat with writable scratch space. These checks followed the original scores. The fifteen additional library tests were written separately after every submitted implementation had passed the original behavior checks. All three additional test suites rejected the original featureless snapshots and passed on the reference implementations. Each task received the same extra suite in all three conditions. Original grades were preserved.


## Replay the recorded study

[Download the offline comparison](https://github.com/usr1l/agent-skills/releases/download/v0.2.0/engineering-planning-paired-v0.2.0.html) · [Download the full study](https://github.com/usr1l/agent-skills/releases/download/v0.2.0/engineering-planning-paired-v0.2.0.zip) · [Verify downloads](https://github.com/usr1l/agent-skills/releases/download/v0.2.0/engineering-planning-paired-v0.2.0.sha256)

The SHA-256 of the ZIP is `c3debbc29cbb0b9f69a60e04f65e0d4e26247431958ab047b0c5bcc7e719d22c`. Check the download before extracting it. Inside the extracted folder, read `methods/REPRODUCE.md`. Use `python3 methods/replay.py` to check the recorded results and hashes offline. Running generated submissions requires the documented isolation and runtimes. Generating new conversations requires separate credentials and may incur usage charges. The [later case review](findings.md) is separate from the archived scores.
