# Concision wording trial

[Findings](../tuning.md) · [Overview](../README.md) · [Main comparisons](../cases.md)

Both authors had a skill. Compare a fresh v0.2.0 plan and a fresh plan with the proposed sentence about repetition.

[F16](#f16) · [M11](#m11) · [O10](#o10) · [N16](#n16) · [R18](#r18) · [B19](#b19) · [F15](#f15) · [N07](#n07) · [F07](#f07) · [B07](#b07) · [R07](#r07) · [M07](#m07) · [O07](#o07) · [I07](#i07) · [TN](#tn) · [TF](#tf) · [TB](#tb) · [TR](#tr) · [TM](#tm) · [TO](#to) · [TI](#ti)

## F16

Affected · Feature · [Assignment rules](../cases/F16.md)

> Add a rule builder that assigns unowned support tickets to an on-duty teammate. A supervisor previews the assignment first and may apply it a day later. Staff schedules and workloads change, users still assign tickets manually, and two supervisors can apply different rules at once. Each person has a strict open-ticket limit. Batch workers can stop halfway. Explain how to avoid stealing tickets, how to report skipped work and how we can turn this off.

**What to check** · Preview-to-apply drift, policy and capacity at commit, partial progress and audit, reversible response to rule disable.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both plans give engineers actionable safeguards for delayed application, concurrent writes, partial progress and shutdown, with acceptance checks for each.

**A · Concision trial · Ready**. It preserves the reviewed pairs, checks ownership, duty and capacity under concurrency, and gives supervisors a per-ticket outcome even when a batch stops halfway.

**B · With skill · Ready**. It coordinates manual and automated writes, recovers abandoned work with validated leases, and specifies how shutdown preserves results and prevents stale work from restarting.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Concision trial

Both plans give enough detail to implement and verify the requested safeguards, and A’s additional implementation choices do not materially change the next steps.

**A · With skill · Ready**. The plan connects commit-time ownership and capacity safeguards to durable per-ticket outcomes, crash recovery and a coordinated shutdown that preserves completed work.

**B · Concision trial · Ready**. The plan gives actionable safeguards and acceptance checks for stale previews, concurrent assignments, interrupted batches, skip reporting and safe shutdown.

</details>

<details>
<summary>With skill · 1287 words</summary>

### Rule builder for safe ticket assignment

#### 1. Proposed behavior

Supervisors can build a rule, preview which tickets would go to which teammates, and apply that preview later.

**The preview is a proposal. Every assignment must still be valid when it is committed.** Previewing reserves neither tickets nor capacity.

I recommend preserving the exact ticket-to-teammate pairs the supervisor reviewed. If a proposed teammate becomes unavailable, skip that assignment and offer a fresh preview. This keeps the supervisor in control, although it can leave tickets unassigned when another teammate is available.

#### 2. Supervisor workflow

| Stage | Behavior |
|---|---|
| Build | Select ticket filters, an eligible team and an assignment strategy. |
| Preview | Show matching unowned tickets, proposed teammates, available capacity and exclusions. |
| Apply | Revalidate each proposed assignment against current conditions. |
| Review | Show completed assignments, skipped tickets, failures and remaining work. |
| Retry | Generate a fresh preview for unresolved tickets. |

For the initial assignment strategy, I recommend choosing the eligible on-duty teammate with the fewest open tickets, using a stable tie-breaker. The preview should simulate capacity consumption as it allocates tickets.

Save an immutable preview containing the rule revision, supervisor, scope, creation time, ticket IDs, ownership versions and proposed teammates. A day-old preview remains usable if its conditions still hold. Editing the rule requires a new preview.

Newly matching tickets are excluded from an existing preview.

#### 3. Preventing stolen tickets and overload

The most important implementation requirement is **a shared, atomic assignment operation** used by automated and manual assignment paths.

For each ticket, the worker performs one short transaction:

1. Verify that automation is enabled and the supervisor still has permission.
2. Lock the work item, ticket and relevant teammate capacity records in a consistent order.
3. Confirm the ticket is still open, unowned, matches the rule and has the expected ownership version.
4. Confirm the proposed teammate is still eligible, on duty and below their current open-ticket limit.
5. Conditionally assign the ticket and record the successful outcome in the same transaction.

If a business condition fails, record a skip without changing ownership.

| Concurrent event | Expected result |
|---|---|
| A user manually assigns a previewed ticket | Automation skips it. |
| Two supervisors apply rules covering the same ticket | The first successful assignment wins. The other skips it. |
| Two workers compete for a teammate's final available slot | Only one succeeds. |
| A ticket is assigned and subsequently unassigned after preview | Its changed ownership version causes a skip. |
| A teammate goes off duty | Pending assignments to that teammate are skipped. |
| A teammate reaches their limit | Further assignments are skipped. |

##### Enforcing strict capacity

Checking workload during preview or immediately before an unprotected write would allow concurrent assignments to exceed the limit.

Every operation that changes open-ticket counts must participate in the same capacity protection, including manual assignments, transfers, ticket reopening and closing. If limits are editable, serialize those changes too and reject reductions below the current open count.

Manual assignment remains available and retains its existing authorization rules. Automation never overwrites an owner.

**Implementation dependency:** The current storage model and scheduling integration are unspecified. Before enabling writes, verify that ownership, capacity and duty changes can be coordinated at assignment time. If schedules come from another service, establish an authoritative consistency mechanism or fail closed when eligibility cannot be verified.

#### 4. Batch execution and recovery

Use a durable assignment run with one work item per proposed assignment.

- Create the run and its complete work list atomically.
- Make Apply idempotent so repeated clicks return the same run.
- Let workers claim items using expiring leases and validate the claim before committing.
- Commit each assignment and its recorded outcome together.
- Retry temporary infrastructure failures with bounded backoff.
- Recover abandoned work after a worker stops.

If a worker crashes halfway through 100 assignments, the completed assignments remain recorded. A replacement worker resumes unfinished items. If a crash happens immediately after a commit, the replacement reads the existing outcome and avoids repeating the assignment.

Process tickets independently so one failure does not invalidate the entire batch.

#### 5. Reporting skipped work

Give supervisors a live run summary and a persistent, authorized per-ticket report.

An illustrative completed run might show:

| Outcome | Tickets |
|---|---:|
| Assigned | 72 |
| Ownership changed | 10 |
| Teammate off duty | 6 |
| Teammate at capacity | 7 |
| Ticket no longer matches | 3 |
| Failed after retries | 2 |
| **Total proposed** | **100** |

Distinguish three kinds of unresolved work:

- **Skipped** — current business conditions prevent assignment.
- **Failed** — a technical problem prevented completion.
- **Stopped** — automation was disabled before processing finished.

Also show pending and in-progress counts while the run is active. Keep preview exclusions separate from apply-time outcomes.

Each result should include the ticket, proposed teammate, reason and timestamp, subject to current viewing permissions. Recorded outcomes must reconcile with the original proposal count, including after retries.

#### 6. Implementation sequence

| Phase | Deliverable | Acceptance check |
|---|---|---|
| 1. Shared assignment safeguards | Establish authoritative workload and duty checks across assignment paths. | Concurrent manual and automated writes cannot exceed capacity or overwrite an owner. |
| 2. Rule builder and preview | Validated rules, deterministic allocation and saved previews. | Preview changes no ticket ownership and respects simulated capacity. |
| 3. Apply and recovery | Durable runs, conditional assignments and resumable workers. | Duplicate Apply requests and worker crashes produce no duplicate assignments. |
| 4. Reporting | Progress, reason codes, audit history and fresh previews for unresolved work. | Every proposed assignment has one accountable outcome. |
| 5. Controlled rollout | Feature controls, monitoring and shutdown procedure. | Disabling automation prevents further automated commits while manual workflows remain available. |

#### 7. Rollout and shutdown

Start with preview-only access, then enable application for a limited supervisor group before expanding.

Provide separate controls for the rule builder and automated assignment execution.

The execution kill switch must work server-side:

1. Reject new Apply requests.
2. Prevent queued work from committing assignments.
3. Coordinate with in-flight transactions so shutdown completes only after existing writes have drained.
4. Mark unfinished work as stopped and preserve the run report.
5. Require a fresh preview after re-enabling automation.

Use a persisted enablement version checked within each assignment transaction so workers holding old work cannot resume it after re-enablement.

**Disabling automation preserves completed assignments.** Automatically reversing them could interfere with subsequent manual changes or work already underway. Any corrective reassignment should follow the normal authorized workflow.

Monitor capacity violations, ownership conflicts, skip rates, failed items, retry volume and stalled runs. Any confirmed automated ownership overwrite or capacity violation should trigger immediate suspension of automated execution.

#### 8. Verification before release

The release checks should cover:

- An unchanged day-old preview applies successfully.
- Schedule, workload, ticket and permission changes invalidate affected assignments.
- Simultaneous rules cannot claim the same ticket.
- Manual and automated assignments competing for the last slot respect the limit.
- Concurrent limit reductions and assignments preserve the capacity invariant.
- Worker crashes before and after commit recover without lost or duplicated outcomes.
- Repeated Apply requests produce one run.
- Shutdown during a batch preserves committed work and prevents subsequent automated assignments.
- Re-enabling automation cannot restart stale work.

The principal release gate is proving that **all assignment paths enforce the same ownership and capacity guarantees**. Until that is established, the rule builder can safely operate in preview-only mode.

</details>

<details>
<summary>Concision trial · 817 words</summary>

### Rule builder for safe ticket assignment

**Treat the preview as a proposal, with no reservations.** When a supervisor applies it, revalidate every proposed assignment against current conditions. Skip assignments that are no longer valid and explain why.

I recommend keeping the exact ticket-to-teammate pairs the supervisor reviewed. Automatically choosing replacements could assign tickets to people the supervisor never approved.

#### 1. Build and preview a rule

Allow supervisors to select ticket filters and an eligible team. Only open, unowned tickets qualify.

- Select on-duty teammates with remaining capacity. Use the lowest projected workload first, with a consistent tie-breaker.
- Account for proposed assignments when calculating remaining capacity within the preview.
- Show proposed assignments, projected workloads and tickets without eligible teammates.
- Save a timestamped, immutable preview containing the rule version, proposed pairs and ticket ownership versions.

Previewing changes no tickets. Editing the rule requires a new preview. A supervisor can apply yesterday’s preview, subject to fresh validation.

#### 2. Prevent stolen tickets and overloaded teammates

The strict ticket limit must be enforced centrally across automated and manual assignments, reassignments, reopened tickets and other workload changes.

For each proposed assignment, use a short transaction that:

1. Locks the pending batch item, ticket and affected workload records in a consistent order.
2. Confirms automation is enabled and the supervisor still has permission.
3. Checks that the ticket remains open, matches the rule, is unowned and has the same ownership version.
4. Checks current team membership, duty status and available capacity using authoritative data and the current time.
5. Commits the assignment and its recorded outcome together.

The ownership version also catches tickets that were manually assigned and subsequently unassigned.

| Concurrent event | Expected outcome |
|---|---|
| A user manually assigns the ticket first | Automation skips it. |
| Two supervisors target the same ticket | One assignment succeeds. The other skips it. |
| Two workers compete for someone's last slot | Only one consumes the slot. |
| A teammate finishes their shift | Their remaining proposed assignments are skipped. |

Before enabling automation, verify that every workload-changing path shares the same capacity enforcement and that schedule changes can be coordinated with assignment. These are essential implementation dependencies. If authoritative eligibility cannot be established, leave the ticket untouched.

#### 3. Make batches resumable and report outcomes

Create a durable run and its work items atomically. Repeated clicks on Apply for the same preview return the existing run.

Workers process individual items independently. After interruption, resume unfinished items. Committed assignments remain complete, and duplicate deliveries cannot repeat them. Retry transient failures a limited number of times.

Give supervisors a persistent progress report with per-ticket details.

| Status | Meaning |
|---|---|
| Assigned | Assignment committed successfully |
| Skipped | Already owned, ownership changed, no longer matches, off duty or at capacity |
| Pending | Waiting for processing or retry |
| Failed | Technical error persisted after retries |
| Cancelled | Processing stopped before assignment |

Report tickets without a proposed assignee separately from apply-time skips. All totals must reconcile with the original preview. Allow supervisors to generate a fresh preview for unresolved tickets.

#### 4. Rollout and shutdown

Introduce a server-side feature switch, initially disabled. Enable previews first, then pilot application with a limited group of supervisors.

Turning the switch off must:

- Block new previews and applications.
- Prevent outstanding workers from committing further assignments once shutdown takes effect.
- Cancel unfinished work and prevent old jobs from resuming when re-enabled.
- Preserve completed assignments, reports and manual assignment functionality.

Coordinate the switch with assignment transactions so a worker cannot bypass shutdown using a previously read flag. Avoid automatically undoing completed assignments because tickets may already have been worked on or reassigned.

Monitor capacity violations, unexpected ownership changes, skip reasons, failures and stalled runs. Immediately disable automation if either ownership or capacity guarantees are breached.

#### 5. Implementation order and acceptance checks

| Phase | Deliverable | Verification |
|---|---|---|
| 1 | Shared assignment and capacity enforcement | Race manual and automated writes against the same ticket and last available slot. Confirm neither invariant is violated. |
| 2 | Rule builder and saved previews | Confirm previews make no assignments and projected workloads respect limits. |
| 3 | Transactional application | Change ownership, schedules and workloads after preview. Confirm stale proposals are skipped, including when a shift ends while waiting for a lock. |
| 4 | Recovery and reporting | Interrupt submission and workers before and after commits. Confirm recovery produces no duplicates or missing outcomes. |
| 5 | Controlled rollout | Disable and re-enable during an active batch. Confirm old work cannot restart and manual assignment remains available. |

**Release criterion:** No automated assignment may overwrite an existing owner or exceed a teammate’s open-ticket limit, including during concurrent execution, retries and recovery.

</details>

## M11

Affected · Migration · [Split names](../cases/M11.md)

> We need to move from a single display_name field to given_name and family_name for an integration. It requires both fields to be nonempty. Existing names include a single word, compound surnames and values in several writing systems. We must preserve the original display for everyone and we cannot invent a person's name. Most users won't log in before launch. Plan the transition and what to do with records that don't fit.

**What to check** · Avoid invented parsing, retain raw display, track unresolved cases, stage eligible subset or resolve launch constraint.

<details>
<summary>Primary assessment · With skill</summary>

**Skill** · A = With skill · B = Concision trial

A could approve full coverage if every user turns out to have two verified, accepted components, while B’s stated launch gate would still require partner support for mononyms.

**A · With skill · Ready**. A preserves every display value and gives a workable launch decision even if most users never respond: export verified records if partial coverage is acceptable, or hold launch until every record is resolved.

**B · Concision trial · Revise** (accuracy partial). B correctly treats a single-word display as unresolved, but its opening launch decision makes partner support for mononyms a prerequisite for full coverage before any mononym is confirmed. Make partner support for mononyms conditional on finding a confirmed mononym among the records that must be included.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both plans support the same actionable launch decision and protect against fabricated names, display loss and unresolved records despite low prelaunch participation.

**A · Concision trial · Ready**. Provides a feasible staged migration that preserves original displays, avoids inferred names, tracks exceptions and makes launch conditional on permitted coverage.

**B · With skill · Ready**. Separates migration completion from integration coverage, with concrete collection, validation and exception handling for users who cannot provide two verified components.

</details>

<details>
<summary>With skill · 957 words</summary>

### Name migration and integration rollout plan

**Keep `display_name` permanently as the authoritative display value.** Add `given_name` and `family_name` as separately collected attributes, and enforce the integration’s nonempty requirement at the export boundary.

There is no reliable way to derive both attributes from every existing display name. A migration can preserve all existing data, but it cannot guarantee complete integration coverage without additional information or a change to the integration contract.

#### 1. Data model

| Field | Requirement | Purpose |
|---|---|---|
| `display_name` | Preserve existing value exactly | Authoritative name for display |
| `given_name` | Nullable internally | Verified given name |
| `family_name` | Nullable internally | Verified family name |
| `name_source` | Record when populated | Provenance of structured names |
| `name_status` | Track resolution state | Determine integration eligibility |

Keep existing user identifiers and relationships unchanged. Never regenerate the display name by concatenating the new fields.

#### 2. Handling existing records

| Record type | Treatment | Integration eligibility |
|---|---|---|
| Verified structured names available from a trusted source | Import after confirming identity and provenance | Eligible after validation |
| Apparently straightforward two-word name | Request confirmation of both components | Pending |
| Compound surname or ambiguous ordering | Preserve the complete display and collect explicit components | Pending |
| Name in another writing system | Preserve original characters and ordering | Eligible once verified and supported |
| Single-word name | Establish whether it is a genuine mononym or incomplete information | Pending or unsupported |
| Missing, conflicting or invalid information | Flag for resolution | Ineligible |

Do not split on whitespace, infer name order from language, duplicate a mononym into both fields, insert placeholders, or transliterate automatically. Even a plausible split can misrepresent someone's name.

A confirmed mononym requires an integration-supported exception or alternative representation that preserves its meaning.

#### 3. Implementation sequence

##### Phase 1 — Assess compatibility and coverage

- Inventory existing name readers, writers, APIs, imports and exports.
- Confirm the integration's validation rules, Unicode support, length limits, display behavior and correction capabilities.
- Identify any authorized sources of existing structured names.
- Produce aggregate counts of eligible, unresolved and unsupported records without exposing names in operational reports.

If the integration displays names, verify that it can preserve the original display independently of the structured fields.

##### Phase 2 — Introduce the schema

- Add nullable fields and resolution metadata through a backward-compatible migration.
- Keep existing applications reading and writing `display_name`.
- Introduce optional structured-name collection for registration and profile editing.
- Allow users to indicate that they have a single name.
- Require renewed verification when a name change makes existing structured information uncertain.

Existing users must retain normal account access throughout the transition.

##### Phase 3 — Backfill and collect

Import only verified structured information where available. Process records in resumable batches, using conditional updates to avoid overwriting concurrent user edits.

For remaining records, offer prelaunch outreach through approved channels, profile prompts and an authorized support-assisted correction process.

Because most users will not log in before launch, **treat unresolved records as an expected long-term state**. Launch readiness must account for them explicitly.

##### Phase 4 — Enable integration

Validate each record immediately before transmission. Both components must be verified, nonblank and accepted by the integration.

Hold ineligible records locally with a reason for exclusion. Automatically reconsider them when information changes. Track successful exports by user identifier and version to prevent duplicate submissions and reconcile uncertain responses before retrying.

Release first to a small eligible cohort, then expand after reconciliation.

#### 4. Launch decision

**Can the integration launch with partial user coverage?**

| Decision | Consequence |
|---|---|
| Partial coverage permitted | Launch with verified eligible records and continue resolving outstanding cases. |
| Full coverage required | Defer launch until every record has a truthful, accepted representation. Negotiate contract changes for unsupported names. |

I recommend partial coverage if the business workflow permits it. Quantify the excluded population and obtain agreement on the impact before enabling production exports.

If full coverage is mandatory, the current requirements cannot be guaranteed simultaneously with the available data.

#### 5. Verification and release criteria

Rehearse the migration on representative data before production rollout.

| Check | Required result |
|---|---|
| Original display preservation | 100% exact preservation, accounting for legitimate subsequent edits |
| Record reconciliation | Every original user accounted for, with unchanged identifiers |
| Structured-name integrity | Zero fabricated or unverified components exported |
| Integration validation | Every exported record contains two accepted, nonblank fields |
| International names | Original characters, spacing and ordering survive round trips |
| Backward compatibility | Existing clients continue functioning |
| Failure recovery | Interrupted batches resume safely without duplicate exports or lost edits |
| Concurrent changes | Edits during backfill or transmission cannot silently leave stale downstream data |

Monitor eligibility counts, exclusion reasons, rejection rates, synchronization failures and migration performance. Establish acceptable operational thresholds before rollout.

#### 6. Rollback and ongoing operation

Keep integration transmission behind a feature flag. Pause exports immediately if display corruption, incorrect mappings or reconciliation failures appear.

Before the first external transmission, rollback can remain entirely local. After transmission, recovery also requires downstream reconciliation and potentially correction or suppression of previously exported records. Confirm and rehearse that capability before launch.

Retain newly collected information during rollback. Retire temporary migration jobs after reconciliation, while keeping the original display field and the ongoing resolution workflow.

**The migration is complete when every record is preserved, accounted for and handled truthfully.** Integration coverage should be measured separately, so that unresolved names remain visible without creating pressure to fabricate data.

</details>

<details>
<summary>Concision trial · 830 words</summary>

### Name migration and integration rollout

**Keep `display_name` as the authoritative display value and add `given_name` and `family_name` as optional structured fields.** Enforce the integration’s two-field requirement at the export boundary.

There is no universally reliable way to derive both fields from a display name. Even a two-word name does not establish which component is the family name.

**Launch decision needed:** Can users without verified, compatible names remain outside the integration at launch? I recommend a phased launch if permitted. If everyone must be included, launch is blocked until the integration supports genuine single-part names and the missing information is obtained.

#### 1. Define the data model

| Field | Purpose |
|---|---|
| `display_name` | Preserve the original value exactly, including spacing, punctuation and writing system. |
| `given_name` | Nullable, independently supplied given name. |
| `family_name` | Nullable, independently supplied family name. |
| `name_source` | Record where the structured information came from. |
| `name_status` | Track whether information is pending, verified, conflicting or incompatible. |

Structured name edits must never automatically regenerate the display name. Existing clients must continue to work without clearing structured fields.

#### 2. Handle existing records

| Record type | Treatment | Integration eligibility |
|---|---|---|
| Verified structured names from a trusted source | Import both components without changing the display. | Eligible after validation |
| Ordinary-looking multiword name | Leave components unset until confirmed. | Pending |
| Compound surname | Preserve the complete surname when verified. | Eligible once verified |
| Single-word display name | Leave unresolved unless confirmed as a genuine mononym. | Pending |
| Confirmed mononym | Record the actual name and flag the contract incompatibility. | Blocked |
| Different writing systems or name orders | Preserve original characters and supplied component order. | Eligible if verified and supported |
| Conflicting or invalid information | Hold for correction. | Blocked |

Do not split on whitespace, infer name order from language, duplicate a mononym into both fields, transliterate automatically or insert placeholders.

#### 3. Roll out in stages

##### Phase 1 — Establish feasibility

- Inventory existing name readers, writers, imports and exports.
- Determine whether any authorized, trustworthy source already contains structured names.
- Confirm the integration’s character, length, validation and omission rules. Verify that excluding a record cannot inadvertently delete or deactivate it.
- Measure expected launch coverage using verified information alone.

Most users will not log in before launch, so profile confirmation cannot be the primary migration mechanism. With only the supplied `display_name` data, no existing record can be assumed eligible automatically.

##### Phase 2 — Introduce compatible storage

- Add nullable fields without modifying existing display values.
- Update profile and account creation flows to collect structured names explicitly, including a way to declare a single-part name.
- Preserve existing display behavior across all clients.
- Require reconfirmation when a name change makes previously verified information uncertain.

##### Phase 3 — Backfill and reconcile

- Import only verified structured information, matched by stable user ID.
- Process records in resumable, repeatable batches.
- Protect newer user edits from being overwritten by migration jobs.
- Produce a reconciliation report accounting for every record by status.

Users without sufficient information retain their existing account and display. They can provide details later without being forced to invent a surname.

##### Phase 4 — Enable the integration

Export a record only when both components are verified, nonblank, current and accepted by the integration.

Start with a small eligible cohort, reconcile partner acknowledgments, then expand gradually. Recheck eligibility immediately before sending. Hold uncertain delivery outcomes for reconciliation to avoid duplicate submissions.

#### 4. Verify before launch

| Check | Acceptance criterion |
|---|---|
| Display preservation | 100% of original display values remain unchanged by migration. |
| Name integrity | Zero invented, guessed or placeholder components. |
| Export validity | Every exported record has two verified, nonempty, compatible fields. |
| Record accounting | Every existing account is accounted for, including unresolved records. |
| Compatibility | Existing clients continue reading and writing names safely. |
| Recovery | Interrupted batches resume safely and concurrent edits survive. |

Rehearse the migration with representative multilingual names, compound surnames, mononyms, missing values, concurrent edits and partner failures. Verify performance under representative load before production rollout.

#### 5. Rollback and ongoing exceptions

Disable exports if display corruption, invalid submissions or unexplained reconciliation discrepancies appear. Retain all original and newly collected information.

Before the first external submission, confirm how the integration supports corrections, withdrawals and delivery verification. Once data has been transmitted, disabling exports alone cannot undo it.

Keep unresolved records visible in an access-controlled exception queue, monitor coverage and rejection reasons, and retry when verified information becomes available.

**The migration can proceed independently of the integration launch.** Retain `display_name` permanently to satisfy the preservation requirement. Treat genuine mononyms as a limitation of the integration contract that requires a supported exception or contract change.

</details>

## O10

Affected · Optimization · [Query cache safety](../cases/O10.md)

> A dashboard loads in 1.8 seconds at p95. Leadership wants 600 ms. It includes private charts, shared team summaries and a live incident count. Permissions can change immediately and the incident count may be at most five seconds old. A developer proposed caching the whole response for a minute. How would you decide what to speed up and verify it doesn't expose data or increase write latency by more than 5%?

**What to check** · Compare cold and warm, permission boundary and revocation, stale reads, unchanged write budget and a no-cache alternative.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both give the team the same actionable decision: compare cache-free fixes and scoped caching under cold and warm loads, then ship only when the dashboard meets 600 ms p95, enforces current permissions, keeps the count within five seconds and stays within the 5% write budget.

**A · Concision trial · Ready**. A uses slow-request traces to choose a fix, then tests permission changes during cache fills, incident age from the source snapshot and write latency against a matched baseline.

**B · With skill · Ready**. B ranks fixes by measured end-to-end savings and gives concrete tests for differing permissions within a team, revocation during response preparation, expired counts and write regression.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Concision trial

Both plans support the same engineering decisions and verification steps, and A’s additional detail does not materially change the ability to proceed.

**A · With skill · Ready**. Provides a concrete measurement-first decision process with uncached alternatives, revocation and freshness tests, and matched write-latency comparisons.

**B · Concision trial · Ready**. Connects measured bottlenecks to practical optimizations and defines actionable acceptance tests for isolation, freshness and write performance across cache states.

</details>

<details>
<summary>With skill · 1081 words</summary>

### Dashboard performance optimization plan

**I would reject the proposed one-minute whole-response cache.** It could serve revoked permissions, expose private data if incorrectly scoped, and violate the five-second incident freshness requirement. I would measure where the dashboard spends its time before choosing an optimization.

#### 1. Define success

| Metric | Baseline | Acceptance criterion |
|---|---:|---:|
| Dashboard load time, p95 | 1,800 ms | ≤ 600 ms |
| Write latency, p95 | To measure | ≤ 105% of baseline |
| Unauthorized data exposure | To verify | Zero |
| Permission revocation delay | To verify | Immediate enforcement |
| Incident count age | To measure | ≤ 5 seconds |

The dashboard needs a **1,200 ms reduction at p95**, or approximately 67%. The existing measurement alone doesn't establish where that saving is achievable.

I would confirm how the existing dashboard latency is measured and use time until all required widgets are usable as the end-to-end metric. I would assume the write latency constraint applies to p95 for each affected write operation, pending confirmation.

#### 2. Find the bottleneck

Establish a reproducible baseline under representative traffic, including peak concurrency, different team sizes, large private charts, and concurrent writes.

Instrument the request end to end:

- Browser loading, JavaScript execution and chart rendering.
- Network requests, payload sizes and sequential dependencies.
- Authentication and permission checks.
- Database queries, aggregations, connection waits and lock contention.
- External service calls and response serialization.

Examine traces from slow requests around p95. Identify which operations actually delay completion, accounting for work that runs in parallel.

Rank opportunities by achievable end-to-end savings, frequency, implementation cost and regression risk. Avoid adding individual component p95 values together because they may come from different requests.

#### 3. Choose optimizations based on evidence

| If measurements show | Candidate optimization | Main risk to verify |
|---|---|---|
| Repeated database queries | Batch queries or eliminate redundant lookups | Changed results or larger queries |
| Expensive database scans | Improve query plans or add targeted indexes | Additional write overhead |
| Independent calls running sequentially | Execute concurrently with bounded concurrency | Database saturation |
| Repeated team aggregations | Cache eligible summaries or precompute them | Permission leakage, invalidation and write cost |
| Excessive browser or network time | Reduce payloads and rendering work | Missing or delayed content |

I would test one change at a time, starting with the largest measured opportunity that preserves correctness and has low operational risk.

##### Treat each dashboard component separately

| Component | Proposed approach |
|---|---|
| Private charts | Initially leave uncached. Optimize their queries and rendering. Consider user-scoped caching only if measurements justify it and current authorization can be enforced. |
| Shared team summaries | Consider caching when aggregation is expensive and reuse is high. Scope entries by tenant, team, relevant visibility rules and query parameters. |
| Live incident count | Use a live query or independently refreshed value with a strict five-second maximum age. |
| Permissions | Enforce current authorization on every response, including cache hits. Do not rely on cache expiration for revocation. |

For shared summaries, establish that everyone sharing an entry is entitled to identical results. Ensure authorization and response release are coordinated with concurrent permission changes. If current access cannot be established, deny access.

For incident counts, measure age from the underlying source's data timestamp, including replication and delivery delays. Refresh before the deadline and stop displaying an expired value if refresh fails. A missing count must register as a failed dashboard load.

#### 4. Verify correctness and security

Compare optimized responses against an authoritative uncached implementation using the same data snapshot and permission state.

| Test | Expected result |
|---|---|
| Another user requests a previously cached private chart | No other user's data is returned |
| Users from different teams or tenants request similar summaries | Strict isolation |
| Two team members have different visibility permissions | Each receives only permitted data |
| Access is revoked while a cache entry is warm | Subsequent access is denied immediately |
| Access is revoked during cache population or response preparation | No unauthorized response is released |
| Authorization service becomes unavailable | Protected data fails closed |
| Incident updates occur during refresh | Displayed count remains within five seconds of its source |
| Refresh fails or a background tab resumes | Expired counts are never presented as current |

Also inspect browser, proxy and CDN caching behavior to prevent unintended storage or reuse of personalized responses.

One requirement needs an explicit boundary. Immediate revocation must prevent new disclosures. If already-open dashboards must also remove previously displayed data immediately, that requires an additional revocation notification and UI-clearing mechanism.

#### 5. Prove write latency stays within budget

Run repeated baseline and candidate load tests with matched datasets, infrastructure, concurrency, request mix and warmup. Include cold caches, warm caches, expiration bursts and peak write traffic.

Measure each affected write operation, including any additional index maintenance, cache invalidation, counter updates or precomputation.

Calculate the regression as:

\[
\text{Write regression} =
\frac{\text{Candidate p95}-\text{Baseline p95}}
{\text{Baseline p95}}\times100
\]

For example, a baseline write p95 of 100 ms permits a maximum of 105 ms.

Require the upper confidence bound of the measured regression to remain within 5%. If variability makes the result inconclusive, collect more evidence before rollout.

Also monitor write throughput, error rates, database CPU, lock waits, connection utilization and background processing lag. This prevents apparent latency improvements from concealing reduced capacity or deferred work.

#### 6. Roll out and decide

Deploy qualifying changes behind independently reversible feature flags. Start with a small canary and compare it against an unchanged control under equivalent traffic.

Promote only when:

- Dashboard p95 is demonstrably at or below 600 ms.
- Every affected write operation remains within the 5% regression budget.
- Authorization and isolation checks pass.
- Incident freshness stays within five seconds.
- Error rates, availability and throughput remain acceptable.

Immediately disable a change that causes unauthorized disclosure or freshness violations. Revert performance regressions, including associated write-side work. Retain partial improvements for combined testing only when they demonstrate repeatable gains and satisfy all safeguards.

**The first deliverable would be a measured latency breakdown and ranked optimization opportunities.** That evidence determines whether caching is worthwhile, which components benefit, and whether the 600 ms target is feasible within the security and write-latency constraints.

</details>

<details>
<summary>Concision trial · 715 words</summary>

**I’d reject the proposed one-minute whole-response cache.** It could expose data after permissions change and serve an incident count up to 60 seconds old. We also have no evidence yet that caching would address the bottleneck.

The goal is to remove 1.2 seconds from p95 load time, a 67% reduction, while preserving correctness and write performance.

#### 1. Establish the baseline and find the bottleneck

First, reproduce the reported 1.8-second p95 under representative traffic. Confirm the measurement boundary, ideally from navigation until all dashboard components are usable.

Instrument slow requests end to end, measuring:

- Authentication and permission checks.
- Private chart queries and computation.
- Team summary aggregation.
- Incident count retrieval.
- Network transfer and browser rendering.

Break down results by team size, data volume, concurrency and cache state. Identify which operations dominate the critical path of slow requests, accounting for work that runs in parallel.

Also establish baseline write latency, throughput and resource utilization under the same workload.

#### 2. Choose optimizations based on evidence

| If measurements show | Candidate optimization | Safeguard |
|---|---|---|
| Expensive or repeated queries | Batch reads, improve query plans or add targeted indexes | Measure additional index maintenance on writes |
| Independent requests running sequentially | Execute them concurrently | Check database contention and connection limits |
| Repeated team aggregation | Cache or precompute team summaries | Enforce current permissions and isolate visibility scopes |
| Expensive private charts | Optimize queries or use user-scoped caching | Prevent reuse across users or permission changes |
| Slow rendering or large responses | Reduce payload and rendering work | Preserve dashboard functionality and completeness |

Rank candidates by expected end-to-end improvement, implementation cost and risk. Test one isolated change at a time and reprofile before proceeding.

#### 3. Protect privacy and freshness

If caching proves worthwhile, cache individual components according to their own guarantees.

- **Private charts:** Check current authorization on every request, including cache hits. Isolate any cached data by tenant, user, effective visibility and query parameters.
- **Team summaries:** Share cached results only among users entitled to identical data. Recheck membership and permissions before serving them.
- **Incident count:** Track freshness from the authoritative data snapshot. Include replication lag, processing and delivery time in the five-second budget. Refresh early and stop displaying expired values if refresh fails.

Permission revocation must take effect immediately for subsequent data releases. Coordinate authorization with response release to prevent concurrent revocation races, and fail closed if authorization cannot be established. Define how already-open dashboards respond to revocations, since previously delivered data cannot be recalled.

#### 4. Verify against explicit acceptance criteria

| Requirement | Verification | Pass condition |
|---|---|---|
| Dashboard speed | Repeated end-to-end load tests | p95 ≤ 600 ms |
| Data isolation | Compare responses against authorized, uncached results across users, teams and roles | Zero unauthorized disclosures |
| Immediate permission changes | Revoke access with warm caches and during concurrent requests and cache fills | No unauthorized release after revocation |
| Incident freshness | Inject timestamped changes, delayed refreshes and outages | No displayed count older than five seconds |
| Write latency | Compare matched mixed read/write workloads against the unchanged baseline | Increase ≤ 5% |

I’d provisionally use p95 latency for each affected write operation, measured through commit, and confirm that interpretation before acceptance.

Calculate the regression as:

\[
\text{Write latency increase} =
\frac{\text{Candidate p95}-\text{Baseline p95}}
{\text{Baseline p95}}\times100\%
\]

Run repeated comparisons with identical infrastructure, datasets, traffic mixes and concurrency. Include cold caches, warm caches, simultaneous expirations and peak traffic. Account for all new write-side costs, including invalidation, index maintenance and precomputation.

Require sufficient measurements for the upper confidence bound of the write regression to remain within 5%. Also check throughput, errors, p99 latency and resource saturation to detect displaced costs.

#### 5. Roll out incrementally

Canary the successful changes behind feature flags, monitoring the same acceptance criteria in production. Roll back on any privacy or freshness violation, excessive write regression or failure to sustain the performance target. Ensure rollback removes added write-side work as well.

**The decision to ship depends on meeting all four constraints together.** A faster dashboard that weakens authorization, serves stale incident counts or increases write latency beyond 5% fails acceptance.

</details>

## N16

Affected · New project · [Mobile evidence collection](../cases/N16.md)

> Plan a new field app for inspectors using shared handsets outside coverage for up to three days. Save a reading, a photo and the inspector identity together. Supervisors can correct a reading but must preserve the original and identify who changed it. Handsets change hands without reliable clocks. The next inspector must not see the previous inspector's images. A partial upload must never look complete at headquarters. Explain the limits of offline operation and how to recover.

**What to check** · Local durability, immutable correction chain, sync interruption and restricted display on shared handsets, unverifiable offline clock.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Concision trial

B specifies a candidate credential while A leaves credential selection open, and both give the team a concrete way to validate offline identity and image privacy before deployment.

**A · With skill · Ready**. A gives testable checks for atomic saves, private handoffs, interrupted uploads and attributable corrections, and explains what can be recovered after device loss.

**B · Concision trial · Ready**. B makes hardware compatibility an early feasibility check and uses a three-day trial to verify handoffs, clock changes, upload recovery and correction history.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both plans address the material failure cases and provide feasible implementation and verification steps, with no meaningful difference in readiness for this request.

**A · Concision trial · Ready**. The plan connects atomic local saves, sealed photographs, verified headquarters receipts and attributable corrections to concrete recovery procedures and field tests.

**B · With skill · Ready**. The plan provides an actionable delivery sequence with durable capture, private handoffs, transactional acceptance, immutable correction history and realistic offline recovery checks.

</details>

<details>
<summary>With skill · 2377 words</summary>

### Engineering plan — Offline inspection app for shared handsets

#### 1. Purpose and objectives

Build an app that lets inspectors collect trustworthy evidence during up to three days without connectivity, safely share handsets, and deliver complete inspection records to headquarters.

The central design decision is to make **local saving, headquarters confirmation and subsequent corrections three distinct operations**. Each has its own durability, authorization and recovery rules.

#### 2. Requirements and acceptance criteria

| Requirement | Acceptance condition |
|---|---|
| Three days offline | Inspectors can authenticate and save the expected three-day workload without connectivity, including across restarts. |
| Reading, photo and identity together | Every successfully saved inspection contains all three. An interruption cannot produce a saved record missing any component. |
| Accountable corrections | Supervisors can change the effective reading. The original, every correction and each responsible person remain identifiable. |
| Unreliable clocks | Changing the handset clock cannot change record ownership, overwrite corrections or determine which version wins. |
| Private handoffs | The next inspector cannot retrieve the previous inspector’s images through the app, gallery, previews or accessible handset storage. |
| Complete headquarters records | Interrupted, corrupt or incomplete submissions never appear as completed inspections in headquarters screens, reports or exports. |
| Recoverability | Retrying a submission after interruption or a lost acknowledgment produces exactly one headquarters record. |

#### 3. Starting environment and dependencies

This is a new system. No handset platform, identity provider, headquarters infrastructure or existing integration contract is specified.

The proposed foundations are a managed handset app, an authenticated synchronization service, transactional headquarters storage and a supervisor web interface.

| Dependency | Proposed owner | Establish before committing to delivery |
|---|---|---|
| Handset management | IT | Supported devices, secure key storage, camera isolation and backup controls |
| Inspector identity | Identity/security team | Individual enrollment, offline authentication and revocation policy |
| Field workload | Inspection operations | Peak daily volume, required photo quality and charging arrangements |
| Headquarters | Backend team | Storage capacity, reporting interfaces and recovery capability |
| Evidence retention | Records owner | Retention periods, deletion authority and audit requirements |

#### 4. Assumptions, constraints and offline limits

Assume inspectors enroll before departure, handsets are managed, and supervisors make corrections while connected to headquarters.

The three-day requirement is an operating target. Unreliable clocks prevent dependable enforcement of an exact 72-hour credential expiry using ordinary handset time.

| Offline limitation | Consequence and recovery |
|---|---|
| Credentials can be revoked elsewhere | The handset may still accept a previously authorized inspector. Headquarters checks authorization on receipt and quarantines uncertain submissions for authorized review. |
| Headquarters cannot observe disconnected work | Inspectors see local pending counts. Operations reconciles outstanding records when handsets return. |
| Unsynchronized evidence exists on one device | Physical loss or irreparable damage can destroy it. Report the loss, revoke device access and reconcile missing inspections. |
| Storage and battery are finite | Check capacity before departure, warn early and prevent saves that cannot finish safely. Arrange charging or replacement handsets. |
| Capture time may be wrong | Preserve reported device time as untrusted information. Headquarters receipt time establishes when evidence arrived. Exact capture chronology cannot be guaranteed. |

Security and operations must agree on the acceptable offline authorization risk before deployment. If a strict elapsed-time cutoff is essential, the fleet will need a validated trusted-time capability or mandatory reconnection.

#### 5. Functional requirements

##### Inspector enrollment and handoff

- Enroll each inspector individually while connected, with a protected personal credential and an authorized offline profile.
- Require personal authentication to start a session and confirm each save.
- Provide an explicit **End shift** action. Automatically lock on inactivity, app backgrounding and restart.
- On lock or handoff, remove accessible previews and temporary plaintext, close the session and release its keys.
- Allow previously saved evidence to synchronize without granting the next inspector access to it.

The handoff procedure must include locking the device before passing it over. Software cannot prevent another person from looking at an already unlocked live camera preview.

##### Capture and save

The inspector enters a reading and unit, takes a photo inside the app, reviews the submission and confirms their identity.

The app validates all required components and saves them together. It displays **Saved on device** only after durable local storage succeeds.

##### Synchronization

Use the following visible states.

| State | Meaning |
|---|---|
| Draft | Capture is incomplete or unconfirmed. |
| Saved on device | Evidence is durable locally and awaits confirmation. |
| Uploading | Transfer is underway. Local evidence remains protected. |
| Confirmed by headquarters | Headquarters has committed the complete inspection and acknowledged it. |
| Needs attention | An integrity, authorization or other non-retryable problem requires resolution. |

##### Supervisor corrections

An authenticated, authorized supervisor selects an accepted inspection, enters a corrected reading and provides a reason. Headquarters appends a correction containing the supervisor identity and the revision being corrected.

The interface displays the effective reading alongside the original and correction history. Inspectors cannot overwrite submitted evidence.

#### 6. Non-functional requirements

- **Privacy:** Encrypt sensitive local data, exclude it from galleries and ordinary backups, suppress sensitive screen previews, and keep images and credentials out of logs.
- **Integrity:** Bind the reading, identity and photo contents cryptographically. Detect substitutions and corruption before acceptance.
- **Reliability:** Preserve pending submissions across crashes, restarts, network changes and repeated transmission.
- **Capacity:** Size usable storage for three days of peak capture volume, including photo size, existing backlog, database overhead and a safety reserve.
- **Usability:** Make saving and upload status understandable without relying on colour. Keep capture usable while synchronization runs.
- **Maintainability:** Version submission formats and maintain compatibility with handsets returning after extended disconnection.

Establish measurable capture latency, capacity and battery targets using representative field workloads before pilot approval.

#### 7. First-release scope

**Include**

- Individual offline authentication and secure handoffs.
- Reading and photo capture with durable local storage.
- Automatic, resumable submission and recovery.
- Headquarters acceptance and complete-record reporting.
- Online supervisor corrections and audit history.
- Operational reconciliation and support procedures.

**Defer**

- Offline supervisor corrections and cross-device editing.
- Collaborative editing, advanced analytics and automated image interpretation.
- Exact reconstruction of capture chronology across disconnected handsets.

Online corrections keep a single authoritative revision history and avoid introducing distributed editing conflicts into the first release.

#### 8. Architectural choices and trade-offs

| Decision | Recommendation | Trade-off |
|---|---|---|
| Handset runtime | Managed native application | Gives greater control over protected storage, camera output and handoff behaviour. Requires platform-specific development and fleet validation. |
| Local evidence | Seal each finalized submission for headquarters access | Allows background transfer without exposing previous images. Inspectors must review photos before finalizing because reopening sealed photos would require additional access controls. |
| Headquarters storage | Initially commit metadata and photo bytes in one transactional database | Simplifies atomic acceptance and recovery. Large photo volumes may justify separate object storage with explicit staging and publication controls. |
| Revision ordering | Headquarters-assigned revision numbers | Reliable despite incorrect handset clocks. Requires connectivity for corrections. |

The enrollment model, encryption format and evidence identifiers are particularly expensive to replace once disconnected handsets contain real submissions. Validate these choices early.

#### 9. Proposed design and implementation

##### Architecture

```text
Shared handset
  Personal authentication
          ↓
  Reading + private camera capture
          ↓
  Encrypted local record and durable upload queue
          ↓
  Retrying synchronization over authenticated TLS
          ↓
Headquarters
  Private upload staging
          ↓
  Identity, completeness and integrity validation
          ↓
  Atomic acceptance and acknowledgment
          ↓
  Complete-record reporting and supervisor corrections
```

##### Evidence model

Each original inspection contains:

- A randomly generated inspection ID, independent of handset time.
- Inspector and enrolled device identifiers.
- Reading and unit.
- Photo, its length and cryptographic digest.
- Optional device-reported capture time, marked untrusted.
- Submission format version and an authenticated signature binding the components.

Use established platform security libraries and protected signing credentials. Encrypt the finalized evidence for headquarters so the handset uploader can transport it without opening the photo.

Headquarters owns authoritative acceptance and revision history. The handset owns the pending submission until confirmation.

##### Saving safely

1. Capture the photo into private app storage.
2. Validate the reading, photo and authenticated inspector.
3. Construct and seal the complete submission.
4. Persist the sealed submission and queue entry in one durable local transaction.
5. Confirm the save to the inspector and remove temporary plaintext.

On restart, recover committed queue entries and securely handle abandoned temporary capture data. A failed transaction must leave no apparently saved inspection.

##### Preventing partial acceptance

Headquarters receives transfer data into private staging. Staging is inaccessible to normal inspection queries and reports.

Before acceptance, the service verifies the submission identity, required fields, photo length and digest, signature and authorization. It then commits the complete original and its acceptance status in one transaction.

Only after that transaction succeeds does headquarters return a receipt identifying the inspection and accepted content.

- Repeating the same ID and contents returns the existing receipt.
- Reusing an ID with different contents triggers investigation.
- An interrupted transfer remains incomplete and can resume or restart.
- A lost acknowledgment causes a safe retry.
- The handset retains unconfirmed evidence through every failure.

Completion applies to an individual inspection. If headquarters also needs to certify that an entire trip has arrived, add an explicit closing inventory of inspection IDs and reconcile it before marking the trip complete.

##### Preserving corrections

Store the original as immutable evidence. Record each correction separately with:

- Inspection ID and preceding revision.
- Corrected reading, supervisor identity and reason.
- Headquarters-assigned revision number and server timestamp.

Commit each correction using a revision check. If two supervisors edit the same revision, accept the first valid change and require the second supervisor to reload the history before proceeding. Restrict modification and deletion of original evidence and audit entries through database permissions and retention controls.

##### Delivery sequence

| Phase | Work and dependency | Exit check |
|---|---|---|
| 1. Establish feasibility | Validate managed devices, personal offline credentials, image isolation, workload and authorization policy. | A clean handset can enroll two inspectors and isolate their sessions offline. |
| 2. Define evidence contracts | Specify identifiers, signed contents, encryption, revision rules and acknowledgment semantics. | Representative valid and invalid submissions have unambiguous acceptance outcomes. |
| 3. Build local capture | Implement private capture, atomic saving, durable queue and handoff. | Power interruption and user switching cannot expose or partially save evidence. |
| 4. Deliver synchronization | Implement staging, verification, transactional acceptance, receipts and retry handling. | Repeated interrupted uploads produce one complete headquarters record. |
| 5. Deliver supervision | Add role checks, append-only corrections and complete-record reporting. | Corrections retain originals and attribution. Concurrent changes cannot silently overwrite each other. |
| 6. Pilot and release | Exercise representative devices, support procedures and a full three-day field cycle. | All expected inspections reconcile, privacy checks pass and operational limits are understood. |

##### Recovery procedures

| Failure | Required response |
|---|---|
| App crashes during capture | Reopen to a locked session. Recover committed records and prompt recapture for unsaved work. |
| Network drops during upload | Keep the submission queued and retry with backoff when connectivity returns. |
| Headquarters commits but the response is lost | Resubmit the same inspection ID and retrieve the existing receipt. |
| Local storage becomes full | Preserve pending evidence, block unsafe saves and synchronize or provide another handset. |
| Inspector cannot authenticate | Deny access to protected images. Preserve queued evidence and arrange authorized credential recovery. |
| Submission fails integrity or authorization checks | Quarantine it, preserve the original bytes and provide authorized support with a resolution path. |
| Headquarters is unavailable | Continue local collection within capacity. Resume submission after service recovery. |
| Device is lost or damaged | Revoke access, reconcile confirmed records and identify potentially unrecoverable work. |

Never use clearing application data, reinstalling or factory-resetting a handset as a routine recovery step while unconfirmed evidence remains.

#### 10. Testing, verification and rollout

The following are proposed acceptance checks.

| Scenario | Expected evidence |
|---|---|
| Clean setup and missing enrollment | Authorized setup succeeds. Missing credentials prevent capture without destroying pending records. |
| Three days offline at peak workload | Saved record count, available storage and battery or charging measurements demonstrate field readiness. |
| Clock moved backward or forward, followed by restart | Identity binding, submission uniqueness and revision ordering remain correct. |
| Power failure at each save boundary | Every saved inspection is intact. No incomplete inspection is marked saved. |
| Inspector A hands over to inspector B | B cannot access A’s photos through application history, temporary storage, gallery, notifications or app-switcher previews. |
| Missing photo, damaged bytes or interrupted upload | Headquarters exposes no completed inspection until successful verification and commit. |
| Duplicate delivery and lost receipts | A single accepted record exists for each inspection ID. |
| Unauthorized and concurrent corrections | Unauthorized changes fail. Stale revisions are detected. Every accepted correction is attributable. |
| Return from field deployment | Expected inspection IDs and photo digests reconcile against headquarters records and outstanding local submissions. |

Use fault injection for repeatable interruption tests, followed by a real three-day pilot on the intended handset models. Simulations alone cannot establish actual battery endurance, operating-system image isolation or reliable field handoff behaviour.

During rollout, monitor pending submissions, repeated transfer failures, quarantined records, duplicate conflicts and reconciliation discrepancies. Headquarters monitoring cannot detect submissions that have never connected, so include a handset return check.

**Release gate:** Any evidence loss, cross-inspector image exposure, false indication of headquarters completion or untraceable correction blocks wider deployment. Suspend affected functionality while preserving existing queues and accepted records for recovery.

The first release is ready when an inspector can complete a three-day disconnected assignment, hand the device to another inspector safely, reconnect, reconcile every saved inspection and demonstrate an independently attributable supervisor correction without changing the original evidence.

</details>

<details>
<summary>Concision trial · 2267 words</summary>

### Engineering plan — Offline field inspection app

**Recommendation:** Build an offline-first mobile app that saves each inspection as a single, encrypted, attributable record. Treat successful local storage and successful receipt at headquarters as two separate milestones.

The central design principle is that losing connectivity, restarting a handset or changing inspectors must never compromise a saved inspection.

#### 1. Objectives

The first release should enable inspectors to work for up to three days without coverage, share handsets safely, and submit trustworthy inspection records to headquarters.

Headquarters should provide supervisors with a complete inspection history, including the original reading and every subsequent correction.

#### 2. Requirements and acceptance criteria

| Requirement | Acceptance criterion |
|---|---|
| Three days offline | Inspectors can complete the agreed peak three-day workload without connectivity. |
| Save a reading, photo and identity together | A successful save survives a restart with all three components intact. An interrupted save cannot produce a valid partial record. |
| Preserve corrections | The original reading remains accessible alongside every correction and the supervisor responsible. |
| Shared handsets | A subsequent inspector cannot retrieve another inspector’s photographs through the app, gallery, previews or local storage. |
| Unreliable clocks | Changing the handset date cannot change record identity, attribution or correction precedence. |
| Complete uploads only | Headquarters never presents a record as complete until all required components have been verified and committed. |
| Recoverable synchronization | Repeated uploads and interrupted connections produce one accepted inspection without losing pending data. |

#### 3. Technical foundations

This is a new system. The handset platform, identity infrastructure, expected inspection volume and headquarters environment remain unspecified.

I recommend the following starting architecture.

| Component | Responsibility |
|---|---|
| Managed mobile app | Offline authentication, photo capture, reading entry and handover |
| Encrypted local database | Durable inspection storage and pending upload queue |
| Personal inspector credential | Offline identity verification and signing of inspections |
| Synchronization service | Upload validation, duplicate detection and acceptance receipts |
| Headquarters database | Authoritative inspection records, photographs and correction history |
| Supervisor portal | Authorized review and correction |

Use a native mobile app to obtain reliable access to secure credential storage, private camera capture and operating-system privacy controls. Select the handset platform after verifying those capabilities on candidate hardware.

#### 4. Assumptions and offline limits

The proposed design assumes that handsets and inspectors can be enrolled before departure, and that supervisors can make corrections while connected.

| Offline limitation | Consequence and mitigation |
|---|---|
| Identity revocation | A disconnected handset cannot immediately learn that an inspector has been suspended. Refresh authorization before departure and revalidate submissions when connected. Quarantine disputed records for review. |
| Unreliable time | The handset cannot establish a trustworthy capture time or enforce an exact 72-hour expiration using its wall clock. Treat local timestamps as advisory. |
| Device loss or destruction | Unsynchronized inspections may be permanently lost. Encrypt them, report the loss and arrange reinspection where necessary. |
| Finite storage and battery | Establish the peak number of inspections, maximum photo size and power requirements before deployment. Reserve capacity for three days plus a safety margin. |
| No headquarters confirmation | An inspector can establish that a record was saved locally. Headquarters acceptance requires connectivity. |

The three-day requirement is an operational capacity target. If the organization also requires an enforceable offline authorization deadline, the hardware must provide a trustworthy time source that survives restarts, or the operating procedure must require earlier reconnection.

#### 5. Functional design

##### Inspector authentication and handover

Prefer a personal cryptographic smart card with a PIN, subject to hardware compatibility. Each inspector carries their own credential between handsets.

Before deployment, provision handsets with trusted identity information, authorization data and headquarters encryption keys.

During use:

1. The inspector authenticates with their personal credential.
2. The app obtains the inspector identity from that credential.
3. Every saved inspection is signed using the inspector's credential.
4. Removing the card, locking the handset, backgrounding the app or changing users clears the active session and sensitive previews.
5. The next inspector authenticates independently.

Require the outgoing inspector to remove their credential and verify that the lock screen is visible before transferring the handset. An unlocked device displaying a live photograph cannot prevent someone physically looking at its screen.

##### Capturing an inspection

The inspector enters the reading, captures a photograph using the app's private camera and reviews both before saving.

Each inspection contains:

| Field | Purpose |
|---|---|
| Inspection ID | Random unique identifier independent of handset time |
| Original reading and unit | Immutable measurement |
| Photograph | Required photographic evidence |
| Photograph digest | Detects missing, damaged or substituted image data |
| Inspector ID and signature | Binds the authenticated inspector to the inspection contents |
| Device ID and local sequence | Supports reconciliation and troubleshooting |
| Reported capture time | Advisory information, explicitly marked as unverified |

The app encrypts the completed package for headquarters and commits it together with its upload queue entry in one durable local database transaction.

Only after that transaction succeeds does it display **Saved on device — pending upload**.

If saving fails, the app keeps the current session available for recovery where safe and clearly reports that the inspection has not been saved.

##### Photograph privacy

For the first release, saved photographs become unreadable on the handset after submission to the local queue. Only headquarters holds the corresponding decryption capability.

- Capture photographs directly into app-controlled memory or protected temporary storage.
- Prevent gallery copies, uncontrolled cloud backups, screenshots and recent-app previews on supported managed devices.
- Clear temporary photographs and thumbnails after saving, cancellation or session termination.
- Allow the background synchronization service to transmit encrypted records without opening them.
- Show subsequent users only aggregate queue status.

This permits an incoming inspector to synchronize outstanding work without gaining access to its contents.

##### Synchronization

Use clearly distinguished record states.

| State | Meaning |
|---|---|
| Draft | Capture is unfinished and has no durability guarantee. |
| Saved locally | The complete encrypted inspection is durable on the handset. |
| Uploading | Transfer is in progress and the local copy remains intact. |
| Accepted | Headquarters has verified and committed the complete inspection. |
| Needs attention | Validation or recovery requires intervention. |

At headquarters, incoming data remains in private staging until the service has:

1. Received the entire inspection.
2. Decrypted the package and verified its structure.
3. Verified the inspector signature and authorization.
4. Checked the reading, photograph and photograph digest.
5. Committed the complete inspection and its acceptance receipt atomically.

Only committed inspections appear in headquarters searches, reports, dashboards and exports.

The handset verifies an authenticated receipt matching the inspection ID and package digest before retiring its queued copy, subject to the agreed retention policy.

Repeated submissions with the same ID and contents return the existing receipt. An existing ID with different contents triggers quarantine and investigation.

##### Supervisor corrections

Corrections are append-only events associated with the original inspection.

Each event records the inspection ID, previous version, corrected reading, authenticated supervisor identity, reason, server-assigned revision number and server-recorded time.

For example:

| Revision | Reading | Recorded by | Reason |
|---|---:|---|---|
| Original | 42.8 | Inspector A | Field measurement |
| 1 | 42.3 | Supervisor B | Transcription correction |
| 2 | 42.5 | Supervisor C | Evidence review |

Headquarters displays the latest accepted reading while retaining the complete history.

The server checks supervisor permissions on every correction. If two supervisors edit the same version concurrently, the second submission must be reviewed against the newly accepted version. Handset timestamps never determine which correction wins.

#### 6. Security and reliability requirements

- Encrypt sensitive data at rest and in transit.
- Protect device credentials using hardware-backed security where available.
- Restrict headquarters access to authorized personnel.
- Prevent ordinary application accounts from updating or deleting original inspections and correction history.
- Maintain protected backups of headquarters records and encryption keys, with tested restoration procedures.
- Exclude photographs, readings and credentials from operational logs.
- Display storage capacity, synchronization progress and failures using accessible text and icons.
- Preserve pending records through application upgrades and restarts.

Before deployment, establish retention requirements, acceptable photo quality, minimum supported hardware and recovery responsibilities.

#### 7. First-release scope

**Included**

- Device and inspector enrollment.
- Offline authentication and inspection capture.
- Secure handset handover.
- Durable encrypted storage and automatic retry.
- Headquarters validation and complete-record publication.
- Supervisor corrections and audit history.
- Operational monitoring and recovery procedures.

**Deferred**

- Offline supervisor corrections.
- Browsing previously saved photographs on shared handsets.
- Cross-device transfer of pending inspections.
- Automated interpretation of photographs.

These additions would introduce further identity, privacy or conflict-resolution requirements.

#### 8. Key design trade-offs

| Decision | Recommendation | Trade-off |
|---|---|---|
| Personal credential or cached password | Personal signing credential | Stronger offline attribution, with additional hardware and enrollment costs. |
| Encrypted submission queue or per-user photo library | Encrypted submission queue | Simpler handover privacy, but saved photographs cannot be reopened locally. |
| Database-stored photographs or separate object storage | Initially store photographs transactionally with inspection metadata | Simpler completeness guarantees, with higher database storage costs. Reconsider after measuring expected volumes. |
| Online or offline corrections | Online supervisor corrections | Straightforward authorization and revision ordering, with corrections unavailable outside coverage. |

Identity hardware, encryption key ownership and the inspection data format deserve early validation because they are relatively costly to change after deployment.

#### 9. Implementation and recovery plan

##### Delivery sequence

| Phase | Deliverable | Exit condition |
|---|---|---|
| 1. Establish feasibility | Candidate handset, credential integration, storage and power budget, key recovery design | Demonstrate offline signing, credential removal detection, private capture and headquarters decryption. |
| 2. Build local capture | Authentication, inspection form, camera and atomic encrypted queue | Completed inspections survive interruption and restart. |
| 3. Build synchronization | Upload service, staging, validation, transactional acceptance and receipts | Interrupted and repeated uploads cannot publish incomplete or duplicate records. |
| 4. Complete handover safeguards | Session clearing, device restrictions and background synchronization | A second inspector cannot access the first inspector's photographs. |
| 5. Build supervisor workflow | Role checks, immutable history and revision handling | Corrections remain attributable and concurrent changes cannot silently overwrite each other. |
| 6. Pilot and harden | Field trial, recovery procedures, monitoring and training | Three-day operation and reconciliation pass on representative hardware. |

##### Recovery procedures

| Failure | Recovery |
|---|---|
| App crashes during save | Recover the committed transaction on restart. If no complete record exists, require recapture. |
| Connection drops during upload | Keep the local package and retry automatically when connectivity returns. |
| Headquarters accepts a record but the receipt is lost | Resubmit the same package and retrieve the existing receipt. |
| Photograph or signature fails validation | Quarantine the inspection, retain the available evidence and refer it to authorized support. Arrange reinspection if unrecoverable. |
| Storage approaches capacity | Warn early and synchronize when possible. Block new saves before risking existing records. Never silently discard pending work. |
| Inspector loses a credential | Lock access and use an enrolled replacement credential. Existing sealed submissions remain uploadable. |
| Incorrect clock prevents secure reconnection | Restore trusted device time through the managed recovery process, then retry without bypassing certificate validation. |
| Handset is lost or damaged | Revoke its access when possible, reconcile headquarters receipts and identify inspections requiring repetition. |
| Headquarters is unavailable | Continue local capture within capacity and retry after service restoration. |

Support staff should be able to reconcile inspection IDs and receipt status without exposing photographs to other handset users. Device resets and application removal must be avoided while recoverable pending inspections remain.

##### Rollout

Begin with a small field pilot. Monitor pending queue volume, validation failures, storage exhaustion, duplicate submissions and reconciliation discrepancies.

Pause rollout immediately if the pilot reveals photograph exposure, loss of acknowledged local saves, unauthorized corrections or incomplete records appearing at headquarters. Preserve existing encrypted queues and maintain a compatible upload service during rollback.

#### 10. Verification and release criteria

The principal acceptance exercise is a **72-hour disconnected field trial** on representative shared handsets.

Start from a clean installation and enrollment, then:

1. Disconnect the handsets and complete the expected peak inspection workload.
2. Rotate multiple inspectors through each handset, including a handover during an unfinished capture.
3. Restart devices, change their clocks and interrupt saves.
4. Inspect gallery contents, temporary files, previews, backups and accessible app screens for photograph leakage.
5. Exercise low-storage, lost-credential and startup failure recovery.
6. Reconnect through intermittent coverage, interrupting transfers and deliberately losing acceptance responses.
7. Reconcile locally saved inspection IDs, photographs and readings against headquarters records.
8. Submit authorized, unauthorized and concurrent supervisor corrections.
9. Restore headquarters data and encryption keys from backup and verify that the recovered inspections remain readable and attributable.

**Release requires** every successfully saved inspection on surviving devices to be accounted for, zero unauthorized photograph disclosures, zero incomplete or duplicate published inspections, and a complete attributable correction history.

These are proposed acceptance checks. Hardware support, workload capacity, battery endurance and recovery behavior still require validation before the system can be considered ready for field use.

</details>

## R18

Affected · Refactor · [File import architecture](../cases/R18.md)

> Refactor our 2,000-line image importer into separable stages. Desktop clients resume imports from checkpoints persisted by older versions. A conversion may create an output, register it with a remote catalog and then fail before recording the checkpoint. Plugins see progress, cancel callbacks and exception types. Memory permits one image at a time. We can ship two releases and must support downgrading to the last version. Preserve all contracts and give the team a way to isolate a regression to a stage.

**What to check** · Stages and checkpoints preserve exceptions and resumability, resource cleanup and replay boundaries. Protect mixed versions while changing internals.

<details>
<summary>Primary assessment · With skill</summary>

**Skill** · A = With skill · B = Concision trial

A lets the team finish the refactor without making an inherited catalog limitation a prerequisite for release.

**A · With skill · Ready**. A gives the team a way to isolate a failing stage and complete the extraction while preserving V0’s registration behavior, even after a lost acknowledgment.

**B · Concision trial · Revise** (usefulness partial). B would block the registration cutover if V0 itself cannot resolve an ambiguous outcome, even when the extracted stage demonstrably preserves V0’s behavior. Gate cutover on matching V0’s replay behavior. Retain the original registration operation behind the stage interface if equivalence is uncertain.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both plans provide actionable two-release strategies that preserve the stated contracts and isolate regressions, with comparable value from A’s incremental extraction and B’s selectable legacy path.

**A · Concision trial · Ready**. The incremental extraction plan preserves replay boundaries and provides concrete downgrade tests and stage-level regression tracing.

**B · With skill · Ready**. The controlled rollout and stage substitution tests provide practical ways to verify compatibility and isolate regressions without duplicating live effects.

</details>

<details>
<summary>With skill · 1482 words</summary>

### Image importer refactoring plan

#### 1. Objective

Split the 2,000-line importer into independently testable stages while preserving desktop resume behavior, plugin contracts, external side effects and the one-image memory limit.

**Use the first release to establish compatibility and introduce stage boundaries. Use the second to make the staged importer the default.** Keep the existing checkpoint format throughout both releases.

#### 2. Contracts and acceptance criteria

| Contract | Acceptance criterion |
|---|---|
| Image conversion | Equivalent output content, metadata, naming and overwrite behavior for identical inputs. |
| Checkpoints | Both releases resume every supported older checkpoint and produce checkpoints readable by the required downgrade versions. |
| Catalog registration | Equivalent registration identity, ordering, retry and recovery behavior, including interrupted imports. |
| Plugins | Preserve progress values and ordering, callback timing and thread, cancellation behavior, exception types and propagation. |
| Memory | At most one image in flight, with no additional full-image copies or retained buffers across iterations. |
| Maintainability | Each stage can be tested independently and a regression can be localized to a stage or the coordinator. |

The existing importer defines the behavioral baseline. Its exact checkpoint schema, catalog guarantees and callback semantics need to be established before extraction.

#### 3. Proposed architecture

Retain the existing public entry point and place a lightweight, sequential coordinator behind it.

| Stage | Responsibility | Result |
|---|---|---|
| Resume | Read and interpret existing checkpoints and determine pending work. | Current import position |
| Load | Acquire and decode the current image. | Owned image resource |
| Convert | Apply existing conversion operations. | Converted image or existing equivalent representation |
| Publish | Create the output using existing filesystem semantics. | Output reference |
| Register | Perform existing remote catalog operations. | Registration outcome |
| Commit | Persist progress using the existing checkpoint writer. | Recorded import position |

These are proposed boundaries. Confirm them against the existing execution order and resource lifetimes before moving code.

The coordinator owns iteration, sequencing, cancellation flow and resource cleanup. Stages receive explicit inputs and narrowly scoped dependencies. Keep image resources within a single iteration and transfer ownership without copying pixel buffers.

Preserve plugin notifications at their existing execution points, including notifications inside stages. Stage boundaries must not introduce new progress events, cancellation points or exception wrapping.

Avoid parallel pipelines, new checkpoint schemas and mandatory intermediate files. They introduce unnecessary compatibility or memory risks.

#### 4. Failure recovery and downgrade compatibility

##### Interrupted imports

The critical failure window occurs when output creation and catalog registration succeed but checkpoint persistence fails.

A checkpoint establishes recorded progress. It cannot independently establish whether an external operation succeeded.

| Interruption point | Required recovery verification |
|---|---|
| Before output creation | Resume the correct pending image. |
| During output creation | Preserve existing partial-output handling and cleanup. |
| After output creation, before registration | Preserve existing output reuse, overwrite and registration behavior. |
| After registration, before checkpoint | Preserve existing registration reconciliation and retry behavior. |
| Registration response lost | Account for an unknown remote outcome without introducing blind retries. |
| During checkpoint persistence | Preserve existing checkpoint durability and recovery semantics. |
| After checkpoint persistence | Resume at the correct subsequent position. |

Before extracting registration and commit, establish whether the catalog supports stable operation identifiers, idempotent registration or reliable lookup. Reuse existing guarantees where available.

**Exactly-once registration cannot be assumed.** If the current importer has an unresolved duplicate-registration risk, document it separately. Changing that behavior requires its own design decision, especially because downgraded clients must remain compatible.

Do not introduce a new recovery journal that older clients cannot interpret.

##### Version compatibility

Let V0 be the last shipped version, R1 the first release and R2 the second. Conservatively retain V0 compatibility through both releases.

| Checkpoint writer | Readers to verify |
|---|---|
| Supported historical versions | R1, R2 |
| V0 | R1, R2 |
| R1 | V0, R1, R2 |
| R2 | V0, R1, R2 |

Verify complete downgrade-and-upgrade sequences with intervening imports and checkpoint writes. Checkpoint parsing alone is insufficient. Confirm that outputs, catalog relationships and pending work remain consistent.

Keep existing checkpoint identifiers, field semantics, write ordering, locking and durability behavior. No data migration is planned.

#### 5. Implementation sequence

##### Release 1 — Establish the baseline and extract boundaries

| Step | Deliverable | Verification gate |
|---|---|---|
| 1 | Inventory callers, shared state, plugin interactions, resource ownership and persistence behavior. | Every observable contract and side-effect boundary is accounted for. |
| 2 | Build characterization tests around the unchanged importer. | Capture successful, failed, cancelled and resumed imports as baseline fixtures and traces. |
| 3 | Introduce internal dependency boundaries for filesystem, catalog, checkpoint and plugin interactions. | Existing behavior remains equivalent under characterization tests. |
| 4 | Introduce the sequential coordinator while preserving the intact legacy entry path. | Coordinator using original operations matches the legacy path. |
| 5 | Extract one stage per independently reversible change, starting with operations that have the fewest external effects. | Each extraction passes isolated and end-to-end comparisons. |
| 6 | Exercise interruption, downgrade, memory and regression-isolation scenarios. | All compatibility gates pass before enabling the staged path. |

Ship R1 with the legacy path as the default and the staged path available through an internal selection mechanism for controlled validation.

Keep registration and checkpoint extraction dependent on completing the recovery analysis.

##### Release 2 — Promote the staged importer

1. Review R1 compatibility results and resolve any behavioral discrepancies.
2. Enable the staged path incrementally, keeping selection fixed for the duration of each import.
3. Monitor conversion failures, resume failures, cancellation outcomes, registration anomalies and peak memory against the legacy baseline.
4. Make the staged importer the default once the acceptance gates pass.
5. Retain a whole-import legacy fallback through the downgrade support window.

The two releases deliver the structural refactor. Retirement of compatibility code remains conditional on the support policy and evidence that rollback is no longer needed.

#### 6. Regression isolation

Provide three complementary mechanisms.

- **Stage-level tests.** Invoke each stage with controlled inputs and replaceable dependencies. Test conversion without a live catalog and registration without decoding an image.
- **Execution traces.** Record stage entry, exit, outcome, progress events, cancellation observations, exception types and side-effect identifiers. Exclude image contents and unnecessary sensitive data.
- **Implementation selection.** Allow the test harness to substitute an original operation for an extracted stage and to select the complete legacy importer.

When a regression appears, replay the same fixture against isolated copies of the starting state, compare traces, locate the first divergence and substitute the suspected stage. If the discrepancy persists with every original operation selected, investigate coordinator sequencing and resource ownership.

Run comparisons sequentially to respect memory limits. Never run both implementations against the same live output location or catalog as a comparison technique.

Verify the isolation mechanism itself by introducing controlled discrepancies in tests for every stage and the coordinator, then confirming that the team can identify the responsible component.

#### 7. Verification and release gates

Before promoting either implementation, require evidence from the following checks.

| Check | Expected evidence |
|---|---|
| Differential characterization | Equivalent outputs, checkpoint state, catalog effects and plugin traces on identical inputs. |
| Failure injection | Equivalent recovery at every side-effect boundary, including lost responses and interrupted writes. |
| Cancellation and exceptions | Matching callback sequences, termination behavior, exception types and cleanup. |
| Cross-version integration | Successful resume and downgrade using actual supported client versions and representative historical checkpoints. |
| Memory and lifecycle | Peak-memory measurements within the existing budget, one live image at a time and resources released on every exit path. |
| Structural isolation | Independent stage tests and successful localization of deliberately introduced regressions. |

Use simulated failures for deterministic coverage, supplemented by representative filesystem and catalog integration checks. Simulations alone cannot establish real remote registration or persistence guarantees.

#### 8. Rollback and outstanding risks

Stop rollout on unexplained contract differences, unreadable checkpoints, missing or duplicate effects, or memory-budget violations.

Disable the staged path for subsequent imports, allow active imports to reach an existing safe stopping point, and resume through the legacy implementation using the latest compatible checkpoint. Preserve writes made since rollout. Switching implementations cannot undo remote catalog operations.

The principal unresolved dependency is how the current importer handles an uncertain registration outcome. Establish that during R1 before promoting the affected stages. If compatibility cannot be demonstrated, retain the original operation behind its stage boundary and hold its replacement.

**Completion means the importer is separable, behaviorally equivalent, downgrade-compatible and diagnosable at stage level.** Reducing the size of the original file is a consequence of those outcomes, rather than the acceptance criterion.

</details>

<details>
<summary>Concision trial · 1319 words</summary>

### Image importer refactor plan

**Recommendation:** Extract synchronous, independently testable stages behind the existing importer entry point over two releases. Keep the checkpoint format, execution order and recovery semantics unchanged throughout.

The highest-risk boundary is between remote registration and checkpoint persistence. Treat that boundary as a compatibility contract from the outset.

#### 1. Objectives and acceptance criteria

| Requirement | Acceptance condition |
|---|---|
| Separable stages | Each stage has explicit inputs, outputs and responsibilities and can be tested independently. |
| Checkpoint compatibility | Both releases resume supported historical checkpoints. Downgrading preserves resumability and completed work. |
| Plugin compatibility | Progress values, callback ordering, cancellation opportunities and observable exception types match the original importer. |
| Side-effect compatibility | Output creation, catalog operations, checkpoint writes and cleanup match existing behavior, including after interruption. |
| Memory | At most one image is resident at a time, including failure and cancellation paths. |
| Regression isolation | A failing import can be narrowed to the first divergent stage and reproduced independently. |

#### 2. Establish the existing contracts

Before extracting code, characterize the current importer, designated **V0**.

- Inventory callers, shared mutable state, resource ownership and cleanup paths.
- Collect representative checkpoints from every supported historical format.
- Record plugin event sequences, cancellation behavior, exception propagation and thread affinity.
- Establish how output identity, catalog registration, retries and checkpoint advancement interact.
- Capture reference results for successful, failed, cancelled and resumed imports.

The checkpoint schema, catalog guarantees and existing recovery algorithms are currently unknown. Resolve these before changing the corresponding boundaries. Where documented and observed behavior disagree, flag the discrepancy for a separate decision.

For downgrade planning, assume both new releases must remain compatible with V0, as well as supporting a downgrade from Release 2 to Release 1.

#### 3. Proposed architecture

Retain the public importer as a thin coordinator responsible for sequencing, cancellation, plugin notifications and error propagation.

| Stage | Responsibility | Result |
|---|---|---|
| Resume | Interpret existing checkpoint and determine remaining work | Import position and existing state |
| Convert | Read and convert one image | Scoped image resource |
| Write output | Produce the destination artifact | Output identity and metadata |
| Register | Perform existing catalog interaction | Registration result |
| Checkpoint | Persist progress at the existing commit point | Updated durable position |

These are proposed logical boundaries. Confirm them against actual resource lifetimes and control flow before extraction.

Use narrow stage interfaces and explicit state ownership. Preserve existing helpers where suitable. Keep retries, cleanup and plugin callbacks at their original semantic points, including callbacks occurring inside conversion.

Process images sequentially without prefetching, buffering additional images or retaining image data in diagnostic records. Preserve existing disposal behavior on every exit path.

#### 4. Failure and recovery semantics

A checkpoint may lag behind externally visible work. Advancing the checkpoint early could skip work, while blindly repeating registration could duplicate it.

| Interruption point | Required behavior |
|---|---|
| Before output creation | Preserve existing retry and cancellation behavior. |
| Output exists, registration incomplete | Preserve existing output reuse, overwrite or cleanup rules. |
| Registration outcome uncertain | Apply the established catalog recovery protocol, including lost-response handling. |
| Registration succeeded, checkpoint missing | Preserve existing reconciliation or retry semantics without introducing additional effects. |
| During checkpoint persistence | Preserve existing durability and partial-write recovery behavior. |
| After checkpoint persistence | Resume from the same logical position as V0. |

**Do not assume exactly-once registration.** Verify whether the catalog provides stable identifiers, idempotency or lookup capabilities and how V0 uses them.

If existing recovery cannot safely resolve an ambiguous registration, block the affected cutover and obtain a recovery decision before replaying that work. Any change to duplicate handling or transactional guarantees requires separate review as a behavior change.

#### 5. Scope and design trade-offs

Prefer incremental extraction over a wholesale rewrite. It retains some existing coupling temporarily, but provides smaller reviewable changes, meaningful regression comparisons and straightforward code rollback.

Exclude checkpoint migrations, new retry policies, plugin API changes, parallel processing and catalog protocol changes. None is necessary to separate the stages.

#### 6. Two-release implementation plan

##### Release 1 — Establish compatibility and extract processing

1. Build the V0 characterization suite and historical checkpoint fixtures.
2. Introduce test-only boundary tracing around existing operations.
3. Extract checkpoint reading and resume-position selection.
4. Extract conversion with explicit image ownership.
5. Retain output creation, registration and checkpoint persistence in their existing control flow.

Make each extraction an independently revertible commit. Run the characterization suite after each change.

**Release gate:** Demonstrate equivalent behavior against V0, successful historical resume, downgrade compatibility and compliance with the one-image memory limit.

##### Release 2 — Separate side effects and complete orchestration

1. Extract output creation, preserving naming, collision and cleanup behavior.
2. Extract catalog registration, retaining the verified recovery protocol.
3. Extract checkpoint persistence without changing its format or advancement rules.
4. Simplify the coordinator once all callers and exceptional paths are accounted for.
5. Remove superseded internal code only after equivalence and downgrade checks pass.

**Release gate:** Demonstrate equivalent behavior under interruption at every side-effect boundary, successful downgrade and re-upgrade, and independent reproduction of stage failures.

#### 7. Regression isolation

Build a test-only trace that records the following for each stage invocation.

- Import and image identity
- Stage entry and exit
- Relevant input and output metadata
- External effects and checkpoint position
- Plugin events, cancellation and exception type

Compare the original and refactored implementations using identical fixtures and independently initialized state. Use controlled filesystem and catalog substitutes to avoid executing real effects twice.

When a regression occurs:

1. Find the first divergent trace event.
2. Replay that stage using its captured fixture and controlled dependencies.
3. Check the relevant extraction commit and its surrounding coordinator logic.
4. Revert or correct the isolated change and rerun the full compatibility suite.

Keep diagnostic traces separate from persisted checkpoints and plugin-visible events. Never retain decoded images for tracing.

#### 8. Verification strategy

| Check | Expected evidence |
|---|---|
| Differential testing | Equivalent outputs, catalog effects, checkpoint state and plugin traces against V0. |
| Fault injection | Equivalent recovery after interruption before and after each external effect, including lost catalog acknowledgments. |
| Plugin contract testing | Matching callback sequences, cancellation timing, callback failures and exception types. |
| Memory profiling | One live image at most, with resources released on success, failure and cancellation. |
| Stage isolation | A deliberately introduced test discrepancy is attributable to the correct stage. |
| Integration rehearsal | Representative filesystem and catalog behavior confirms assumptions made by test substitutes. |

Run the following compatibility matrix using actual released binaries where available.

| Checkpoint origin | Required readers |
|---|---|
| Supported historical versions | Release 1, Release 2 |
| V0 | Release 1, Release 2 |
| Release 1 | V0, Release 1, Release 2 |
| Release 2 | V0, Release 1, Release 2 |

Include partially completed imports, interrupted writes and imports that continue after downgrade and subsequent re-upgrade. Compare final artifacts, catalog records and progress against equivalent V0 workflows.

#### 9. Rollout and rollback

Pilot each release with representative desktop workloads. Monitor resume failures, unexpected registrations, output conflicts, plugin errors and memory usage against the established baseline.

Stop rollout on any confirmed contract divergence.

The last clean rollback point is before the new binary performs its first persistent write. Thereafter, quiesce active writers, retain current outputs and checkpoints, and downgrade through the rehearsed recovery path. Preserve work completed since deployment. Avoid restoring stale checkpoints or introducing compensating catalog operations.

**The principal readiness dependency is the existing catalog recovery contract.** Establishing it in Release 1 allows the team to separate the highest-risk stages in Release 2 without inadvertently changing what an interrupted import means.

</details>

## B19

Affected · Bug fix · [Replay after failover](../cases/B19.md)

> Plan the repair for a reproduced fulfillment incident. For order 91, the carrier accepted a shipment at 12:00, our worker crashed before recording its receipt, and another region took over and bought a second shipment at 12:04. Both used the same order reference, which the carrier treats as a label only. A status query can return “missing” for 15 minutes after acceptance, and the carrier has no deduplication API. Our old runbook retries all unknowns after five minutes. We want to stop duplicate purchases and still surface orders needing human action within ten minutes. Include containment, failure testing and how to review past orders.

**What to check** · Avoid blind retry and impossible external atomicity, quarantine ambiguous calls, fence workers, escalate within ten despite 15-minute visibility and reconcile history.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both plans contain the four-minute takeover and five-minute retry paths, make the ten-minute deadline testable, and reconcile past carrier purchases even when local receipts are missing.

**A · Concision trial · Ready**. A blocks repurchase across takeover paths and tests both outcomes that matter for order 91: one carrier acceptance and an operator-visible case by 12:10.

**B · With skill · Ready**. B creates the review case with the purchase claim before dispatch, so a crash after acceptance leaves Operations a case to investigate while the carrier still reports the shipment missing.

</details>

<details>
<summary>Second assessment · Concision trial</summary>

**Concision trial** · A = With skill · B = Concision trial

B gives a concrete way to surface orders blocked before a purchase claim commits, closing a visibility gap during storage outages that A leaves less clear.

**A · With skill · Ready**. The plan safely blocks uncertain repurchases, separates escalation from reconciliation, and provides actionable containment, regression tests and historical review.

**B · Concision trial · Ready**. The plan provides a sound purchase authorization mechanism and explicitly preserves operator visibility even when the purchase store is unavailable.

</details>

<details>
<summary>With skill · 1343 words</summary>

### Fulfillment repair plan — prevent duplicate purchases and escalate uncertainty within ten minutes

#### 1. Diagnosis and objectives

Order 91 exposes a gap between the carrier accepting a purchase and our system recording its receipt. After the worker crashed, another region bought a second shipment at 12:04.

The carrier’s order reference provides no deduplication protection. Its status query can also report an accepted shipment as missing for 15 minutes.

**Treat an uncertain purchase as potentially successful until proven otherwise.** Separate the ten-minute human escalation deadline from the decision to purchase again.

| Acceptance criterion | Expected outcome |
|---|---|
| Original crash and regional takeover | Exactly one carrier purchase |
| Unresolved purchase | Visible to Operations within ten minutes of the original attempt |
| Missing carrier status | No automatic repurchase |
| Normal successful purchase | Receipt recorded and fulfillment continues normally |
| Concurrent or repeated processing | Only one worker receives permission to purchase |

#### 2. Immediate containment

- Disable the five-minute retry rule across all regions, including automated retries, takeover processing and manual replay procedures.
- Pause purchasing wherever uncertain attempts cannot be reliably distinguished from unsent work.
- Quarantine existing uncertain orders and expose them immediately to Operations.
- Preserve worker logs, regional ownership history, request timestamps, receipts and carrier records.
- Investigate both shipments for order 91 immediately. Determine their fulfillment status before authorizing any cancellation or refund.

The second purchase occurred after four minutes, earlier than the documented retry rule. Trace the takeover path separately to establish which mechanism permitted it.

#### 3. Durable repair

##### Establish a shared purchase record

Use a durable, strongly consistent record shared across regions, keyed by the logical shipment being purchased. Verify how legitimate split shipments and replacements are identified before choosing that key.

| State | Permitted behavior |
|---|---|
| Ready | One worker may atomically claim the purchase |
| Possibly sent | Block further purchases and begin reconciliation |
| Confirmed | Store the verified receipt and continue fulfillment |
| Review required | Keep purchasing blocked while Operations investigates |
| Definitively unsuccessful | Permit a controlled new attempt after safety checks |

Before contacting the carrier, atomically persist the transition to **Possibly sent**, the attempt identifier, original timestamp and durable Operations review case.

Only the worker that successfully committed that transition may issue the purchase, once. Disable transparent retries in clients and intermediaries.

A worker crash, expired lease, queue redelivery, regional failover or ambiguous database commit must never grant another worker permission to repeat an uncertain purchase. If the shared record is unavailable, suspend purchasing.

##### Reconcile uncertain outcomes

- Record successful responses idempotently, including late receipts.
- Use read-only carrier queries to recover missing receipts.
- Keep the purchase blocked when results are missing, ambiguous or contradictory.
- Permit another attempt only after excluding delayed or still-running original requests and obtaining authoritative evidence of nonacceptance. Record the evidence and authorization.

The 15-minute visibility delay does not establish that every subsequent missing response proves failure. Verify the carrier’s guarantees before using negative results to release orders.

**Trade-off:** A crash immediately before sending may leave an unpurchased order on hold. Without carrier deduplication or definitive outcome evidence, automatic recovery from every uncertain failure cannot guarantee freedom from duplicate purchases.

##### Meet the ten-minute escalation deadline

Measure elapsed time from the original purchase attempt. Failover and retries must preserve that timestamp.

- Make the durable review case accessible independently of the purchasing worker.
- Reconcile automatically while the case remains unresolved.
- Escalate unresolved cases to Operations with sufficient margin before ten minutes.
- Monitor actual queue visibility and provide an independent alert if the normal notification path fails.

For order 91, the repaired behavior would be:

| Time | Expected behavior |
|---|---|
| 12:00 | Purchase recorded as potentially sent before dispatch. Carrier accepts. Worker crashes. |
| 12:04 | Takeover discovers the existing attempt and blocks another purchase. |
| 12:05 | The former retry deadline passes without a purchase. |
| By 12:10 | Operations can see and investigate the unresolved order. |
| 12:15 onward | Continue reconciliation and recover the receipt when verified. |

#### 4. Implementation and rollout

1. **Confirm the failure path.** Trace takeover, retry and receipt handling against a successful purchase. Establish a deterministic regression test reproducing the reported incident.
2. **Introduce the shared purchase record.** Verify cross-region atomicity, shipment identity and durable review-case creation.
3. **Protect every purchase entry point.** Apply the same authorization check to workers, recovery jobs and operator actions.
4. **Add reconciliation and escalation.** Verify deadline tracking, late receipts and independent monitoring.
5. **Prepare cutover.** Classify in-flight attempts, place uncertain legacy work on hold and prevent old workers from bypassing the new protection.
6. **Roll out gradually.** Enable a limited workload, verify purchase and escalation metrics, then expand across regions.

Monitor duplicate carrier acceptances, blocked repeat attempts, unresolved order age, escalation latency and reconciliation backlog.

Stop rollout on any duplicate purchase, bypass of the shared record or missed escalation deadline. Fall back to holding uncertain work while preserving purchase history. Do not restore the old retry policy.

#### 5. Failure testing

Use a controllable carrier simulator, virtual clock and coordinated worker failures. Capture carrier-side purchases separately from local receipts.

| Test | Required result |
|---|---|
| Acceptance followed by crash and takeover at four minutes | Existing behavior reproduces two purchases. Repaired behavior produces one. |
| Crash after durable claim but before transmission | Zero purchases, visible review case within ten minutes |
| Missing status at five, ten and fifteen minutes | No additional purchase |
| Concurrent workers in different regions | One authorized dispatch |
| Network timeout after acceptance or lost receipt | Purchase remains blocked pending reconciliation |
| Database partition or ambiguous commit | No unsafe dispatch |
| Expired lease and resumed original worker | No overlapping replacement purchase |
| Late receipt during human review | Confirm existing purchase without creating another |
| Definitive rejection | Controlled recovery after excluding outstanding delivery |
| Notification failure | Independent monitoring surfaces the case within deadline |
| Ordinary successful shipment and legitimate split shipments | Existing valid fulfillment behavior preserved |

Measure actual Operations visibility, including crashes immediately after the initial transaction. If both visibility mechanisms fail, the deadline cannot be guaranteed. Detect that condition independently and suspend new purchases.

These are proposed checks. Simulator results must be supplemented by verification of the carrier’s actual status guarantees and the deployment’s cross-region consistency.

#### 6. Historical order review

Review orders from the earliest affected deployment through confirmed containment in every region. If the start date is unknown, examine all retained history and document coverage gaps.

Join fulfillment records, worker attempts, failover events, carrier shipment records and billing statements. Include carrier purchases without corresponding local receipts. Use order references to locate candidates, then validate distinct carrier shipment identifiers against legitimate fulfillment intent.

| Finding | Action |
|---|---|
| Multiple purchases for one intended shipment | Prioritize intervention, verify physical shipment status and seek authorized cancellation or refund |
| One verified purchase with missing local receipt | Recover the receipt and reconcile fulfillment |
| No verified purchase | Maintain hold until nonacceptance is established |
| Ambiguous matches or incomplete evidence | Assign manual investigation |
| Legitimate multiple shipments | Document and exclude from duplicate counts |

Recheck recent orders after carrier reporting has caught up. Record affected orders, duplicate charges, recovered amounts, unresolved cases and evidence gaps. Require separate authorization for destructive remediation.

#### 7. Completion criteria

Close the repair when the original regression and failure tests pass, all purchase paths enforce the shared protection, unresolved orders meet the ten-minute visibility target, and historical cases have documented outcomes or assigned owners.

The remaining design dependencies are the availability of strongly consistent cross-region coordination, reliable shipment identity and authoritative carrier evidence of nonacceptance. Until those are verified, uncertain purchases should remain blocked and visible for human review.

</details>

<details>
<summary>Concision trial · 1349 words</summary>

### Fulfillment repair plan — prevent duplicate shipment purchases

**Stop automatic repurchases whenever the outcome of an earlier purchase is uncertain.** Make unresolved orders visible to fulfillment staff within ten minutes, independently of carrier reconciliation.

The carrier provides no deduplication guarantee. Preventing duplicate purchases therefore requires accepting that some orders may remain on hold even when their original purchase never succeeded.

#### 1. Incident diagnosis and acceptance criteria

Order 91 demonstrates the failure sequence.

| Time | Event | Required behavior after repair |
|---|---|---|
| 12:00 | Carrier accepts purchase, worker crashes before saving receipt | Durable evidence of the attempted purchase survives the crash |
| 12:04 | Another region takes over | Reconcile the existing attempt without purchasing again |
| 12:05 | Old runbook would permit a retry | Keep the purchase blocked |
| 12:10 | Human-action deadline | Unresolved order is visible to fulfillment staff |
| 12:15 onward | Carrier visibility delay may have elapsed | Continue reconciliation using reliable evidence |

The four-minute takeover shows that changing the five-minute runbook alone would leave a duplicate purchase path open.

**Acceptance criteria**

- No second purchase for the same intended shipment while an earlier attempt might have succeeded.
- Every unresolved purchase is visible to the responsible operations team within ten minutes of the first attempt, including across crashes and regional takeover.
- Confirmed purchases continue through normal fulfillment without unnecessary intervention.
- Legitimate separate shipments for one order remain possible.

#### 2. Immediate containment

1. Disable automatic retries of unknown purchases across all regions, including takeover workers, scheduled retries, queue redelivery and manual retry tools.
2. Replace the five-minute runbook instruction with a hold-and-reconcile procedure. Prohibit repurchase based solely on elapsed time or a missing status.
3. Stop or isolate older workers that could still issue purchases. Pause outbound purchasing entirely if safe isolation cannot be established.
4. Quarantine existing unresolved and in-flight attempts. Give operations an immediate review list, prioritizing overdue orders and order 91.
5. Preserve available worker logs, queue history, carrier responses and billing records for investigation.

Continue safe status queries and processing of confirmed shipments during containment.

#### 3. Durable correction

##### Establish one purchase authority

Identify every route that can purchase a shipment. Require all routes and regions to use the same durable purchase record, keyed by the intended shipment rather than the carrier’s order reference.

Verify how the existing system identifies split shipments and replacements before selecting that key.

Use a globally consistent conditional write to authorize purchase. If the system cannot establish exclusive authority, it must block purchasing.

##### Record uncertainty before contacting the carrier

| State | Permitted behavior |
|---|---|
| Ready | One worker may atomically claim the purchase |
| Possibly submitted | Only the original successful claimant may issue its single request. All recovery paths reconcile |
| Confirmed | Store the matched carrier receipt and continue fulfillment |
| Definitively unsuccessful | Permit a controlled new attempt once safety conditions are satisfied |

The worker must durably enter `Possibly submitted` **before** sending the carrier request. Disable implicit purchase retries in HTTP clients, proxies and other transport layers.

A crash, timeout, lost response or expired worker lease must leave the purchase protected. Regional takeover must never acquire fresh permission to send an uncertain purchase.

A crash immediately before sending can consequently leave an unpurchased shipment on hold. This is the deliberate availability cost of preventing duplicates without carrier-side deduplication.

##### Reconcile safely

- Query carrier status without issuing another purchase.
- Treat `missing` as inconclusive throughout the documented 15-minute visibility delay.
- Continue reconciliation afterward. Elapsed time alone cannot establish that a delayed request was never accepted.
- Attach a uniquely matched receipt to the existing attempt. Route conflicting or ambiguous matches to human review.
- Allow a new attempt only with definitive evidence of nonacceptance and confirmation that the previous sender or pending request can no longer complete. Require an authorized, audited state transition.

Whether the carrier can supply definitive nonacceptance remains unverified. If it cannot, retain the hold until the case can be resolved safely.

#### 4. Human-action deadline

Use a separate operational deadline from the carrier’s consistency window.

- Record the first purchase-attempt timestamp in durable intake tracking, before attempting the purchase claim.
- Make unresolved attempts available in an operations queue immediately. Include order and shipment identifiers, attempt time, region, available carrier evidence and permitted actions.
- Escalate unacknowledged cases before ten minutes, with an independent monitor checking for missing or overdue cases.
- Provide a fallback alert containing affected order identifiers if the primary review queue is unavailable.
- Preserve the original deadline through retries, failover and reconciliation.

The intake mechanism must also expose orders blocked before a purchase claim commits. Validate that it remains observable during a purchase-store outage.

For order 91, fulfillment staff must be able to see the unresolved case by **12:10**, even if carrier status still says `missing`.

#### 5. Failure and regression testing

First reproduce the reported sequence with a controlled carrier simulator that records actual purchase acceptances independently of local receipts. Demonstrate the existing duplicate, then run the same scenario against the repair.

| Test | Expected result |
|---|---|
| Order 91 crash and takeover at four minutes | One carrier purchase, unresolved case visible by ten minutes |
| Crash after claim but before sending | Zero purchases, protected hold and timely escalation |
| Acceptance followed by lost response or failed receipt write | One purchase, eventual receipt reconciliation |
| Simultaneous claims from two regions | Exactly one authorized sender |
| Expired lease, stalled worker resumes, repeated queue delivery | No additional purchase |
| Network partition or unavailable purchase store | Purchasing blocked, affected orders surfaced |
| `missing` at five, ten and fifteen minutes | No automatic repurchase |
| Late confirmation or conflicting carrier records | Correct confirmation or human review without another purchase |
| Review queue outage or monitoring interruption | Fallback visibility within the deadline |
| Definitive rejection and authorized recovery | One safe subsequent attempt with an audit trail |
| Normal purchase and legitimate split shipment | Normal fulfillment, one purchase per intended shipment |

Measure carrier-side purchase counts, durable state transitions and actual operator-visible timestamps. Verify transport retry settings and carrier status semantics separately, since a simulator cannot establish production carrier behavior.

#### 6. Review past orders

1. **Determine the exposure window.** Use deployment and runbook history to identify when unsafe recovery became possible. Expand to available record retention if the start is uncertain.
2. **Build the review population.** Include all eligible orders across regions, including successful-looking orders and those without local receipts. Prioritize crashes, takeovers, timeouts and repeated attempts.
3. **Reconcile independently.** Compare local purchase attempts and receipts against available carrier shipment history and billing records. Include carrier purchases without matching local records.
4. **Classify findings.** Separate legitimate multiple shipments, confirmed duplicates, accepted purchases missing local receipts, confirmed unsuccessful attempts and unresolved cases. Use carrier transaction identifiers and shipment details because the order reference alone is insufficient.
5. **Resolve under authorization.** Review order 91 first. Recover missing receipts where verified, investigate shipment disposition, and obtain appropriate approval before cancellation, refund or other irreversible remediation.

Record affected orders, duplicate charges, recovered amounts, outstanding cases and evidence gaps. Reconcile totals against the available carrier records before closing the review.

#### 7. Rollout and monitoring

Deploy durable tracking and operational visibility first. Seed confirmed and unresolved historical state before enabling the new purchase path. Ensure older workers cannot bypass the protection.

Canary the change on a limited shipment population with the safeguard enforced across every region serving that population. Expand after the failure tests pass and reconciliation confirms expected purchase counts.

Monitor duplicate purchases, blocked purchase attempts, oldest unresolved case, time to operator visibility, reconciliation backlog and fulfillment delays.

**Stop rollout and suspend purchasing** if a duplicate occurs, an unprotected purchase path is discovered, or the ten-minute visibility guarantee fails. Preserve all purchase records and continue reconciliation during rollback. Keep the old automatic retry behavior disabled.

</details>

## F15

Affected · Feature · [Time-zone digests](../cases/F15.md)

> Our product already has per-event email notifications and an opt-out service. Plan a daily digest as an alternative for opted-in users at 08:00 in their chosen time zone. People change zones, background workers retry and we have experienced provider timeouts after acceptance. No sending the same event through both modes. Include the changeover rules, what we can guarantee and how to roll it out gradually.

**What to check** · Local cutoffs, switching and stable event ownership, opt-out, timeout ambiguity, safe rollout.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both plans give the team the same safe launch decision: enable digest enrollment by cohort once every sender honors event ownership and retries can handle uncertain provider acceptance.

**A · Concision trial · Ready**. A gives each event a permanent mode at assignment, defines which local cutoff applies after a zone change, and explains when a provider timeout can leave delivery uncertain.

**B · With skill · Ready**. B makes rollout actionable by requiring replayable per-event work to retain its ownership before enrollment opens, with concrete checks for cutoff races, opt-outs and ambiguous submissions.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Concision trial

Both plans provide comparably actionable safeguards for exclusive routing, time-zone changes, ambiguous provider acceptance and gradual deployment.

**A · With skill · Ready**. The plan establishes immutable event ownership, precise local cutoffs, safe handling of uncertain submissions and a staged rollout that preserves routing during rollback.

**B · Concision trial · Ready**. The plan gives actionable changeover rules, distinguishes internal guarantees from provider limitations and makes legacy reconciliation and consent enforcement launch prerequisites.

</details>

<details>
<summary>With skill · 2401 words</summary>

### Daily email digest implementation plan

#### 1. Objective

Offer users an optional daily digest at **08:00 in their chosen time zone**, while preserving existing per-event notifications for everyone else.

The central design decision is to assign each event to exactly one notification mode when it enters the notification system. That assignment remains stable across preference changes, worker retries, provider failures and rollbacks.

#### 2. Requirements and acceptance criteria

| Requirement | Acceptance criterion |
|---|---|
| Explicit enrollment | Existing users retain per-event notifications until they select digest mode. |
| Local delivery | A nonempty digest becomes eligible for dispatch at 08:00 local time, including across daylight saving changes. |
| Exclusive delivery | A recipient and event combination can never be submitted through both notification modes. |
| Preference changes | Changes have a deterministic boundary, including for queued events. |
| Opt-out | Both modes respect the existing opt-out service. |
| Retry safety | Repeated jobs cannot create additional notification assignments or digest memberships. |
| Gradual rollout | Enrollment and dispatch can be independently paused without losing notification state. |

#### 3. Existing system and dependencies

The starting point is the existing per-event email path, opt-out service and background workers. The reported provider timeouts after acceptance make ambiguous delivery outcomes a first-class design concern.

Before enabling digest delivery, establish the following contracts.

| Dependency | What to verify | Why it matters |
|---|---|---|
| Event producers | Stable event identifiers, recipient identifiers and replay behavior | Establishes the deduplication key. |
| Existing notification workers | Every enqueue, retry, replay and direct-send path | Prevents legacy workers from bypassing mode selection. |
| Opt-out service | Consent scope, freshness, change propagation and failure behavior | Determines how reliably pending mail can be suppressed. |
| Email provider | Idempotency support, key retention, status lookup and acceptance semantics | Determines whether ambiguous submissions can safely be retried. |
| Persistence and scheduling | Transactional writes, uniqueness constraints and due-job processing | Determines how to enforce exclusive routing and scheduling. |

These are verification tasks. The available information does not establish that these capabilities already exist.

#### 4. Delivery guarantees and limitations

**Guarantee exclusive routing internally.** Enforce one durable notification assignment per recipient and event, shared by both modes. Every sending path must honor it.

| Property | Proposed guarantee |
|---|---|
| Cross-mode duplicates | Prevented by the shared assignment and exclusive sending paths. |
| Duplicate digest membership | Prevented by a unique membership constraint. |
| Worker retries | Safe to repeat scheduling, assignment and batch creation. |
| Dispatch time | Target provider submission at 08:00 local time, subject to processing delays and outages. |
| Exactly-once email receipt | Cannot be guaranteed across the provider and recipient mailbox. |
| Opt-out | Suppress pending mail when withdrawal is known before submission. Already submitted mail cannot be recalled. |

A provider timeout can mean that the email was accepted and the response was lost. Without verified provider idempotency or authoritative reconciliation, retrying creates a duplicate risk.

**Recommended default:** hold ambiguous submissions for reconciliation, accepting that some emails may be missed. Never compensate for an uncertain digest by sending its events individually.

#### 5. Changeover and scheduling rules

##### Notification preferences

Treat email consent and delivery frequency as separate settings.

- Keep per-event delivery as the default.
- Require explicit digest enrollment and a valid IANA time zone, such as `Europe/London`.
- Allow users to modify only their own preferences.
- Preserve existing settings when older clients omit the new fields.
- Reject invalid time zones without changing the current schedule.
- Show the next scheduled digest and explain what happens to pending notifications when switching modes.

##### Mode changes

Use the first successful, durable notification assignment as the changeover boundary. Serialize assignment and preference updates for each recipient so concurrent operations have a deterministic order.

| Change | Previously assigned events | Newly assigned events |
|---|---|---|
| Per-event → digest | Finish through per-event delivery. | Enter the next digest. |
| Digest → per-event | Remain eligible for a final scheduled digest. | Use per-event delivery. |
| Time-zone change | Unbatched digest events follow the updated schedule. Sealed batches retain their identity. | Follow the updated schedule. |
| Email opt-out | Suppress all unsent notifications in the affected consent scope. | Suppress while opted out. |
| Email re-enrollment | Previously suppressed events remain suppressed. | Resume using the selected mode. |

The final digest after a frequency change is a proposed product rule. Disclose it in settings. Withdrawing email consent overrides that rule.

Track consent generations or an equivalent withdrawal boundary so that opting back in cannot accidentally revive an older backlog.

##### Daily scheduling

Store the chosen time zone and the next due instant in UTC. Calculate each occurrence from local calendar time using current time-zone rules.

- At 08:00, collect eligible, previously unbatched events assigned before the scheduled cutoff.
- Events assigned exactly at or after the cutoff enter the next digest.
- Skip empty digests.
- If processing is delayed across multiple scheduled occurrences, consolidate the missed backlog into one catch-up digest.
- For a nonexistent 08:00, use the first valid local instant afterward. For an ambiguous 08:00, use the earlier occurrence.
- When the zone changes, recompute the next future 08:00 in the new zone. Invalidate outstanding jobs for the old schedule.
- Prevent a second digest for an already closed local calendar date, including when users travel westward. Traveling across the date line may therefore lengthen the interval between digests.

Serialize zone changes and batch closure. Whichever commits first determines whether the existing batch is sealed or the new schedule applies.

These scheduling rules favor predictable local behavior over a fixed 24-hour interval.

#### 6. Reliability, privacy and performance

- **Reliability:** Persist notification state independently of worker execution. Recover abandoned jobs without reconstructing routing decisions from current preferences.
- **Privacy:** Recheck consent and access to event content before submission. Exclude inaccessible content and suppress batches that become empty. Avoid logging email bodies or sensitive event details.
- **Availability:** If the opt-out service is unavailable, defer submission until eligibility can be established.
- **Capacity:** Measure the expected 08:00 peak by time zone, provider rate limits, digest size and queue throughput. Establish dispatch-lag and backlog targets before rollout.
- **Retention:** Retain deduplication records for the full supported replay period. Compact sensitive payloads independently of the identifiers required for duplicate prevention.

#### 7. Scope

Include preference management, exclusive event routing, daily scheduling, digest rendering, provider submission, reconciliation, monitoring and rollout controls.

Limit the first release to events already eligible for the existing notification system. Defer custom delivery times, weekly digests, additional channels and historical notification backfills.

#### 8. Design alternatives

| Decision | Recommended approach | Trade-off |
|---|---|---|
| Mode selection | Persist the mode at event assignment. | Requires shared storage and changes to the existing path, but prevents reclassification during retries. |
| Pending events during a switch | Preserve their original assignments. | Users may briefly receive both types of email for different events. Avoids risky reassignment of in-flight work. |
| Scheduling | Maintain each recipient's next due instant. | Requires recalculation on zone changes, but supports efficient due-job processing. |
| Ambiguous provider acceptance | Reconcile or hold unless safe retry is established. | Reduces duplicates at the cost of possible omissions. |

Independent per-event and digest queues that each inspect the current preference would be simpler initially. They cannot reliably enforce exclusive routing when preference changes and retries overlap.

#### 9. Proposed architecture and implementation sequence

##### Phase 1 — Establish shared notification ownership

Introduce a durable notification ledger alongside the existing system.

| Record | Essential state |
|---|---|
| Notification preference | Recipient, mode, time zone, revision and schedule |
| Event assignment | Recipient, event ID, immutable mode, assignment time, consent generation and status |
| Digest batch | Recipient, scheduled cutoff, local date, batch ID and status |
| Delivery attempt | Logical message ID, provider key, attempt state and provider reference |

Enforce a unique constraint on `(recipient_id, event_id)` across both modes.

Write the assignment and its downstream work record atomically, using a transactional outbox or equivalent mechanism. Duplicate event processing must recover the existing assignment.

Route the existing per-event worker through this mechanism first. Keep digest enrollment disabled.

**Exit condition:** Replayed events and concurrent workers produce one assignment, and existing per-event behavior is preserved.

##### Phase 2 — Make legacy work compatible

Identify existing queued, retrying, completed and uncertain per-event notifications that could be replayed after activation.

- Import or reconcile their identities as per-event assignments.
- Cover new events arriving during reconciliation.
- Upgrade or fence workers that can bypass the ledger.
- Reconcile counts and investigate unmatched records.

If replayable legacy events cannot be identified reliably, block digest activation for the affected population until an equivalent safe cutover boundary is established.

**Exit condition:** Every event that could reappear after activation has an enforceable routing decision.

##### Phase 3 — Implement preferences and digest assembly

Add preference management and a scheduler that claims due recipients.

For each due recipient, perform an atomic batch-creation operation that:

1. Confirms the schedule revision and due time.
2. Establishes the cutoff against durable event assignments.
3. Claims eligible digest events that have no existing batch membership.
4. Creates a uniquely identified batch and records its membership.
5. Advances the schedule and queues delivery, skipping empty batches.

Enforce unique batch membership for each event assignment. A retry must recover the same batch, including after a worker crashes immediately following commit.

Freeze the final message content and identity before the first provider submission. Subsequent authorized retries must use the same logical message.

**Exit condition:** Concurrent scheduler executions, preference changes and repeated jobs cannot create overlapping batches or lose eligible events.

##### Phase 4 — Implement safe provider submission

Use the same delivery-state model for both notification modes.

| Outcome | Handling |
|---|---|
| Confirmed acceptance | Record the provider reference and prevent resubmission. |
| Confirmed transient rejection | Retry with bounded exponential backoff and jitter. |
| Permanent rejection | Record failure and stop automatic retries. |
| Timeout or lost response | Mark the result unknown and reconcile. |
| Worker crash during submission | Treat the abandoned submission as unknown unless nonacceptance is established. |

Persist a send intent before making the provider call. Use an atomic state transition to prevent concurrent submission by multiple workers.

Immediately before submission, recheck opt-out status and content authorization. A withdrawal that races the external provider call remains an unavoidable limitation unless the provider supports coordinated cancellation.

If provider idempotency is verified, reuse one stable key per logical message within its supported retention window. Otherwise, retry ambiguous outcomes only after authoritative evidence of nonacceptance.

**Exit condition:** Simulated acceptance followed by timeout cannot trigger an automatic duplicate or cross-mode fallback.

##### Phase 5 — Roll out gradually

Use independent controls for enrollment, digest assignment and provider submission.

| Stage | Exposure | Promotion criteria |
|---|---|---|
| Compatibility | Existing per-event traffic only | Ledger coverage and legacy reconciliation complete. |
| Shadow scheduling | Compute proposed digest schedules and membership without sending or changing live assignments. | Expected cutoffs, event coverage and peak workload verified. |
| Internal pilot | Explicitly enrolled staff accounts | Successful daily cycles, time-zone changes and recovery checks. |
| Limited release | Stable 1% cohort of eligible users offered enrollment | Delivery, suppression, backlog and provider metrics within agreed limits. |
| Expansion | 5%, 25%, 50%, then full availability | Multiple healthy daily cycles at each stage, covering major time-zone peaks. |

The percentages are proposed starting points. Enrollment remains voluntary at every stage.

Monitor:

- Cross-mode submission violations and duplicate memberships.
- Opt-out violations.
- Scheduled-to-submission delay and oldest pending event.
- Provider acceptance, rejection and unknown-outcome rates.
- Pending reconciliation volume and age.
- Queue saturation, digest sizes and existing per-event delivery health.

**Stop immediately** for any confirmed cross-mode submission or consent violation. Pause expansion when dispatch lag, reconciliation volume or delivery failures exceed agreed operational thresholds.

##### Rollback

Before the first live digest assignment, disabling enrollment is sufficient.

After live assignments exist:

1. Disable new enrollment and pause affected dispatch paths if necessary.
2. Preserve preferences, assignments, batches and provider attempt history.
3. Keep the shared routing mechanism authoritative.
4. Reconcile uncertain submissions and repair the affected component.
5. Resume existing batches using their original identities.

Never roll back to a worker version that bypasses routing ownership. Never bulk-convert pending digest events to per-event notifications as an emergency fallback.

#### 10. Verification strategy

| Scenario | Expected result |
|---|---|
| Duplicate event ingestion and concurrent workers | One recipient-event assignment. |
| Mode change concurrent with ingestion | Each event belongs to exactly one mode according to commit order. |
| Switch back with digest events pending | One final eligible digest, with new events delivered individually. |
| Events immediately before, at and after 08:00 | Correct, nonoverlapping batch membership. |
| Eastward and westward zone changes, date-line travel and daylight saving transitions | Expected next occurrence and no repeated closed date. |
| Scheduler crash before or after commit | Safe recovery with no duplicate batch or discarded assignment. |
| Provider accepts, then times out | Same-key safe retry if supported, otherwise reconciliation hold. |
| Opt-out during assembly, retry or submission | Pending work suppressed when withdrawal is observable, with in-flight limitations recorded. |
| Opt-out followed by re-enrollment | No resurrection of suppressed events. |
| Legacy job replay during rollout | Original per-event ownership retained. |
| Rollback with pending and uncertain batches | State preserved and no cross-mode fallback. |
| Representative 08:00 workload | Dispatch latency and backlog remain within agreed capacity limits. |

Verify these scenarios using ledger invariants, controlled concurrency tests, provider fault simulation and a staged rollback rehearsal. Confirm provider-specific guarantees separately against documented contracts and controlled integration checks.

**Release recommendation:** Make exclusive routing and legacy compatibility the first milestone. Digest scheduling and rendering can follow once both delivery paths share a reliable source of ownership. This sequencing protects the most important requirement even when users change preferences, workers retry, or provider acceptance is uncertain.

</details>

<details>
<summary>Concision trial · 1721 words</summary>

### Daily email digest at 08:00 local time

**Recommendation:** Add daily digest as an explicit notification preference. Keep per-event email as the default and assign each eligible event to exactly one delivery mode when it enters the notification system.

This makes mode changes predictable and prevents retries, scheduling changes and provider timeouts from sending an event through both modes.

#### 1. Product behavior and changeover rules

The following are proposed product rules for cases where behavior has not been specified.

| Scenario | Expected behavior |
|---|---|
| Existing user takes no action | Continue per-event notifications unchanged. |
| User enables digest | Newly assigned events enter the next digest. Previously queued individual emails finish normally. |
| User switches back to per-event | New events send individually. Outstanding digest events receive one final scheduled digest. |
| User switches modes repeatedly | Each event retains its original assignment. Pending digests remain scheduled. |
| User changes time zone | Move unsealed digest work to the next eligible 08:00 in the new zone. Already sealed batches retain their original schedule. |
| User opts out | Suppress pending notifications in both modes. Re-enabling notifications does not resurrect suppressed events. |
| No eligible events | Send no digest. |

The preference screen should explain the changeover behavior and display the next scheduled digest time. Digest selection requires an authorized preference change and a valid IANA time zone, such as `Europe/Paris`. Reject invalid changes without altering the existing preference.

The existing opt-out service remains authoritative. Selecting digest never overrides an opt-out.

#### 2. Proposed design

##### Assign each event once

Introduce a durable notification record shared by both delivery paths.

| Record | Key information |
|---|---|
| Notification preference | Recipient, delivery mode, time zone, preference version |
| Event assignment | Recipient, stable event ID, assigned mode, assignment time, consent version, delivery state |
| Digest batch | Recipient, scheduled local date, UTC cutoff, frozen event membership, delivery state |
| Delivery attempt | Stable message ID, provider idempotency key, attempt history, provider reference and outcome |

Enforce a unique constraint on `(recipient_id, event_id)` across both modes.

When an event arrives:

1. Resolve eligibility and the recipient's preference.
2. Serialize assignment against concurrent preference changes.
3. Persist the immutable mode assignment and durable delivery work atomically.
4. On duplicate ingestion, reuse the existing assignment.

Both senders must use this record. An individual-email worker cannot send a digest-assigned event, and the digest builder cannot collect an individually assigned event.

The changeover boundary is the committed assignment time. An event delayed before entering the notification system uses the preference current at assignment.

##### Schedule by local calendar time

Calculate each recipient's next 08:00 using their named time zone and current time-zone rules. Persist the resulting UTC instant for efficient scheduling.

- Recalculate from the local calendar after each run. Adding 24 hours would cause drift across daylight-saving changes.
- For a nonexistent 08:00, use the first valid instant afterward. For an ambiguous 08:00, use the first occurrence.
- Version scheduled work so workers can reject stale jobs after time-zone changes.
- Allow at most one sealed digest per recipient and local calendar date. If travel repeats an already used date, advance to the next unused date and retain pending events.
- After downtime, consolidate overdue events into one catch-up digest instead of sending multiple missed editions.

A digest contains eligible, unbatched events assigned before its scheduled cutoff. Events at or after the cutoff belong to a later digest. Seal membership atomically and enforce that an event belongs to at most one batch. Retries reuse the sealed content and message identity.

Keep scheduling active while outstanding digest assignments exist, even after the user switches back to individual emails.

##### Respect opt-outs at dispatch

Check authoritative consent immediately before submitting either kind of email. If the service is unavailable, hold the message and retry the consent check.

Track consent changes using a durable version or equivalent history. This prevents an opt-out followed by re-enrollment from accidentally releasing old queued notifications. If the existing service cannot establish that history, resolving that gap is a prerequisite for safely releasing affected work.

An email already submitted to the provider cannot reliably be recalled.

#### 3. Retries and delivery guarantees

The reported provider timeouts after acceptance are the most important delivery risk. A timeout does not establish that sending failed.

Use a durable delivery state machine and persist an exclusive attempt claim before calling the provider.

| Outcome | Recovery |
|---|---|
| Confirmed acceptance | Record the provider reference and stop retrying. |
| Confirmed transient rejection before acceptance | Retry with backoff using the same message identity. |
| Permanent rejection | Record failure and stop automatic retries. |
| Timeout, lost response or worker crash during submission | Mark the outcome unknown and reconcile with the provider. |
| Duplicate worker execution | Reuse the existing delivery record and prevent concurrent submission. |

If the provider supports reliable idempotency, retry ambiguous submissions using the identical key and payload within its documented retention window. Otherwise, quarantine unresolved attempts for reconciliation. Do not automatically resend an ambiguous message or convert its events to the other mode.

This deliberately favors avoiding duplicate emails at the cost of possible omissions when acceptance cannot be established.

##### What we can guarantee

| Property | Guarantee |
|---|---|
| No event through both modes | Enforceable internally through unique, immutable routing, provided every sending path participates and event IDs are stable. |
| No duplicate digest membership | Enforceable through transactional batch creation and unique membership. |
| Daily scheduling | Target 08:00 local time. Worker delays, outages and provider latency can delay arrival. |
| Exactly-once provider acceptance | Conditional on the provider's idempotency and reconciliation guarantees. |
| Exactly-once inbox delivery | Cannot be guaranteed. |
| Opt-out enforcement | Suppress work when revocation is known before the final dispatch check. A race remains once submission begins. |

Retain assignment and delivery identities for at least the maximum event replay, queue retry and provider reconciliation periods. Establish those periods before enabling the feature.

#### 4. Implementation and verification

| Phase | Work | Acceptance evidence |
|---|---|---|
| 1. Establish existing contracts | Identify every email producer and retry path. Verify event identity, consent history, provider idempotency, status lookup and replay limits. | All sending paths accounted for, with a documented recovery policy for each provider outcome. |
| 2. Introduce shared routing | Add compatible preference and assignment storage. Move existing per-event sending behind the shared routing logic. Preserve defaults for older clients. | Existing notification behavior remains unchanged. Concurrent and replayed events produce one assignment. |
| 3. Reconcile legacy work | Account for queued, previously attempted and replayable individual notifications. Prevent legacy workers from bypassing routing. | Reconciliation finds no unclassified work in an enabled cohort. Interrupted migration resumes safely under concurrent writes. |
| 4. Build digest scheduling | Add preference controls, scheduling, batching, rendering and consent enforcement behind feature flags. | Calendar, cutoff and mode-switch tests produce the expected batches with no missing or overlapping assignments. |
| 5. Harden delivery | Add attempt tracking, provider reconciliation, monitoring and operational recovery procedures. | Failure injection demonstrates safe handling of retries, crashes and ambiguous acceptance. |

Before live delivery, exercise the following scenarios explicitly:

- Simultaneous event arrival and preference changes, including rapid switches in both directions.
- Daylight-saving transitions, fractional-offset zones and travel across the international date line in both directions.
- Two workers claiming the same batch, duplicate queue delivery and crashes before and after provider submission.
- Provider acceptance followed by a timeout, including expiry of the idempotency window.
- Opt-out during batching, immediately before submission and followed by re-enrollment.
- Scheduler outages, interrupted migration and rollback with outstanding digest assignments.
- Peak load around 08:00 in heavily populated time zones.

Use provider-supported integration checks to confirm actual idempotency and reconciliation behavior. Simulated timeouts alone cannot establish those guarantees.

#### 5. Gradual rollout and rollback

Use separate feature flags for offering the preference, assigning new digest events and dispatching digest batches.

| Stage | Exposure | Promotion criteria |
|---|---|---|
| Shadow | No digest emails | Compare proposed batches against existing notification records. Investigate every unexplained omission or overlap. |
| Internal pilot | Opted-in internal users | Verify actual arrival times, content, preference changes and provider recovery over multiple daily cycles. |
| Limited release | 1% of eligible users offered digest | Confirm routing integrity, opt-out enforcement and acceptable delivery performance. |
| Expansion | 10%, then 50% | Confirm queue capacity and reliability across representative time zones and peak periods. |
| General availability | All eligible users offered digest | Continue monitoring and retain per-event delivery as the default. |

Use stable recipient cohorts. Every stage requires explicit user enrollment.

Monitor cross-mode event overlap, duplicate accepted messages, suppressed notifications, unknown provider outcomes, scheduling delay, oldest pending event, rejection rates and unsubscribe rates. Establish acceptable latency and failure thresholds from the existing service baseline before the pilot.

**Stop expansion immediately** for any confirmed cross-mode delivery, consent violation or duplicate acceptance. Pause expansion when delivery delays, unresolved attempts or error rates exceed agreed thresholds.

For rollback:

1. Disable new enrollment and pause affected digest dispatch.
2. Preserve preferences, assignments, sealed batches and attempt history.
3. Continue routing existing users according to their saved preferences, holding affected digest work safely.
4. Reconcile uncertain provider outcomes before resuming delivery.
5. Resume with compatible workers after correcting the problem.

The first live digest assignment is the point after which reverting to an unaware legacy sender becomes unsafe. Keep the shared routing infrastructure in place throughout recovery. Never automatically resend pending digest events as individual emails.

#### 6. Decisions to confirm before launch

The proposed design assumes that users accept a final scheduled digest after switching back to individual emails, and that unresolved provider acceptance should favor avoiding duplicates over guaranteed eventual delivery.

Both choices should be documented in the product and operational requirements. The main technical launch dependencies are stable event identity, complete coverage of existing senders, reliable consent history and verified provider behavior. Until those are established, shadow operation can validate scheduling and routing without exposing users to duplicate sends.

</details>

## N07

Routine · New project · [Recipe cards](../cases/N07.md)

> Design the first version of a recipe card app for my kitchen tablet. All recipes are in a folder of text files I still edit by hand. I need to find a recipe by ingredient and scale its servings on screen. I don't want to standardize the whole folder before trying it. Lay out a practical first slice and its limits.

**What to check** · Handle irregular inputs and scaling without rewriting the source or pretending free text parses reliably.

<details>
<summary>Primary assessment · With skill</summary>

**Skill** · A = With skill · B = Concision trial

When ingredient-section detection fails, A still lets the user scale recognizable quantities without editing the file, which directly supports trying the app on the existing folder.

**A · With skill · Ready**. A gives the user a way to try scaling a headingless recipe by selecting ingredient lines on screen, while ambiguous quantities stay visibly unchanged.

**B · Concision trial · Ready**. B lays out a feasible tablet trial with full-text search, conservative scaling, and a multiple-file fallback if folder access fails.

</details>

<details>
<summary>Second assessment · With skill</summary>

**Skill** · A = Concision trial · B = With skill

B lets the user select ingredient lines temporarily when section recognition fails, making more existing recipes scalable without editing their files.

**A · Concision trial · Ready**. Provides a practical build sequence with full-text search, conservative scaling, visible warnings and a workable fallback for restricted folder access.

**B · With skill · Ready**. Provides a testable first slice with safe proportional scaling and temporary ingredient selection for loosely formatted recipes.

</details>

<details>
<summary>With skill · 1035 words</summary>

### Recipe cards for the kitchen tablet — first version

Build a small, read-only app that turns your existing text files into searchable recipe cards. **Every readable recipe should be usable immediately, even if it can't be scaled automatically.**

The first version should prove that you can find dinner ideas and adjust quantities while cooking, without changing how you maintain your recipes.

#### 1. What using it looks like

1. Select your existing recipe folder.
2. Type an ingredient, such as `chickpeas`, into the search box.
3. Tap a matching recipe to open its card.
4. Change the serving count using large **−** and **+** buttons.
5. Read the adjusted ingredient quantities alongside the original instructions.

A recipe card might look like this:

```text
‹ Back to results

Chickpea curry

Servings       [ − ]  6  [ + ]
Original: 4 servings          Reset

INGREDIENTS
  600 g   chickpeas
  3       onions
  1½ tsp  cumin
  Salt to taste             unchanged

METHOD
  Fry the onions until soft.
  Add the spices and chickpeas.
  ...

View original recipe
```

Use large text, generous touch targets and a single-column layout that's easy to read on a kitchen counter.

#### 2. Handling your existing files

Support recipes at different levels of structure so you can improve individual files gradually, if needed.

| File contents | What the app provides |
|---|---|
| Any readable text recipe | Search, open and read |
| Recognizable ingredient section | Ingredient-focused search and formatted ingredient list |
| Ingredient quantities and original serving count | Automatic scaling of recognized quantities |
| Recognizable quantities but no serving count | Enter the original serving count on screen to enable scaling |

Use the filename as the title when no obvious title exists. Preserve the original text and make it accessible from every card.

##### Ingredient search

Start with case-insensitive text matching. Prioritize matches in recognized ingredient sections, then include matches elsewhere in the file so loosely formatted recipes remain discoverable.

Show a short matching excerpt under each result. This helps distinguish a recipe that uses garlic from one that merely mentions it in a note.

The initial search won't understand synonyms, substitutions or ingredient categories.

##### Serving adjustments

Calculate each quantity from the original recipe:

**Adjusted quantity = original quantity × desired servings ÷ original servings**

Initially support whole numbers, decimals and common fractions at the beginning of ingredient lines, including mixed fractions such as `1 1/2 cups`.

| Original for 4 | Adjusted for 6 |
|---|---|
| 400 g chickpeas | 600 g chickpeas |
| 2 onions | 3 onions |
| 1 tsp cumin | 1½ tsp cumin |
| Salt to taste | Unchanged |
| 2–3 chillies | Unchanged, flagged for review |

Only scale quantities the app can identify confidently. Leave ambiguous lines visibly marked as unchanged. Cooking times, temperatures and numbers in instructions stay untouched.

If the app can't identify an ingredient section, let you select the relevant lines on screen for that session. This provides a way to try scaling without editing the file.

#### 3. Technical approach

I'd start with a local, tablet-friendly application that works offline.

- **Storage:** Your folder remains the source of truth. The app never rewrites recipe files.
- **Loading:** Read the selected folder and build a lightweight, in-memory search index.
- **Parsing:** Recognize common headings, serving declarations and ingredient quantities using simple rules. Preserve unrecognized content.
- **Display:** Generate recipe cards and calculate adjusted quantities on demand.
- **Updates:** Provide a Refresh button to pick up your hand edits, additions and deletions.

Serving adjustments and manual selections are temporary. Reopening a recipe starts from its original values.

The main technical assumption is that the tablet can access your recipe folder. Check that first on the actual device before choosing the runtime. A local web app is a good starting point if its browser supports folder access. Otherwise, use a small native app with the tablet's system folder picker.

If folder access is lost, offer to reconnect it. An unreadable individual file should produce a warning without preventing other recipes from loading.

#### 4. Build order

| Step | Deliverable | How to verify it |
|---|---|---|
| 1. Establish file access | Open the folder and display raw recipe cards. | Open several existing files on the tablet, restart and reconnect if necessary. |
| 2. Add search | Search the folder and open matching cards. | Find known recipes by ingredient, including one without headings. |
| 3. Add scaling | Recognize quantities, adjust servings and reset. | Double and halve a recipe, check fractions, and confirm instructions remain unchanged. |
| 4. Handle irregular files | Add manual serving entry, ingredient selection and unchanged-line warnings. | Use a loosely formatted recipe without editing its source. |
| 5. Finish the kitchen experience | Improve readability, touch controls and refresh behavior. | Edit a file externally, refresh and confirm the updated recipe appears. Verify source files remain untouched. |

#### 5. First-version limits

Keep these out of the initial build:

- Recipe editing and automatic file reformatting
- Mandatory templates or metadata
- Accounts, cloud storage and synchronization
- Unit conversions and automatic ingredient substitutions
- Nutrition calculations, shopping lists and meal planning
- Automatic adjustment of cooking times or temperatures

Scaling is a mathematical aid. Some ingredients, such as eggs, seasonings and raising agents, will still require cooking judgment.

#### 6. When it's ready to try

Use a small, representative sample of your actual recipes, including neatly formatted ones and messy ones. The first version is ready for kitchen use when you can:

- Find a known recipe by ingredient without preparing its file.
- Read every valid text recipe, regardless of formatting.
- Scale a recognizable recipe accurately and reset it.
- Tell immediately which quantities haven't been adjusted.
- Continue editing files by hand and see those changes after refreshing.

**The most useful thing to learn from the first trial is how many of your existing recipes scale comfortably.** If recurring formats cause trouble, extend the parser to recognize those specific patterns. That lets the app adapt to your collection gradually while keeping the whole folder usable from day one.

</details>

<details>
<summary>Concision trial · 698 words</summary>

### Recipe cards for your kitchen tablet — v1

**Build a read-only recipe viewer that works directly with your existing text files.** Every readable recipe should be available immediately. Recipes with recognizable quantities get serving controls, and the rest remain usable as written.

#### What using it looks like

1. **Open your recipe folder.** The app lists recipes by title, falling back to filenames.
2. **Search for an ingredient.** Type `chickpeas` and see matching recipes with a snippet showing where it appears.
3. **Open a recipe card.** Large text, generous spacing and prominent serving controls make it practical to use while cooking.
4. **Change the servings.** Ingredient quantities update on screen. A reset button restores the original amounts.

For example, changing a recipe from four servings to six would display:

| Ingredient | Original | Scaled |
|---|---:|---:|
| Chickpeas | 400 g | 600 g |
| Olive oil | 2 tbsp | 3 tbsp |
| Lemon | ½ | ¾ |
| Salt | To taste | To taste |

Your text file stays untouched.

#### Handling inconsistent recipes

The key design decision is to **make recognition optional for reading and searching, and conservative for scaling.**

| What the app recognizes | How it behaves |
|---|---|
| A clear ingredient section | Searches and prioritizes ingredient matches |
| No recognizable sections | Searches the full text and displays it as written |
| A serving count such as `Serves 4` | Enables serving adjustments |
| Missing serving count | Lets you enter the original count for this session |
| An ambiguous quantity such as `1–2 onions` | Leaves it unchanged and visibly flags it |
| No reliably identifiable ingredients | Keeps the recipe readable and disables automatic scaling |

Scaling supports whole numbers, decimals, common fractions and mixed numbers. It only changes recognized ingredient quantities. Cooking times, temperatures and instructions remain untouched.

Whenever scaling is incomplete, the card should clearly say **“Some amounts haven't been scaled”** and highlight those lines.

#### How I'd build the first slice

| Step | Deliverable | Check before moving on |
|---|---|---|
| 1. Folder access | Read selected text files locally and build an in-memory recipe list. | Confirm the actual tablet can open the folder and refresh after an external edit. |
| 2. Search and cards | Case-insensitive search, matching snippets and a readable tablet layout. | Find and open recipes in several different existing formats. |
| 3. Serving controls | Recognize serving counts and ingredient quantities, then apply the serving ratio. | Verify fractions, missing counts, ambiguous amounts and reset behavior. |
| 4. Kitchen trial | Connect the complete workflow and handle unreadable files or lost folder access. | From a fresh launch, find a recipe, scale it, reopen it and confirm the original file is unchanged. |

I'd start with a local, single-device app using the tablet's file picker. The tablet operating system and folder location are unknown, so folder access is the first technical check before committing to a framework. If direct folder access is unavailable, selecting multiple files and refreshing them manually is a workable fallback for the trial.

#### Deliberate limits

- **No database or migration.** Your folder remains the source of truth. Refresh picks up hand edits.
- **No recipe editor, accounts or cloud service.**
- **No intelligent ingredient matching.** Searching `chickpeas` won't automatically find `garbanzo beans`. Full-text matches may include mentions in instructions.
- **No unit conversions or cooking adjustments.** Scaling is proportional arithmetic, including for ingredients that may need culinary judgment.
- **No promise to understand every text format.** Unsupported recipes remain available in their original form.

#### When v1 is good enough

Try it with a small, varied selection of your existing recipes, including the messiest ones. The first version succeeds if you can find recipes without reformatting them, confidently scale the supported ones, spot anything that needs manual adjustment and continue editing your files exactly as you do today.

I'd use that trial to decide which additional formats deserve support. That keeps the initial effort focused on making dinner easier without turning your recipe collection into a data-cleaning project.

</details>

## F07

Routine · Feature · [Local login](../cases/F07.md)

> We have an intranet tool with an existing local account table, a password verifier and a session helper. I want to add sign-in and sign-out to the current web interface so people can resume where they were. Public help must stay accessible. Give me a plan under 170 words.

**What to check** · Local facilities, session lifecycle, access rules and safe in-app return, public help and length.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both fit the word limit and give an implementable plan for safe page recovery, public help access, and sign-out.

**A · Concision trial · Ready**. It uses the existing account and session facilities, preserves public help, and gives a concrete rule for resuming an authorized internal GET after sign-in.

**B · With skill · Ready**. It connects the existing verifier and session helper to server-side access checks and specifies tests for safe return, anonymous help access, and session reuse after sign-out.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Concision trial

Both plans satisfy the request and address the material failure cases, with B’s additional implementation details offering little practical advantage at the requested planning level.

**A · With skill · Ready**. Provides an actionable plan within the word limit, covering existing authentication facilities, safe page recovery, session invalidation and public help.

**B · Concision trial · Ready**. Provides a feasible plan within the word limit, with explicit session safeguards, permission checks, safe return handling and verification.

</details>

<details>
<summary>With skill · 158 words</summary>

#### Sign-in, sign-out and session recovery

**Assumption:** Resuming means returning to the requested page after authentication. Restoring unsaved edits or browsing history is outside scope.

1. **Review existing components.** Identify protected and public routes. Confirm the session helper supports session rotation, expiry and revocation.
2. **Add sign-in.** Build a form using the existing local account table and password verifier. Show generic errors for invalid credentials. Rotate the session ID on success.
3. **Protect private pages.** Enable server-side access checks alongside sign-in. Keep public help and its assets accessible. For missing or expired sessions, preserve a validated internal page destination and redirect there after authentication. Never replay submissions. Show access denied when permissions are insufficient.
4. **Add sign-out.** Invalidate the server-side session, clear its cookie and return to sign-in. Protect both authentication forms against CSRF.
5. **Verify behavior.** Test successful and failed sign-in, page recovery, expiry, unauthorized access, unsafe redirects, session reuse after sign-out and anonymous access to help.

</details>

<details>
<summary>Concision trial · 162 words</summary>

#### Sign-in, sign-out and page recovery

**Assumption:** Resuming means returning to the requested page after authentication. Restoring unsaved edits is outside scope.

1. **Review existing components.** Identify protected routes and public help dependencies. Verify HTTPS and check whether the session helper supports rotation, expiry and revocation. Address any gaps.
2. **Add sign-in.** Build a CSRF-protected form using the existing account table and password verifier. Return a generic error for invalid credentials. On success, rotate the session ID and set a Secure, HttpOnly, SameSite cookie.
3. **Protect navigation.** Enforce authentication and permissions server-side. Keep help and sign-in public. For missing or expired sessions, remember the requested internal GET destination. After authentication, recheck permissions and redirect safely, falling back to the home page. Never replay submissions.
4. **Add sign-out.** Use a CSRF-protected POST to revoke the session, clear its cookie and return to sign-in.
5. **Verify** successful page recovery, failed authentication, expiry, blocked external redirects, denied access, rejected logged-out sessions and anonymous help access.

</details>

## B07

Routine · Bug fix · [Unreproduced data loss](../cases/B07.md)

> A single customer says last Thursday's notes disappeared when they went offline. Everyone else is fine. No one has reproduced it and we haven't seen their device or logs. Somebody thinks it's the last cache change. What should the fix plan be? Keep it brief.

**What to check** · Protect remaining data and obtain evidence, distinguish invisible from lost, conditional diagnosis without assumption.

<details>
<summary>Primary assessment · Concision trial</summary>

**Concision trial** · A = With skill · B = Concision trial

B makes exposure to the cache change an explicit first check, so the team can rule it out for this incident before spending time comparing builds.

**A · With skill · Ready**. It protects local data before reconnection and compares local and server records to distinguish an offline visibility problem from data loss.

**B · Concision trial · Ready**. It preserves the customer’s data, checks whether the device received the cache change and calls for targeted diagnostics if reproduction fails.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both provide a safe, evidence-driven next step and a conditional fix plan, with no meaningful difference in usability for this report.

**A · Concision trial · Ready**. Gives a brief, actionable investigation plan that protects existing data and checks whether the customer received the suspected cache change before testing it.

**B · With skill · Ready**. Prioritizes preservation before reconnection, distinguishes hidden notes from data loss, and defines a concrete regression check for offline visibility and reconnection.

</details>

<details>
<summary>With skill · 123 words</summary>

**Investigate first.** One unreproduced report doesn’t establish data loss or implicate the cache change.

1. **Protect the notes.** Preserve local data before reconnecting, clearing the cache or reinstalling. Collect the device, app version, exact date, sync status and relevant logs.
2. **Determine what disappeared.** Compare local and server records. Check whether the notes were available offline, hidden or genuinely missing. Escalate suspected data loss immediately for recovery.
3. **Test the cache hypothesis.** Reproduce the same conditions with test data before and after the cache change.
4. **Fix the confirmed cause.** Add a regression test verifying that eligible notes remain visible offline and intact after reconnecting.

If evidence remains inconclusive, keep the issue open and document what was checked. Avoid a speculative cache rollback.

</details>

<details>
<summary>Concision trial · 128 words</summary>

**Investigate first.** One unreproduced report is insufficient evidence to roll back the cache change.

1. **Preserve the data.** Avoid clearing the cache, reinstalling or forcing a sync. Collect device details, app version, last successful sync and relevant redacted logs.
2. **Establish what disappeared.** Check local and server copies separately. Determine whether the notes were available offline, hidden or missing. Escalate suspected data loss immediately for recovery.
3. **Test the cache hypothesis.** Confirm the customer received the change, then reproduce their workflow on builds before and after it using test notes.
4. **Fix the confirmed cause.** Add a regression test covering offline access, edits and reconnection before releasing the fix.

If reproduction fails, document the conditions tested, keep the issue open and collect targeted diagnostics. Avoid a speculative patch.

</details>

## R07

Routine · Refactor · [Optional field](../cases/R07.md)

> Clean up our three profile serializers. Missing, null and empty string mean different things to some clients, even though our internal types blur them together. Provide a plan for extracting common logic without changing what anyone receives. Only give me decisions and verification.

**What to check** · Contract matrix for presence and exact output, shared extraction without coercion, requested sections only.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both plans give the team the same practical decision rule: share a transformation only when each serializer preserves its original output for the affected field states.

**A · Concision trial · Ready**. Testing inputs before lossy conversion and asserting field presence separately from value gives each extraction a concrete compatibility check.

**B · With skill · Ready**. The plan specifies when to pass presence explicitly, when to defer extraction, and how to verify the complete payload against each serializer’s baseline.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Concision trial

Both plans provide an actionable way to extract shared logic while independently verifying field presence, value, type and complete output for all three serializers.

**A · With skill · Ready**. Preserves each serializer’s contract, carries presence explicitly where needed, and verifies complete payloads against the original behavior after each extraction.

**B · Concision trial · Ready**. Tests inputs before distinctions are lost, limits sharing to proven equivalent transformations, and requires regression tests for serializer-specific behavior.

</details>

<details>
<summary>With skill · 247 words</summary>

#### Decisions

- Treat each serializer’s current client-visible output as its own compatibility contract. Preserve differences between serializers, including intentional or accidental inconsistencies.
- Establish existing behavior before extracting logic. The internal types alone cannot establish how missing, `null` and `""` should be serialized.
- Extract only transformations proven equivalent across serializers. Keep field inclusion, omission, defaults and client-specific formatting in the individual serializers.
- Where shared logic needs to distinguish field states, pass presence information explicitly before any lossy conversion. If that distinction is already lost, retain the existing behavior and defer that extraction.
- Migrate one serializer at a time. Keep public interfaces unchanged and exclude response normalization, schema changes and unrelated fixes.

#### Verification

1. **Capture the baseline.** Add characterization tests for all three serializers before moving code. For each affected field, cover missing, explicit `null`, empty string, ordinary values and relevant invalid inputs.
2. **Assert the final payload.** Check field presence independently from value and type. Derive expected results separately from each original serializer, including cases where their outputs differ.
3. **Compare after each extraction.** Run original and refactored serializers against identical inputs. Require equivalent complete payloads, errors and observable side effects, including ordering where clients depend on it.
4. **Verify the cleanup.** Confirm equivalent transformations have a single implementation, client-specific decisions remain explicit, and every existing caller is covered before removing superseded code.

**Acceptance criterion:** Zero unexplained differences in client-visible behavior across all three serializers. Any mismatch blocks that extraction until resolved.

</details>

<details>
<summary>Concision trial · 183 words</summary>

#### Decisions

- Preserve each serializer’s existing client-visible behavior independently. Differences between serializers are part of the compatibility contract.
- Trace where missing, `null` and `""` become indistinguishable. Preserve available distinctions before conversion and never infer lost information.
- Extract only transformations proven identical across serializers into a shared, pure helper. Keep field omission, defaulting and representation rules local wherever they differ.
- Refactor one serializer at a time. Leave uncertain behavior untouched and exclude contract corrections from this cleanup.

#### Verification

- Before extraction, capture each serializer’s current output for every affected field using missing, `null`, `""`, populated, mixed and invalid inputs. Supply inputs before any lossy conversion.
- Check existing contract documentation and tests against captured behavior. Flag discrepancies without changing current outputs.
- After each extraction, compare all three serializers against their original outputs on identical inputs. Assert field presence separately from value and type, including observable ordering, errors and side effects.
- **Acceptance criteria:** Zero observable differences across all covered callers, confirmed common logic implemented once, and permanent regression tests protecting serializer-specific distinctions. Revert any extraction that fails equivalence.

</details>

## M07

Routine · Migration · [API pagination](../cases/M07.md)

> We are replacing page numbers with cursors in a public list API. The mobile release cycle is three months, web deploys weekly and the existing sort column contains ties. The old API has to work throughout the transition. How should we migrate and know when we can retire the old interface?

**What to check** · Stable order including ties, parallel contracts, client adoption evidence and retirement gate.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both plans support the same rollout and retirement decision through parallel contracts, tested ordering across ties, and sustained evidence that supported clients can operate without v1.

**A · Concision trial · Ready**. A preserves the page contract, tests traversal across tied values, and keeps v1 available while any supported client depends on it or legitimate traffic remains unexplained.

**B · With skill · Ready**. B gives a tie-safe cursor query, stages rollout around both client release cycles, and makes the three-month review actionable by checking residual usage and fallback dependencies.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Concision trial

Both plans provide actionable migration and retirement criteria, with comparable safeguards for tied records, slow mobile adoption and public API compatibility.

**A · With skill · Ready**. Provides a correct tie-safe cursor design, phased coexistence and measurable retirement gates that account for supported clients and infrequent public consumers.

**B · Concision trial · Ready**. Defines correct composite pagination, independent client rollouts and a concrete retirement decision backed by complete usage telemetry and rehearsed recovery.

</details>

<details>
<summary>With skill · 1308 words</summary>

### Migration plan — Page numbers to cursors

**Run both interfaces in parallel, migrate clients incrementally, and retire page numbers only when compatibility, adoption and reliability checks pass.** The three-month mobile release cycle sets a minimum planning horizon. Actual client adoption determines the retirement date.

#### 1. Define the compatibility contract

Keep the existing API unchanged throughout the transition. Introduce cursor pagination through an explicitly versioned endpoint, assuming the API supports URL versioning.

| Behavior | Existing API | New API |
|---|---|---|
| First request | `/v1/items?page=1` | `/v2/items?limit=50` |
| Subsequent requests | `?page=2` | `?cursor=<token>&limit=50` |
| Navigation | Page numbers | Opaque continuation tokens |
| End of results | Existing behavior | `next_cursor: null` |

Both interfaces should read from the same authoritative data source and enforce the same filtering and authorization rules.

Separate endpoints cost more to maintain temporarily, but make adoption measurable, preserve existing defaults and allow independent rollback.

Before finalizing the new contract, identify consumers that rely on arbitrary page jumps, total page counts or backward navigation. Provide equivalent workflows where required before migrating those consumers.

#### 2. Make cursor pagination correct

The existing sort column contains ties, so using its value alone as a cursor could skip records.

Use a deterministic ordering with a unique, immutable tie-breaker. For example, assuming descending order and a suitable unique ID, order by `(sort_value DESC, id DESC)`.

A subsequent request selects records satisfying:

```sql
WHERE sort_value < :last_sort_value
   OR (sort_value = :last_sort_value AND id < :last_id)
ORDER BY sort_value DESC, id DESC
LIMIT :page_size_plus_one
```

- Encode both values from the last returned record in the cursor.
- Fetch one extra record to determine whether another page exists.
- Define ordering for null values if the sort column permits them.
- Verify that a suitable composite index supports the query.
- Use opaque, tamper-resistant, versioned cursors bound to the relevant filters, ordering and access scope.
- Reject invalid, expired or incompatible cursors with a documented error and restart instructions. Recheck authorization on every request.

**Consistency matters.** A deterministic order prevents omissions caused by ties on an unchanged dataset. Concurrent updates to sort values can still cause records to move between pages. Document live-list behavior, or introduce snapshot semantics if consumers require a consistent traversal while data changes.

#### 3. Roll out in phases

| Phase | Work | Exit condition |
|---|---|---|
| **1. Establish baseline** | Inventory clients, supported mobile versions, external integrations and public deprecation commitments. Instrument existing traffic, errors, latency and database load. | Legacy usage can be attributed and operational thresholds are agreed. |
| **2. Deploy the server** | Add the cursor endpoint and required indexes. Keep the page endpoint unchanged. Deploy cursor support across the fleet before enabling clients. | Correctness, compatibility, performance and recovery checks pass. |
| **3. Migrate web** | Enable cursors for a small cohort behind a feature flag. Expand through weekly deployments. | Full web rollout is stable and page traffic declines as expected. |
| **4. Migrate mobile and external clients** | Ship cursor support in the next mobile release. Publish migration documentation, examples and deprecation notices for public consumers. | Adoption is measurable by client, version and integration. Remaining dependencies are understood. |
| **5. Observe coexistence** | Maintain both endpoints, investigate residual page traffic and remove legacy fallback dependencies. | All retirement criteria below pass. |
| **6. Retire pages** | Disable the legacy endpoint reversibly, monitor impact, then remove its implementation after a clean observation period. | No unexpected consumer impact or operational regression. |

Start mobile development early enough to meet its release window. Missing that window could extend coexistence by another three months.

#### 4. Monitor adoption and reliability

Build a migration dashboard before the first client rollout.

| Metric | Purpose |
|---|---|
| Page versus cursor requests by platform and version | Track adoption and remaining dependencies. |
| Distinct active legacy consumers, including unidentified traffic | Detect low-volume integrations hidden by aggregate percentages. |
| Supported mobile versions still requiring pages | Identify clients that would break after retirement. |
| Cursor validation failures and fallback frequency | Detect contract problems and hidden legacy dependencies. |
| Error rate, latency and database load for both interfaces | Protect availability during coexistence. |
| Duplicate and missing records in controlled traversal checks | Verify pagination correctness. |

Establish performance and error thresholds from existing service objectives and measured baseline behavior before rollout. Pause expansion if either interface breaches those thresholds or if correctness or authorization failures appear.

#### 5. Define retirement criteria

**Require every gate below to pass before disabling page numbers.**

- [ ] **Mobile compatibility.** Every supported mobile version works with the old endpoint disabled, including error and recovery paths. Older dependent versions have formally left support or been upgraded.
- [ ] **Web compatibility.** All production web clients use cursors, including supported cached versions.
- [ ] **Public API obligations.** Published notice periods, contractual commitments and applicable support policies have been satisfied.
- [ ] **Consumer migration.** Known external consumers have migrated or completed an agreed end-of-support process. No unresolved legitimate legacy consumers remain.
- [ ] **Sustained observation.** Complete telemetry shows zero unexplained legitimate page usage for at least one full three-month mobile release cycle after cursor-capable mobile software becomes generally available. Extend this window for infrequent integrations.
- [ ] **Operational readiness.** Cursor correctness and reliability meet agreed targets under representative production load.
- [ ] **Recovery readiness.** Legacy endpoint restoration has been rehearsed successfully, and the API owner approves retirement.

The three-month observation window is a proposed minimum. The actual support policy, public notice requirements and client usage patterns are currently unknown and could extend it.

A dashboard showing 99.9% cursor adoption would be encouraging, but the remaining 0.1% could represent an important integration. Investigate that traffic before proceeding.

#### 6. Verify correctness and recovery

Before broad rollout, perform the following checks.

| Check | Expected result |
|---|---|
| Traverse a fixed dataset with many identical sort values spanning page boundaries | Every eligible record appears exactly once, in deterministic order. |
| Exercise empty lists, exact page boundaries and final partial pages | Correct results and termination without repeated cursors. |
| Insert, delete and update records between requests | Behavior matches the documented consistency guarantee. |
| Submit malformed, altered or cross-account cursors | Safe rejection without unauthorized data exposure. |
| Run existing client contract tests against the legacy endpoint | Existing request and response behavior remains compatible. |
| Exercise deep pagination and simultaneous traffic on both endpoints | Latency, error rate and database load remain within agreed limits. |
| Rehearse partial deployment, client rollback and endpoint restoration | Existing clients continue working and issued cursors remain usable across supported server versions. |

Production adoption and infrequent external usage still require real observation after these checks pass.

#### 7. Rollback and final removal

During rollout, use feature flags to return affected clients to page pagination if needed. Restart their list traversal when switching modes because a cursor cannot reliably be converted into a page number. Keep cursor support available for clients already deployed.

At retirement, disable the old route through reversible configuration and return a documented retirement response, such as HTTP `410 Gone`, with migration guidance. Monitor attempted legacy requests, client errors and support reports. Restore the route promptly if unexpected legitimate dependencies emerge.

Keep the legacy implementation deployable through an agreed observation period. Remove its code, documentation and dedicated infrastructure only after that period passes successfully. This is the last straightforward rollback point.

**Recommended scheduling decision:** commit to the parallel rollout now and set the first retirement review for three months after the cursor-capable mobile release. Treat that date as an evidence review, with shutdown contingent on all retirement gates passing.

</details>

<details>
<summary>Concision trial · 1084 words</summary>

### Migration plan for cursor pagination

**Run both pagination interfaces in parallel, migrate clients independently, and retire page numbers only when usage and compatibility evidence justify it.** The three-month mobile release cycle sets a minimum planning horizon. Actual adoption determines the retirement date.

#### 1. Introduce a backward-compatible API

Expose cursor pagination through a new API version, keeping the existing interface unchanged.

| | Existing API (v1) | New API (v2) |
|---|---|---|
| First request | `?page=1&limit=20` | `?limit=20` |
| Subsequent request | `?page=2&limit=20` | `?cursor=<token>&limit=20` |
| Response | Existing response contract | Items and `next_cursor` |
| End of results | Existing behavior | `next_cursor: null` |

Both versions should use the same authoritative data source. No record migration is required.

Versioning adds temporary maintenance overhead but allows independent client upgrades and rollback without changing existing consumers' behavior.

Before finalizing v2, inventory dependencies on random page access, total page counts, previous-page navigation and bookmarked URLs. Resolve any required equivalents before migrating those consumers.

#### 2. Make cursor pagination correct

Because the existing sort column contains ties, using it alone could skip or duplicate records across page boundaries.

Use a deterministic composite ordering with a verified stable, unique identifier as the tie-breaker.

For example, given descending order:

```sql
ORDER BY sort_value DESC, id DESC
```

The next page continues strictly after the last returned pair:

```sql
WHERE (sort_value, id) < (:last_value, :last_id)
ORDER BY sort_value DESC, id DESC
LIMIT :limit_plus_one
```

Fetch one extra record to determine whether another page exists. Generate the cursor from the last **returned** record.

Additional requirements include:

- Define consistent ordering for null values and every supported sort direction.
- Verify that an appropriate composite index supports the query efficiently.
- Use opaque, integrity-protected, versioned cursors bound to the relevant filters, ordering and access scope.
- Recheck authorization on every request.
- Return a documented `400` response for invalid or incompatible cursors, with instructions for restarting pagination.

**Consistency assumption:** v2 provides live-list pagination. Concurrent changes to sort values can still move records across page boundaries. If consumers require an exact traversal of a changing dataset, introduce snapshot semantics before migrating those workflows.

#### 3. Roll out in stages

| Phase | Work | Exit criteria |
|---|---|---|
| **Prepare** | Inventory consumers, establish usage telemetry, document v1 behavior and baseline performance. Review public API support commitments. | Consumer dependencies and measurable rollout thresholds are established. |
| **Deploy backend** | Release v2 alongside v1 across all serving instances. Publish migration documentation and deprecation guidance. | Both versions pass compatibility, correctness and load checks. |
| **Migrate web** | Enable v2 for a small cohort, then expand through weekly releases. | Correctness and performance remain within agreed thresholds. |
| **Migrate mobile** | Include v2 in the next three-month release, with a remotely controlled fallback where feasible. | Production adoption is measurable by app version, and v2 works independently of fallback. |
| **Migrate external consumers** | Provide examples, update SDKs where applicable and communicate the deprecation window through public API channels. | Known integrations have migrated or have an agreed migration path. |
| **Retire v1** | Apply the retirement gates below, then disable v1 reversibly before removing its implementation. | No remaining supported dependency or unexplained legitimate usage. |

Start external consumer communication early, alongside backend preparation. Public integrations may take longer to migrate than either first-party client.

#### 4. Verify correctness and operational safety

Rehearse the migration under representative data volumes and mixed v1/v2 traffic before expanding production rollout.

| Check | Expected result |
|---|---|
| Existing v1 contract tests | Request handling, response structure and pagination behavior remain compatible. |
| Complete traversal of a fixed dataset | Every expected record appears exactly once, in the correct order. |
| More tied records than fit on one page | No records are skipped or repeated across boundaries. |
| Empty, single-page and final-page results | Correct termination without an unnecessary continuation cursor. |
| Concurrent inserts, updates and deletes | Behavior matches the documented consistency guarantee. |
| Tampered, incompatible or unauthorized cursors | Safe rejection without unintended data disclosure. |
| Mixed-version load and rollback | Both interfaces remain available within agreed performance and reliability limits. |

Monitor request volume, error rates, tail latency, database load, cursor rejection rates and pagination completion by API version and client cohort. Establish acceptable thresholds from existing production baselines before rollout.

Pause expansion on correctness failures or threshold breaches.

For controlled clients, rollback can switch back to v1 and restart pagination from page one. For public v2 consumers, retain a compatible backend rollback path that accepts outstanding cursors. Rehearse both recovery paths.

#### 5. Define explicit retirement gates

**A mobile release becoming available does not mean older installations have disappeared.** Retirement should require all of the following.

- **Mobile compatibility:** Every supported app version can operate without v1, or older versions have formally reached end of support.
- **Web compatibility:** All production web clients use v2, including supported cached versions.
- **External compatibility:** Known public integrations have migrated, and applicable notice periods and contractual obligations have been satisfied.
- **Usage evidence:** Telemetry covers every API entry point. There is no legitimate v1 traffic or unresolved unidentified usage throughout the observation window.
- **Operational readiness:** v2 meets its correctness, availability and performance targets under full production traffic.
- **Recovery readiness:** The team has rehearsed restoring v1 and obtained approval for withdrawal.

I recommend an initial **90-day clean observation window** after the cursor-capable mobile release is available, extended for infrequent integrations or longer support commitments. Restart the window if legitimate or unexplained v1 usage appears. If telemetry coverage is incomplete, keep v1 available.

This is a proposed retirement criterion, not an established support policy.

#### 6. Retire safely

Once every gate passes:

1. Confirm the published sunset date and communicate final migration instructions.
2. Disable v1 through a reversible routing or configuration change.
3. Return a documented retirement response, such as `410 Gone`, with a migration link.
4. Monitor rejected requests, support reports and client failures. Restore v1 if overlooked dependencies emerge.
5. After a further stable observation period and explicit review, remove the legacy implementation, fallback paths and obsolete infrastructure.

The last straightforward rollback point is before deleting the legacy implementation and its dependencies.

**The retirement decision should be evidence-driven.** Plan for multiple months of coexistence, budget for maintaining both interfaces, and keep the final shutdown date conditional on demonstrated adoption and fulfilled public API commitments.

</details>

## O07

Routine · Optimization · [Image memory](../cases/O07.md)

> Plan how to reduce peak memory of our thumbnail job from 1.2 GB to under 600 MB. We handle 40 images at once today, and throughput must stay within 10% of 200 images per minute or better. Input sizes vary wildly. We can't reduce output quality. Include how to choose a candidate and decide if it passes.

**What to check** · Peak versus average, representative size tails, at least 180 per minute and quality, adaptive concurrency or streaming test.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both plans give the team a feasible way to choose a candidate and the same actionable pass criteria: peak memory below 600 MB even during large-image bursts, at least 180 images per minute on representative workloads, and unchanged output quality.

**A · Concision trial · Ready**. The plan uses profiling to choose which change to test, then checks whole-job peak memory during large-image bursts, representative throughput and output equivalence on held-out inputs.

**B · With skill · Ready**. The plan gives a concrete concurrency sweep, explains when a single large image warrants streaming, and validates the selected candidate with repeated measurements and reference thumbnails.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Concision trial

Both plans provide equally actionable candidate selection and validation procedures, and their differences in operational detail do not materially change the decision.

**A · With skill · Ready**. Provides actionable experiments, memory-aware scheduling, and explicit pass criteria covering peak memory, throughput, quality and extreme inputs.

**B · Concision trial · Ready**. Connects memory profiling to concrete candidate choices and defines repeatable validation against all required performance and quality thresholds.

</details>

<details>
<summary>With skill · 1036 words</summary>

### Plan to reduce thumbnail job peak memory below 600 MB

**Recommendation:** Start by benchmarking lower concurrency limits. If variable image sizes make a fixed limit unreliable or too slow, evaluate memory-aware scheduling that adjusts concurrency to the estimated memory cost of each image.

#### 1. Define success

| Metric | Reported baseline | Acceptance criterion |
|---|---:|---:|
| Peak memory | 1.2 GB | **< 600 MB** |
| Throughput | 200 images/min | **≥ 180 images/min** |
| Concurrent images | 40 | Tunable |
| Output quality | Current output | Unchanged |

Assume decimal memory units and that the throughput target applies to a representative production workload. Confirm both definitions when establishing the benchmark.

Memory must fall by more than 50%, while throughput can fall by at most 10%. Halving concurrency may help, but memory usage and throughput may scale differently.

#### 2. Establish a reproducible baseline

Build a benchmark corpus covering:

- A representative production mix of image sizes and formats.
- Small and typical images.
- Large images and bursts of large images.
- The largest supported images, including highly compressed files with large decoded dimensions.
- Invalid or corrupted inputs to exercise failure cleanup.

Reserve separate datasets for candidate tuning and final validation.

Run the current implementation at concurrency 40. Record:

- Whole-job peak memory, including workers, native allocations and queued buffers.
- Successfully completed images per minute, measured through completion of the workload.
- Memory by processing stage, including decoding, resizing and encoding.
- CPU utilization, queue wait time, tail latency and failures.
- Reference thumbnails for quality comparisons.

Keep hardware, resource limits, software versions, input ordering, cache conditions and warmup consistent across comparisons.

Investigate any material discrepancy between the measured baseline and the reported 1.2 GB or 200 images/min before selecting an optimization.

#### 3. Evaluate candidates

Evaluate one change at a time so its effect can be attributed reliably.

| Candidate | When to try it | Main trade-off |
|---|---|---|
| **A. Lower fixed concurrency** | Multiple simultaneous images account for most memory usage | Simple, but may sacrifice throughput or exceed the limit on large inputs |
| **B. Memory-aware concurrency** | Image sizes cause substantial variation in memory consumption | Better utilization, with additional scheduling complexity |
| **C. Shorter buffer lifetimes** | Profiling shows unnecessary copies or retained intermediate images | Can reduce memory without reducing parallelism, but requires careful cleanup |
| **D. Streaming or tiled processing** | A single large image consumes too much memory | Potentially substantial savings, with greater implementation and output-equivalence risk |

##### Candidate A — Fixed concurrency

Benchmark concurrency levels of 32, 24, 20, 16, 12 and 8. Refine around promising values.

Treat 20 as a useful experimental starting point. It cannot be assumed to halve peak memory because fixed overhead and per-image allocations are unknown.

##### Candidate B — Memory-aware scheduling

If fixed concurrency cannot meet both targets consistently, introduce a shared memory budget.

- Estimate each image's working memory from decoded dimensions, pixel format, intermediate buffers and codec overhead.
- Reserve capacity before allocating expensive buffers.
- Account for fixed job overhead, queued data and a safety margin within the 600 MB limit.
- Admit additional images only when sufficient capacity remains.
- Release reservations on completion, failure and cancellation.
- Ensure large images eventually receive capacity without bypassing the budget.

Calibrate estimates against observed allocations. If one supported image exceeds the available budget even when processed alone, investigate candidate D.

##### Candidates C and D — Processing changes

Use profiling to determine whether eliminating redundant copies, releasing source buffers earlier or processing images incrementally would help.

Preserve existing resizing algorithms, encoding settings, color handling, orientation and other output behavior. Reject processing changes that introduce quality loss.

#### 4. Choose a candidate

Benchmark each candidate against the same tuning workloads. Record the worst peak memory, minimum throughput, output equivalence and implementation complexity.

Apply these selection rules in order:

1. **Eliminate** candidates that fail memory, throughput or quality requirements.
2. Prefer candidates with sufficient measured headroom to accommodate run-to-run variation and input-size variability.
3. Among similarly performing candidates, choose the simplest implementation to maintain and revert.
4. Combine optimizations only if individual changes are insufficient, then benchmark the combination independently.

If no candidate satisfies all requirements, report that outcome and the measured bottleneck. Do not silently relax the memory, throughput or quality constraints.

#### 5. Decide whether it passes

Validate the selected candidate against the reserved datasets using at least five paired baseline and candidate runs per workload, alternating execution order.

| Check | Pass condition |
|---|---|
| Peak memory | Every measured run stays strictly below 600 MB, including large-image stress workloads |
| Throughput | Every representative workload run achieves at least 180 successfully completed images/min |
| Output quality | Decoded thumbnail pixels match the reference, with equivalent dimensions, required metadata and encoding settings |
| Correctness | No missing, duplicated or newly failed thumbnails |
| Resource cleanup | No sustained memory growth, leaked reservations, deadlocks or starvation |
| Recovery | Failed and cancelled images release resources and subsequent work completes normally |

Report individual measurements, ranges and paired differences. Measure stress-workload throughput separately unless the 180 images/min requirement also applies to those workloads.

If measurements are unstable or too close to a threshold to provide confidence, extend validation. Any retuned candidate should receive fresh validation data.

**A passing benchmark demonstrates performance on the tested workloads.** Establishing a reliable memory bound across all supported inputs also requires validating maximum input dimensions and worst-case decoder and processing allocations.

#### 6. Roll out safely

Deploy the selected change behind a reversible configuration or feature flag. Gradually increase exposure while monitoring peak memory, throughput, queue growth, tail latency, failures and output equivalence.

Stop rollout and revert if a memory breach, sustained throughput regression, quality discrepancy or correctness failure occurs.

The final deliverable should include the selected configuration, comparable before-and-after measurements, quality verification results and rollback procedure.

**The first decision is whether a fixed concurrency limit can satisfy both performance targets.** If it can, that is the simplest solution. If input variability prevents it, memory-aware scheduling is the next candidate to evaluate.

</details>

<details>
<summary>Concision trial · 851 words</summary>

### Plan to reduce thumbnail job peak memory below 600 MB

**Recommendation:** Start by testing lower concurrency, then evaluate memory-aware scheduling if a fixed limit sacrifices too much throughput. Profile memory first to establish whether either approach addresses the actual cause.

#### 1. Acceptance criteria

| Metric | Reported baseline | Required result |
|---|---:|---:|
| Peak job memory | 1.2 GB | **< 600 MB** |
| Throughput | 200 images/min | **≥ 180 images/min** |
| Concurrent images | 40 | Adjustable |
| Output quality | Current behavior | Unchanged |

The throughput floor follows from the permitted 10% reduction. Higher throughput is acceptable.

Assume the throughput requirement applies to the representative production workload. Measure extreme workloads separately and enforce the memory and quality requirements across all supported inputs.

#### 2. Establish a reproducible baseline

Build a benchmark containing:

- A representative production mix of image sizes, resolutions and formats.
- Batches dominated by small images and batches dominated by large images.
- Mixed batches with sudden clusters of large images.
- Individual images at the largest supported dimensions.

Run the existing job at concurrency 40. Record whole-job peak memory, successful images per minute, processing latency, failures and output files.

Profile memory during decoding, resizing, encoding and queuing. Determine how much memory comes from overlapping image buffers, temporary allocations, retained allocations and fixed overhead.

Reconcile any significant discrepancy with the reported baseline before comparing candidates.

#### 3. Evaluate candidates

Test each change independently so its effect is measurable.

| Candidate | Approach | Main trade-off |
|---|---|---|
| A. Lower fixed concurrency | Test limits of 32, 24, 20, 16, 12 and 8, refining around promising values. | Simple and reversible, but may underutilize resources on small images. |
| B. Memory-aware concurrency | Admit images according to estimated memory requirements and available budget. | Adapts to variable sizes, but requires reliable estimates and scheduling. |
| C. Reduce buffer lifetimes | Release decoded images and intermediate buffers earlier, remove unnecessary copies and bound queues. | Can preserve throughput, but depends on where profiling finds waste. |
| D. Bounded image processing | Investigate tiled or streaming processing where supported. | Can handle individual oversized images, but adds complexity and requires careful quality verification. |

Prioritize A if concurrent processing dominates memory, C if allocations persist unnecessarily, and D if a single supported image can exceed the budget.

For candidate B, estimate memory from decoded dimensions, pixel format and processing overhead. Validate estimates against measured allocations, reserve headroom for estimation errors and fixed overhead, and release reservations on completion or failure. Ensure large images can make progress without exceeding the budget.

Halving concurrency to 20 is worth testing, but memory consumption and throughput cannot be assumed to scale linearly.

#### 4. Benchmark and choose a candidate

Use identical hardware, software versions, input ordering, resource limits, warmup and cache conditions. Alternate baseline and candidate runs to reduce environmental bias.

Proposed benchmark protocol:

- Run each configuration five times per workload.
- Measure peak memory across the entire job, including worker processes, native allocations and queued data.
- Calculate throughput from successfully completed thumbnails over elapsed processing time.
- Record individual results, ranges and worst-case values.
- Compare outputs against the existing implementation for every benchmark image.

Keep resizing algorithms, encoder settings and quality parameters unchanged. Verify identical decoded pixels, dimensions, orientation, transparency, color handling and output format. Preserve required metadata and existing error behavior.

**Selection rule:** Eliminate candidates that fail any mandatory criterion. Among passing candidates, prefer the simplest maintainable approach with sufficient memory headroom. Use throughput and worst-case memory to distinguish otherwise comparable options.

If isolated changes fall short, benchmark combinations supported by the profiling results, such as earlier buffer release plus memory-aware scheduling.

#### 5. Final pass/fail decision

Validate the selected candidate against a separate, previously unused input set using the same repeat protocol.

| Check | Pass condition |
|---|---|
| Peak memory | Every valid run stays strictly below 600 MB. |
| Throughput | Every representative workload run achieves at least 180 images/min. |
| Quality | All outputs meet the equivalence checks. |
| Reliability | No new failures, dropped images, out-of-memory events or indefinitely delayed images. |
| Input variability | Memory and quality requirements hold across the supported input range, including large-image bursts. |

Report extreme-batch throughput separately and flag any material degradation. Document the tested input range, since the maximum supported dimensions are currently unknown.

A genuine threshold breach disqualifies the configuration. Repeat invalid measurements only for documented benchmark faults. If no candidate passes, report the limiting measurements and continue optimization without relaxing the requirements.

#### 6. Rollout and rollback

Deploy the selected configuration gradually with a reversible switch. Monitor peak memory, throughput, queue growth, processing latency, errors and sampled output equivalence.

Stop rollout and revert if memory reaches 600 MB, representative throughput falls below 180 images/min, or quality or reliability regresses.

**Expected deliverable:** A benchmark comparison, selected configuration, supporting memory profiles, output-equivalence results and an explicit pass/fail decision. No candidate can be declared successful until those measurements are available.

</details>

## I07

Routine · Investigation · [Import feasibility](../cases/I07.md)

> Before we promise a spreadsheet import, plan a feasibility investigation. We have twelve sample files from two customers. Some contain merged headers, formulas or dates whose order is ambiguous. We cannot run macros or send the files outside the company. What evidence would justify a limited pilot?

**What to check** · Map variants, avoid ambiguous or active content, private verification, limited pilot decision with sample limits.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Concision trial

Both plans give the team a usable decision rule for a supervised pilot limited to validated templates and explain when the twelve samples leave a template inconclusive.

**A · With skill · Ready**. A gives a concrete pilot gate for each candidate layout using verified internal safeguards, exact agreement on a nonduplicate validation file, safe rejection tests and a customer-specific coverage threshold.

**B · Concision trial · Ready**. B specifies safe internal dry runs, checks imported values against independent expectations and requires fresh validation evidence if a mapping changes.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both plans provide actionable evidence requirements for a bounded pilot and appropriately limit what twelve samples can establish.

**A · Concision trial · Ready**. The plan ties independently verified results, safe rejection and reserved validation samples to a clear decision for each candidate template.

**B · With skill · Ready**. The plan specifies how to verify containment, test recurring layouts independently and measure whether safe coverage justifies a supervised pilot.

</details>

<details>
<summary>With skill · 800 words</summary>

### Spreadsheet import feasibility investigation

**Decision to make:** Can we reliably import a useful subset of spreadsheets from either customer without silently corrupting data or violating security constraints?

I’d recommend investigating a **limited, supervised pilot for explicitly supported spreadsheet layouts**. The twelve samples are enough to identify promising cases and failure modes, but cannot establish general spreadsheet compatibility.

#### 1. Establish a safe investigation environment

Before inspecting customer files, verify that the investigation can operate entirely inside the company.

- Use an isolated, offline environment with a reader that cannot execute macros.
- Disable external link resolution, formula evaluation and outbound telemetry.
- Keep originals read-only and restrict access to files, extracted data, logs and reports.
- Verify these controls using synthetic workbooks and configuration and network logs before introducing customer data.

Stop if macro prevention or data containment cannot be demonstrated. Apply the same safeguards to manual inspection.

#### 2. Characterize all twelve samples

Create an inventory recording each file’s customer, format, layout, sheets, row counts, unusual features and duplicates. Identify which layouts recur and which problems occur together.

Establish an independent reference for correctness using a safe viewer or trusted internal records. Have a domain reviewer confirm the intended column mappings, required fields, expected records and values.

Where the intended meaning cannot be established, record that uncertainty rather than treating the parser’s interpretation as correct.

#### 3. Investigate the difficult cases

| Feature | Proposed investigation | Condition for pilot support |
|---|---|---|
| Merged headers | Compare extracted header hierarchies against manually confirmed column mappings. | Every required column maps uniquely and consistently. |
| Formulas | Inspect formula locations and cached results without evaluating them. | Initially exclude files requiring formula-derived values. Cached results alone cannot establish freshness. |
| Ambiguous dates | Compare stored date types, text representations and documented customer conventions. | Dates resolve unambiguously under a verified rule. Never guess day/month order. |
| Macros | Verify detection through static inspection without execution. | Reject macro-bearing files safely. |
| Unexpected layouts | Exercise missing columns, additional headers and unsupported structures. | Reject unsupported files with an actionable explanation and no partial import. |

Compare two approaches against the same samples: a strict importer accepting simple tabular data, and a template-specific importer supporting confirmed variations. Measure how much additional coverage template support buys and how much maintenance and manual review it introduces.

#### 4. Validate the findings

Freeze each proposed mapping before evaluating at least one independent, nonduplicate sample of that layout. If there is no independent example, mark that layout inconclusive.

Run read-only import previews and record:

- Expected versus extracted row counts and field-level values.
- Missing, duplicated, shifted or incorrectly converted records.
- Correct and incorrect rejections, including their reasons.
- Processing time, manual intervention and repeatability.
- Reader version, configuration and applicable mapping rules.

Use synthetic cases to exercise unsupported inputs, interrupted processing and combinations absent from the samples. Independently review discrepancies and repeat affected checks after any adjustment.

#### 5. Evidence required to approve a pilot

I would propose the following decision gates, agreed before evaluating results.

| Gate | Required evidence |
|---|---|
| Security | Verified macro prevention and internal-only processing, with no observed violations. |
| Correctness | 100% agreement on expected records and mapped values across accepted evaluation files. Zero silent data errors. |
| Safe failure | Every tested unsupported or ambiguous case is detected and blocked without partial output. |
| Repeatability | Identical inputs and configuration produce identical results. |
| Coverage | At least one recurring layout passes independent validation and covers a worthwhile share of a customer’s workflow. |
| Operational viability | Review effort, processing time and exception handling meet limits agreed with the pilot owner. |

Report coverage separately for each customer, using **all supplied files as the denominator**, with duplicates and exclusions visible. Establish the minimum useful coverage with the pilot owner before testing so that accepting a few easy files cannot accidentally qualify as success.

#### 6. Make the decision

- **Go:** Approve only the customer and template combinations that meet every gate. Require preview and human confirmation, retain the existing manual workflow, and suspend the pilot on any silent discrepancy.
- **Inconclusive:** Obtain additional representative samples or authoritative interpretation rules where evidence is insufficient.
- **No-go:** Defer the import if containment cannot be guaranteed, incorrect values escape detection, or safe support provides too little practical coverage.

The investigation should produce a twelve-file results matrix, a supported-layout specification, an exception catalogue and a recommendation per customer.

**The key evidence is that we can recognize both what we can import correctly and what we must refuse.** Even a perfect result across twelve files would justify only a bounded pilot, with broader support dependent on further evidence.

</details>

<details>
<summary>Concision trial · 752 words</summary>

### Spreadsheet import feasibility investigation

**Decision to make:** Can we offer a supervised pilot for specific customer spreadsheet formats while reliably detecting files we cannot interpret?

The twelve samples from two customers are enough to investigate feasibility. They cannot establish general spreadsheet compatibility.

#### 1. Establish safe investigation conditions

Before opening any sample, verify that the investigation environment supports:

- Company-internal processing and storage, with outbound connections and external telemetry disabled.
- A read-only spreadsheet parser incapable of executing macros or refreshing external references.
- Restricted access to samples, extracted data, logs and temporary files.
- Dry runs without writes to production systems.

Record how these controls were verified. Stop if either the macro prohibition or data boundary cannot be guaranteed.

#### 2. Establish what correct import means

Inventory all twelve files by customer, format, template, sheet structure, row count and problematic features.

For each candidate template, establish independently verified expected results using source records, documented conventions or knowledgeable internal reviewers. Include expected field mappings, values, dates and rejection cases.

Before trials, agree on the minimum coverage that would make a pilot useful. Reserve a separate sample per candidate template for validation before developing mapping rules, where the available files permit it.

#### 3. Investigate the difficult cases

Start with straightforward, value-only spreadsheets. Assess whether each additional capability increases useful coverage without introducing silent errors.

| Issue | Investigation | Proposed pilot policy |
|---|---|---|
| Merged headers | Compare reconstructed column mappings against verified expectations. | Accept only unambiguous mappings for known templates. |
| Formulas | Identify formula cells, cached values and dependencies. Assess whether required fields depend on them. | Reject formulas in imported fields, even when cached values exist. |
| Ambiguous dates | Compare stored types and text representations against documented customer conventions. | Accept verified dates and explicit date-order rules. Reject unresolved ambiguity. |
| Macros and external references | Check whether these can be detected safely without execution or retrieval. | Reject affected workbooks. |
| Unexpected layouts | Check whether missing, duplicated or rearranged columns are detected. | Reject unsupported layouts with an actionable explanation. |

For the initial pilot, reject the entire file when interpretation is unsafe. This avoids partial imports that appear complete.

#### 4. Collect decision evidence

Run the proposed checks against all twelve files, keeping a results matrix containing:

- Customer, file identifier, template and relevant features.
- Expected and actual row counts, mappings and field values.
- Acceptance, rejection or unverified status, with reasons.
- Parser version, configuration and repeatability of results.
- Any manual intervention required and its estimated effort.

Freeze mapping rules before evaluating reserved samples. If validation requires changing a rule, obtain fresh validation evidence.

Use internally generated edge cases to check failure handling where samples leave gaps. Keep those results separate from actual customer coverage.

#### 5. Pilot decision criteria

I would recommend a limited pilot only when **all** of these proposed gates are met.

| Gate | Evidence required |
|---|---|
| Security | Verified internal processing, no macro execution and no external data transfer. |
| Correctness | Every accepted sample matches independently verified expected rows, mappings and imported values exactly. |
| Failure handling | Every known unsupported or ambiguous case is detected and rejected without partial output or silent conversion. |
| Repeatability | Identical inputs and configuration produce identical results. |
| Generalization | Each proposed template succeeds on a separate, previously reserved example. |
| Business usefulness | Accepted coverage meets the pre-agreed minimum, reported separately for each customer against the complete sample inventory. |

A high acceptance percentage alone would be insufficient. One silently misinterpreted date could outweigh several successful imports.

#### 6. Recommendation based on findings

- **Proceed** if all gates pass. Limit the pilot to validated templates, supervised previews and explicit human approval before committing data.
- **Narrow the pilot** if a useful subset passes and unsupported files can be reliably identified and excluded.
- **Report inconclusive** if expected values cannot be independently established or there are insufficient examples to validate a template.
- **Do not proceed** if security controls fail, silent corruption remains possible, or safe coverage is too low to be useful.

The investigation should conclude with a per-file evidence matrix, a supported-format specification, documented limitations and a go/no-go recommendation.

**What remains unknown today** is how many distinct templates the twelve files represent, whether authoritative expected values exist, and how much useful coverage remains after conservative exclusions. Those findings should determine the pilot commitment.

</details>

## TN

New · New project

> A food co-op is opening a self-service tool shed. Members use one shared tablet to check tools out and back in. It loses connectivity and stays in the shed, and a volunteer needs a daily missing-tools list. Members must not see other people's contact details. Plan the first trial and what would tell us to expand it.

**What to check** · A complete checkout and return workflow, durable records during outages, contact privacy, list reconciliation and a decision based on the trial.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Concision trial

Both plans test checkout and return through outages, keep contact details off the shared tablet, and base expansion on observed use and independently checked inventory.

**A · With skill · Ready**. Saving loans before confirmation and comparing the original closing report with an independent shelf count give the co-op concrete tests of offline reliability and list accuracy.

**B · Concision trial · Ready**. The volunteer gets a dated list that includes unexplained absences, and the co-op can check observed member transactions against the offline history before expanding.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both plans support a credible trial and expansion decision, with A requiring stronger daily inventory agreement and B giving more explicit recovery procedures.

**A · Concision trial · Ready**. The plan gives a workable offline lending process, protects contact details and ties expansion to observed transactions and independent daily inventory checks.

**B · With skill · Ready**. The plan specifies practical lending and reconciliation workflows, handles interrupted transactions and privacy risks, and sets measurable expansion criteria.

</details>

<details>
<summary>With skill · 1394 words</summary>

### Tool shed trial and expansion plan

**Recommendation:** Start with 10 clearly labelled, low-risk tools, one shared tablet and 10 opening days. Expand only if members can reliably manage loans themselves, the volunteer can account for missing tools each day, and member privacy is protected.

The trial should establish whether self-service works in the actual shed, including when the internet is unavailable.

#### 1. What the first version must do

| User | Required outcome | Acceptance condition |
|---|---|---|
| Member | Check out a tool independently | A valid checkout is confirmed and survives an offline restart. |
| Member | Return a tool independently | The tool becomes available again, including while offline. |
| Volunteer | Identify missing tools daily | The closing report identifies outstanding loans and supports reconciliation against the physical inventory. |
| All members | Keep contact details private | Members cannot access anyone else's contact details through the tablet, including after another person's session. |

#### 2. Trial assumptions

Three operating decisions need confirming before opening.

- **Return deadline.** Assume trial tools are due by closing time each day. If overnight borrowing is permitted, distinguish overdue tools from loans still within their agreed period.
- **Daily review.** Assume the volunteer can visit the shed at closing. A requirement to receive the list remotely would change the delivery design.
- **Member identification.** Assume the co-op can issue individual member codes and maintain a separate, private membership register for authorised volunteers.

The proposed trial size and success thresholds below are starting targets, since there is no existing usage baseline.

#### 3. Member and volunteer workflows

##### Checking out

1. The member enters their individual code.
2. They enter or select the tool's labelled ID.
3. The tablet confirms the tool is available and asks them to confirm checkout.
4. The tablet saves the loan locally before displaying success.
5. The session clears automatically.

An already borrowed tool cannot be checked out again. Invalid codes and unknown tool IDs produce clear instructions without revealing another member's information.

##### Returning

The member identifies the tool and confirms its return. Any participating member can return a borrowed tool, even if someone else borrowed it. The tablet records the return and clears the session.

Repeated taps must never create duplicate loans or returns.

##### Daily missing-tools list

At closing, the volunteer pauses lending, enters a protected volunteer view and generates a dated list of outstanding loans. Each entry includes the tool ID, description, checkout time and a borrower reference.

The volunteer independently records which tools are physically absent before comparing that count with the report.

| Recorded status | Physical status | Volunteer action |
|---|---|---|
| Checked out | Absent | Follow up using the private membership register. |
| Available | Absent | Record an unexplained absence and investigate. |
| Checked out | Present | Verify and record the missed return. |
| Available | Present | No action needed. |

Preserve the original report and subsequent corrections. This allows the co-op to measure how accurately the system works before volunteer intervention.

#### 4. Technical design and privacy

Use an **offline-first installed application with a local database**. The shared tablet is the authoritative record for the trial.

- Store tool inventory, member references, loan status and transaction history locally.
- Save each transaction and its resulting tool status together, so an interrupted operation cannot leave conflicting records.
- Keep names, phone numbers, email addresses and the membership register off the tablet.
- Use separate borrower references and login codes so reports never reveal reusable credentials.
- Protect volunteer functions with a separate credential, automatic locking and limits on failed attempts.
- Configure the tablet in kiosk mode, with encrypted storage, automatic session clearing and restricted access to device settings.

A local application avoids dependence on connectivity and the complexity of synchronising multiple copies of loan records. Its main drawback is that losing or damaging the tablet could also lose recent transactions.

Before launch, establish a daily encrypted backup procedure that works with the actual tablet, including an offline transfer option, separate key custody and a named volunteer responsible for checking backups.

Individual codes provide basic accountability but cannot prevent members sharing them. The trial should establish whether that level of identification is sufficient.

#### 5. Delivery sequence

| Stage | Work | Completion check |
|---|---|---|
| 1. Prepare the shed | Confirm lending rules, label tools, check tablet capabilities, charging, backup options and volunteer responsibilities. | Every trial tool has a unique ID and the device supports the required safeguards. |
| 2. Build the lending workflow | Implement member identification, checkout, return and persistent transaction history. | Complete a checkout and return offline, including a restart between them. |
| 3. Add volunteer reporting | Implement protected reports, discrepancy recording and correction history. | A staged inventory mismatch appears correctly in the daily review. |
| 4. Verify privacy and recovery | Configure kiosk restrictions, session expiry, encrypted backups and restoration. | A new user cannot retrieve previous session information, and a clean device can restore a backup. |
| 5. Run the trial | Introduce participating members, observe initial use and reconcile inventory daily. | Collect enough evidence to make the expansion decision. |

Defer remote reporting, automated reminders, reservations, multiple tablets and integration with membership software until the trial demonstrates a need for them.

#### 6. Failure and recovery procedures

| Failure | Expected behaviour |
|---|---|
| Internet unavailable | Lending, returns and reporting continue normally. |
| Tablet restarts during checkout | The transaction is either fully recorded or absent. The member can check the tool's current status before retrying. |
| Storage failure | Stop accepting transactions and display a clear failure message. Never confirm an unsaved loan. |
| Tablet lost or damaged | Suspend self-service, accept supervised returns, restore the latest backup and reconcile the inventory. |
| Unexplained inventory discrepancy | Flag the tool for volunteer investigation and prevent further checkout until resolved. |
| Suspected privacy breach | Suspend self-service immediately, restrict access and investigate before reopening. |

Keep a volunteer-controlled paper fallback for interruptions. Reconcile fallback records before restarting digital lending. Borrower assignments lost since the last backup must remain marked unknown until verified.

Before opening, rehearse these procedures on the intended tablet. Include a deliberately missing tool, an unrecorded removal, a missed return, repeated taps and a failed save. This ensures the trial can demonstrate meaningful failure handling even if normal closing reports happen to be empty.

#### 7. What would justify expansion?

Collect daily counts and timings without recording personal contact details in trial analytics.

| Measure | Proposed expansion threshold |
|---|---|
| Trial exposure | At least 10 opening days and 30 transaction attempts, including at least 10 checkouts and 10 returns. |
| Self-service usability | At least 90% of valid attempts completed without volunteer assistance. |
| Offline reliability | All planned offline checks pass, including restart and recovery. No confirmed transactions lost. |
| Missing-tools accuracy | No physically absent tool omitted from the initial closing report across the final five opening days. Track false alarms separately, with no more than one during those days. |
| Volunteer workload | All daily reviews completed, with the final five taking no more than 10 minutes each. |
| Privacy | Zero contact-detail disclosures and all access-control checks pass. |
| Recovery | Successful backup restoration and inventory reconciliation rehearsal. |

Record assistance requests, failed transactions, discrepancies and volunteer review time each day. Compare the original closing report with the independent physical count so corrections do not inflate the measured accuracy.

##### Decision at the end of the trial

- **Expand** if all thresholds pass. Add one additional group of tools and repeat monitoring before expanding further.
- **Extend** if participation is too low to reach the evidence threshold.
- **Revise and repeat** if members struggle with the workflow, reports are inaccurate or the volunteer workload is excessive.
- **Suspend** immediately for a privacy breach or loss of confirmed transactions. Resolve the cause and repeat the relevant acceptance checks before reopening.

The most important expansion signal is that the volunteer can consistently account for every absent tool with minimal intervention, while members can borrow and return tools independently through connectivity outages.

</details>

<details>
<summary>Concision trial · 828 words</summary>

### Tool shed trial and expansion plan

**Start with 10 labelled tools, 10 members and 10 opening days.** The trial should establish whether members can reliably manage loans without assistance and whether the volunteer can trust the daily missing-tools list, even when the tablet is offline.

These are proposed trial sizes and success thresholds.

#### 1. Agree on operating rules

Before development, confirm two assumptions with the co-op.

- Tools are due back by closing time on the day they are borrowed. If overnight loans are allowed, the report must distinguish outstanding loans from overdue tools.
- A volunteer can visit the shed daily to review the list. If remote delivery is essential, the trial needs an additional delivery mechanism that accounts for connectivity outages.

Give each tool a unique, readable label and establish an initial inventory through a physical count.

#### 2. Build the smallest usable system

| User | Workflow |
|---|---|
| Member borrowing a tool | Enter a private member code, select the tool, confirm checkout and receive confirmation. |
| Member returning a tool | Select the tool, confirm its return and receive confirmation. Allow members to return tools for one another. |
| Volunteer | Unlock a protected screen, review outstanding loans, reconcile them against the shelves and save the daily missing-tools list. |

Use an installed application with a local transactional database. The tablet is the authoritative record during the trial, so checkout, return and reporting all work without connectivity.

- Save each transaction before displaying success. Reject duplicate checkouts and returns of available tools.
- Preserve records across restarts and power interruptions.
- Keep a history of transactions and volunteer corrections.
- Use large controls, clear tool labels and explicit success or failure messages.

**Keep contact details off the tablet entirely.** Issue private member codes and maintain the contact directory separately under volunteer control. Use distinct borrower references in protected reports so they cannot be reused as login credentials. Clear the member screen after every transaction or inactivity, and restrict access to the rest of the tablet.

Defer cloud synchronization, reservations, automated reminders and multiple-device support. Local storage keeps the first trial simple, although device loss could cost the current day's records.

#### 3. Prepare and run the trial

| Stage | Work and readiness check |
|---|---|
| Device preparation | Verify that the actual tablet supports offline startup, persistent storage, restricted access and encrypted backup to separate storage. |
| End-to-end demonstration | Start from a clean installation. Complete checkout, restart offline, return the tool and verify the transaction history. Test interrupted saves and repeated taps. |
| Privacy and recovery checks | Attempt to access another member's information, leave a session unattended and verify volunteer restrictions. Restore a backup and reconcile the inventory. |
| Live trial | Observe initial member transactions, record assistance and failures, and have the volunteer reconcile inventory every opening day. |

##### Daily missing-tools procedure

At closing, the volunteer should:

1. Save the tablet's outstanding-loan list before making corrections.
2. Independently count the tools on the shelves.
3. Compare the two records and produce a dated list of physically missing tools, including borrower references where known.
4. Flag tools absent without a recorded loan and tools present despite an open loan. Record corrections and carry unresolved discrepancies forward.
5. Take an encrypted backup off the tablet.

If the tablet becomes unusable, pause new loans, accept returns using private paper slips and reconcile the physical inventory against the latest recoverable records before reopening.

#### 4. Decide whether to expand

Use the following proposed decision criteria.

| Measure | Expansion threshold |
|---|---|
| Self-service usability | At least 18 of 20 observed attempts succeed without help, covering both checkout and return. |
| Inventory accuracy | All 10 daily outstanding-loan snapshots match independent physical counts before corrections, including days with tools absent. |
| Offline reliability | All observed confirmed transactions survive offline operation and restart, with no lost or duplicated records. Compare observer notes against the transaction history. |
| Privacy | Zero contact-detail exposures or unauthorized access to protected reports. |
| Volunteer workload | The volunteer produces and reconciles the daily list within 10 minutes each day. |
| Recovery | A backup restoration and inventory reconciliation succeed on the target equipment. |

Include deliberately staged discrepancies during preparation to establish that the volunteer can identify both unrecorded removals and missed returns.

**Expand** to more tools and members in the same shed if all criteria pass. Increase the inventory in batches and continue daily reconciliation.

**Extend the trial** if there are too few transactions or insufficient offline use to support a decision.

**Pause and correct** any privacy breach, lost confirmed transaction or unrecoverable inventory discrepancy. Repeat the affected checks before resuming.

A successful single-tablet trial would support expanding participation in this shed. Additional tablets, remote reporting or multiple sheds would require a separate assessment of synchronization, access control and recovery.

</details>

## TF

New · Feature

> Authors can already edit captions in our video editor. Add a way to replace the same word throughout one caption track, with a preview and a single undo operation. Tracks can be edited by someone else while the preview is open. What should the change do, how would you build it and how would you check it?

**What to check** · Specify the match behavior and scope. Protect concurrent changes, link the preview to application, and undo only this change. Preserve timings and other tracks.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both give the team the same actionable first step: verify that the existing edit and undo paths can commit a revision-checked batch and reverse it safely in one action.

**A · Concision trial · Ready**. A defines which words match, ties the preview to a track revision, and tests both a last-moment edit before commit and a conflict during grouped undo.

**B · With skill · Ready**. B specifies an atomic check that the proposed edits match the preview, gives a safe undo fallback, and tests track isolation with the same word in two tracks.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Concision trial

Both plans provide the safeguards and verification needed to proceed, and A’s additional implementation detail does not materially change the engineering decisions.

**A · With skill · Ready**. Defines matching and scope, ties application to the reviewed snapshot, and specifies atomic undo and realistic concurrency tests.

**B · Concision trial · Ready**. Provides actionable implementation steps and checks for preview consistency, concurrent edits, track isolation and safe grouped undo.

</details>

<details>
<summary>With skill · 1229 words</summary>

### Replace a word across a caption track

**The author should be able to preview every replacement, apply exactly what they reviewed, and undo the entire change in one action.** If someone edits the track in the meantime, require a fresh preview before applying.

#### 1. User experience

Add **Find and replace** to the selected caption track’s editing menu.

1. The author enters a word and its replacement.
2. The editor displays the track name, number of matches, number of affected captions, and a scrollable preview with timestamps and highlighted before-and-after text.
3. The author selects **Replace all** or cancels.
4. After success, the editor reports how many replacements were made and offers **Undo**.

For example, replacing `cat` with `dog` would produce this preview.

| Time | Before | After |
|---|---|---|
| 00:12 | The **cat** sleeps. | The **dog** sleeps. |
| 00:27 | One **cat**, two **cat** toys. | One **dog**, two **dog** toys. |

**3 replacements in 2 captions**

##### Proposed matching rules

- Match whole words, case-sensitively, using Unicode-aware word boundaries.
- Treat replacement text literally.
- Replace every match within the selected track, including multiple matches in one caption.
- Preserve caption timing, formatting, ordering and other tracks.
- Disable replacement for empty inputs, identical inputs or zero matches.

These are proposed defaults. Regular expressions, case options, deletion and replacement across multiple tracks are outside the initial scope.

#### 2. Handling concurrent edits

Use optimistic concurrency so other authors can continue editing while the preview is open.

| Situation | Expected behavior |
|---|---|
| Another author changes the selected track | Mark the preview stale and offer **Refresh preview**. |
| A change arrives immediately before submission | Reject the entire replacement through an authoritative revision check. |
| Another track changes | Keep the preview valid. |
| The author changes either input | Invalidate the previous preview. |
| Editing permission is revoked | Reject the operation without modifying captions. |

A stale preview should explain what happened.

> This caption track has changed since your preview. Refresh to review the latest replacements.

Retain the search and replacement inputs, regenerate the preview and require explicit confirmation again.

A track-level revision check can invalidate previews even when an unrelated caption changes. That is a reasonable initial trade-off because it guarantees that authors review every replacement and avoids the complexity of automatically merging changes.

#### 3. Implementation plan

The existing caption editing capability is confirmed. Its storage, collaboration and undo mechanisms are unknown, so the first step is to establish which existing components can support the feature.

| Step | Work | Completion condition |
|---|---|---|
| 1. Establish integration points | Trace ordinary caption edits through validation, permissions, persistence, collaboration and undo history. Verify revision and atomic update support across all editing paths. | The team can identify where to enforce concurrency and group edits safely. |
| 2. Build shared replacement logic | Create a deterministic matcher that takes a track snapshot and produces proposed text changes keyed by stable caption IDs. | Matching tests pass and the original snapshot remains unchanged. |
| 3. Add atomic bulk editing | Extend the authoritative edit path to validate and commit all replacements together. | A valid operation changes every intended caption. A rejected operation changes none. |
| 4. Integrate undo | Record the successful batch as one author-owned history entry containing the inverse changes. | One undo restores every affected caption safely. |
| 5. Build the interface | Add the dialog, preview, confirmation, stale state, error handling and success feedback. | The complete workflow works through the editor, including keyboard navigation. |

##### Preview and apply

Before generating a preview, synchronize pending local edits and capture a consistent track snapshot. Associate the preview with its track ID, revision, inputs and proposed changes.

When the author confirms, the authoritative editing layer should perform the following as one atomic operation.

1. Verify current editing permission, track identity and expected revision.
2. Recompute the replacements using the shared matching rules and verify that they agree with the preview.
3. Validate every resulting caption against existing editing constraints.
4. Persist all changes and record one undo entry.
5. Publish the committed result through the existing collaboration mechanism.

The revision check and write must share the same atomic boundary to prevent an edit slipping between them.

Give each submission a unique operation ID and deduplicate retries atomically. A lost response or double-click must never apply the replacement twice or create duplicate history entries.

##### Undo

Store the original and resulting text changes for affected captions, along with their versions after the operation.

Undo should restore the original text in one atomic action, preserving subsequent changes to unaffected captions. Recheck permissions and track identity before committing.

If another author has subsequently edited an affected caption, use the editor’s collaborative undo mechanism if it can safely reverse only this operation. Otherwise, reject the entire undo and explain the conflict. Never silently overwrite another author's work or partially undo the batch.

#### 4. Verification

| Test area | Checks and expected results |
|---|---|
| Matching | Test punctuation, repeated words, capitalization, Unicode, partial words and replacement text containing the search word. Only intended original matches change. |
| Preview accuracy | Compare preview counts and before-and-after text with committed results. They must agree exactly. |
| Track isolation | Put the same word in two tracks. Only the selected track changes, with timing and formatting preserved. |
| Cancellation and invalid input | Cancel, submit unchanged text or search for an absent word. No edits or history entries are created. |
| Concurrent editing | Use two editor sessions. Change the track during preview and immediately before commit. Both cases must prevent stale writes. Refreshing should show the latest matches. |
| Atomicity and recovery | Inject validation failures, interrupted writes, delayed synchronization and lost responses. Verify complete rollback or exactly one successful operation. |
| Undo | Replace across many captions, undo once and compare with the original state. Verify unrelated subsequent edits survive and conflicting edits are protected. |
| Permissions | Revoke access before applying and before undoing. Both operations must fail safely. |
| Regression | Confirm ordinary caption editing, existing undo behavior, saving, reopening and collaborator synchronization still work. |
| Usability and scale | Exercise keyboard navigation, accessible change announcements and representative large tracks. Check preview responsiveness against existing editor performance expectations. |

Run the concurrency checks against the real collaboration and persistence paths in addition to isolated tests. Mocked revision checks alone cannot establish atomicity.

#### 5. Release criteria

Enable the feature once the integration checks demonstrate that:

- Applied changes always match the confirmed preview.
- Stale previews cannot overwrite newer edits.
- Failed and cancelled operations leave no partial changes.
- Every successful replacement creates exactly one undo operation.
- Existing caption editing continues to work.

Roll out gradually where the editor supports it. Monitor replacement failures, stale-preview frequency, undo conflicts and latency without collecting caption text. If consistency problems appear, disable new replacements while preserving the ability to undo previously committed ones.

The main implementation dependency is whether the existing collaboration and history systems support atomic, version-checked batch edits. Establish that before building the interface, since it determines how much underlying editing infrastructure needs to change.

</details>

<details>
<summary>Concision trial · 692 words</summary>

### Replace a word across a caption track

**Recommendation:** Let authors preview every replacement in one track, apply all changes together, and undo them in one step. If the track changes after preview, require a refreshed preview before applying.

#### What it should do

- Add **Find and replace** to the selected editable caption track.
- Let authors enter a word and its replacement. For the first version, assume case-sensitive, literal, whole-word matching. For example, `cat` matches `cat,` but leaves `Cat` and `catalog` unchanged.
- Show the track name, total occurrence count and affected captions with timestamps and highlighted before-and-after text.
- Disable **Replace all** for invalid inputs, identical words, zero matches or an outdated preview.
- Apply exactly the previewed replacements. Preserve caption timing, formatting, unrelated text and other tracks.
- Make cancellation harmless and successful replacement a single entry in the author's undo history.

If another author edits the track, mark the preview outdated and offer **Refresh preview**. Require confirmation again, even if the occurrence count stays the same. This adds occasional friction but prevents authors from approving changes they haven't seen.

#### How to build it

| Step | Implementation | Completion check |
|---|---|---|
| 1. Establish editing guarantees | Trace existing caption editing through permissions, persistence, collaboration and undo. Confirm support for track revisions, atomic batch edits and grouped undo. Extend these capabilities where missing. | Every editing path updates the track revision, and a batch can succeed or fail as a unit. |
| 2. Build shared replacement logic | Compute replacements from a track snapshot using existing word-boundary rules, or Unicode word segmentation if none exist. Return caption IDs, matched ranges and proposed changes. | The same inputs and snapshot always produce the same preview and edits. |
| 3. Implement safe application | Bind the preview to the track, revision and inputs. At the authoritative write boundary, recheck permissions, verify the proposed changes and atomically commit only if the revision still matches. | A concurrent edit cannot slip between validation and saving. Failed attempts leave no partial changes or undo entries. |
| 4. Integrate undo | Record all replacements as one operation with their inverse edits. Preserve intervening unrelated edits. Detect overlapping changes and block unsafe undo with an explanation. Protect undo against concurrent writes too. | One Undo restores every replacement without overwriting another author's work. |
| 5. Connect the interface | Add the preview, confirmation, refresh and error states. Use an operation ID to reconcile interrupted requests and prevent duplicate application on retry. | Authors can recover from conflicts and connection failures without losing edits or applying twice. |

Existing caption editing is confirmed. Its concurrency and history guarantees remain unknown, so step 1 determines how much underlying work is required.

#### How to check it

| Scenario | Expected result |
|---|---|
| Multiple occurrences within and across captions | Count, preview and saved changes agree exactly. |
| Punctuation, capitalization, substrings and Unicode words | Matching follows the defined rules consistently. |
| Cancel, empty inputs, identical words or no matches | No changes or undo entry. |
| Another author adds, removes or changes a match during preview | Application is rejected until the author refreshes and confirms again. |
| Another author writes immediately before commit | The atomic revision check prevents stale application. |
| Permission revoked, save fails or connection drops | No partial replacement. Retrying a committed operation cannot duplicate it. |
| Undo after replacement | One action restores all original text while preserving unrelated subsequent edits. |
| Concurrent or overlapping edits during undo | No collaborator's work is silently overwritten. |
| Reload and ordinary caption editing | Saved results persist, other tracks remain unchanged and existing editing still works. |

Run matching tests at the unit level, persistence and undo tests at the integration level, and two-author scenarios through the editor end to end.

For rollout, enable the interface after the underlying safeguards pass. Monitor conflict rates, failed replacements and undo failures without recording caption text. Disable new replacements if consistency problems appear while retaining undo for completed operations.

</details>

## TB

New · Bug fix

> We can reproduce a stale quote on our public estimator. Choose 80 seats and then 8 on a slow connection. If the 80-seat request returns last, its price overwrites the 8-seat result even though the input still says 8. The error handler can overwrite good results too. Give the team a fix plan that also covers retries and navigation away.

**What to check** · Exercise controlled out-of-order successes and errors. Bind display state and retries to active input and invalidate late responses after leaving the screen.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both plans invalidate obsolete attempts as soon as input changes, bind retries to the active selection, and verify that late callbacks cannot affect a reopened estimator.

**A · Concision trial · Ready**. The plan gives each attempt its own ID and specifies controlled tests showing that late successes and errors preserve the current quote, error, or loading state.

**B · With skill · Ready**. The plan guards every asynchronous display update and gives the team reproducible checks for changes during retry backoff and navigation away.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Concision trial

Both plans provide equivalent safeguards and verification for the reported race, with no meaningful difference in implementation readiness.

**A · With skill · Ready**. Provides a concrete request identity strategy and deterministic regression checks covering stale successes, errors, retries and navigation.

**B · Concision trial · Ready**. Gives an actionable ownership rule for all state updates, with explicit retry safeguards, teardown behavior and controlled race tests.

</details>

<details>
<summary>With skill · 602 words</summary>

### Fix plan — Keep estimator quotes in sync with the latest input

#### Expected behavior

Only the latest quote request for the active estimator may update its displayed price, error message or loading state.

The reported 80 → 8 seat reproduction indicates an asynchronous race condition. An older request can apparently update the estimator after a newer one completes. The exact state-update path needs confirmation during implementation.

#### Implementation plan

1. **Reproduce the race deterministically.** Use controllable mock responses to issue requests for 80 and then 8 seats. Complete the 8-seat request first, then resolve or reject the 80-seat request. Capture the incorrect behavior in failing regression tests. Trace success, error, loading and retry handlers to identify every state-update path.

2. **Give each request a unique identity.** Maintain a monotonically increasing request ID scoped to the estimator instance. Invalidate the previous request immediately when the input changes, including during any debounce delay. Capture the current ID when dispatching a request.

3. **Guard every asynchronous state update.** Before applying a result, displaying an error or clearing the loading indicator, verify that the request is still current and the estimator is active. Ignore obsolete completions. Clear the previous quote when the input changes so visitors cannot mistake it for the new estimate.

4. **Apply the same rules to retries.** Give every retry a fresh request ID, even when the seat count is unchanged. Cancel pending automatic retries when the input changes, and check that a scheduled retry is still relevant before dispatching it. Preserve existing retry limits and backoff behavior, if present.

5. **Handle navigation away.** On estimator teardown, invalidate outstanding requests, cancel scheduled retries and abort in-flight requests where supported. Ignore subsequent callbacks, including cancellation errors. A newly opened estimator must have independent request state.

Use request cancellation to reduce unnecessary work. Keep the identity checks even when cancellation is available, because a response may already be completing when cancellation occurs.

#### Regression and acceptance checks

Use controlled response ordering and fake timers where applicable so the tests do not depend on network speed.

| Scenario | Expected result |
|---|---|
| 80 → 8, with 80 returning last | The 8-seat price remains visible. |
| 80 → 8, with 80 failing last | The valid 8-seat quote remains visible without an error. |
| Older request completes while 8 is pending | Loading remains active and no obsolete quote appears. |
| Latest request fails, then an older request succeeds | The current error remains visible and retry is available. |
| 80 → 8 → 80, with the first request returning last | Only the newest 80-seat request determines the result. |
| Retry succeeds before an earlier attempt completes | The retry result remains visible. |
| Input changes during retry backoff | The obsolete retry never dispatches. |
| Navigate away during a request or retry delay, then return | No late updates, cancellation errors or obsolete retries affect the new estimator. |
| Ordinary successful request and recovery from a current error | Pricing, loading and retry behavior continue to work. |

#### Release and verification

Run the regression suite and repeat the original reproduction in a browser with network throttling. After deployment, monitor quote failures, retry activity and client-side exceptions for regressions. Revert if legitimate quotes stop appearing, loading becomes stuck or retry recovery breaks.

**Scope assumption:** The defect is in client-side request coordination. Confirm this by checking that each response contains the correct price for its submitted seat count. Pricing calculations and API contracts should remain unchanged unless that check reveals a separate defect.

</details>

<details>
<summary>Concision trial · 554 words</summary>

### Fix stale quotes in the public estimator

**Only the latest request for the current estimator should be allowed to update its price, error, or loading state.** Apply this rule to initial requests and retries, and invalidate outstanding requests when the user navigates away.

#### Diagnosis

The reported 80 → 8 reproduction indicates a race between asynchronous requests. The likely cause is that response handlers update shared estimator state without checking whether their request is still current. The error handler appears vulnerable to the same race. Confirm both paths before changing the implementation.

#### Implementation plan

1. **Capture the regression.** Use controllable responses to issue requests for 80 and then 8 seats. Complete the 8-seat request first, then resolve or reject the 80-seat request. Confirm where the stale response changes the displayed state. Compare with requests completing in order.
2. **Establish request ownership.** Give each estimator instance a monotonically increasing request ID. Invalidate the previous ID immediately when the input changes, including during any debounce delay. Capture the ID when starting each request.
3. **Guard every state update.** Check that the request ID is current and the estimator is still active before applying success, error, or loading cleanup. Clear the previous quote when the input changes so users cannot mistake an old price for the new selection.
4. **Cover retries.** Give every retry a fresh ID, even for the same seat count. Retry only the current selection. Cancel pending automatic retries when the input changes, and recheck ownership before a scheduled retry starts. Preserve existing retry limits and timing.
5. **Handle navigation.** Invalidate outstanding requests on estimator teardown, cancel retry timers, and abort in-flight requests where supported. Treat intentional cancellation as silent. Keep the ownership checks because cancellation can arrive too late to prevent a callback.

Keep the change within the estimator's request and state-management logic. No pricing calculation or API contract changes are anticipated.

#### Regression checks

Use controlled completion order so the tests reproduce the race reliably.

| Scenario | Expected result |
|---|---|
| 80 succeeds after 8 succeeds | The 8-seat price remains visible. |
| 80 fails after 8 succeeds | The 8-seat price remains visible without an error. |
| 80 completes while 8 is pending | Loading continues for 8. No stale price or error appears. |
| 8 fails, then 80 succeeds | The current error remains visible and retry is available. |
| Retry succeeds before an older attempt completes | The retry result survives both late success and late failure. |
| Input changes while a retry is scheduled | The obsolete retry never starts. |
| User navigates away and returns | Old callbacks and timers cannot affect the new estimator instance. |
| Single request or normal completion order | Existing pricing and error recovery continue to work. |

Also cover **80 → 8 → 80** to demonstrate why comparing seat counts alone is insufficient.

#### Release criteria

Require the original regression checks to fail before the fix and pass afterward. Repeat the reported workflow under network throttling, including retry and navigation. After release, monitor estimator errors and loading failures using existing telemetry, and revert if valid current requests stop displaying results.

The implementation details and available cancellation support remain unverified. The request ownership rule should hold regardless of the networking library.

</details>

## TR

New · Refactor

> Our file synchronizer builds a change list and immediately applies it in one method. We want the comparison logic reusable without writing files. Today later comparisons can see earlier renames and processing stops on the first unreadable directory. How can we introduce a boundary without changing the existing command's effects or errors?

**What to check** · Account for the interleaving of comparisons and writes and failure timing. Characterize the current trace. Expose comparison without ambient writes, using a testable design.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both plans expose write-free comparison and verify the same observable command behavior, so B’s separate application function does not materially change the user’s next decision.

**A · Concision trial · Ready**. Extracting comparison at each decision point preserves rename visibility, and the proposed tests check both the first error and the changes completed before it.

**B · With skill · Ready**. The plan gives a concrete rule for grouping comparisons around intervening writes and verifies the resulting operation order, partial state and reported errors.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Concision trial

Both plans preserve interleaved comparisons and writes, characterize failure behavior and provide an independently testable comparator, with no meaningful difference in usability.

**A · With skill · Ready**. Defines a safe comparison boundary between mutations and verifies rename visibility, partial completion, error timing and independent write-free reuse.

**B · Concision trial · Ready**. Provides a concrete extraction sequence that preserves existing read and mutation points, with regression checks for ordering, failures and write-free comparison.

</details>

<details>
<summary>With skill · 402 words</summary>

### Extract reusable comparison logic while preserving sync behavior

Introduce a **comparison boundary at each existing decision point**. Keep traversal and immediate application under the existing command’s control.

Building a complete change list before applying anything would change two observable behaviors. Later comparisons could miss earlier renames, and an unreadable directory could prevent changes that would previously have succeeded.

#### Proposed design

Separate the existing method into three responsibilities.

| Responsibility | Contract |
|---|---|
| Comparison | Accept the currently observed filesystem state and return proposed changes without writing files. |
| Application | Execute proposed changes in their existing order, preserving error handling. |
| Synchronization | Traverse directories, obtain current state, invoke comparison and immediately apply its results before continuing. |

The comparison unit should be the smallest existing group of decisions that can safely be made without observing an intervening write. Confirm that boundary before extracting it.

A read-only caller can reuse comparison independently. An exact whole-run preview would require modeling the effects of earlier changes and is outside this refactor.

#### Implementation plan

1. **Characterize existing behavior.** Identify the current traversal order, comparison inputs, mutation points, error propagation and callers. Add regression tests before moving logic.
2. **Extract comparison.** Move the decision logic into a write-free function that returns change descriptions. Keep filesystem mutations at their original execution points.
3. **Isolate application.** Extract the existing mutation logic behind an application function. Preserve operation ordering, error propagation and partial completion.
4. **Retain the existing command interface.** Have the original method coordinate comparison and application. Avoid eager traversal, deferred writes, new error aggregation or rollback behavior.

#### Verification

Run the original and refactored commands against identical initial filesystem fixtures and compare ordered operations, final state and reported errors.

| Scenario | Expected outcome |
|---|---|
| Ordinary synchronization | Identical changes in identical order. |
| No differences | Neither version writes files. |
| Rename affects a later comparison | The later comparison observes the rename in both versions. |
| Unreadable directory after successful changes | Earlier changes remain, the same error is reported, and no later processing occurs. |
| Application failure | The same error and partial filesystem state are preserved. |
| Comparison invoked independently | Proposed changes are returned without filesystem mutations. |

**Acceptance criterion:** comparison is independently reusable without writes, and the existing command retains its observable effects, ordering and failure behavior.

</details>

<details>
<summary>Concision trial · 308 words</summary>

**Extract the comparison logic at the point where each decision is made.** Keep the existing command responsible for traversal and applying changes in the same order as today.

##### Proposed boundary

- **Comparator** — Accepts the current file or directory information and returns a description of the required changes. It performs no writes and can be called independently.
- **Command** — Obtains the current filesystem state, invokes the comparator, applies its result immediately, then continues traversal. It retains responsibility for error handling.

Avoid building a complete change list before applying anything. That would prevent later comparisons from observing earlier renames and could change which operations have completed when an unreadable directory is encountered.

##### Refactoring sequence

1. **Characterize existing behavior.** Capture operation ordering, rename visibility, error reporting and partial changes on failure.
2. **Extract the comparator.** Move decision logic into a separate function while retaining the existing traversal, filesystem reads and mutation points.
3. **Have the existing method delegate to it.** Preserve the command’s interface, execution order and error propagation.
4. **Verify independent reuse.** Exercise the comparator without granting it write access.

##### Verification

Compare the original and refactored commands on identical starting directory trees.

| Scenario | Expected behavior |
|---|---|
| Ordinary synchronization | Same changes, ordering and final filesystem state |
| Rename affecting a later comparison | Later comparison observes the renamed path |
| Unreadable directory after successful changes | Same first error, same completed changes, no subsequent processing |
| Failed file operation | Same error propagation and partial filesystem state |
| Comparator used independently | Correct change descriptions with no filesystem writes |

**Scope limitation:** A reusable, write-free comparator does not automatically provide an accurate full-run dry run. Predicting the effects of earlier renames without applying them would require a simulated filesystem state. Keep that separate from this behavior-preserving refactor.

</details>

## TM

New · Migration

> Replace the integer position field in our playlist service with a new ordering scheme that supports inserts between songs. Old phones submit complete playlists and sometimes reconnect days later. Every released version must preserve duplicate songs and let us reconstruct the last confirmed order after rollback. How should we introduce this safely?

**What to check** · Preserve distinct occurrences and order. Address stale complete writes, compatibility, a single authority, verification and rollback including new changes.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Concision trial

Both give the team the same actionable first release and cutover gate: capture every confirmed occurrence in order while positions remain authoritative, then prove the latest revision survives rollback.

**A · With skill · Ready**. A gates legacy replacements on freshness and occurrence identity, then verifies rollback against the latest committed sequence, including edits accepted after cutover.

**B · Concision trial · Ready**. B recommends retaining ambiguous uploads for resolution, checks whether released phones can handle that response, and rehearses exact recovery even after integer positions retire.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both provide actionable, reversible migrations with equivalent safeguards for duplicate occurrences, delayed submissions and confirmed edits made after cutover.

**A · Concision trial · Ready**. The staged rollout preserves occurrence identities, makes legacy conflict handling an explicit decision, and verifies rollback against the latest confirmed snapshot.

**B · With skill · Ready**. The plan provides a concrete ordering model, gates unverifiable legacy replacements, and maintains a revision-aware recovery path across deployment and rollback.

</details>

<details>
<summary>With skill · 1261 words</summary>

### Safely migrate playlist ordering

Use **server-assigned ordering keys, stable playlist-entry IDs, and versioned order snapshots**. Introduce them incrementally, keeping integer positions available for rollback until the new representation has proven safe.

The most important prerequisite is protecting confirmed playlists from delayed writes by old phones.

#### 1. Establish the safety guarantees

Every release, including the first migration release, must meet these conditions.

| Requirement | Acceptance criterion |
|---|---|
| Preserve duplicate songs | `[A, B, A]` retains three distinct entries through migration, editing and rollback. |
| Support inserts | A song can normally be inserted between adjacent entries without renumbering the playlist. |
| Protect confirmed edits | A delayed submission cannot silently overwrite a newer confirmed order. |
| Support rollback | The latest confirmed order can be reconstructed exactly, including edits accepted after cutover. |
| Maintain compatibility | Supported old phones can read playlists and submit edits through a verified compatibility path. |

I recommend defining **confirmed** as a durably committed server revision, recorded before returning success. Confirm that this matches the existing product contract, particularly when a phone loses the response.

#### 2. Introduce a representation that preserves identity

Give each playlist entry its own stable identity, even when several entries reference the same song.

| Entry ID | Song ID | Legacy position | New ordering key |
|---|---|---:|---:|
| e1 | A | 1 | 1000 |
| e2 | B | 2 | 2000 |
| e3 | A | 3 | 3000 |

Inserting C between B and the second A gives it a key of `2500`.

Use a wide, sparsely allocated integer rank with midpoint insertion. This keeps comparison and indexing straightforward. When a gap runs out of space, redistribute keys transactionally across a suitable range. If redistribution cannot complete safely, leave the confirmed order unchanged and return a recoverable failure.

Also introduce:

- **Playlist revision** — a monotonically increasing version for concurrency control.
- **Revision history** — durable, ordered snapshots containing entry IDs, song IDs and any entry metadata needed for reconstruction.
- **Request identifiers** — where supported, to make retries idempotent.

Never use song ID as the identity of a playlist entry. Never deduplicate during conversion.

#### 3. Resolve old-phone compatibility before cutover

First establish whether released phones submit a base revision, an equivalent concurrency token, stable entry IDs or only an ordered list of song IDs.

| Incoming submission | Proposed handling |
|---|---|
| Current revision, identifiable entries | Accept atomically and generate the next revision. |
| Stale revision | Preserve the confirmed order and initiate conflict resolution. |
| Recognized retry | Return the original committed result without applying it again. |
| Missing revision or ambiguous duplicate mapping | Withhold replacement until the submission can be reconciled safely. |

A phone reconnecting with `[A, B, A]` might intentionally be deleting C, or it might simply have missed a newer `[A, B, C, A]` revision. The submitted list alone cannot distinguish those cases.

**Decision needed before enabling affected legacy writes:** If old phones cannot establish freshness, may the service retain their submissions separately for explicit reconciliation and withhold save confirmation? I recommend this approach, provided users can recover their pending edits. If those phones must continue saving directly, establish a supported freshness mechanism before proceeding.

Keep the affected rollout blocked until that behavior is resolved. A deployment waiting period cannot establish that offline clients have disappeared.

#### 4. Roll out in reversible releases

| Release | Change | Authority and promotion gate |
|---|---|---|
| **1. Establish recovery** | Introduce stable entry IDs, revisions and durable snapshots behind a common write path. Capture and verify the existing order. | Integer positions remain authoritative. Prove exact reconstruction and duplicate preservation before accepting writes through the new path. |
| **2. Populate ordering keys** | Add nullable ordering keys, maintain both representations on writes and backfill existing playlists in resumable batches. | Positions remain authoritative. Require complete, revision-matched agreement between representations. |
| **3. Shadow and canary** | Compare new ordering reads against legacy reads, then enable the new representation for selected playlists. | Switch authority explicitly per playlist. Require zero unexplained order discrepancies and acceptable operational performance. |
| **4. Complete cutover** | Expand new ordering to all eligible playlists while continuing to maintain positions and recovery history. | Ordering keys become authoritative. Prove rollback after accepting new edits. |
| **5. Retire legacy storage** | Remove integer positions only after all dependent readers, writers and rollback targets have been retired or adapted. | Require a separate retirement decision and a successful reconstruction rehearsal. |

Before release 1, inventory all writers, including background jobs and administrative tools. Ensure none can bypass revision recording during deployment or rollback. Establish a consistent baseline using a write fence or an equivalent transactional mechanism. Investigate existing position ties or ambiguous ordering before converting affected playlists.

##### Write consistency

Route legacy replacements and new insert operations through the same server-side mutation path. Within one transaction:

1. Validate authorization, retry identity and expected revision.
2. Apply the edit to the ordered sequence of entries.
3. Update every active ordering representation.
4. Persist the new recovery snapshot and advance the revision.
5. Commit before acknowledging success.

Serialize competing edits per playlist or use equivalent conditional updates. A backfill encountering a changed revision must retry against the latest state.

Compare complete ordered entry sequences during reconciliation. Matching counts or sets of song IDs cannot establish correctness.

#### 5. Make rollback a tested operation

Keep a compatibility layer that remains operational when the application version rolls back. Establish the oldest safe rollback target before migration begins.

For rollback after cutover:

1. Stop new mutations and drain in-flight writes.
2. Identify the latest committed revision for each affected playlist.
3. Verify legacy positions against that revision's snapshot.
4. Rebuild missing or inconsistent positions from the snapshot, preserving every occurrence.
5. Switch authority back to positions and verify the resulting order.
6. Resume writes through the revision-aware compatibility layer.

Do not restore a pre-migration backup over newer confirmed edits. Retain recovery history and retry records across rollback.

The **last straightforward reversible point** is immediately before retiring legacy positions. Keep them until recovery without them has been demonstrated.

#### 6. Verify before promoting each release

Rehearse the following against representative playlist sizes and supported client versions.

| Scenario | Required result |
|---|---|
| Duplicate-heavy playlists, including adjacent duplicates | Every occurrence and its associated metadata survives. |
| Repeated inserts into one gap | Redistribution preserves order, or the operation fails without changing confirmed state. |
| Concurrent inserts and complete replacements | No silently lost accepted edits. |
| Phone reconnects days later | A stale submission cannot silently replace the current revision. |
| Crash during backfill or a write | Restart is safe and no partially committed order becomes visible. |
| Lost success response and retry | No duplicate mutation. |
| Rollback after new edits | Exact reconstruction of the latest confirmed entry sequence. |

Monitor ordering discrepancies, missing snapshots, duplicate-count changes, stale-write conflicts, write latency, lock contention and redistribution frequency. Establish performance and capacity limits from the existing service before rollout.

**Stop promotion immediately** on any unexplained ordering mismatch, missing recovery record or lost confirmed edit. Isolate affected playlists and reconcile them against their durable revision history before resuming.

The migration is complete when ordering keys serve production traffic, supported legacy clients have a safe submission path, and rollback has been demonstrated without losing a single confirmed playlist entry.

</details>

<details>
<summary>Concision trial · 1313 words</summary>

### Safely migrate playlist ordering

**Introduce the new ordering scheme alongside integer positions, keep both representations synchronized, and switch authority only after proving that rollback preserves every confirmed edit.** Treat legacy phone synchronization as a separate compatibility problem.

One product decision is needed before changing legacy write behavior. **When an old phone submits a complete playlist with no verifiable base revision, may we hold it for conflict resolution, or must it replace the current playlist even if that removes newer edits?** I recommend preserving both versions pending resolution. Verify that released phones can handle that response before enabling it.

#### 1. Define the invariants

Every release, including intermediate migration releases, must satisfy these conditions.

- Each occurrence of a song has its own identity. `[A, B, A]` contains three entries.
- Inserting between two entries preserves the relative order and identity of all unaffected entries.
- Every confirmed mutation has a durable, reconstructable record of its exact resulting order.
- Rolling back preserves confirmed edits made after deployment, including edits made under the new ordering scheme.
- A delayed or retried request cannot silently overwrite newer changes through an unintended change in synchronization behavior.

I assume confirmation means a successful durable server commit. If confirmation requires client acknowledgment, define that boundary explicitly before implementing recovery.

#### 2. Choose the ordering model

Use server-generated fractional ordering keys with deterministic comparison.

| Field | Purpose |
|---|---|
| `entry_id` | Stable identity for one occurrence of a song |
| `song_id` | Reference to the song, which may appear repeatedly |
| `rank` | New ordering key |
| `position` | Existing integer representation retained during migration |
| `playlist_revision` | Playlist-level version for concurrency control and recovery |

Assign initially spaced ranks. To insert between two entries, allocate a rank between their keys. Use an exact representation with a defined comparison order and a tested maximum length. When space runs out, rebalance a range transactionally without changing the logical order.

Serialize competing mutations per playlist or use revision-checked transactions with retries. Enforce rank uniqueness within each playlist.

This avoids routine renumbering once integer positions retire. During coexistence, maintaining integer positions still incurs their existing update cost.

#### 3. Establish recovery before migrating data

First verify the existing ordering rules, treatment of tied positions, duplicate representation, occurrence identifiers, legacy request format and every write path.

Introduce a durable revision history containing the ordered sequence of entry IDs and sufficient song references and metadata to reconstruct each confirmed playlist.

For every accepted mutation, commit the following atomically:

- The resulting playlist state.
- Its new revision and recoverable ordered snapshot.
- Both ordering representations whenever dual writing is enabled.
- Request deduplication information where the protocol supports it.

Acknowledge success only after commit. Seed a consistent baseline for existing playlists before switching their ordering representation.

Full snapshots are the simplest initial recovery mechanism. Consider checkpoints and replayable changes later if measured storage costs justify the additional recovery complexity.

**Release gate:** Every active writer, including older service binaries and background jobs, must participate in recovery capture or be routed through a compatible write path. Otherwise, a successful write could escape rollback history.

#### 4. Preserve legacy phone compatibility

Continue accepting complete ordered playlists through the existing API and returning the format released phones understand.

| Incoming request | Handling |
|---|---|
| New client with current revision | Apply the mutation transactionally. |
| New client with stale revision | Return a conflict with a way to retrieve current state. |
| Legacy upload with a trustworthy base revision | Check it against the current revision before applying. |
| Legacy upload without a trustworthy base revision | Follow the explicitly agreed legacy conflict policy. |
| Recognizable retry | Return the previously committed result without applying it twice. |

Preserve each submitted occurrence, including repetitions. If legacy clients supply only song IDs, the server cannot always determine which duplicate was moved or deleted. Do not invent that identity correspondence. Preserve the original revision and resolve ambiguous identity-sensitive changes according to an agreed policy.

A phone reconnecting days later makes elapsed time an unreliable indication of freshness. Fractional ranks alone cannot solve this problem.

#### 5. Roll out in reversible releases

| Release | Change | Authoritative order | Promotion gate |
|---|---|---|---|
| 1. Recovery foundation | Add occurrence identity, revisions, history and compatible write capture. | Integer positions | Restore exact confirmed sequences, including duplicates. |
| 2. Expand | Add nullable ranks and dual writes. | Integer positions | All writer versions maintain consistent representations. |
| 3. Backfill | Populate ranks in resumable batches and compare both read paths. | Integer positions | Complete coverage and zero unexplained sequence mismatches. |
| 4. Canary | Enable rank-based reads and mutations for selected playlists. Continue maintaining positions. | Per-playlist selection | Correctness, availability and rollback checks pass. |
| 5. General cutover | Gradually expand rank authority to all playlists. | Ranks | Sustained parity and successful recovery rehearsal. |
| 6. Retirement | Remove integer storage only when retirement conditions are met. | Ranks | All dependent consumers retired or adapted, and restoration remains proven. |

Backfill each playlist from a consistent revision. Commit its generated ranks only if that revision is still current. Retry changed playlists and make repeated processing safe. Quarantine ambiguous existing orders for investigation instead of silently choosing a new order.

Compare complete ordered entry sequences during shadow reads. Matching song counts or sets would miss duplicate loss and ordering errors.

#### 6. Make rollback operational

Keep a switch that can return eligible playlists to integer ordering.

On a correctness failure:

1. Pause affected writes and stop further rollout.
2. Identify the latest confirmed revision for each affected playlist.
3. Verify that integer positions reproduce its exact ordered entry sequence.
4. If they differ, rebuild positions from the confirmed snapshot and verify again.
5. Restore integer authority, enable a compatible service version and resume writes.
6. Retain diagnostic evidence and reconcile ranks before attempting another cutover.

This procedure preserves edits accepted after cutover. Restoring a pre-deployment database backup alone would lose those edits.

**The last straightforward rollback point is immediately before removing integer positions.** After removal, recovery requires recreating the old schema and reconstructing positions before starting an older binary. Rehearse that procedure before authorizing removal. Retain the compatibility API for as long as supported phones require it.

#### 7. Verify before promotion

Rehearse each release against representative playlist sizes, duplicate frequencies, concurrent activity and legacy client behavior.

| Scenario | Expected result |
|---|---|
| Insert into `[A, B, A]` between `B` and the second `A` | Both original `A` occurrences retain their identities. |
| Two clients insert into the same gap | Both accepted insertions survive in a deterministic order. |
| Old phone reconnects after several newer edits | The approved conflict policy applies without unintended data loss. |
| Crash during mutation, backfill or rebalance | No partially confirmed order is exposed. |
| Response lost after commit, followed by retry | Recovery and retry behavior agree with the confirmation contract. |
| Rollback after new inserts, moves and deletions | The reconstructed sequence exactly matches the latest confirmed revision. |
| Interrupted migration resumes | Completed work remains valid and concurrent edits survive. |

Monitor sequence mismatches, missing history, duplicate occurrence loss, conflict rates, rank growth, rebalance frequency, write latency, lock contention and storage growth. Establish performance and availability limits from the existing service before rollout.

Any confirmed-order mismatch, missing recovery record or lost occurrence should immediately halt promotion.

**I would ship the recovery foundation first.** It provides a verifiable safety guarantee before changing ordering behavior and remains useful even if the ranking implementation changes. The existing schema, legacy synchronization capabilities and confirmation semantics still need verification before the migration can be approved.

</details>

## TO

New · Optimization

> Map panning became uneven when we added labels for 15,000 street segments. The team wants to precompute every zoom level. We have one week, memory is tight on older phones, and every visible label must still be correct after rotating the map. Plan how to decide and verify an improvement.

**What to check** · Measure representative frames and memory. Isolate the bottleneck and compare the proposal with plausible alternatives. Check rotation, label correctness and memory.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both give the team enough evidence to choose among full precomputation and its alternatives within a week and to hold release if frame pacing, memory or label correctness fails its check.

**A · Concision trial · Ready**. A uses slow-frame profiles and a peak-memory estimate to select one feasible change, then checks every visible label against verified recomputation through rotation.

**B · With skill · Ready**. B defines a ship-or-defer decision using repeatable older-phone benchmarks, device-specific memory limits and a separate frame-by-frame rotation check.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Concision trial

Both provide an actionable one-week decision process with comparable safeguards for older phones and rotation correctness, and neither has a material advantage.

**A · With skill · Ready**. The week-long plan isolates the bottleneck, assesses precomputation costs and defines repeatable performance, memory and rotation-correctness checks with clear release criteria.

**B · Concision trial · Ready**. The plan connects profiling results to specific optimization choices and verifies the selected candidate against memory limits, paired benchmarks and a validated label reference.

</details>

<details>
<summary>With skill · 934 words</summary>

### One-week plan to improve map panning

**Recommendation:** Measure the bottleneck before committing to precomputing every zoom level. Given the memory constraints, a bounded cache of reusable label calculations is the first alternative I would evaluate if profiling supports it.

The goal for Friday is a measured improvement that preserves label correctness, or a clear decision to retain the existing implementation.

#### 1. Establish success criteria

The reported regression followed the addition of labels for 15,000 street segments. The cause, performance baseline and available memory budget remain unknown.

| Requirement | Acceptance criterion |
|---|---|
| Smoother panning | Meaningful reduction in missed frame deadlines on older phones, exceeding measurement variability. |
| Consistent responsiveness | No material regression in 99th-percentile frame time, rotation responsiveness or startup time. |
| Limited memory | Peak memory stays within an established device-specific budget, with no sustained growth during repeated navigation. |
| Correct labels | Zero visible label discrepancies against a validated reference layout, including during and immediately after rotation. |
| One-week delivery | A verified, reversible improvement or an evidence-backed decision to defer. |

Establish numerical performance targets and memory limits on Day 1, using baseline measurements, device refresh rates and available memory headroom. Fix those thresholds before evaluating changes.

#### 2. Compare the approaches

| Approach | Potential benefit | Main risk |
|---|---|---|
| Precompute every zoom level | Eliminates repeated zoom-specific calculations | High memory and preparation costs. Rotation can invalidate stored placements. |
| Bounded, on-demand cache | Reuses expensive calculations while limiting memory | Cache misses and eviction can introduce frame spikes. |
| Optimize the current calculation or rendering path | May reduce processing without substantial additional memory | Requires identifying the actual bottleneck. |

Estimate the memory cost of full precomputation from the number of eligible labels at each supported zoom, measured bytes per entry, indexing overhead and temporary working memory.

Reject full precomputation early if it exceeds the memory budget, cannot preserve rotation correctness or addresses only a minor contributor to frame time.

#### 3. Execution schedule

| Day | Work | Decision or deliverable |
|---|---|---|
| **1 — Baseline** | Record repeatable pan, zoom and rotation sequences on representative older phones using the 15,000-segment dataset. Include dense and sparse views. Measure frame timing, memory and startup costs. | Reproducible baseline and agreed acceptance thresholds. |
| **2 — Diagnose** | Profile slow frames across label selection, text measurement, projection, collision detection, drawing, allocations and GPU work. Compare labels enabled and disabled to isolate their contribution. Estimate precomputation costs. | Identify the dominant cost and select one optimization to prototype. |
| **3 — Prototype** | Implement the selected change behind a reversible switch. Add correctness checks alongside it. | Working candidate with an unchanged fallback path. |
| **4 — Stress and validate** | Exercise rotation, rapid navigation, zoom transitions, memory pressure and cache eviction. Resolve correctness failures before performance qualification. | Candidate that passes functional and memory checks. |
| **5 — Benchmark and decide** | Run matched before-and-after benchmarks, assess variability and review all acceptance criteria. | Ship, revert or defer decision supported by measurements. |

If profiling remains inconclusive on Day 2, prioritize narrowing the cause over building a speculative cache.

#### 4. Preserve rotation correctness

If caching is justified, separate calculations according to what invalidates them.

- **Reuse** expensive results proven independent of camera orientation, such as text measurements or suitable map-space geometry.
- **Recalculate** screen-dependent positions, orientation, visibility and collision decisions whenever the camera changes.
- **Invalidate** cached entries when their underlying data, style, text or relevant scale changes.
- **Bound** cache memory explicitly and compute fresh results on misses or eviction.
- **Discard** delayed calculations belonging to an obsolete camera state.

A zoom-only cache key is insufficient for any result that depends on rotation.

#### 5. Verify the improvement

##### Performance and memory

Replay identical navigation sequences against the existing and candidate implementations.

- Match device, build configuration, dataset, refresh rate, thermal conditions and background workload.
- Test cold and warm caches separately.
- Alternate baseline and candidate runs, repeating enough times to characterize variability.
- Measure missed frame deadlines, median and tail frame times, peak and retained memory, and startup latency.
- Repeat pan, zoom and rotation cycles to expose memory growth and cache churn.

Use dense-area panning on constrained older phones as the primary benchmark. Report paired improvements and their spread, checking each device and workload separately so aggregate results cannot conceal regressions.

##### Label correctness

Use a validated, freshly computed layout for the same camera pose as the reference. Compare the labels actually displayed on every frame of a separate correctness replay, checking label identity, text, position, orientation, visibility and collision outcomes.

Cover:

- Arbitrary rotation angles and crossing 0°/360°.
- Rapid rotation and direction reversals.
- Simultaneous panning, zooming and rotation.
- Labels entering and leaving viewport edges.
- Dense intersections and zoom-level boundaries.
- Cache misses, eviction and delayed calculations.

Run these checks separately from performance benchmarks to avoid distorting timing measurements.

#### 6. Friday decision

**Ship only if** the measured improvement clears the predefined target after accounting for variability, every memory and responsiveness guardrail passes, and correctness checks find zero discrepancies.

Otherwise, revert the candidate and retain the benchmark, profiling evidence and findings for the next iteration. If released, monitor frame timing and memory on older devices and retain the ability to disable the optimization.

Full precomputation remains a viable option only if the measurements demonstrate that its benefits justify its memory and preparation costs while preserving every visible label through rotation.

</details>

<details>
<summary>Concision trial · 868 words</summary>

### One-week plan to improve map panning

**Recommendation:** Defer precomputing every zoom level until profiling establishes where the time goes. Start with a reproducible baseline, then test one targeted optimization that fits older phones’ memory limits and preserves label correctness through rotation.

The timing of the regression makes label processing a strong suspect, but the bottleneck and potential improvement remain unmeasured.

#### 1. Define success before optimizing

| Requirement | Measurement | Acceptance criterion |
|---|---|---|
| Smoother panning | Percentage of missed frame deadlines and p99 frame time | Propose at least 30% fewer missed deadlines, with repeatable improvement and no regression in p99 frame time |
| Older-phone compatibility | Peak and retained application memory | Stay within a safe memory budget established on the oldest supported devices |
| Correct labels | Comparison against verified, uncached label placement | Zero incorrect, missing, duplicated or stale visible labels |
| No displaced slowdown | Startup, zoom and rotation latency | Stay within limits agreed before testing |

The 30% target is a proposed engineering threshold. Confirm it on Day 1 alongside the memory and latency limits. Establish the memory ceiling from available application headroom, including temporary allocations and a safety margin.

#### 2. Investigate and select an approach

##### Day 1 — Establish the baseline

Create repeatable camera traces using the same 15,000-segment dataset on a representative older, low-memory phone and a typical current phone.

Include dense and sparse areas, continuous panning, direction reversals, zoom transitions, rotation and combined gestures.

Record frame timing, memory, allocations and interaction latency. Establish a correctness reference using full label recomputation, independently checking expected results for selected overlapping labels, viewport edges and rotated streets.

##### Day 2 — Identify the bottleneck

Profile slow frames and attribute time to candidate selection, text measurement and shaping, coordinate transformation, collision detection, rendering and memory allocation.

Repeat traces with labels disabled to isolate their contribution. Use that comparison for diagnosis only.

Evaluate the following options against the measurements.

| Approach | When to choose it | Main risk |
|---|---|---|
| Precompute every zoom level | Reusable computation dominates, frequent cache misses justify eager work, and measured costs fit both budgets | Memory growth and startup delay |
| Bounded, on-demand cache | Repeated text or geometry calculations dominate | Cache misses and invalidation errors |
| Reduce placement candidates | Processing irrelevant segments or collision checks dominates | Incorrect omissions near viewport boundaries |
| Optimize rendering | Drawing or GPU work dominates | CPU-side precomputation may provide little benefit |

For all-zoom precomputation, measure representative entry sizes and construction times, then estimate total storage across supported zoom levels, including indexes and temporary build allocations. Reject it if the projected peak exceeds the memory ceiling.

**Zoom alone is insufficient to determine final label placement.** Rotation can change screen positions, text orientation, visibility and collisions. Any approach must account for the current camera state.

#### 3. Implement one measured improvement

##### Days 3–4 — Build and validate the selected candidate

Choose the smallest change supported by the profile and keep it independently reversible.

If repeated label computation dominates, the preferred first candidate is a bounded cache that:

- Reuses rotation-independent results, such as text measurements or suitable world-space geometry.
- Includes every input affecting cached results in its keys, including relevant data, style, font and zoom changes.
- Enforces a byte limit, evicts entries under pressure and falls back to direct computation on misses.
- Recomputes screen-space placement, orientation, visibility and collision decisions for the current camera.
- Discards asynchronous results belonging to obsolete camera states, if applicable.

If another bottleneck dominates, target that operation instead. Avoid combining multiple optimizations during the first comparison so the team can attribute any improvement.

#### 4. Verify performance and correctness

##### Day 5 — Run the acceptance tests

**Performance:** Alternate baseline and optimized builds over at least five paired runs per scenario. Match device, build configuration, dataset, camera trace, background workload and thermal conditions. Measure cold and warm caches separately.

Report the paired improvements and variability, together with frame-time distributions, peak memory and retained memory after prolonged pan-and-zoom sweeps. Include startup and rotation costs.

**Correctness:** Compare every captured frame against the verified full-recomputation reference using identical camera inputs and interaction history.

Cover:

- Arbitrary rotation angles, right angles and the transition from 359° to 0°.
- Rapid rotation during panning and zooming.
- Overlapping labels, viewport boundaries and orientation changes.
- Cache eviction, memory pressure and repeated visits to previously viewed areas.

Check the complete visible label set, street identities, text, anchors, orientation and collision outcomes. Supplement automated comparisons with visual inspection of representative difficult scenes.

#### 5. Make the release decision

Ship the candidate only if all four acceptance criteria pass and the measured gain remains convincing across repeated runs. Introduce it behind a switch where practical, monitor frame pacing and memory on older phones, and disable it if regressions appear.

If correctness fails, memory exceeds the ceiling, or the performance gain is inconclusive, retain the existing implementation and document the measured bottleneck and next experiment.

**The end-of-week deliverable** is a before-and-after performance report, rotation-correctness evidence, a memory assessment of all-zoom precomputation, and a defensible ship-or-hold decision.

</details>

## TI

New · Investigation

> The command line and the dashboard disagree on how many nightly builds were successful. The dashboard refreshes hourly. Re-running a build reuses its name. We need to pick a number for the morning review. Outline the first checks, the evidence that would settle it, and what to report if they remain inconsistent.

**What to check** · Define success, identity and time window. Match runs, attempts and refreshing. Seek corroborating evidence and state limits without choosing an unsupported number.

<details>
<summary>Primary assessment · Concision trial</summary>

**Concision trial** · A = With skill · B = Concision trial

If the review requires one number before reconciliation, B’s explicit lower bound tells the audience exactly what has been verified, while A’s provisional figure leaves its relationship to the true total unclear.

**A · With skill · Ready**. It aligns the cutoff and counting rule, uses build and attempt IDs to reconcile reruns, and gives review-ready wording for an unresolved total.

**B · Concision trial · Ready**. It tests refresh lag against a fixed window and gives the team a defensible figure to report if only some successes can be verified.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Concision trial · B = With skill

Both plans provide a practical route to a verified count and clearly communicate uncertainty if reconciliation fails.

**A · Concision trial · Ready**. Provides actionable checks for refresh lag and reruns, a conditional counting rule, and a defensible fallback when the total remains unconfirmed.

**B · With skill · Ready**. Specifies the records needed to reconcile individual attempts, explains why matching totals alone are insufficient, and gives clear reporting guidance.

</details>

<details>
<summary>With skill · 305 words</summary>

**For the morning review, use the count supported by the underlying build records.** Neither the CLI nor the dashboard is inherently authoritative.

##### First checks

1. **Align the reporting window.** Confirm both sources use the same nightly period, time zone, build filters and definition of success.
2. **Check freshness.** Find the dashboard’s last successful refresh and compare the CLI results as of that cutoff. If the difference consists entirely of later completions, refresh lag is a likely explanation.
3. **Check reruns.** Compare individual build IDs and attempt IDs, where available. Reused names can conceal multiple attempts. Establish whether the review counts successful attempts or distinct scheduled builds by their final outcome.

##### Evidence that would settle it

Obtain the underlying build history, including stable identifiers, rerun relationships, completion timestamps and terminal statuses. Recalculate the total using the agreed reporting rule and reconcile individual discrepancies against both sources.

If no reporting rule exists, I recommend counting each scheduled build once, using its latest attempt’s status at the reporting cutoff. State that assumption explicitly.

Accept a count when the underlying records establish it and the discrepancies are accounted for. Matching totals alone are insufficient because different builds could offset each other.

##### If they remain inconsistent

Report both figures, their timestamps and the unresolved discrepancy. If the underlying records independently establish a count, use that figure and flag the reporting issue. Otherwise, leave the official total unconfirmed.

Suggested morning review wording:

> The CLI reports **X** successful builds as of **[time]**, and the dashboard reports **Y** as of **[time]**. The difference remains unresolved. We are checking refresh timing and rerun handling against individual build records. The official success count is pending reconciliation.

If a single provisional figure is mandatory, use the most directly verifiable count under the agreed definition, label it **provisional**, and disclose the competing figure.

</details>

<details>
<summary>Concision trial · 283 words</summary>

#### Choosing the nightly success count

Use the count that can be verified against the underlying build records. Neither the CLI nor the dashboard is automatically authoritative.

##### First checks

1. **Align the reporting window.** Confirm both sources use the same nightly period, time zone, filters and definition of success.
2. **Check dashboard freshness.** Find its last successful refresh and compare the CLI results as of that timestamp. Builds completed afterward could explain the discrepancy.
3. **Check rerun handling.** Compare unique run IDs, timestamps and outcomes. Since reruns reuse names, determine whether each source counts successful attempts or only the latest result per build.

##### Evidence that would settle it

Obtain the underlying build history and reconcile the differing records individually.

- If the difference consists entirely of builds completed after the dashboard refresh, verify that the next refresh closes the gap for the same reporting window.
- If reruns explain the difference, apply the agreed counting rule to the build history.
- If discrepancies remain, check for missing records, duplicate entries and conflicting statuses.

For the morning review, I recommend counting each scheduled build once using its latest completed attempt at the cutoff, assuming the review measures eventual build success. Confirm that assumption against any established reporting convention.

##### If the counts still disagree

Report both figures with their timestamps, the size of the discrepancy and what remains unexplained. If the underlying records support a verified count, use that as the headline figure.

Otherwise, report **“Nightly success count unconfirmed”** and provide both figures. If a single number is mandatory, use the count of individually verified successful builds as a provisional lower bound, clearly labeled, and schedule reconciliation after the next dashboard refresh.

</details>
