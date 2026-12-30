# Engineering Planning benchmark · v0.2.0

How useful is a plan before anyone writes code? This run tested [Engineering Planning](../../skills/engineering-planning/SKILL.md) on 70 fictional engineering requests. Seven repeat runs used the previous five-section edition. Two more tested word limits, for **79 responses** in all.

[Browse the cases](#all-70-cases) · [Download the searchable report](https://github.com/usr1l/agent-skills/releases/download/v0.2.0/engineering-planning-benchmark.html) · [Download the original records](https://github.com/usr1l/agent-skills/releases/download/v0.2.0/engineering-planning-benchmark-data.zip)

## What the results show

The evaluating agent rated all 70 main responses ready to use for their stated purpose. It gave the same rating to all seven earlier-edition responses. The rating alone leaves little room to distinguish the two editions.

Separate readers preferred v0.2.0 in all seven comparisons without version labels. Their reasons often concerned what to check after a failure. In [case 27](cases/27.md), a retry had charged a customer twice. The new plan also tested whether retrying the repair could credit that customer twice.

The trade-off was length. The seven current responses totaled 6,366 words against 4,111 previously, about 55% more. Six grew. The median across the 70 main responses was 476 words.

Two follow-ups added only a word limit. [Voucher recovery](cases/27.md#shorter-follow-up) went from 1,061 to 493 words with a 550-word cap. [Inventory migration](cases/47.md#shorter-follow-up) went from 1,373 to 777 with an 800-word cap. The evaluator judged that both retained the essential checks. The counts include whitespace-separated Markdown markers.

## Paired comparisons

Each link opens both responses, the original prompt, the main assessments and the reader’s explanation. The two columns of word counts use the same request in each row.

| Case | Previous | v0.2.0 | What mattered to the reader |
| --- | ---: | ---: | --- |
| [07 Workshop bookings](cases/07.md) | 758 | 1,294 | A late retry after cancellation and an out-of-order refresh |
| [17 Review requests](cases/17.md) | 580 | 963 | Revoked access and queued mobile approvals |
| [27 Retried redemption](cases/27.md) | 554 | 1,061 | Preventing a second credit during recovery |
| [37 Streaming parser](cases/37.md) | 449 | 634 | Checking the contract even when both implementations agree |
| [47 Live inventory](cases/47.md) | 818 | 1,373 | Finding offsetting errors that leave balances unchanged |
| [57 Rendering comparison](cases/57.md) | 430 | 396 | Comparing the whole scene under the required power mode |
| [67 Drop in conversion](cases/67.md) | 522 | 645 | Separating customers from attempts and checking group comparability |

## How the run worked

An AI agent wrote ten prompts of increasing difficulty for each planning category and recorded what to check before the run. A fresh agent handled each prompt, one at a time. Each author received the assigned skill edition and the scenario. The authors did not receive the scoring notes. The agent that wrote the scenarios also assessed the answers.

The assessment covered focus, usefulness, coverage and accuracy against the supplied evidence. **Ready** meant the response gave the requester a usable next step. **Revise** meant a specific correction would improve a decision or check. **Rework** meant the approach needed to change. A useful answer could include a request for a decision, as in [case 45](cases/45.md), where two requirements were incompatible.

The seventh prompt in each category was selected in advance for comparison. A fresh AI reader saw the original request and two answers labeled A and B, with the current edition first three times and second four times. Readers could choose either answer or a tie.

## Limits

All writers and evaluators were AI agents from the same model family. The results describe this run. A single comparison per category cannot establish a general win rate. The current edition used independent review for 50 of 70 main responses, including all seven paired cases. The previous edition used self-review in all seven. The comparison cannot isolate the effects of the written guidance, extra review or answer length.

The agents explicitly invoked the skill and worked from self-contained prompts. The exercise did not test automatic skill selection, behavior in real repositories or implementation correctness.

## Inspect the evidence

The [offline report](https://github.com/usr1l/agent-skills/releases/download/v0.2.0/engineering-planning-benchmark.html) supports search and filtering. Its first-person assessments come from the evaluating agent. The [data archive](https://github.com/usr1l/agent-skills/releases/download/v0.2.0/engineering-planning-benchmark-data.zip) includes the original prompts, responses, review notes, scoring rubric, assessments and A/B decisions. The pages below adjust heading levels and links for GitHub. The archive preserves the original wording and Markdown.

## All 70 cases

Within each category, prompts run from level 1 to level 10. The categories group the original requests. A response may take a different route when evidence is missing, as in [case 24](cases/24.md).

### New project

[01 Tea timer](cases/01.md) · [02 Trip packing list](cases/02.md) · [03 Reading log](cases/03.md) · [04 Recipe cards](cases/04.md) · [05 Choir attendance](cases/05.md) · [06 Seed exchange](cases/06.md) · [07 Workshop bookings](cases/07.md) · [08 Mobile field notes](cases/08.md) · [09 Shared exhibit controller](cases/09.md) · [10 Reservation rights](cases/10.md)

### Feature

[11 Show archived](cases/11.md) · [12 Remaining characters](cases/12.md) · [13 Recent filters](cases/13.md) · [14 Local login](cases/14.md) · [15 Undo bulk labels](cases/15.md) · [16 Team export](cases/16.md) · [17 Review requests](cases/17.md) · [18 Time-zone digests](cases/18.md) · [19 Delegated scheduling](cases/19.md) · [20 Partial fulfillment](cases/20.md)

### Bug fix

[21 Zero score](cases/21.md) · [22 Last page](cases/22.md) · [23 Duplicate labels](cases/23.md) · [24 Unreproduced data loss](cases/24.md) · [25 Sort jump](cases/25.md) · [26 Late thumbnail](cases/26.md) · [27 Retried redemption](cases/27.md) · [28 Timezone regression](cases/28.md) · [29 Cross-workspace stale view](cases/29.md) · [30 Replay after failover](cases/30.md)

### Refactor

[31 Repeated trim](cases/31.md) · [32 Invoice formatting](cases/32.md) · [33 Split command](cases/33.md) · [34 Optional field](cases/34.md) · [35 Notification adapters](cases/35.md) · [36 Generated reports](cases/36.md) · [37 Streaming parser](cases/37.md) · [38 REST client facade](cases/38.md) · [39 Transaction boundaries](cases/39.md) · [40 Plugin host](cases/40.md)

### Migration

[41 Rename setting](cases/41.md) · [42 Move templates](cases/42.md) · [43 Convert durations](cases/43.md) · [44 API pagination](cases/44.md) · [45 Conflicting retention](cases/45.md) · [46 Split names](cases/46.md) · [47 Live inventory](cases/47.md) · [48 Media relocation](cases/48.md) · [49 Regional tenants](cases/49.md) · [50 Event schema transition](cases/50.md)

### Optimization

[51 Slow startup](cases/51.md) · [52 Wasted recalculation](cases/52.md) · [53 Search latency](cases/53.md) · [54 Image memory](cases/54.md) · [55 Report query](cases/55.md) · [56 Upload throughput](cases/56.md) · [57 Noisy rendering comparison](cases/57.md) · [58 Worker cost](cases/58.md) · [59 Contention during peaks](cases/59.md) · [60 Telemetry trade-offs](cases/60.md)

### Investigation

[61 Which setting wins](cases/61.md) · [62 Missing badges](cases/62.md) · [63 Missing reports](cases/63.md) · [64 Import feasibility](cases/64.md) · [65 Where is time spent](cases/65.md) · [66 Delivery mismatch](cases/66.md) · [67 Drop in conversion](cases/67.md) · [68 Storage discrepancy](cases/68.md) · [69 Failover gaps](cases/69.md) · [70 Competing explanations](cases/70.md)
