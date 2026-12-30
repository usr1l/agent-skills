# Did a small edit improve the skill?

[Overview](README.md) · [Planning comparison](planning.md) · [Methods](methods.md)

The main comparison used the released v0.2.0 files throughout. We tested three potential changes separately. For each request a fresh author used the release and a different fresh author used the release with one sentence added. Each reader saw both answers without version labels. The second reader saw them in reverse order. These comparisons test possible improvements to the skill. They do not affect the raw-agent comparison.

Each experiment had a decision rule before its first plan. A gain needed to extend beyond the examples that prompted the change and preserve useful decisions. There was no retry for an unfavorable result. Counts are small, selected and sensitive to model variation. A rejected change can still have helped individual answers.

## 1. Reduce repetition in long plans

[21 requests, plans and reasons](checks/concision.md) · [Scores and word counts](tuning.csv)

The proposed addition to `references/PLANS.md` was as follows.

> When the format allows, lead with the decision or next action the user needs and explain each safeguard once, referring back where a later step or check depends on it.

The original study identified some longer guided plans where neither reader saw a meaningful advantage. We selected seven of those requests, added seven routine cases at level 7 and wrote seven new cases. Both versions wrote new plans. The target was a median reduction of at least 15% on the selected cases and 10% on the new ones, with at least half the plans shorter in each group. Both readers also had to favor the edit more often overall, with no loss of readiness or net preference on new requests.

| Sample | Shorter | Median reduction | Primary preference, edit / tie / release | Second preference, edit / tie / release |
| --- | ---: | ---: | ---: | ---: |
| Longer cases | 6 of 7 | 13.3% | 0 / 5 / 2 | 1 / 6 / 0 |
| Routine cases | 5 of 7 | 17.1% | 1 / 5 / 1 | 0 / 6 / 1 |
| New cases | 6 of 7 | 8.0% | 1 / 6 / 0 | 0 / 7 / 0 |
| All | 17 of 21 | 13.3% | 2 / 16 / 3 | 1 / 19 / 1 |

The primary reader marked 19 edited plans ready and all 21 release plans ready. The second reader marked all 42 plans ready. Both preferred the release on N07 because it let a cook manually select ingredient lines when section detection failed. The primary reader preferred the edit on TI because it gave the meeting a verified lower bound while reconciliation was still open.

The two primary revisions were debatable. In M11 the shorter answer required the partner to support single-part names for a complete launch even if investigation found that nobody needed the exception. In R18 it could delay a refactor over a pre-existing catalog limitation. The second reader found both answers usable on each of these cases.

**Decision.** Leave the shared outline unchanged. Most plans were shorter, but both length targets were missed and neither reader showed an overall preference for the edit. The sample does not establish that brevity caused either revision.

## 2. Explain what a migration assumption changes

[12 requests, plans and reasons](checks/migration.md) · [Ratings](migration.csv)

A disagreement about three migrations motivated an addition to `references/types/MIGRATION.md`.

> When a proposed cutover or retirement condition depends on an unconfirmed assumption, say how the decision changes if the assumption proves false.

We used the three disputed requests, three controls and six new requests. Both readers had to prefer the edit more often overall and on the six new requests, with no net loss on the disputed cases, no lower overall readiness and no important condition weakened.

| Reader | Edit preferred | Tie | Release preferred | Ready with edit | Ready with release |
| --- | ---: | ---: | ---: | ---: | ---: |
| Primary | 1 | 11 | 0 | 12 | 11 |
| Second | 2 | 9 | 1 | 12 | 11 |

Both readers preferred the edit on TX1. The user wanted timer presets in seconds and had no evidence that anyone still used an old importer. The edited plan allowed the team to isolate the new file and preserve old imports while checking actual compatibility. The release plan could hold up the migration until someone formally retired a tool that might already be unused.

On TX2 the second reader preferred the release plan's instructions for queuing and replaying writes and checking old receipt links while DNS caches expired. That reader also favored the edit on the original M06 because it explained how to track changes during an image transfer. The primary reader tied both of those cases.

All controls tied. Both versions paused for a decision on irreversible erasure versus exact recovery in M09. The release author did this using only the entry point. Both rejected an impossible promise to undo multi-guest bookings in a system that can hold only one guest in M20.

**Decision.** Keep the migration guide unchanged. The edit produced a useful option on TX1 and gained one ready answer per reader. On the six new requests the second reader recorded one win each and four ties. That falls short of the preset test for consistent improvement.

## 3. Stay within explicit word limits

[24 requests, plans and reasons](checks/limit.md) · [Measured counts and ratings](limit.csv)

The [300-word comparison](planning.md) suggested a narrower problem. In some otherwise usable replies the agent went a few words over the user's limit. The proposed line in `SKILL.md` was as follows.

> For a maximum word count, aim about 10% below it and check the whole reply, including headings and list markers unless the user specifies otherwise.

Both versions generated fresh answers for the 14 capped cases. The seven new requests used limits between 125 and 230 words. Three controls used two sentences, an unresolved policy choice or three bullets. No author saw the other answer. The readers saw measured counts for both plans.

We required at least 19 of 21 replies within the limit and at least three more successes than the release. At least six of the seven new replies needed to fit, with no loss on either capped subset. Both readers had to favor the edit overall on capped tasks, with no readiness loss there or on new requests and no preference deficit on the new requests or controls. We also checked the actual answers for missing safeguards.

| Requests | Release within limit | Edit within limit | Primary preference, edit / tie / release | Second preference, edit / tie / release |
| --- | ---: | ---: | ---: | ---: |
| Repeated at 300 words | 11 of 14 | 13 of 14 | 2 / 12 / 0 | 3 / 10 / 1 |
| Seven new limits | 6 of 7 | 7 of 7 | 1 / 6 / 0 | 2 / 5 / 0 |
| All capped | 17 of 21 | 20 of 21 | 3 / 18 / 0 | 5 / 15 / 1 |
| Other formats | N/A | N/A | 0 / 3 / 0 | 0 / 3 / 0 |

The primary reader marked 20 edited and 17 release plans ready on the capped requests. The second marked 20 and 16 ready. Every control was ready with both versions. Both used 18 completed independent reviews across the 24 requests.

The edit brought WB13, WB16 and VR under their limits. VR also compared the order of warnings and writes, useful when two separate output comparisons could miss a change in timing. WN13 still reached 305 words against a maximum of 300. On WO16 one reader preferred the release's explicit fleet-cost treatment of ineligible devices and cumulative retry limit. Both readers still rated the edited plan ready. It retained the fallback, retry budget, disk bound and freshness checks.

**Decision.** Keep this sentence in the local candidate only. The change met all preset conditions. It is a modest result based on three additional successes. The original release itself moved from nine to eleven successes when the same 14 requests were regenerated. A planning instruction cannot guarantee exact counting. The 140 main comparisons and coding runs still describe v0.2.0.
