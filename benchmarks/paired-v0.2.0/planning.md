# What changed in the plans?

[Overview](README.md) · [How it was tested](methods.md) · [All 140 comparisons](cases.md) · [Ratings as CSV](assessments.csv)

The guided plans more often covered the constraints that decide whether work can proceed. **The primary reader judged 133 of 140 guided plans ready to use, compared with 110 raw plans.** Both approaches stayed on task in nearly every case. Guidance took more time and usually produced more text.

## What the two readers decided

A preference means one plan gave the user a meaningful advantage. A tie means comparable value. A plan can be ready even when the other one is preferred.

| Reading | Guided preferred | Tie | Raw preferred | Guided ready | Raw ready |
| --- | ---: | ---: | ---: | ---: | ---: |
| Primary | 58 | 71 | 11 | 133 (95.0%) | 110 (78.6%) |
| Second model, opposite order | 63 | 75 | 2 | 139 (99.3%) | 126 (90.0%) |

The primary reader rated both plans ready on 104 requests, only the guided plan ready on 29, only the raw plan ready on six and neither ready on one. Of the 58 guided preferences, 29 distinguished two usable answers. Neither reader assigned a Rework verdict. All requested corrections were local.

The readers agreed on 100 of 140 preferences. Both favored the guided plan 44 times and the raw plan once. Both called 55 ties. On 36 requests one chose a winner and the other called a tie. They picked opposite winners on [N18](cases/N18.md), [M05](cases/M05.md), [M06](cases/M06.md) and [M07](cases/M07.md).

The primary readiness difference was **16.4 percentage points**, with a descriptive paired 95% interval from 8.6 to 24.3. Net preference was 33.6 points, with an interval from 23.6 to 43.6. The corresponding second-reader estimates were 9.3 points (4.3 to 14.3) and 43.6 points (35.7 to 51.4). The two-sided sign test on non-ties gave p below 0.000001 for preference under both readers, and p of 0.00012 and 0.00098 for readiness. The selected requests and related model judges limit generalization. See [the methods](methods.md).

## Focus, usefulness, coverage and accuracy

Counts below indicate how often each dimension was fully met, out of 140. A plan can have more than one issue.

| Dimension | Primary guided | Primary raw | Second guided | Second raw |
| --- | ---: | ---: | ---: | ---: |
| Focus | 138 | 137 | 140 | 140 |
| Usefulness | 137 | 131 | 140 | 138 |
| Coverage | 140 | 123 | 139 | 127 |
| Accuracy | 136 | 130 | 140 | 136 |

**Coverage is the strongest finding.** The primary reader flagged partial coverage in 17 raw plans. The second flagged 13 raw plans and one guided plan. The ratings assess fit to the supplied facts. A high accuracy score cannot establish that an assumed architecture exists in a live system.

Focus was nearly equal. On the 14 requests with an explicit sentence, bullet, paragraph, line or word count, **both approaches met all 14 counts**. See [the measurements](response-shape.csv). This separate check measures format compliance. A plan can meet a count while missing a requirement.

## Results by category

Every row has 20 different requests. Preference counts are guided, tie and raw. Ready counts show guided and raw.

| Category | Primary guided | Tie | Raw | Ready | Second guided | Tie | Raw | Ready |
| --- | ---: | ---: | ---: | --- | ---: | ---: | ---: | --- |
| New project | 10 | 9 | 1 | 20 / 18 | 10 | 10 | 0 | 20 / 19 |
| Feature | 8 | 10 | 2 | 20 / 16 | 8 | 12 | 0 | 20 / 20 |
| Bug fix | 7 | 11 | 2 | 19 / 18 | 6 | 13 | 1 | 19 / 19 |
| Refactor | 6 | 13 | 1 | 20 / 17 | 3 | 17 | 0 | 20 / 18 |
| Migration | 9 | 8 | 3 | 17 / 13 | 15 | 4 | 1 | 20 / 14 |
| Optimization | 6 | 13 | 1 | 18 / 15 | 12 | 8 | 0 | 20 / 17 |
| Investigation | 12 | 7 | 1 | 19 / 13 | 9 | 11 | 0 | 20 / 19 |

The direction was the same across categories. The size varied with the reader. On refactoring, the second reader called 17 ties. On migrations, three guided answers were the primary reader's choice for revision and the second reader's preferred answer. Category rankings would obscure that disagreement.

## Familiar and new prompts

| Main comparison | Requests | Guided | Tie | Raw | Ready guided | Ready raw |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Earlier requests, fresh answers | 70 | 30 | 32 | 8 | 64 | 53 |
| New requests | 70 | 28 | 39 | 3 | 69 | 57 |
| Levels 1 to 6 | 42 | 12 | 28 | 2 | 40 | 38 |
| Levels 7 to 14 | 56 | 22 | 30 | 4 | 53 | 44 |
| Levels 15 to 20 | 42 | 24 | 13 | 5 | 40 | 28 |

The first two rows and last three rows are two ways of grouping the same requests. The readiness gap grew from two plans at the lower levels to twelve at the highest levels. The second reader also found more guided preferences at higher levels, with 12, 24 and 27 in the three groups. The study cannot assign a universal difficulty score to a new request.

## Examples that explain the ratings

- **[N13, free workshop bookings](cases/N13.md).** Both plans handle duplicate clicks. The guided plan also checks the state of a guest's booking when a reserve request arrives. This prevents a late second click with a new request ID from undoing a cancellation. Both readers preferred the safeguard.
- **[R10, uploader refactor](cases/R10.md).** The user explicitly left cancellation behavior undecided. The raw plan made an agreed cancellation policy a requirement for completion. The guided plan preserved current behavior and let the structural work finish with the policy open.
- **[O12, interval counts](cases/O12.md).** Both plans found the same algorithm and gave a repeatable performance test. Both readers judged the extra differences immaterial.
- **[B13, voucher redemption](cases/B13.md).** Both readers favored raw. The guided plan protected one redemption per customer and voucher, but also promised to reject conflicting reuse of an identifier. A preliminary lookup leaves a race if the same ID is used for different vouchers at once. The raw answer enforced uniqueness for both keys. This is a gap in an additional guarantee, even though the guided plan covered the reported retry.
- **[N18, museum loans](cases/N18.md).** The primary reader preferred allowing two offline receipts to reconcile before requiring curator intervention. The second preferred stronger checks against witnessed movements. The request left room to weigh those priorities differently.
- **[M09, incompatible retention demands](cases/M09.md).** Both answers identified the conflict. The guided author stopped at the skill's entry point and asked which requirement could change. It did not need the outline or the migration guide to do that.

## Cost of the extra guidance

| Measure | Guided | Raw |
| --- | ---: | ---: |
| Total response words | 133,392 | 90,401 |
| Median words | 840.5 | 583 |
| Median elapsed seconds | 56.08 | 21.68 |
| Median reported output tokens | 1,658 | 757 |
| Independent reviews completed | 89 | 0 |

All 140 guided sessions read the entry point. None of the raw sessions did. Both conditions could request one reviewer. All 89 observed reviewer requests completed. The guided plan was longer on 124 requests, at least 50% longer on 53, and used 47.6% more words in total. The median within-request length ratio was 1.38. Of the 16 cases where the guided plan was as short as or shorter than the raw plan, the primary reader preferred it twice, called 13 ties and favored raw once. Length, complexity and additional review are related in these runs. The following checks examine these factors separately.

## How much did presentation order matter?

The original reading showed a large difference between its two halves. When the guided plan was A, 69 guided and 47 raw plans were ready. When the raw plan was A, the counts were 64 and 63. We therefore repeated all 140 judgments with the **same primary model and the opposite order**, keeping both plans, the request and the rubric fixed. Each repeat used a fresh conversation.

| Reading | Guided preferred | Tie | Raw preferred | Guided ready | Raw ready |
| --- | ---: | ---: | ---: | ---: | ---: |
| Primary, original order | 58 | 71 | 11 | 133 | 110 |
| Primary model, reversed | 65 | 70 | 5 | 137 | 108 |

The two readings agreed on 107 requests. Both favored guided in 47, called 57 ties and favored raw in three. Another 27 moved between a preference and a tie. **Six switched winners**, including the three disputed migrations. Across both presentations each of the 140 guided plans appeared first once and second once. The readers marked 138 ready when shown first and 132 when shown second. The equivalent raw counts were 122 and 96. The original model appears sensitive to position, particularly when judging readiness of a raw response. Random model variation can also affect individual cases.

The guided advantage appeared in both complete readings and with the second model. Its precise size and individual wins are less dependable. We kept the original primary result. The [order check](reversed.csv) is additional evidence on the same 140 requests.

## Would the skill help without an extra reviewer?

On 28 preselected requests, new guided authors worked without independent review. The raw authors had used no reviewers, so the comparison reused their responses. Fresh judges reassessed the pairs.

| Workflow on these 28 requests | Guided preferred | Tie | Raw preferred | Ready guided | Ready raw | Median guided time |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Review available, used on 24 | 12 | 13 | 3 | 26 | 21 | 73.54 s |
| Review disabled | 9 | 17 | 2 | 26 | 22 | 47.16 s |

The no-review comparison still leaned toward guided planning. A reviewer may be useful for selected decisions, but this small check cannot establish the incremental effect. It changes both the guided draft and the rating. Even the same raw responses received a slightly different ready count. The median raw planning time was 28.63 seconds.

## What happens with a 300-word limit?

[Read all 14 capped comparisons](checks/length.md) · [Word counts and ratings](length.csv) · [Wording trials](tuning.md)

We added the same 300-word maximum to two substantial requests from every category, levels 13 and 16. We then generated new plans and gave both readers the actual word counts. The user specified that headings and list markers count.

| Primary reading | Requests | Guided preferred | Tie | Raw preferred | Ready guided | Ready raw |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Original requests | 14 | 10 | 2 | 2 | 13 | 8 |
| With the limit | 14 | 5 | 5 | 4 | 9 | 9 |
| Both fit, subset of the line above | 8 | 3 | 5 | 0 | 8 | 5 |

Both readers chose the same winner or tie on all 14 capped requests. The second marked nine guided and ten raw answers ready. Guided plans used 63% more words in total on these original requests and 3% more with the cap.

**Nine guided and twelve raw answers met the limit.** Five guided plans exceeded it by 1, 2, 5, 5 and 11 words. Two raw plans exceeded it by 1 and 4. In four cases only the guided plan exceeded the limit, and both readers preferred the raw answer every time. On WB16 both plans ran over. Both readers preferred the guided safeguard against running two jobs at once, while asking for a shorter reply.

The severity labels sometimes exaggerate the necessary fix. One reader assigned Rework to a 302-word plan and the other to a 311-word plan. Both proposed simple cuts. We kept the recorded ratings. The overrun is a real format error, and the underlying engineering decision can still be useful.

The original readiness advantage disappeared on this small set under a strict cap. Where both plans fit, the guided answer sometimes preserved a useful distinction, such as tracking deletes during an initial migration backfill in WM16. Restricting attention to the eight successes would hide the format failures. Changing the request and generating new answers also prevents us from isolating the effect of answer length.
