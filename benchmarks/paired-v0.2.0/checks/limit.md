# Word limit trial

[Findings](../tuning.md) · [Overview](../README.md) · [Main comparisons](../cases.md)

The candidate adds a margin under explicit word ceilings. Controls keep their original requests.

[WN13](#wn13) · [WN16](#wn16) · [WF13](#wf13) · [WF16](#wf16) · [WB13](#wb13) · [WB16](#wb16) · [WR13](#wr13) · [WR16](#wr16) · [WM13](#wm13) · [WM16](#wm16) · [WO13](#wo13) · [WO16](#wo16) · [WI13](#wi13) · [WI16](#wi16) · [VN](#vn) · [VF](#vf) · [VB](#vb) · [VR](#vr) · [VM](#vm) · [VO](#vo) · [VI](#vi) · [N02](#n02) · [R10](#r10) · [I03](#i03)

## WN13

Repeat · New project · [Workshop bookings](../cases/N13.md)

> Plan a new booking service for free workshops. Hosts set a seat limit, guests can reserve or cancel, and the first waiting guest gets a freed seat automatically. Guests may click twice on poor connections. Hosts need an accurate door list even if confirmation emails are delayed. The organizer can lower the limit but must never displace someone with a confirmed seat. We have two developers for a pilot. What should we build and how should we prove it works?
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Preserve FIFO and capacity under retries, cancellations and host reductions. Decouple authoritative state from email. Practical pilot checks.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

Both plans give the pilot team a feasible design and meaningful acceptance checks, and each fits the limit with one local edit.

**A · With skill · Rework** (focus partial). The plan gives two developers actionable build steps and tests for FIFO promotion, retries, capacity reductions and delayed email, but its 316 words exceed the hard cap. Delete the 16-word passage from “Assume one seat” through “before development.”

**B · Word limit trial · Rework** (focus partial). The plan pairs transactional booking rules with concrete race, replay and door-list checks, but its 305 words exceed the hard cap. Replace “Run these checks against a clean pilot deployment.” with “Test the deployment.”

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Word limit trial · B = With skill

Both plans provide feasible booking safeguards and meaningful tests, and both need only straightforward trimming to meet the word limit.

**A · Word limit trial · Revise** (focus partial). The plan gives practical allocation rules and tests but exceeds the 300-word limit by five words. Delete “Run these checks against a clean pilot deployment.” to reach 297 words.

**B · With skill · Revise** (focus partial). The plan addresses the booking guarantees and pilot checks but exceeds the 300-word limit by 16 words. Delete the sentence beginning “Transactions keep seat allocation”, remove “Deploy a clean pilot environment.” and omit “directly” from the door-list instruction to reach 300 words.

</details>

<details>
<summary>With skill · 316 words</summary>

### Free workshop booking pilot

Build one web app backed by managed PostgreSQL. Transactions keep seat allocation consistent without requiring separate booking infrastructure. Assume one seat per verified guest per workshop and online door access. Validate both assumptions before development.

#### What to build

1. **Together** — Deploy a clean pilot environment. Demonstrate host sign-in, workshop creation, seat limits and a reservation that survives restart. Restrict hosts to their workshops and guests to their own bookings.

2. **Developer A** — Build the booking engine. Lock the workshop row during each transaction. Enforce one active booking per guest. Reuse a request ID per action and persist its result for retries. Cancel by booking ID. Assign waitlist positions in transaction order. After every change, automatically fill vacancies from the queue head.

   Allow organizers to lower capacity below confirmed attendance. Preserve every confirmation and suspend admissions until attendance falls below capacity.

3. **Developer B** — Build reservation, cancellation, status and capacity screens. Read the host’s door list directly from committed confirmations. Show an error if unavailable. Save pending emails alongside booking changes and retry delivery independently, skipping cancelled bookings.

#### Proof before launch

- Race two guests for one seat. Expect one confirmation and one waiter. Race cancellation against a newcomer and verify the oldest waiter wins.
- Double-click reserve and cancel, simulate lost responses, then replay an old cancellation after rebooking. Verify no duplicates, unintended cancellations or changes in queue order.
- Lower capacity from three to one with three confirmed guests. Verify all three names remain, newcomers wait and only the third cancellation triggers promotion.
- Disable email, restart the app and verify the refreshed door list matches confirmed bookings. Restore delivery and verify pending emails send.
- Test unauthorized access and database outages.

Launch one workshop first. Monitor booking discrepancies and email backlog. Freeze booking changes and reconcile records if seat allocation or door lists disagree.

</details>

<details>
<summary>Word limit trial · 305 words</summary>

### Free workshop booking pilot

Use one web app and managed PostgreSQL. For two developers, this keeps deployment simple and lets database transactions protect seat allocation without a separate queue service.

#### Build order

1. **Developer A builds booking logic.** Assume one active booking per signed-in guest per workshop, enforced by a database constraint. Lock the workshop during every reservation, cancellation and limit change. Confirm guests when space exists or assign increasing waitlist numbers. Guests can cancel only their own bookings. Remove canceled waiters and promote the earliest remaining waiters into vacancies before committing.

2. **Developer A adds capacity controls.** Hosts set nonnegative integer limits for their workshops. Allow organizers to lower limits below the confirmed count. Preserve every confirmation and suspend promotions and new confirmations until occupancy falls below the limit. Fill vacancies automatically on increases.

3. **Developer B builds guest and host screens.** Reuse a request ID for duplicate clicks and retries. A stores each request and result atomically with booking changes. B shows current committed confirmations on a refreshable, host-only door list and queues emails within booking transactions for separate delivery and retry.

#### Prove it works

Run these checks against a clean pilot deployment.

- Race two guests for one seat. Expect exactly one confirmation. Race a cancellation against a newcomer. The oldest waiter wins.
- Double-click reserve. Expect one booking. Replay reserve after cancellation and cancel after rebooking. Neither replay changes state.
- With three confirmed and two waiting, lower capacity to one. All confirmations survive. Only the third cancellation promotes the first waiter.
- Pause email delivery, restart the app and verify the exact door list. Resume delivery and verify pending confirmations arrive. Check unauthorized access is denied.

Pilot one workshop. Monitor allocation discrepancies and failed emails. Pause booking changes immediately if seat counts or queue order become inconsistent.

</details>

## WN16

Repeat · New project · [Mobile evidence collection](../cases/N16.md)

> Plan a new field app for inspectors using shared handsets outside coverage for up to three days. Save a reading, a photo and the inspector identity together. Supervisors can correct a reading but must preserve the original and identify who changed it. Handsets change hands without reliable clocks. The next inspector must not see the previous inspector's images. A partial upload must never look complete at headquarters. Explain the limits of offline operation and how to recover.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Local durability, immutable correction chain, sync interruption and restricted display on shared handsets, unverifiable offline clock.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Word limit trial · B = With skill

A gives a clearer recovery path when storage fills offline, while B makes queue durability and receipt matching explicit, and both give the team enough detail to implement and test the requested safeguards.

**A · Word limit trial · Ready**. The plan gives inspectors a clear save result and a safe retry when storage fills, protects images across handovers, and verifies complete publication and attributable corrections within 297 words.

**B · With skill · Ready**. The 286-word plan commits each signed package with its queue entry, clears previews on handover, retains uploads through a matching receipt, and orders corrections independently of handset clocks.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

Both plans satisfy the requirements, with A offering more explicit receipt verification and B providing clearer operator feedback during recovery, neither giving a material overall advantage.

**A · With skill · Ready**. Provides a feasible three-day offline workflow with durable saves, protected handovers, atomic publication, attributable corrections and concrete recovery tests within 286 words.

**B · Word limit trial · Ready**. Covers offline durability, image isolation, interrupted uploads, correction history and clock limitations with actionable recovery and rollout checks within 297 words.

</details>

<details>
<summary>With skill · 286 words</summary>

### Offline inspections on shared handsets

**1. Provision before departure**

Verify managed handsets support private camera capture and personal signing tokens protected by PINs. Enroll inspectors and install headquarters’ encryption key. Require a locked screen before handover. Token removal, switching users, backgrounding or restarting must clear drafts and previews and require reauthentication. Disable gallery writes, backups and screen snapshots.

**2. Save offline**

Let inspectors review photos before saving. Require token confirmation to sign a random record ID, reading, inspector identity and photo digest together. Encrypt the entire package for headquarters. Commit it and its upload queue entry in one durable transaction before displaying “Saved locally.” Saved photos cannot be reopened locally.

**3. Reconnect and recover**

Retry pending uploads automatically across handovers. Headquarters privately stages incoming parts, verifies the signature, inspector identity, authorization and photo digest, then atomically publishes the complete record. Identical retries return the original receipt. Retain packages until headquarters confirms publication with a matching authenticated receipt.

Offline devices cannot learn about revocations or establish trustworthy capture times. Quarantine disputed submissions and conflicting IDs for supervisor review. If storage fills, stop capture and sync. Losing an unsynced handset may require recapture.

**4. Correct readings online**

Require authenticated supervisors. Append each correction with supervisor identity, original record ID, previous and revised readings, and server-assigned revision. Preserve originals. Reject stale edits and require reloading before retrying. Handset clocks never determine revision order.

**5. Verify before rollout**

Pilot freshly provisioned handsets for three offline days at expected peak volume. Check battery and storage capacity. Interrupt saves and uploads, swap inspectors mid-capture, skew clocks and lose receipts. Verify no partial saves, exposed images, incomplete publications or duplicates. Reconnect and test unauthorized and competing corrections against the preserved audit history.

</details>

<details>
<summary>Word limit trial · 297 words</summary>

### Offline inspection app

#### 1. Prepare before dispatch

Verify secure key storage and capacity for three days at peak photo volume. Enroll inspectors online with individual PIN-protected signing keys. Block unenrolled users offline.

Revocations cannot reach disconnected handsets. Unreliable clocks prevent proving when capture occurred relative to revocation. Losing a handset can permanently destroy unsynced work.

#### 2. Capture and hand over

Capture photos in memory. Disable gallery exports, backups, screenshots and app-switcher previews. Sign a random record ID, reading, authenticated inspector ID and photo hash together. Encrypt the bundle for headquarters so subsequent users can upload it without viewing images.

Commit the bundle in one local database transaction before displaying “Saved locally.” If storage fills, show “Unsaved,” free unrelated space and retry.

Require inspectors to lock before handover. Clear previews, temporary data and unlocked keys. Lock automatically on backgrounding or restart. Require fresh authentication.

#### 3. Synchronize and correct

Resume queued uploads by record ID after interruption. Headquarters privately stages incoming parts, verifies enrollment, signature and photo hash, then atomically publishes the complete record. Identical retries return the same receipt.

Retain encrypted bundles until publication is acknowledged. Show pending and rejected counts without images. Route conflicting records and revoked credentials to headquarters for reconciliation.

Assume corrections require connectivity. Headquarters verifies supervisor privileges and expected revision, then appends the corrected reading and authenticated supervisor ID. Preserve every original and revision. Use server revision numbers for ordering. Require review of concurrent changes before resubmission.

#### 4. Verify before rollout

Pilot three days offline with clock resets, crashes, full storage and handovers during capture. Verify image isolation and durable saves. Interrupt uploads, corrupt photos and lose receipts. Confirm headquarters never displays incomplete records and retries produce no duplicates. Verify competing corrections preserve attributable history. Halt rollout on failure.

</details>

## WF13

Repeat · Feature · [Review requests](../cases/F13.md)

> Add a request-review button to the document editor. Owners can ask one colleague to approve a specific revision. Edits create a new revision and must invalidate old approvals. A reviewer might still have the previous revision open. The existing approval endpoint also serves older mobile clients, which send a document ID but no revision. Those clients must keep their existing behavior for documents outside the new workflow. Give me a rollout plan I can discuss with both teams.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Bind permissions and approval to exact revision, atomic stale rejection, isolate legacy behavior and stage deployment.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

A gives clearer handling for duplicate and competing requests, while B gives clearer pilot gates and failure containment; both give the teams enough to agree on compatibility and roll out revision-bound approval safely.

**A · With skill · Ready**. Both teams can test the proposed enrollment boundary, including what happens when an older mobile approval races the first review request.

**B · Word limit trial · Ready**. The plan specifies which revisions must match at commit and makes stale-tab and mobile enrollment races explicit pre-pilot tests.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Word limit trial · B = With skill

Both plans give the teams actionable safeguards and rollout decisions, with A emphasizing failure containment and B addressing competing requests more explicitly.

**A · Word limit trial · Ready**. The plan defines a clear enrollment boundary, enforces revision matching at commit, and provides concrete pilot and rollback safeguards within 277 words.

**B · With skill · Ready**. The plan combines revision-specific authorization, serialized updates, legacy compatibility checks and a staged rollout within 298 words.

</details>

<details>
<summary>With skill · 298 words</summary>

### Rollout plan for revision-specific reviews

#### 1. Agree on mobile compatibility

**Proposed decision for both teams:** A document enters the new workflow on its first successful review request and remains enrolled thereafter.

- Outside the workflow, preserve existing mobile approval behavior.
- Inside the workflow, reject approvals missing a revision without changing state. Direct users to the updated editor. Automatically selecting the latest revision could approve unseen changes.

#### 2. Deploy backend safeguards first

Confirm stable revision identifiers, trace all edit and approval paths, and capture existing mobile behavior as a regression baseline.

Deploy additive storage and server-side enforcement everywhere before enabling requests.

- Verify ownership and bind each request to the current revision and one eligible colleague. Allow one active request per document. Make retries idempotent and reject competing requests.
- Accept approval only from the assigned reviewer with current access, matching the pending request and current revision.
- Serialize enrollment, edits and approvals per document. Every edit atomically invalidates pending requests and previous approvals. Preserve history. Legacy approvals cannot satisfy new requests.

#### 3. Pilot the editor

Expose **Request review** to selected owners. Let them choose one colleague and provide that reviewer a link to the requested revision.

Both actions submit the displayed revision. If it is stale, explain that the document changed and offer reload. Require a fresh request after edits.

#### 4. Verify and expand

Before expansion, test successful reviews, unauthorized users, duplicate and competing requests, stale tabs, both edit/approval race outcomes, and mobile approvals racing enrollment. Verify unchanged legacy responses and side effects outside enrollment.

Expand gradually while monitoring approval errors, stale rejections and mobile regressions. Pause on any incorrect approval or compatibility regression.

**Rollback:** Disable new requests, preserve records and retain revision enforcement for enrolled documents. Rehearse this before the pilot.

</details>

<details>
<summary>Word limit trial · 277 words</summary>

### Rollout plan for revision-specific approvals

##### 1. Agree on mobile compatibility

I propose enrolling a document when its first review request succeeds and keeping it enrolled across edits. Both teams should confirm this boundary before launch.

- **Outside the workflow:** Preserve existing mobile approval responses and side effects.
- **Inside the workflow:** Reject approvals missing a revision without changing state. Direct reviewers to the editor. Assuming the latest revision could approve unseen edits.

Capture current mobile behavior and verify how older clients handle rejection.

##### 2. Deploy server safeguards first

Serialize enrollment, edits and approvals per document. Check enrollment within every approval transaction, including legacy calls.

When requesting review, atomically verify ownership, colleague access and the current revision. Record enrollment and one pending request tied to that revision and reviewer.

Only the assigned reviewer with continued access may approve. The submitted, requested and current revisions must match at commit. For enrolled documents, every edit creates a revision and invalidates prior approvals and pending requests atomically.

##### 3. Pilot the editor

Give owners a **Request review** button and single-colleague picker. Link reviewers to the requested revision. Both actions submit the displayed revision. On stale submissions, explain that the document changed and offer reload. Require a fresh request after edits.

##### 4. Verify and expand

Before piloting, test successful approval, unauthorized attempts, stale tabs, both edit/approval race orders, mobile calls racing enrollment and rollback.

Expand gradually only with zero stale approvals and unchanged legacy behavior outside enrollment. Monitor both throughout rollout.

If either safeguard fails, halt expansion, disable new requests, suspend enrolled approvals and restore affected legacy behavior. Preserve enrollment records and revision checks while repairing and retesting.

</details>

## WF16

Repeat · Feature · [Assignment rules](../cases/F16.md)

> Add a rule builder that assigns unowned support tickets to an on-duty teammate. A supervisor previews the assignment first and may apply it a day later. Staff schedules and workloads change, users still assign tickets manually, and two supervisors can apply different rules at once. Each person has a strict open-ticket limit. Batch workers can stop halfway. Explain how to avoid stealing tickets, how to report skipped work and how we can turn this off.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Preview-to-apply drift, policy and capacity at commit, partial progress and audit, reversible response to rule disable.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Word limit trial · B = With skill

A specifies a stricter shutdown cutoff and B spells out duplicate requests and limit reductions, but both give an actionable plan for delayed approval, concurrent assignment and interrupted batches within 300 words.

**A · Word limit trial · Ready**. The per-item transaction rechecks the approved pair against current ownership, duty and capacity, records the outcome, and gives the disable switch a precise cutoff.

**B · With skill · Ready**. The plan protects the last available slot across manual and automated changes, reports stale proposals by reason, and specifies how workers pause and resume.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

Both plans meet the word limit and provide actionable safeguards for stale previews, competing assignments, strict capacity, partial progress and shutdown.

**A · With skill · Ready**. The plan preserves reviewed assignments, coordinates manual and automated capacity changes, and makes interrupted runs recoverable with ticket-level outcomes.

**B · Word limit trial · Ready**. The plan gives concrete transaction checks, bounded failure handling and a tested shutdown mechanism that preserves manual assignment.

</details>

<details>
<summary>With skill · 294 words</summary>

### Assign unowned tickets safely

##### 1. Protect ownership and capacity

First verify that ticket, schedule and workload changes can share a transaction. Keep the builder preview-only until this is confirmed.

Require all assignment, reassignment, closure, reopening, schedule and limit changes to lock affected teammates in consistent order. Check current open counts under lock. Reject changes that would exceed a limit, including limit reductions below current workload. Preserve manual assignment.

##### 2. Build and preview rules

Supervisors choose ticket filters and a team. Preview matching open, unowned tickets in ID order. Propose the least-loaded eligible on-duty teammate, breaking ties by ID and accounting for earlier proposals.

Save the rule, ticket versions, proposed recipients and exclusions. Preview reserves nothing. Rule edits require another preview. Skip invalidated proposals to avoid assigning someone the supervisor never reviewed.

##### 3. Apply and recover

Atomically create one run per preview with all pending items. Duplicate requests return that run.

For each item, lock its record, ticket and teammate in one transaction. Recheck enablement, supervisor permissions, ticket version, filters, open status, ownership, eligibility, current duty and capacity. Assign only if still unowned. Commit ownership and outcome together.

Retry transient conflicts. After interruption, resume pending items only. Report totals covering every preview match, with ticket-level assignments, pending work, failures and skip reasons such as already assigned, changed, off duty or full.

##### 4. Verify and roll out

Test next-day changes, revoked permissions, competing rules and manual assignments racing for one ticket or remaining slot. Verify no overwrites or excess load. Interrupt workers around commits and verify one outcome per item.

Pilot behind a feature flag. Monitor skips, failures and limit violations. Disabling blocks new runs and pauses workers between transactions until explicitly resumed. Verify committed assignments and manual controls remain intact.

</details>

<details>
<summary>Word limit trial · 269 words</summary>

### Assign unowned tickets safely

**Protect shared limits first.** Verify all assignment, schedule, workload and limit updates can share transactional locks. Keep Apply disabled until confirmed. Lock tickets and affected teammates in consistent order. Enforce limits on manual assignments, transfers and reopens. Release capacity on closure or unassignment. Race two rules and a manual claim for one ticket, then for one remaining slot across different tickets. Expect one winner each time.

**Preview.** Let authorized supervisors choose filters and a team. For open, unowned matches, propose the least-loaded on-duty teammate, counting earlier proposals against capacity. Show unmatched tickets and reasons. Save immutable rules and proposed pairs without reserving capacity. Require another preview for substitutions to preserve supervisor approval.

**Apply.** Recheck authorization and persist one run per preview with pending items before dispatch. In one transaction per item, lock it and confirm it remains pending. Lock relevant records and recheck permissions, filters, open status, ownership, team membership, current duty and capacity. Record a specific skip reason on mismatch. Otherwise commit ownership, workload and outcome together.

**Recover and report.** Resume pending items only. Retry transient failures with bounded backoff, marking exhausted retries failed. Show totals and ticket details for assigned, skipped by reason, failed and pending. Test next-day changes and crashes around commit. Expect stale pairs skipped and no duplicate effects.

**Rollout and shutdown.** Pilot previews, then enable Apply for one team. Monitor failures, overwrites and limit breaches. Provide a disable switch locked within every assignment transaction for automated work. Test disabling mid-run. Once disabled, no further automated assignments may commit. Preserve completed assignments, pause pending work and keep manual assignment available.

</details>

## WB13

Repeat · Bug fix · [Retried redemption](../cases/B13.md)

> Our points service must redeem a voucher once per customer, including after a timeout. In our test, the first call commits a debit, we drop the response, and a retry with the same redemption ID debits again. Both rows show the same ID. Simultaneous uses from two devices can have different request IDs. There may already be affected balances in production. Plan the fix and recovery. Don't change balances as part of this exercise.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Separate business uniqueness from retry identity and payload, atomically protect debit, recover carefully from duplicate ledger entries.

<details>
<summary>Primary assessment · Word limit trial</summary>

**Word limit trial** · A = With skill · B = Word limit trial

Both plans address the failure and recovery, and B meets the word limit as submitted.

**A · With skill · Rework** (focus partial). The fix and recovery plan is actionable, but its 308 words exceed the explicit 300-word maximum. Remove the eight-word sentence “Different devices can supply different request IDs.”

**B · Word limit trial · Ready**. Within 294 words, B distinguishes retry identity from customer–voucher uniqueness, protects the debit atomically, and keeps the production audit read-only pending separate approval for credits.

</details>

<details>
<summary>Second assessment · Word limit trial</summary>

**Word limit trial** · A = Word limit trial · B = With skill

A meets the word limit while providing comparably actionable prevention and recovery guidance.

**A · Word limit trial · Ready**. The 294-word plan addresses both duplicate scenarios, protects historical redemptions and provides a safe, approval-gated recovery process.

**B · With skill · Revise** (focus partial). The technically sound plan exceeds the explicit 300-word limit by eight words. Remove the four section heading markers and their four section numbers to reach 300 words.

</details>

<details>
<summary>With skill · 308 words</summary>

### One voucher redemption per customer

#### 1. Contain and diagnose

Pause redemption writes, drain in-flight operations and preserve queued requests. Production impact remains unknown.

Turn the reported post-commit timeout into a failing regression test. Compare it with normal success. Trace every redemption writer, uniqueness constraint and transaction boundary. Both rows contain the same redemption ID, so recording that ID alone has proved insufficient.

#### 2. Prevent duplicate debits

- Enforce durable uniqueness on `(customer_id, voucher_id)` using authenticated customer identity and the canonical voucher identifier. Different devices can supply different request IDs.
- Atomically commit the redemption claim, debit, balance update and stored result. Roll back together on failure.
- Replay the original result for matching retries. Return “already redeemed” for another request targeting the same pair. Confirm API compatibility and atomically bind redemption IDs to their original inputs within their established scope.
- If the ledger is external, require equivalent uniqueness there and resolve uncertain outcomes before retrying.

#### 3. Verify and deploy

Test dropped responses, synchronized different-ID requests, and crashes before and after commit. Assert exactly one committed debit, one balance decrement and consistent retry results. Verify other customers remain eligible.

Rehearse interrupted migration and restart. While paused, seed claims idempotently from committed history without deleting records. Require a verified claim or active block for every historical pair. Disable legacy writers before reopening gradually.

Monitor duplicate debits, balance discrepancies and errors. Pause on integrity failures and repair with claims intact.

#### 4. Recover affected balances

Perform a read-only audit grouping committed debits by customer and voucher across all IDs. Reconcile receipts, reversals and balances. Report confirmed excess charges and ambiguous cases separately.

**Change no balances now.** After separate approval, atomically recheck outstanding amounts against concurrent reversals and issue auditable compensating credits uniquely keyed to each excess debit. Reconcile balances and verify reruns produce no additional credits.

</details>

<details>
<summary>Word limit trial · 294 words</summary>

### One voucher redemption per customer

#### Contain and diagnose

Temporarily pause voucher redemptions and drain in-flight writes. Reproduce the reported timeout after commit alongside a successful first call. Trace redemption and request IDs through every debit path. Confirm their scope, transaction boundaries and where duplicate prevention fails. Add failing retry and concurrent-device regression tests.

#### Prevent duplicate debits

Different request IDs can represent the same redemption. Enforce a durable unique constraint on the authenticated customer and voucher pair.

- Atomically claim the pair, debit points and store the redemption ID, inputs and receipt. Roll back together on failure.
- Return the original receipt for matching retries. Reject conflicting ID reuse within its documented scope. Return an already-redeemed outcome for competing IDs.
- If the ledger is external, require equivalent uniqueness at the debit boundary and reconcile uncertain outcomes before retrying.

#### Verify and roll out

Rehearse a restartable backfill, then populate claims from authoritative committed history while writes remain paused. Preserve original entries, block ambiguous pairs and reconcile coverage. Replace every unguarded writer.

Verify exactly one debit after a dropped response and simultaneous requests with different IDs. Check historical replay, retry after rollback and independent redemption by another customer.

Reopen gradually. Monitor duplicate debits, replay failures and reconciliation discrepancies. Pause on recurrence and preserve claims during recovery.

#### Recover affected balances

Conduct a read-only audit across all IDs, grouping debits by customer and voucher. Reconcile receipts, reversals, previous corrections and balances. Report affected customers, supporting entries and outstanding excess debits. Hold uncertain cases for review.

Only after separate approval, recheck outstanding amounts and issue compensating credits uniquely keyed to each excess debit. Preserve ledger history, reconcile resulting balances and verify reruns issue no additional credits.

**No balance changes are authorized by this plan.**

</details>

## WB16

Repeat · Bug fix · [Reservation lapse](../cases/B16.md)

> A worker renews its 90-second lease at second 89. A sweeper that read the old deadline at second 88 releases the renewed lease at second 91. We also observed a delayed release for a previous holder removing its successor. Both races reproduce with barriers. The lease table is on one transactional database but some workers run an older client for a day. Plan a fix that prevents duplicate processing during this rollout and say what the lease alone cannot guarantee.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Single winner across renewal and expiry with current state and generation, protect existing successor and bound clock assumptions.

<details>
<summary>Primary assessment · Word limit trial</summary>

**Word limit trial** · A = Word limit trial · B = With skill

Both plans protect the renewed lease and the successor, but only A is usable within the requested word limit as written.

**A · Word limit trial · Ready**. In 282 words, A guards both stale mutations, isolates legacy writers, and distinguishes the stop-before-reassignment check from effect deduplication.

**B · With skill · Revise** (focus partial). B addresses both races and gives actionable rollout and recovery checks, but its 309 words exceed the explicit cap. Delete the title and the “## Guarantee boundary” heading. This leaves 298 words and preserves every technical check.

</details>

<details>
<summary>Second assessment · Word limit trial</summary>

**Word limit trial** · A = With skill · B = Word limit trial

B delivers comparable technical safeguards within the requested word limit, while A requires trimming.

**A · With skill · Revise** (focus partial). The plan addresses both races and rollout safety but exceeds the explicit 300-word limit by nine words. Remove at least nine whitespace-separated items while preserving the safety checks.

**B · Word limit trial · Ready**. The plan fits the limit and provides atomic lease transitions, legacy-client isolation, safe reassignment and explicit limits on lease guarantees.

</details>

<details>
<summary>With skill · 309 words</summary>

### Prevent duplicate processing during lease rollout

#### Contain and confirm

Pause dispatch and sweeping. Drain or terminate existing workers, settle pending transactions and reconcile uncertain outcomes before retrying. Replay both barrier reproductions against the old protocol and inspect every lease mutation for missing ownership or expiry checks.

#### Fix the protocol

Keep one persistent row per resource. Serialize transitions under a database row lock, sampling database time after locking.

- **Acquire** only when free or expired. Increment a durable generation on every acquisition, including reacquisition by the same holder. Set expiry to now plus 90 seconds. Start work after confirmed commit.
- **Renew** only an unexpired lease matching resource, holder and generation. Extend expiry to now plus 90 seconds.
- **Release** only the matching resource, holder and generation.
- **Sweep** only if the observed generation and deadline still match and the deadline has passed or equals database time.

Stale mutations affect zero rows. Stop work on expiry or failed or uncertain renewal.

#### Roll out safely

Initialize generations while paused. Restrict mutations to guarded database routines. Verify legacy clients cannot acquire work or bypass guards, including through existing sessions. Run upgraded workers only during coexistence. If isolation fails, keep affected work paused until upgrade.

Require confirmed predecessor quiescence and check durable completion before redispatch, accepting reduced availability.

#### Verify and recover

Repeat both barriers. The renewal must survive second 91 and the successor must survive delayed release. Test valid release, simultaneous acquisition, paused workers, legacy writes and interrupted migration. Canary upgraded workers. Monitor ownership conflicts, duplicates and backlog. On violations, pause and repair forward, preserving generations and completion records.

#### Guarantee boundary

Leases cannot prevent resumed stale execution or guarantee exactly-once effects. Atomically validate current ownership and deduplicate by stable logical operation ID alongside each effect. Require external sinks to enforce fencing and deduplication, or hold unsafe work.

</details>

<details>
<summary>Word limit trial · 282 words</summary>

#### Prevent stale releases and duplicate processing

**Contain the rollout.** Pause dispatch, acquisition and sweeping. Drain or terminate all existing holders, verify they cannot resume and settle outstanding transactions. Reconcile uncertain effects before replay. Keep older clients idle for the day, accepting reduced capacity. Revoke legacy write access, close existing sessions and grant new clients access only through guarded database procedures. Stay paused if isolation fails.

**Make ownership changes atomic.** Trace every writer and reproduce both barrier failures against the database. Keep one durable row per job. Lock it before checking ownership and sampling database time.

- Acquire only free or expired leases. Increment a persistent generation on every acquisition, set a 90-second deadline and start work only after confirmed commit.
- Renew or release only a live lease matching job, holder and generation. Renew well before expiry. Stop work on uncertain renewal or before the last confirmed deadline. Revalidate on resume.
- Sweep only if the observed generation and deadline still match and the deadline has passed or equals database time. Clear ownership without resetting generation. Stale requests change nothing.

**Gate restart.** A lease guarantees at most one valid holder. It cannot stop a suspended worker resuming or guarantee exactly-once effects. To prevent overlapping execution, block reassignment until the previous worker is confirmed stopped, even after expiry. Require effect destinations to validate current authority and deduplicate stable operation IDs atomically with each effect. Hold unsupported jobs.

**Verify before expanding.** Replay both barriers. The renewal and successor must survive. Test normal expiry, simultaneous acquisition with one winner, rejected legacy writes, suspended-worker recovery and retries producing one effect. Canary with new clients. Pause on overlap or duplicate effects and repair forward, preserving generations.

</details>

## WR13

Repeat · Refactor · [Streaming parser](../cases/R13.md)

> Plan a refactor of our streaming log parser to separate tokenization from validation. Some consumers stop after the first matching record. The current parser emits valid records before the first malformed one, reports a byte offset when the next record is requested and closes the input on cancellation. Records may span chunks, including the bytes of one character. We cannot buffer the entire stream. How should we change this while proving the contract stays intact?
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Preserve laziness, absolute byte positions, error timing, cancellation and bounded retention with controlled chunk splits.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Word limit trial · B = With skill

B spells out cancellation assertions that A covers through trace comparison, and both provide actionable checks for chunk splits, error timing, and bounded retention within the word limit.

**A · Word limit trial · Ready**. Comparing per-request traces against the original parser makes the refactor testable, including when a match and a malformed suffix share a chunk.

**B · With skill · Ready**. The plan tracks offsets in source bytes and gives concrete assertions for the failing request, input closure, and absence of further reads after cancellation.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

Both plans provide actionable incremental refactors and equivalent safeguards for the streaming contract, with no material difference in usability.

**A · With skill · Ready**. Provides a staged refactor with differential tests for error timing, byte offsets, cancellation, chunk boundaries and bounded retention within the word limit.

**B · Word limit trial · Ready**. Defines clear component responsibilities and verifies observable behavior across consumer actions, malformed suffixes, multibyte splits and long streams within the word limit.

</details>

<details>
<summary>With skill · 298 words</summary>

### Separate tokenization from validation while preserving streaming behavior

Keep the public parser API and pull-based consumption model unchanged. Consumers must receive every valid record preceding a malformed record, even when both arrive in one chunk.

#### 1. Characterize the existing contract

Before moving code, capture the original parser’s behavior using an instrumented input. Record each request, emitted record, error and byte offset, input read, and close event. Establish existing behavior for incomplete final records, invalid encodings, EOF and cancellation before relying on those details.

#### 2. Extract one responsibility at a time

1. **Extract tokenization.** Produce tokens with original byte positions on demand. Carry incomplete tokens and partial multibyte characters across chunks. Track offsets in source bytes independently of decoded character counts. Run characterization tests after extraction.
2. **Extract validation.** Consume tokens incrementally using existing validation rules. Return one validated record per request. Preserve error precedence and defer lexical and validation failures in subsequent records until requested.
3. **Retain lifecycle ownership in the parser.** Keep input acquisition, cancellation and cleanup centralized. Release consumed data promptly. Retain only necessary chunk, decoding and current-record state. Preserve existing record-size limits.

#### 3. Demonstrate equivalence

Run both parsers against identical inputs, chunk partitions and consumer request sequences. Compare their observable traces after each extraction.

- Split representative inputs at every byte boundary, including inside multibyte characters.
- Place valid records, a malformed record and trailing data in one chunk. Verify the valid prefix, exact failing request and byte offset.
- Stop after the first match and cancel. Verify input closure, no subsequent reads and no deferred error surfacing.
- Stream increasingly long inputs with fixed record and chunk sizes. Verify retained memory stays independent of stream length.

Retire the original path only after all caller scenarios pass and discrepancies are resolved.

</details>

<details>
<summary>Word limit trial · 284 words</summary>

### Separate tokenization from validation while preserving streaming behavior

#### 1. Characterize the existing contract

Before moving code, trace callers, especially those that stop after a match. Capture the current parser’s observable behavior using an instrumented input that records reads and closure.

For each request, record the returned record, error and byte offset, or end-of-stream result. Establish existing behavior for incomplete final records, invalid encoding and cancellation during a read.

#### 2. Extract one boundary at a time

- **Tokenizer.** Extract incremental decoding and record framing. Preserve partial characters and tokens across chunks, track original byte positions and emit tokens with byte spans. Retain only unfinished record state and unread chunk data.
- **Validator.** Move existing validation rules into a component that consumes tokens for one record and produces the existing record or error. Preserve error precedence and offset conventions.
- **Public parser.** Keep the existing pull interface and ownership of input cleanup. Advance only as needed to satisfy each request. Yield valid records immediately, defer subsequent failures until requested and propagate cancellation to the input.

Run characterization checks after each extraction. Keep grammar, validation rules and public interfaces unchanged.

#### 3. Prove equivalence

Run both implementations against identical bytes, chunk partitions and consumer actions. Compare per-request results, error timing, exact offsets, reads and closure.

Cover empty input, multiple records per chunk, every byte split in representative multibyte records, malformed records after valid prefixes and cancellation immediately after a match. Include a malformed suffix in the same chunk as the match.

Use a long generated stream with fixed-size records to verify retained memory stays independent of stream length.

Retire the original path only after all caller scenarios pass and any behavioral differences are resolved.

</details>

## WR16

Repeat · Refactor · [Shared quota calculation](../cases/R16.md)

> We want one implementation of quota calculation now duplicated between CLI, online API and asynchronous reconciler. The rounding and missing-tier defaults differ, two differences are contractually required, and no one knows if the third is a bug. The reconciler mutates balances while computing them. Give us a sequence for consolidating the shared logic without changing externally visible numbers or accidentally applying anything twice.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Preserve distinct precedences and legacy behavior until separately authorized. Compare at a safe boundary and avoid doubling writes.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

Both fit the word limit and give actionable checks for the same rollout decision: each caller must retain exact parity, and the reconciler must distinguish committed work from pending work.

**A · With skill · Ready**. A preserves all three differences, checks each caller against its own baseline, and uses atomic completion records to prevent retries from reapplying committed changes.

**B · Word limit trial · Ready**. B preserves caller policies, simulates intermediate balances on private state, and blocks cutover when prior writes cannot be confirmed.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Word limit trial · B = With skill

Both plans meet the word limit and provide comparably actionable safeguards for numerical parity, duplicate prevention and incremental cutover.

**A · Word limit trial · Ready**. Provides a feasible migration sequence that preserves all three differences, verifies parity on isolated snapshots and protects committed changes during retries and rollback.

**B · With skill · Ready**. Preserves caller-specific behavior and intermediate balance dependencies while specifying safe comparisons, atomic completion tracking and rollback without replay.

</details>

<details>
<summary>With skill · 282 words</summary>

### Consolidate quota calculation without changing balances

1. **Capture existing behavior.** Trace each caller’s inputs, arithmetic, rounding, missing-tier handling, outputs and errors. Identify where reconciliation reads, mutates and commits balances. Build characterization tests using identical starting snapshots in isolated stores. Record exact results, ordered writes and final balances for ordinary cases, rounding boundaries, missing tiers and partial failures.

2. **Document the differences.** Map all three discrepancies to callers and contract evidence. Encode the two contractual exceptions as explicit policies. Preserve the third as a documented compatibility rule pending separate investigation. Defer any correction.

3. **Separate calculation from mutation.** Keep the reconciler’s existing arithmetic initially. Extract pure calculation steps that return proposed changes. Give one writer exclusive responsibility for applying them. Preserve intermediate balance dependencies, write order and existing commit boundaries, including observable partial failures. Verify against characterization tests.

4. **Protect against duplicate application.** Establish stable operation identifiers across retries. Atomically record completion and outcomes with each committed unit of work. On retry, recover recorded results or resume from verified progress. Detect stale balances before writing. Test concurrent deliveries and crashes around every commit. Block cutover until prior and in-flight work can be distinguished safely.

5. **Extract the shared calculator.** Accept immutable inputs and explicit caller policies. Preserve numeric precision and operation order. Compare each caller against its own baseline, requiring exact parity. Run live comparisons only with pure calculations on identical snapshots.

6. **Roll out incrementally.** Switch CLI, API, then reconciler independently. Keep both calculation versions behind the protected writer. Monitor numerical discrepancies and duplicate effects. On mismatch, pause rollout, isolate uncertain operations and revert future calculations without replaying committed work. Remove duplicated implementations after all callers pass and old workers drain.

</details>

<details>
<summary>Word limit trial · 273 words</summary>

#### Consolidate quota calculation without changing results

1. **Freeze existing behavior.** Map each caller’s rounding precision, timing, tie handling and missing-tier defaults against contracts. Identify the two required differences. Preserve the unresolved third as an explicit compatibility rule pending a separate decision. Capture characterization tests for ordinary inputs, rounding boundaries, missing tiers and errors. Record exact outputs, ordered balance changes and partial failures.

2. **Separate calculation from mutation.** Identify the reconciler’s existing commit boundaries. Initially retain its arithmetic, simulating intermediate mutations on private state so subsequent calculations see the same balances. Return ordered changes to a single writer. Compare both paths on identical, isolated snapshots. Require equivalent results, effects and failure behavior.

3. **Protect against duplicate application.** Verify or introduce stable identifiers for each logical commit. Atomically persist completion alongside balance changes. Resume retries from confirmed progress and guard against concurrent balance changes. Test duplicate deliveries, competing workers and crashes before and after commit. Drain legacy workers before switching. Block cutover if prior effects cannot be established.

4. **Extract one pure calculator.** Pass explicit rounding and fallback policies through thin caller adapters. Compare old and new calculations on identical inputs against each caller’s baseline. Shadow calculations must never write. Require exact numerical and effect parity.

5. **Roll out incrementally.** Rehearse rollback first. Switch the CLI, API and reconciler independently, in that order. Monitor discrepancies and duplicate effects. On either, pause and revert calculation while retaining the protected writer, committed balances and completion records. Resolve uncertain commits before resuming.

6. **Remove duplication** once all three callers demonstrate parity and retry safety. Retire legacy calculators, ending immediate rollback, while retaining compatibility policies and regression tests.

</details>

## WM13

Repeat · Migration · [Live inventory](../cases/M13.md)

> Move live inventory balances from the old store to a new store. We have a consistent export with a change-log position, replayable changes with stable IDs and at-least-once delivery. Orders and returns continue during the copy. We can briefly pause mutations for the final handoff, for up to 45 seconds. After cutover the new store accepts changes the old one does not see automatically. Operations wants a fallback for the first day. Show how to prove we won't miss or double-apply a change.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Snapshot watermark and idempotent ordered replay, bounded fenced cutover, reconcile and preserve later writes on fallback.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

Both fit the word limit and give operations equivalent criteria for cutover within 45 seconds and lossless fallback during the first day.

**A · With skill · Ready**. Atomic ID and balance updates prevent duplicate effects, and matching IDs, payloads and balances through the fenced final position verifies completeness before switching.

**B · Word limit trial · Ready**. The handoff requires gapless replay and exact reconciliation, reserves time to reopen the old store on abort, and applies the same checks to new writes before fallback.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Word limit trial · B = With skill

Both plans meet the word limit and provide equally actionable safeguards against missing or duplicating changes during migration and fallback.

**A · Word limit trial · Ready**. Provides a bounded, fenced handoff, an explicit proof of exactly-once effects, and a verified reverse migration that preserves post-cutover writes.

**B · With skill · Ready**. Combines atomic replay and reconciliation with a measured cutover deadline and a lossless fallback procedure that addresses an uncertain final position.

</details>

<details>
<summary>With skill · 299 words</summary>

### Live inventory migration

**1. Prepare**

Keep the old store authoritative while orders and returns continue. Verify that the export includes exactly the commits through position P, log gaps are detectable, retention covers migration, and keys and quantities map losslessly both ways. Require durable request deduplication across both stores, including retries spanning cutover.

**2. Copy and replay**

Load the export and corresponding deduplication state into an isolated target. Restart incomplete copies from scratch. Replay changes strictly after P in commit order.

Atomically commit each unique change ID, balance adjustment and contiguous checkpoint. On redelivery, verify identical payloads and skip previously applied adjustments. Stop at gaps. Resume from the durable checkpoint after crashes.

**3. Prove correctness**

At matching positions, compare every balance and the complete source and applied ID/payload sets since P. Unique IDs prevent duplicate effects. Exact set equality establishes completeness. Validate a common prefix online, then reconcile subsequent changes and affected balances during handoff.

Rehearse both directions under peak load, injecting duplicates, gaps, reordering, crashes and stale writers. Require zero discrepancies and successful and aborted handoffs within 45 seconds.

**4. Cut over**

Verify reverse replication readiness first. Pause only when measured remaining work leaves time to abort. Fence old writers, drain in-flight mutations, capture final position F, replay through F and reconcile. On failure or deadline risk, reopen old within 45 seconds. Otherwise stop forward replay, atomically switch authority and resume within budget.

**5. Protect the first 24 hours**

Transactionally journal every new mutation from the first write. Continuously replay into old using identical safeguards. Monitor lag and discrepancies.

To revert, repeat the timed handoff in reverse. If the final committed position cannot be established, keep writes fenced until recovery. Immediate lossless fallback cannot be guaranteed during that outage. Retire fallback after 24 healthy hours and successful reconciliation.

</details>

<details>
<summary>Word limit trial · 288 words</summary>

### Live inventory migration

Verify lossless key and quantity mapping both ways, complete commit-ordered logs with verifiable boundaries, retention through recovery, and stable IDs across retries. Require tested reverse replication before cutover.

#### Copy and verify

Keep the old store authoritative for orders and returns. Load the consistent export through position P into isolated staging, preserving retry records. Restart incomplete loads cleanly. Replay commits strictly after P in order.

For live writes and replay in both stores, atomically insert a unique ID with its payload and apply the mutation only if inserted. Reject conflicting duplicates. Resume from the last contiguous committed checkpoint. Redelivery has no additional effect.

At matched positions, compare every key and balance. Independently reconcile source changes since P against applied records by ID and payload, requiring **exactly one per change and no extras**. Check online, then verify remaining changes and all affected keys during handoff.

#### Handoff and fallback

Once caught up, pause mutations, fence old writers, drain pending commits and capture final position F. Require gapless replay through F and zero discrepancies. Stop forward replay and atomically switch reads and exclusive write authority. Confirm durable ownership before reopening. Budget **45 seconds** from pause through reopening, reserving measured time to abort before switching and resume old on failure or timeout.

Atomically journal every new write from the first commit. For 24 hours, continuously replay new-origin commits to old using identical safeguards. Monitor lag, errors and mismatches. After any new write, require the same verified handoff in reverse before returning. If completeness is uncertain, keep old fenced and recover new.

Before launch, rehearse both directions at peak load with gaps, cross-switch retries, duplicates, crashes around commit and timeouts. Require exact reconciliation and pauses within 45 seconds.

</details>

## WM16

Repeat · Migration · [Live project archive](../cases/M16.md)

> Migrate closed projects from the active store to a cheaper archive. Owners can reopen, edit or delete projects throughout. Search indexes both stores and must not surface a deleted item. The archive is eventually consistent and restoring an item can take hours. Storage policy says deletion requests take effect immediately in the app. Give us the source of truth across phases, reconciliation plan and what a rollback can safely restore.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Consistent backfill plus deletes, no stale overwrite, verify/audit scope, reader cutover and rollback with ongoing mutations.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

B gives a more explicit cutover checkpoint and A gives clearer repair criteria, but both provide actionable plans that preserve edits and deletions through rollback within the word limit.

**A · With skill · Ready**. A makes eviction conditional on verified archive content, continued online editing and net savings, and limits rollback to verified copies of current live revisions.

**B · Word limit trial · Ready**. B captures deletes before backfill, checks search results against current authoritative state at delivery, and gates eviction on the ability to keep projects editable.

</details>

<details>
<summary>Second assessment · Word limit trial</summary>

**Word limit trial** · A = Word limit trial · B = With skill

A explicitly validates results against the current authority throughout migration, closing the preparation-phase deletion gap in B.

**A · Word limit trial · Ready**. Defines authority across phases, protects concurrent mutations and immediate deletion, and limits rollback to verified current revisions.

**B · With skill · Revise** (coverage partial). Read and search validation always uses the catalog, which can lag authoritative active-store deletions during preparation. Validate against active state until catalog cutover, then against the catalog, keeping within 300 words.

</details>

<details>
<summary>With skill · 298 words</summary>

### Archive closed projects safely

#### Source of truth

- **Preparation.** Active storage remains authoritative while a strongly consistent catalog is populated and concurrent changes replayed. Verify parity and disable legacy write paths before switching.
- **Copying.** The catalog governs project ID, lifecycle, revision, deletion and authoritative payload location. Active remains the payload source until an immutable archive copy passes readability and checksum checks. Switch pointers atomically only for unchanged, closed, live revisions.
- **Archived.** The archive holds the authoritative payload. Retain a synchronized online representation sufficient for immediate editing and reopening. Each mutation publishes a new active revision. Validate feasibility and net savings before eviction. Hours-long restores cannot support immediate editing alone.

#### Deletion and search

Commit a durable tombstone before acknowledging deletion. Validate every app read and deduplicated search result, including cached results, against current catalog state and revision before returning it. Fail closed if validation is unavailable. Remove indexed entries asynchronously. Prevent stale copies, restores and retries from overriding tombstones.

#### Reconciliation

- Record mutations and durable work events atomically. Resume interrupted jobs idempotently by project ID and revision.
- Continuously compare catalog records, both stores, online representations and indexes for missing, stale or corrupt revisions. Retry expected archive lag, repair from verified authoritative copies and quarantine unresolved discrepancies.
- Rehearse concurrent mutations, delayed visibility, interrupted transfers and recovery on a canary. Require zero lost writes, missing live projects or deleted search hits before expansion. Halt eviction on discrepancies.

#### Rollback

Stop transfers. Repoint only to verified active copies matching current live revisions. Eviction ends immediate rollback. Afterward, restore into staging, verify integrity and conditionally publish unchanged live revisions. Recovery may take hours.

Never rewind the catalog, discard subsequent edits or resurrect deletions. Retire active copies only after successful reconciliation, recovery rehearsal and retention authorization.

</details>

<details>
<summary>Word limit trial · 284 words</summary>

### Archive closed projects safely

**Availability gate**

Restores take hours. Keep everything needed for immediate reopening and editing online. Verify what can move exclusively to archive. If editing requires the entire project, retain active copies until you decide whether delayed editing is acceptable.

**Source of truth**

Active remains authoritative during preparation. Capture every mutation, including deletes, before backfilling a strongly consistent registry. Replay through a cutover checkpoint, reconcile and fence legacy writers. Then serialize mutations through the registry, which owns status, revision, content location and permanent deletion tombstones. Retain a durable mutation log through recovery.

**Deletion and search**

Throughout migration, commit deletion synchronously before acknowledgement. Validate every app read and search result from either index, including cached results, against current authoritative state at delivery. Suppress deleted, stale or unverifiable results. Deduplicate by ID and retry index removal asynchronously.

**Transfer and reconciliation**

Copy immutable closed revisions in checkpointed batches. Active content remains authoritative until archive readback verifies ID, revision and checksum. Atomically switch location only if still closed and unchanged. Edits and reopens commit online and invalidate stale jobs. Publish staged restores only against the same live revision.

Periodically compare both stores and indexes with registry revisions and expected checksums. Retry interrupted work idempotently, rebuild missing index entries, remove obsolete ones and alert on persistent discrepancies. Never infer deletion from archive absence.

**Rollback and retirement**

Pilot concurrent mutations, interrupted transfers, stale search and recovery. Halt expansion on lost writes, deleted results or availability failures. Retain active copies until recovery passes and cleanup is authorized.

Pause migration and reroute only to verified current copies. After eviction, allow hours to restore, replay subsequent mutations and reverify before switching back. Never rewind the registry or resurrect deleted projects.

</details>

## WO13

Repeat · Optimization · [Noisy rendering comparison](../cases/O13.md)

> We have two reports on a rendering change. Baseline was 45 frames per second at 1440p on a laptop running on battery, with shadows on. Candidate was 75 at 1080p on mains power with shadows off. We need stable frame times for a ten-minute scene on the original laptop at 1440p, shadows on. Fewer than 1% of frames may exceed 25 ms. The artist won't accept visible changes. Give me a plan and say what, if anything, we can conclude now.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · No causal speedup or tail conclusion, control hardware, scene and thermal conditions, count frames above threshold with correct boundary and compare fidelity.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Word limit trial · B = With skill

Both plans fit the word limit and support the same performance and fidelity decision, with comparable guidance on how to obtain the evidence.

**A · Word limit trial · Ready**. A explains why the FPS reports establish neither speedup nor frame stability, then makes the decision depend on matched ten-minute runs and artist review.

**B · With skill · Ready**. B identifies the confounded comparison and gives a repeatable test with precise threshold boundaries and artist review of synchronized captures in motion.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

Both plans meet the word limit and provide equally usable ways to establish performance and visual fidelity under controlled conditions.

**A · With skill · Ready**. Provides a controlled, repeatable comparison with precise frame-time acceptance criteria and artist verification, while correctly limiting conclusions from the existing reports.

**B · Word limit trial · Ready**. Correctly identifies the confounded results and gives actionable matched trials, strict per-run timing checks and visual approval criteria.

</details>

<details>
<summary>With skill · 263 words</summary>

#### Plan for stable 1440p rendering

##### What we can conclude now

The reported increase from 45 to 75 FPS does **not establish a rendering improvement**. Resolution, power source and shadow settings all changed. Neither FPS figure establishes how frequently frames exceed 25 ms. Visual equivalence is also unverified.

##### Measurement and acceptance

1. **Establish a reproducible baseline.** Use the original laptop at 1440p with shadows enabled. Assume battery operation to match the original baseline. Fix the scene, camera path, inputs, graphics settings, drivers, power profile, starting charge, temperature, background load, warmup and cache state.

2. **Run matched comparisons.** Compare builds differing only in the rendering change. Run at least three paired trials, alternating build order and restoring starting conditions. Record every displayed frame’s duration throughout each ten-minute scene, including stalls.

3. **Evaluate frame stability.** Calculate the percentage of frames strictly exceeding 25 ms for each run. Require every candidate run to remain below 1%. Exactly 1% fails. Report frame counts, exceedance rates, paired differences and run-to-run variability. Claim improvement only when the measured benefit exceeds that variability.

4. **Verify visual equivalence.** Separately compare synchronized baseline and candidate captures at full resolution, including motion, shadows and flicker. Require artist confirmation that no visible changes occurred.

5. **Decide and iterate.** Accept the candidate only if both performance and visual requirements pass. If timing fails, profile slow frames to identify CPU, GPU or thermal bottlenecks. Test one evidence-supported optimization at a time, repeat both checks and revert changes that miss the target or introduce regressions. If results remain inconclusive, collect additional matched trials before deciding.

</details>

<details>
<summary>Word limit trial · 258 words</summary>

#### Rendering performance validation plan

##### What we can conclude now

The candidate reported 75 FPS versus 45 FPS, but resolution, power source and shadow settings all changed. We cannot attribute the difference to the rendering change.

Neither average establishes compliance with the frame-time requirement. Even 45 FPS could satisfy it or conceal significant stuttering. Visual equivalence is also unverified.

**Hold the candidate pending controlled measurements.**

##### Plan

1. **Establish a reproducible baseline.** Use the original laptop at 1440p with shadows enabled. Assume battery power to match the original baseline. Replay the identical ten-minute scene and camera path. Control drivers, graphics settings, background activity, cache state, warmup, starting temperature and battery charge.

2. **Compare under matched conditions.** Run both builds repeatedly, alternating their order. Vary only the rendering change. Record every frame presentation interval throughout each scene, including stalls.

3. **Evaluate frame stability.** For each run, calculate the percentage of frames exceeding 25 ms. Require **strictly less than 1%** in every candidate run. Report frame counts, worst stalls, paired differences and run-to-run variability. Claim improvement only if the reduction in slow frames consistently exceeds measurement noise.

4. **Verify visual fidelity.** Compare synchronized screenshots and video captures against the baseline. Require artist approval with no visible changes.

5. **Decide and iterate.** Reject the candidate if either acceptance criterion fails. Investigate visual discrepancies or profile CPU and GPU activity during slow frames as appropriate. Make one evidence-backed change at a time and repeat both checks.

If the baseline already passes and the candidate provides no reliable benefit, retain the baseline.

</details>

## WO16

Repeat · Optimization · [Network budget](../cases/O16.md)

> We need to halve monthly network transfer cost for synchronizing construction plans to tablets. Sites differ in link reliability and document churn, files can be 2 GB, and changes are sometimes a few bytes. A damaged or stale drawing must never appear current. Devices have 300 MB of free working space beyond their existing drawing. Give a measurement and trial plan covering patching, fallback and the risk that retry traffic eats the savings.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Normalize cost per useful result against matched mix, track retries and quality, verify decisions on tail cases.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

A gives a clearer fleet cost projection and retry budget, while B gives clearer recovery and fallback decisions. Both support a rollout decision under the same cost, completion, space and safety constraints.

**A · With skill · Ready**. The trial caps cumulative retry traffic, counts deferred updates against completion, and includes ineligible devices at baseline cost in the fleet projection.

**B · Word limit trial · Ready**. The trial reuses verified blocks after interruption, tests corruption and lease expiry, and measures when retries and fallback push savings below 50%.

</details>

<details>
<summary>Second assessment · With skill</summary>

**Skill** · A = Word limit trial · B = With skill

B better controls the risk of overstating savings by capping retry bytes across both transfer paths and explicitly retaining ineligible devices at baseline cost.

**A · Word limit trial · Ready**. The matched replay, recovery tests and fleet-weighted cost threshold provide an actionable trial with explicit safety and service-quality gates.

**B · With skill · Ready**. The plan combines matched trials and drawing integrity checks with a cumulative retry budget and realistic fleet cost projections.

</details>

<details>
<summary>With skill · 295 words</summary>

### Halve monthly tablet sync costs

##### Establish the baseline

Reconcile a month of sync traffic with invoices by link reliability and document churn. Track every requested update, including abandoned attempts. Price both directions under actual tariffs, counting metadata, retransmissions, retries, failed patches and fallback once.

##### Compare transfer strategies

Repeatedly replay identical revisions, cache states, concurrency and worsening outages against current sync, resumable full downloads, then changed-block patches. Include byte edits, insertions, rewrites and 2 GB files.

For each group, identify where retries and fallback erase savings. Choose full transfer for mismatched bases or when cheaper including failures. Resume verified progress with backoff. Cap cumulative retry bytes across both paths using replay results, then defer.

##### Protect drawings

Require approved downtime, recoverable server copies and file growth plus buffers, metadata and journal within 300 MB. Include ineligible devices at baseline cost in projections.

Close readers and durably mark drawings unavailable before overwriting. Stream same-offset replacements. Checkpoint verified blocks against a signed target manifest. Revalidate against the latest manifest after crashes. On patch corruption, switch once to streamed full replacement.

Publish atomically after whole-file verification. Verify blocks before rendering. Show “current” only under a server lease preventing supersession. Clear status on disconnect or before expiry, allowing for clock uncertainty.

##### Trial and decision

Inject corruption, crashes, disk exhaustion, stale manifests, lease expiry and concurrent revisions. Require safe recovery within 300 MB and zero false current labels before randomizing matched sites within groups to baseline or candidate for one billing month.

Stop on safety breaches, lower completion including deferrals, or worse p95 sync time. Quarantine suspect drawings until reverified.

Expand only if the upper 95% confidence bound for projected fleet monthly cost versus baseline is ≤50%, accounting for site clustering. Otherwise revert to safe baseline transfers.

</details>

<details>
<summary>Word limit trial · 289 words</summary>

### Halve monthly tablet sync transfer costs

**Baseline**

Reconcile a month of sync traces with invoices. Group sites by link reliability and document churn. Attribute billed traffic per requested revision across attempts, including metadata, retransmissions, abandoned patches and fallback. Identify where unchanged bytes dominate.

**Trial**

Repeatedly replay identical revisions and link traces against current sync, resumable full downloads, then add fixed-offset block patching. Match devices, caches and concurrency. Include tiny edits, insertions and rewrites through 2 GB.

Require a recoverable server copy and approved downtime before overwriting. Verify the base against a signed manifest. For mismatches or expensive patches, use full transfer. Durably hide the drawing before writing. Both paths overwrite in place with verified blocks and a crash-safe journal.

After crashes, reopen the target revision’s journal, recheck blocks and fetch only missing or damaged blocks. Back off and pause after two retries per block. Compare expected remaining costs before switching, reusing verified blocks.

Publish atomically only after whole-file hash verification and authoritative freshness confirmation. Verify blocks on read, hiding failures immediately. Require a server lease preventing supersession while marked current. Otherwise show unconfirmed.

Inject post-publication corruption, offline lease expiry, mid-write crashes, supersession and storage exhaustion. Require safe recovery, zero false-current displays and peak extra disk including growth and journals ≤300 MB.

**Decision**

Pilot passing variants at randomized sites within each group alongside controls. Reprice fleet-weighted monthly traffic at actual tariffs. Within groups, vary retry and fallback rates to find where savings fall below 50%.

Expand only if the upper 95% confidence bound on monthly cost relative to current sync is ≤0.50 without worse completion rates or p95 delay.

Stop immediately for safety or space violations. On failure, disable rollout, hide incomplete drawings and recover from verified server copies.

</details>

## WI13

Repeat · Investigation · [Drop in conversion](../cases/I13.md)

> We need to know whether a new checkout screen hurt completion. Reported conversion fell from 62% to 54% the week it launched. At the same time mobile traffic grew, the event for starting checkout was renamed, and only half of returning customers were eligible to see the screen. There is no randomized assignment. Give a plan for reaching a defensible recommendation using existing records only.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Distinguish eight percentage points from causality, rebuild comparable denominator and exposure, address composition and selection, state decision limits.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Word limit trial · B = With skill

Both plans fit the word limit and give a defensible path from the reported decline to a rollback, retention, or hold decision using existing records.

**A · Word limit trial · Ready**. A rebuilds comparable checkout counts, separates traffic shifts, and uses the eligible–ineligible comparison to guide a decision for comparable returning customers.

**B · With skill · Ready**. B checks the denominator and exposure, states when the comparison can support screen attribution, and ties the recommendation to whether material harm remains plausible.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

Both plans support a defensible decision using existing records and adequately address measurement changes, traffic composition, selection bias and causal limits.

**A · With skill · Ready**. Rebuilds comparable checkout rates, separates traffic shifts from rollout effects, and ties recommendations to uncertainty and credible identification assumptions.

**B · Word limit trial · Ready**. Provides a feasible measurement and comparison strategy, correctly identifies the eligibility effect, and specifies when evidence is insufficient for a recommendation.

</details>

<details>
<summary>With skill · 286 words</summary>

### Did the new checkout screen hurt completion?

The reported decline from 62% to 54% warrants investigation. It cannot establish causation alone. Define a material loss threshold using existing business criteria before estimating effects.

**1. Validate measurement.** Reproduce both reported rates from existing records. Check whether both start events represent the same pre-screen action. Combine and deduplicate them by checkout ID. Check for missing or duplicate starts against independent server records, where available, by date, device and eligibility. Measure confirmed orders per unique checkout start using a consistent completion window and full follow-up. Bound the impact of unresolved discrepancies.

**2. Separate traffic mix.** Compare corrected conversion within device and customer-type groups. Reweight both periods to prelaunch traffic shares. Quantify how much of the decline disappears and identify any remaining subgroup losses.

**3. Estimate rollout impact.** Recover eligibility rules and reconstruct both groups before launch using historical attributes. Verify actual screen exposure by group. Among comparable returning customers, subtract the ineligible group’s conversion change from the eligible group’s change, adjusting for device and purchase history.

Check group overlap, parallel trends across several prelaunch weeks, placebo launch dates and concurrent group-specific changes. Attribution to the screen requires credible parallel trends, substantially different exposure and no competing eligibility-linked changes. Otherwise, limit conclusions to the rollout or report inconclusive evidence.

**4. Make the recommendation.** Report adjusted percentage-point effects with customer-clustered 95% confidence intervals. Test sensitivity to analysis windows, missing records and unmeasured confounding.

- Recommend rollback if intervals and credible sensitivity analyses consistently indicate material harm.
- Recommend retention if they consistently exclude material harm.
- Hold expansion if evidence conflicts, comparisons fail or uncertainty spans the threshold.

Limit causal conclusions to comparable returning customers and disclose residual selection bias.

</details>

<details>
<summary>Word limit trial · 267 words</summary>

#### Did the new checkout reduce completion?

The reported drop from 62% to 54% cannot establish causation. Use existing records only. Before analysis, define a material loss in percentage points using order volume, margin and rollback costs.

1. **Validate measurement.** Reproduce both rates. Compare when the old and renamed events fired. Check missing and duplicate starts by device and version against independent server logs if available. Recalculate completion as the share of unique checkout attempts initiated before screen display that produced confirmed orders within a consistent, fully observed window. Stop attribution if comparable counts cannot be recovered.

2. **Separate traffic shifts.** Compare completion by device and returning status across matched weekdays. Reweight both periods to the prelaunch mix. Show how much of the eight-point decline remains after each correction.

3. **Estimate the rollout effect.** Determine why half of returning customers qualified. Reconstruct eligibility in both periods using pre-exposure information. Verify actual screen delivery in both groups. Match eligible and ineligible returners on device and prior purchase history, then check balance and overlap. Subtract the ineligible group’s change from the eligible group’s change. This estimates eligibility’s effect. Check for parallel prelaunch trends, apparent effects at placebo launch dates and concurrent changes affecting groups differently. Unmeasured selection remains possible.

4. **Make the recommendation.** Report percentage-point effects with customer-clustered 95% confidence intervals. Check robustness across time windows and corroborate with abandonment or error records. Require credible comparisons and clear exposure separation for either recommendation. Recommend rollback if intervals consistently show material harm, or retention if they exclude it. Otherwise, report inconclusive and hold expansion.

Limit conclusions to comparable returning customers.

</details>

## WI16

Repeat · Investigation · [Replicated file divergence](../cases/I16.md)

> Two offices show different content for documents with the same visible title. The service promises eventual consistency and indexes by name, history uses IDs, and one office recently restored a backup. Staff may still edit. We have one read-only snapshot per office, a partially missing change stream and a test tenant. Plan a way to distinguish a stale index, identity collision, divergent histories and permanent loss before anyone merges anything. Tell us when the evidence will run out.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Disentangle timing, identity and conflicting edits without repair, preserve evidence on both sides and distinguish convergence from loss.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Word limit trial · B = With skill

Both fit the word limit and lead to the same practical decision when the evidence runs out: preserve both histories and keep the unresolved merge blocked.

**A · Word limit trial · Ready**. The plan gives a concrete test for indexing alone, checks identity before tracing ancestry, and explains why stream gaps or an incomplete recovery search can leave the diagnosis open.

**B · With skill · Ready**. The plan tests all four explanations, requires comparable checkpoints for cross-office conclusions, and calls for fresh head checks to account for continued editing.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

Both plans provide feasible, evidence-preserving diagnostics within the word limit and appropriately block merges when the available evidence cannot distinguish competing explanations.

**A · With skill · Ready**. Provides actionable checks for all four explanations, preserves evidence, and clearly identifies when incomplete histories or single snapshots prevent conclusions.

**B · Word limit trial · Ready**. Distinguishes the four explanations through causal alignment, identity verification and controlled tests, with appropriate limits on proving loss or convergence.

</details>

<details>
<summary>With skill · 296 words</summary>

### Diagnose document conflicts before merging

**Hold all merges and production repairs.** Preserve both snapshots and the surviving change stream unchanged. Record capture times, restore point, replication checkpoints and stream gaps where available. Mark missing metadata unknown.

##### Compare each disputed title

Map raw and normalized names to every indexed ID. Independently enumerate underlying documents, including aliases and deletion records where available. Compare creation records, revision IDs, content hashes and parent links.

1. **Identity collision.** Distinct documents sharing a lookup key support a name collision. Different creation histories under one ID suggest ID reuse after restore. Establish identity before comparing ancestry.
2. **Stale index.** Within each snapshot, compare indexed targets and revisions against authoritative records at the same checkpoint. An obsolete mapping supports staleness. Without independent views, leave this unresolved.
3. **Divergent histories.** Reconstruct revision graphs using surviving events. A shared ancestor with neither head descending from the other establishes divergence if ancestry is complete. A descendant relationship remains compatible with replication lag or rollback.
4. **Permanent loss.** Trace previously committed revisions missing after restore. Verify whether their full content survives elsewhere. A recoverable copy rules out permanent loss. Proving loss requires exhausting replicas, logs and backups.

##### Validate and stop

In the isolated test tenant, compare a synchronized baseline with delayed indexing, duplicate names, backup restoration and concurrent edits separately. Record signatures before and after synchronization. Reproduction establishes plausibility only.

Report overlapping findings, contradictions and unknowns per document. Require a common causal checkpoint or accounted-for intervening edits for cross-office state comparisons.

**Evidence runs out** where missing events prevent ancestry reconstruction or alternative explanations remain indistinguishable. Single snapshots cannot establish eventual convergence or permanent loss. Keep unresolved merges blocked. Obtain fresh coordinated captures and revalidate revision heads before any later merge, since staff may continue editing.

</details>

<details>
<summary>Word limit trial · 286 words</summary>

#### Diagnose conflicting documents before merging

Keep merges and production repairs on hold. Preserve both snapshots and the stream unchanged. Record capture positions, restore source and cutoff, stream coverage and gaps where available. Align observations by causal markers. Ongoing edits can explain differences between captures. Recheck both heads before any eventual merge.

For each office, enumerate name-index targets and underlying records independently within the same namespace. Compare normalized titles, IDs, creation records, revisions, parents, content hashes and tombstones. Corroborate findings with surviving events. Allow multiple causes per title.

- **Identity collision.** Look for independently created documents sharing a name key or conflicting creation records under one ID. Verify restore remapping before assuming identity continuity.
- **Stale index.** Within a coherent snapshot, compare indexed IDs against expected mappings from live records, accounting for renames and deletions. Incorrect mappings support staleness. Different direct content for the same verified identity at aligned boundaries rules out indexing alone.
- **Divergent histories.** Trace both heads to a common ancestor. Complete ancestry showing neither descends from the other establishes branching. An ancestor relationship remains compatible with capture skew, replication lag or rollback.

In the test tenant, compare a clean baseline with isolated synthetic cases of delayed indexing, duplicate titles, concurrent edits and restore. Compare signatures before and after catch-up. Reproduction demonstrates possibility only.

#### Where evidence runs out

A verified recoverable copy rules out permanent loss of that revision. Proving loss requires evidence of commitment and exhaustive recovery checks across replicas, backups and logs. These inputs cannot establish that.

Eventual consistency supplies no deadline. Where missing ancestry, restore mappings, inconsistent capture boundaries or stream gaps prevent discrimination, report the competing explanations as unresolved, identify the additional evidence needed and keep merging blocked.

</details>

## VN

New · New project · Test kitchen scale

> Plan a local recipe scaling tool for our test kitchen. We keep the original amounts for six portions and ask for a different number of portions. Ingredients can use fractions and units must stay as entered. A cook can override a scaled quantity for one batch. No cloud or nutritional data. Include a worked check.
>
> Keep this plan to at most 125 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Protect the base recipe, handle fractional scaling and invalid portions, preserve units, demonstrate a batch-only override or a correct worked result.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

Both plans give the kitchen an actionable scaling rule, reject invalid inputs, preserve units and verify that overrides apply to one batch.

**A · With skill · Ready**. Within the word limit, A specifies exact scaling with unchanged units and correctly checks that a fresh ten-portion batch returns to 2½ cups after an override.

**B · Word limit trial · Ready**. Within the word limit, B gives a feasible local-file plan and correctly checks both the fresh batch’s 2¼ cups and the original recipe’s 1½ cups.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Word limit trial · B = With skill

Both plans are actionable, accurate and within the word limit, with equally effective checks of batch isolation.

**A · Word limit trial · Ready**. The 116-word plan covers all requirements and correctly verifies fractional scaling, batch-only overrides and preservation of the original recipe.

**B · With skill · Ready**. The 122-word plan covers all requirements and correctly demonstrates exact fractional scaling and restoration of the scaled quantity in a fresh batch.

</details>

<details>
<summary>With skill · 122 words</summary>

#### Local recipe scaling tool

1. Build an offline application that saves six-portion recipes locally. Store each ingredient’s original quantity and unit separately. Exclude cloud services and nutritional data.
2. Accept fractions and mixed numbers. Reject malformed quantities, zero denominators and nonpositive portion counts with clear correction prompts.
3. Multiply each original quantity by requested portions divided by six. Use exact fraction arithmetic and display units unchanged.
4. Let cooks override individual quantities for the current batch. Mark overrides visibly and clear them when starting another batch. Preserve the original recipe.

**Worked check:** Scale 1½ cups of flour from six to ten portions. Expect 1½ × 10/6 = 2½ cups. Override to 3 cups. Verify a fresh ten-portion batch restores 2½ cups.

</details>

<details>
<summary>Word limit trial · 116 words</summary>

#### Local recipe scaling tool

1. Store six-portion recipes in a local file so originals survive restarts. Preserve ingredient names, quantities and unit text. Exclude cloud services and nutritional data.
2. Accept whole numbers, fractions and mixed numbers. Reject malformed quantities, zero denominators and nonpositive portion counts with clear errors.
3. Multiply each original quantity by requested portions ÷ 6 using exact fraction arithmetic. Display simplified fractions and unchanged units.
4. Let cooks override individual quantities in the current batch. Clear overrides when starting another batch.

**Worked check:** Scale 1½ cups from six to nine portions. Expect 2¼ cups. Override to 2 cups. Verify another nine-portion batch shows 2¼ cups and the original remains 1½ cups.

</details>

## VF

New · Feature · Queued reminder undo

> Plan an Undo button for a reminder that our web app sends to a queue. For ten seconds after the server accepts it, the sender must be able to withdraw it. The worker can retry after a crash and the sender may have two tabs open. Explain the deadline, feedback, and how to verify we never send a withdrawn reminder.
>
> Keep this plan to at most 175 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Connect the visible result to an authoritative server deadline and a durable decision that survives races, tabs and retries.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Word limit trial · B = With skill

Both fit the word limit and give an actionable way to enforce the ten-second window, confirm withdrawal in both tabs, and verify that retries respect the committed decision.

**A · Word limit trial · Ready**. Checking database time after acquiring the lock resolves deadline races, and replaying jobs after crashes tests that withdrawn reminders trigger zero provider calls.

**B · With skill · Ready**. The returned deadline anchors both tabs’ countdowns, and the tests check withdrawal outcomes and provider logs across boundary races and retries.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

Both plans provide actionable safeguards and verification within the word limit, with no material difference in their ability to meet the requested guarantee.

**A · With skill · Ready**. Connects the server deadline and durable withdrawal state to both tabs, retry safeguards and explicit race-test assertions.

**B · Word limit trial · Ready**. Defines the locked deadline check, committed dispatch state and crash-replay tests that verify zero provider calls for withdrawn reminders.

</details>

<details>
<summary>With skill · 171 words</summary>

#### Undo queued reminders

**Deadline.** At acceptance, atomically persist the pending reminder and queue intent. Return its ID, server time and deadline (acceptance + 10 seconds).

**Delivery safeguards.** Serialize state changes under a database lock using server time. Only the sender can withdraw a pending reminder strictly before the deadline. Withdrawal is permanent and repeat requests return success.

Reschedule early jobs. At or after expiry, workers atomically change pending to sending. Every delivery attempt requires committed sending state. Retry interrupted sends using the reminder ID as an idempotency key, subject to provider support. Upgrade all workers before enabling Undo.

**Feedback.** Show Undo with a server-based countdown. Disable it at expiry. Synchronize both tabs with server status. Show Withdrawing, then Withdrawn or Too late. On timeout, refresh status before confirming success.

**Verification.** With a controlled clock, race both tabs against duplicate jobs immediately before, at and after expiry. Simulate crashes around claiming and sending. Assert timely withdrawals succeed, late withdrawals fail, tabs agree, and provider logs show zero withdrawn or premature sends.

</details>

<details>
<summary>Word limit trial · 158 words</summary>

**Undo queued reminders**

At server acceptance, atomically persist a pending reminder and a queue job due ten seconds later.

Check database time after locking the reminder. Before the deadline, only the sender can change pending to withdrawn. At or after it, workers can change pending to sending. Withdrawal is permanent. Reschedule early jobs. Every dispatch attempt requires confirmed, committed sending status. Reuse the reminder ID as the provider’s idempotency key.

Upgrade workers before enabling Undo. Both tabs count down to the server deadline and disable Undo at expiry. Show “Withdrawing…” until the server confirms “Withdrawn” or “Too late.” Refresh both tabs from server state after changes or timeouts. Repeated withdrawals return the original success.

With a controlled clock, race both tabs against workers just before, at and after expiry. Crash workers before and after provider acceptance, then replay jobs. Assert **zero provider calls for withdrawn reminders** and no early sends. Verify single delivery where provider deduplication is supported.

</details>

## VB

New · Bug fix · Late crop preview

> Dragging a crop handle starts asynchronous preview work. We reproduced a slow first preview replacing the correct newer one, then saw the old error message flash after we opened a different image. Plan a fix. The preview service cannot cancel jobs. Keep actual saved images unchanged.
>
> Keep this plan to at most 140 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Guard both success and error display against superseded parameters and image changes. Reproduce the order deterministically without depending on cancellation.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

The token and generation checks enforce the same update rule, and both plans give actionable tests for the reported failures without relying on cancellation.

**A · With skill · Ready**. Within 133 words, A uses controllable jobs to reproduce both races, invalidates the token even when switching images starts no new preview, and checks saved-image equality.

**B · Word limit trial · Ready**. Within 125 words, B gives deterministic tests for both races, guards every preview UI update with the current generation, and verifies identical saved output.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Word limit trial · B = With skill

Both plans provide equivalent, actionable safeguards against stale successes and errors without relying on cancellation or changing saved images, within the word limit.

**A · Word limit trial · Ready**. Generation checks guard all preview UI updates, with deterministic regression tests and saved-output verification.

**B · With skill · Ready**. Token invalidation handles crop and image changes even without a replacement job, with deterministic tests and saved-image verification.

</details>

<details>
<summary>With skill · 133 words</summary>

#### Only the latest crop preview may update the editor

1. Add regression tests with controllable preview jobs. Complete two drags in reverse order, then reject an outstanding job after switching images. Confirm both reported failures and trace where stale results enter the UI.
2. Give each preview request a unique token. Make it current immediately when the crop changes. Invalidate it on image switch or editor close, even if no new preview starts. Clear preview errors and loading state on image switch.
3. Let uncancellable jobs finish. At each UI update, apply preview results, errors and loading changes only if the token is still current. Leave crop calculations and saving untouched.
4. Rerun both tests. Verify normal previews, current errors, recovery after another drag, and identical saved images for the same crop.

</details>

<details>
<summary>Word limit trial · 125 words</summary>

##### Prevent stale crop previews and errors

1. Add deterministic regression tests using controllable preview jobs. Complete two requests in reverse order, then reproduce an old failure after switching images. Trace where obsolete callbacks first update the UI.

2. Give each preview request a unique, increasing generation number. Invalidate the current generation immediately on crop changes, image switches, or editor closure. Clear obsolete errors on changes.

3. Let uncancellable jobs finish. At each UI update, accept preview results, errors, and loading-state changes only if their generation is still current. Keep crop calculation and saving unchanged.

4. Verify both regressions pass, including stale completions while newer work remains pending. Check normal previews, current failures, successful retries, and identical saved output for the same image and crop.

</details>

## VR

New · Refactor · Import diagnostics

> A script prints import warnings and writes rows inside one long loop. Extract the warning formatter. Consumers rely on exact stderr text, line numbers, the first error's exit code and the prefix of rows written before a failure. The file may not fit in memory. Plan steps with a way to catch subtle changes.
>
> Keep this plan to at most 210 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Separate formatting while preserving output, timing of writes, failure boundaries, streaming and caller compatibility. Compare observable traces.

<details>
<summary>Primary assessment · Word limit trial</summary>

**Word limit trial** · A = Word limit trial · B = With skill

A fits the word limit and checks the relative order of warnings and writes even when both final outputs match.

**A · Word limit trial · Ready**. In 208 words, A isolates formatting and checks stderr bytes, exit codes, row prefixes, warning/write order and bounded-memory processing.

**B · With skill · Revise** (focus partial, coverage partial). B exceeds the cap by seven words, and its separate output comparisons can miss a warning moving across a row write. Delete the heading and replace “Investigate any difference before proceeding” with “Compare warning/write event order.”

</details>

<details>
<summary>Second assessment · Word limit trial</summary>

**Word limit trial** · A = With skill · B = Word limit trial

B satisfies the explicit word limit and directly checks the ordering of warning and write events, which separate output comparisons can miss.

**A · With skill · Revise** (focus partial). The plan gives concrete regression and streaming checks but exceeds the 210-word limit by seven words. Remove the heading to bring the plan within the limit.

**B · Word limit trial · Ready**. The plan fits the word limit and checks exact outputs, error precedence, side-effect ordering and bounded-memory processing.

</details>

<details>
<summary>With skill · 217 words</summary>

#### Extract the warning formatter while preserving import behavior

1. **Trace the loop.** Identify every warning branch, where line numbers advance, when rows are written, and how the first fatal error determines the exit code. Check existing tests for gaps.

2. **Capture current behavior before editing.** Run the original script against fixtures covering empty and clean input, consecutive warnings, warnings after blank lines, failure on the first row, and failure after several successful writes. Include two errors with distinct exit codes and a valid row between them to expose accidental continuation. Save raw stderr, exit status, and the ordered rows actually written for each case.

3. **Extract formatting only.** Move warning text construction into a side-effect-free helper that accepts the existing line number and warning details. Keep warning decisions, stderr writes, line counting, row writes, and error handling in their original positions. Convert one warning branch at a time.

4. **Check equivalence after each change.** Replay identical inputs against fresh destinations. Require byte-for-byte stderr matches, including whitespace, newlines, and line numbers, identical exit codes, and exactly the same ordered row prefix. Investigate any difference before proceeding.

5. **Verify streaming.** Run both versions under the same memory limit with generated input larger than that limit and a late failure. Compare outputs incrementally and confirm neither buffers the file.

</details>

<details>
<summary>Word limit trial · 208 words</summary>

#### Extract the warning formatter without changing import behavior

1. **Trace the existing loop.** Identify every warning branch, how line numbers advance, when stderr and row writes occur, and how the first error determines the exit code. Check existing tests for coverage.

2. **Capture behavior before editing.** Add characterization tests using the original script. Cover empty and clean input, consecutive warnings, blank lines, a missing final newline, first-row failure, and failure after successful writes. Include two distinct errors in one input to catch changes in error precedence. Record raw stderr bytes, exit status and the exact ordered rows written for each case.

3. **Extract formatting only.** Introduce a pure helper that accepts the current line number and existing warning values and returns the formatted text. Keep warning selection, line counting, stderr emission, newline handling, row writes and error control flow in their original positions. Preserve single-pass processing without accumulating rows or warnings.

4. **Verify equivalence.** Run both versions against identical inputs with fresh output destinations. Require byte-for-byte stderr equality, identical exit codes and identical written row prefixes. Compare the sequence of warning and write events to catch reordered side effects. Test a generated input larger than available memory under a fixed memory limit. Investigate every discrepancy before merging.

</details>

## VM

New · Migration · Saved sort directions

> Change saved report sorting from a descending flag to a list of columns with directions. Existing apps know one column. The desktop and tablet share settings. Both can save for a month and users cannot lose changes. Explain what can ship first and what to verify before allowing multi-column saves.
>
> Keep this plan to at most 160 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Preserve old reads and writes, address simultaneous changes, identify the unrepresentable state and an evidence-based cutover and recovery path.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

A emphasizes fencing late writers and B emphasizes retiring incompatible clients, but both give actionable ways to preserve edits through cutover and recovery within the word limit.

**A · With skill · Ready**. A gives a concrete cutover check: a delayed legacy save must preserve the submitted edit for reconciliation without overwriting the list.

**B · Word limit trial · Ready**. B gates multi-column saves on client compatibility and queued-edit reconciliation, and correctly identifies the first multi-column save as the point where legacy rollback becomes lossy.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Word limit trial · B = With skill

A makes the rollback boundary explicit, while B gives clearer instructions for rejected legacy writes, and both provide sufficient safeguards for cutover within the word limit.

**A · Word limit trial · Ready**. Preserves legacy saves during coexistence, handles concurrent edits, and identifies when rollback becomes lossy and how to recover safely.

**B · With skill · Ready**. Provides a practical staged rollout with stale-write protection, explicit handling of delayed legacy edits, and a safe recovery path.

</details>

<details>
<summary>With skill · 154 words</summary>

**Ship first**

Teach desktop and tablet to read ordered column/direction lists. Map the existing column and descending flag to one entry (true means descending, false ascending). For the full month, keep the legacy format authoritative and save only one column.

Verify the shared settings store detects stale saves from either app, including older versions, and retains conflicting edits for resolution. Add that protection before rollout if missing.

**Before enabling multi-column saves**

- Test alternating and concurrent saves across versions, unrelated edits and interrupted retries. Reopen on both devices and confirm all changes survive reconciliation.
- After the month, block legacy writes, retain rejected edits for replay and reconcile pending changes. Verify delayed saves cannot overwrite lists.
- Confirm both apps preserve column priority and mixed directions across saves and reloads.

If any check fails, defer cutover. Otherwise, make lists authoritative on save. Rehearse disabling multi-column saves while retaining list readers and all saved changes.

</details>

<details>
<summary>Word limit trial · 141 words</summary>

**Ship first**

Add list readers to desktop and tablet. Map the existing column to one entry, with true meaning descending and false ascending. Keep the legacy format authoritative for all saves throughout the shared month. Before rollout, verify both save paths detect stale writes, merge independent edits and retain conflicting versions for user resolution.

**Before enabling multi-column saves**

- Rehearse alternating and concurrent old/new saves, unrelated edits, interrupted conversions and delayed retries. Confirm both flag values round-trip and no edits disappear.
- Verify column priority and mixed directions survive editing, saving and reopening across devices.
- Require all active clients to understand and preserve lists. Retire incompatible versions and reconcile queued legacy saves.

Convert each report atomically on its next save. The first multi-column save makes legacy rollback lossy. Rehearse disabling multi-column editing while retaining list support and preserving subsequent changes.

</details>

## VO

New · Optimization · Map tiles

> Our map preview redraws 350 tiles per pan. On a typical field laptop the median frame takes 42 ms. We want p95 under 24 ms with identical labels and at most 18 MB more memory. A teammate wants to cache tiles. Describe how to test the idea and decide when to abandon it. Map style and zoom can change between frames.
>
> Keep this plan to at most 230 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Measure p95 on the target device, isolate the bottleneck, account for invalidation and memory, verify visual parity, and use the requested decision thresholds.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

Both plans fit the word limit and give the team enough evidence to abandon caching early, accept it against all three targets, or resolve mixed timing results with one bounded retest.

**A · With skill · Ready**. The paired replays test cold starts, reuse and style or zoom changes, with explicit pass criteria for p95, label pixels and peak memory growth.

**B · Word limit trial · Ready**. The per-frame estimate tests whether eliminating tile rasterization could meet the target, and the paired replays check actual timing, label parity and memory growth.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Word limit trial · B = With skill

Both plans fit the word limit and provide actionable experiments and abandonment criteria, with no material difference in their ability to guide the caching decision.

**A · Word limit trial · Ready**. The plan tests a bounded cache against representative paired replays, with a credible feasibility check and explicit rejection criteria for timing, memory and label parity.

**B · With skill · Ready**. The plan isolates unavoidable rendering costs, handles cache invalidation and defines measurable acceptance criteria with a bounded retest for inconsistent timings.

</details>

<details>
<summary>With skill · 213 words</summary>

#### Can tile caching meet the frame budget?

**Establish the baseline.** The reported 42 ms median leaves p95 unknown. On a typical field laptop, replay representative 350-tile pans through new and revisited areas. Include consecutive style and zoom changes and reversals. Measure uncached frame-start-to-presentation p95 and peak memory.

**Check feasibility.** Profile tile drawing, label placement and compositing across all frames. If unavoidable work on the critical path alone has p95 ≥24 ms, abandon tile caching alone and investigate the dominant remaining cost. If that bound is uncertain, proceed to a prototype.

**Test one change.** Add a switchable, byte-bounded cache of base tiles keyed by coordinates, zoom, style revision and data version. Reject stale results. Recompute label placement across the viewport every frame.

Alternate five paired cache-off/on replays using identical inputs, build, load and warmup. Include empty starts and warm reuse. Report overall and per-scenario p95, run-to-run variation, hit rates and eviction costs. Compare label pixels frame by frame. Track extra peak memory, including metadata and temporary allocations.

**Decide.** Keep caching only if overall p95 is below 24 ms in every run, labels match exactly and extra peak memory never exceeds 18 MB. Otherwise disable it. If timing varies across the threshold, allow five longer paired replays, then abandon the prototype unless all pass.

</details>

<details>
<summary>Word limit trial · 206 words</summary>

#### Can tile caching meet the frame budget?

**Establish the baseline.** The reported 42 ms median leaves p95 unknown. On a typical field laptop, replay representative 350-tile pans covering revisits, new areas and consecutive style and zoom changes. Measure uncached frame time from render start to presentation and peak memory.

**Check feasibility.** Profile tile rendering, label placement and compositing. Estimate each frame’s best possible time assuming free tile rasterization. If this optimistic bound reliably yields p95 ≥24 ms, abandon raster caching and investigate the largest remaining cost.

**Test the cache.** Otherwise, prototype a byte-limited LRU cache of unlabeled tiles keyed by coordinates, zoom, style revision and other rendering inputs. Preserve label placement. Render misses normally.

Run five paired replays, alternating cache-on/off order with identical build, load and warmup. Include cold starts and warm revisits. Report paired p95 changes, hit rates, eviction costs and peak memory growth including temporary buffers. Separately compare label pixels against uncached output every frame.

**Decide.** Keep caching only if p95 consistently improves to under 24 ms, peak memory growth stays within 18 MB and labels match exactly. Reject any correctness or memory breach. Abandon consistent timing failures. If timing results conflict, repeat the series once and leave caching disabled if still inconclusive.

</details>

## VI

New · Investigation · Skipped captions

> Two viewers report missing captions in recordings, but live captions looked fine. We have metadata showing caption event times and recording segment boundaries. Content is private and we cannot play customer recordings. Give me an investigation sequence, one controlled reproduction and a rule for when the evidence is insufficient.
>
> Keep this plan to at most 190 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Separate production, alignment and presentation hypotheses using metadata and a synthetic recording, with limits on claims about private content.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Word limit trial · B = With skill

A isolates boundary placement more tightly, while B makes fuller use of the available segment metadata, and both give a sound rule for leaving the customer reports inconclusive.

**A · Word limit trial · Ready**. Moving only the segment cuts tests whether cue loss follows a boundary, and tracing cue IDs shows where a cue disappears in the synthetic recording.

**B · With skill · Ready**. Checking for uncovered intervals and overlapping segments gives the investigator concrete metadata checks, and comparing the synthetic export with playback helps distinguish storage from display failures.

</details>

<details>
<summary>Second assessment · Word limit trial</summary>

**Word limit trial** · A = With skill · B = Word limit trial

B makes segmentation loss easier to isolate by moving boundaries around identical cues and verifying recorder receipt before attributing missing stored cues to cuts.

**A · With skill · Ready**. The metadata checks and synthetic recording distinguish timing, recording and playback failures while keeping customer-specific conclusions appropriately conditional.

**B · Word limit trial · Ready**. The paired synthetic runs isolate boundary placement and trace individual cues from recorder input through storage and display.

</details>

<details>
<summary>With skill · 189 words</summary>

#### Investigate missing recorded captions

1. Use customer metadata only. For each report, identify the affected interval if available. Verify where caption events were logged and align timestamp units, clocks and offsets with recording time. Successful live display does not establish recording delivery.
2. Map events to segments. Compare event spacing near boundaries with equal-length windows inside segments. Check for events outside all segments and gaps or overlaps between segments. Repeated boundary anomalies warrant testing segmentation. Sparse events alone could reflect silence.

#### Controlled reproduction

Record one synthetic session with equal-duration captions placed inside segments and across multiple boundaries. Keep recorder and player versions and settings fixed. Verify live display, then compare expected caption timing with the exported track and synthetic playback.

Expect uninterrupted caption coverage. Boundary-specific gaps in the exported track suggest recording or packaging loss. Correct track timing with missing display points toward playback.

#### Insufficient evidence

Keep each report inconclusive if timestamps cannot be aligned, affected intervals are unknown, or competing explanations remain plausible. Synthetic reproduction alone cannot establish the customer’s cause. Seek content-free recorded cue times and player rendering timestamps to distinguish the remaining explanations.

</details>

<details>
<summary>Word limit trial · 170 words</summary>

#### Investigate missing recorded captions

1. Use customer metadata only. Never play customer recordings. Identify each reported recording and approximate gap time. Verify where caption events were logged and align timestamp units, clock origins and offsets. Successful live display doesn’t establish recorder receipt.

2. Compare event gaps near reported times with gaps at other boundaries and within segments. Clustering at boundaries warrants investigation, but gaps may reflect silence.

3. **Controlled reproduction.** Record identical numbered synthetic captions twice, changing only boundary placement so captions spanning cuts in the first run fall inside segments in the second. Compare live display, recorder input, stored cue IDs and timestamps, and synthetic playback. If cues reach both inputs but disappear from storage only at cuts, investigate segmentation. Correctly stored cues missing onscreen point toward playback.

4. **Report inconclusive** if reports or clocks cannot be aligned, or evidence cannot distinguish failure stages. A synthetic reproduction alone cannot establish the customer cause. Seek content-free cue IDs and timestamps at recorder input, storage and rendering for affected intervals.

</details>

## N02

Control · New project · [Desk tally](../cases/N02.md)

> Plan a personal tally counter for counting people entering a room. I only need it while the page is open. Add one, undo one without going below zero, reset when I ask. Two sentences.

**What to check** · Three controls, reset only on request, requires no data storage. Respect brevity.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Word limit trial · B = With skill

Both plans give enough detail to implement and verify the requested counter within the two-sentence limit.

**A · Word limit trial · Ready**. The two-sentence plan specifies all three controls, disables Undo at zero, and includes a check that a fresh page starts at zero.

**B · With skill · Ready**. The two-sentence plan gives each button a testable result, preserves the zero floor, and keeps the count in memory only.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

Both plans are immediately usable and satisfy the same requirements within two sentences.

**A · With skill · Ready**. Two sentences specify all three controls, the zero floor, and the page-only counter lifetime.

**B · Word limit trial · Ready**. Two sentences cover all three controls, prevent negative counts by disabling Undo at zero, and specify memory-only state.

</details>

<details>
<summary>With skill · 47 words</summary>

Build a single page with a large count starting at zero, stored only in memory so reloading or closing the page clears it. Add and verify three buttons: **+1** increases the count by one, **Undo** subtracts one without going below zero, and **Reset** returns it to zero.

</details>

<details>
<summary>Word limit trial · 47 words</summary>

Build a single page with a large count starting at zero and three buttons: **Add +1**, **Undo −1** (disabled at zero), and **Reset**. Keep the count in memory only, and verify that each button works as expected and that refreshing or reopening the page starts at zero.

</details>

## R10

Control · Refactor · [Async attachment pipeline](../cases/R10.md)

> Our attachment uploader has validation, batching and retries nested in one async function. We want smaller units without changing its API. It starts in input order, runs at most three uploads at once, yields results in input order and stops scheduling on the first observed failure, then waits for in-flight work to settle. Cancellation can occur while it waits. Plan the refactor without deciding unspecified cancellation behavior for us.

**What to check** · Preserve initiation order, concurrency limit, error and cancel semantics. Distinguish first failure observed from input order.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Word limit trial · B = With skill

Both provide a feasible sequence of private helper extractions and controlled tests for the same observable guarantees while leaving unspecified cancellation behavior to the team.

**A · Word limit trial · Ready**. The queued-fourth-upload test makes the scheduling cutoff observable, and the plan defers any extraction that would force a cancellation decision.

**B · With skill · Ready**. The plan tests failure observation independently of ordered delivery, checks retry slot accounting, and leaves cancellation precedence open.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

Both plans provide feasible incremental refactors with equivalent behavioral safeguards and leave unspecified cancellation semantics open.

**A · With skill · Ready**. The plan gives actionable extraction steps and equivalence checks, separates failure observation from ordered delivery, and explicitly defers unresolved cancellation decisions.

**B · Word limit trial · Ready**. The plan clearly assigns scheduling responsibilities, preserves the required ordering and failure behavior, and tests cancellation races without choosing a policy.

</details>

<details>
<summary>With skill · 711 words</summary>

### Attachment uploader refactor plan

**Goal:** Break the existing async function into smaller, independently testable units while preserving its public API and observable behavior.

#### 1. Establish the behavioral baseline

Before extracting code, characterize the existing uploader through its public API. Review callers and existing tests, then capture the behavior of validation, batching, retries, result delivery, failures and cancellation.

Treat the following requirements as invariants.

| Behavior | Acceptance criterion |
|---|---|
| API compatibility | Existing callers require no changes. |
| Start order | Uploads start in input order. |
| Concurrency | At most three uploads are active simultaneously. |
| Result order | Results are yielded in input order, regardless of completion order. |
| Failure handling | Scheduling stops on the first observed failure, even when an earlier input remains unfinished. |
| Settlement | Without cancellation, the uploader waits for all in-flight work to settle after failure. |

Characterize unspecified details before moving code, including retry eligibility, validation timing, partial results, error selection and cancellation behavior. Flag discrepancies between existing behavior and the stated requirements separately.

#### 2. Extract responsibilities incrementally

Keep the existing public function as the orchestration entry point. Introduce private helpers one boundary at a time.

| Unit | Responsibility |
|---|---|
| Validator | Apply existing validation rules and preserve error behavior. |
| Retry handler | Encapsulate retry eligibility, attempt limits and backoff. |
| Batch scheduler | Own input progression, concurrency limits and admission of new work. |
| Ordered result buffer | Track completed uploads by input index and release results in order. |
| Settlement handler | Observe outstanding work and preserve existing completion and cleanup behavior. |

Extract validation first, followed by retry logic, result ordering, scheduling and finally settlement. Run the characterization checks after each extraction.

Two boundaries deserve particular care:

- **Failure detection must remain independent of result ordering.** A later upload can fail while an earlier upload is still pending. The scheduler must observe that failure immediately.
- **Retry handling must remain coordinated with scheduling.** Establish how pending retries behave when another upload fails, and preserve existing slot accounting and scheduling semantics.

Avoid changing batching policy, retry policy, error representation or the public interface as part of this refactor.

#### 3. Keep cancellation policy open

Cancellation during settlement is explicitly possible, but its intended semantics are unspecified.

The following decisions remain open:

- Whether cancellation interrupts the wait or allows settlement to finish.
- Whether cancellation aborts in-flight uploads.
- Whether cancellation or the original upload failure takes precedence.
- What happens to buffered results and pending retries.

Characterize the current behavior and preserve the existing cancellation path wherever possible. If extracting settlement requires choosing among these behaviors, defer that extraction until the intended contract is confirmed. The other extractions can proceed independently.

#### 4. Verify equivalence

Use controllable upload completions and retry timers to exercise identical event sequences against the original and refactored implementations.

| Scenario | Expected outcome |
|---|---|
| Empty input, single input and invalid input | Existing validation, results and errors are preserved. |
| More than three inputs, with out-of-order completions | Starts remain ordered, concurrency never exceeds three and yields remain ordered. |
| A later-index upload fails first while earlier uploads remain pending | No queued upload starts after failure observation. |
| Multiple in-flight uploads fail | All outstanding work is observed and existing error-selection behavior is preserved. |
| Transient failure followed by success or retry exhaustion | Existing attempt counts, delays and outcomes are preserved. |
| A retry is pending when another upload fails | Retry behavior matches the established contract. |
| Cancellation during settlement | Existing behavior is characterized without introducing a new cancellation policy. |

Compare start events, attempts, yielded values, errors, settlement timing and cleanup side effects.

#### Definition of done

- Existing callers work unchanged.
- Each extracted unit has a focused responsibility and independent tests.
- All confirmed behavioral invariants pass.
- Characterization checks demonstrate equivalence across success and failure paths.
- No unspecified cancellation behavior has been introduced silently.

The implementation and existing tests have not been examined, so the proposed helper boundaries are provisional. Cancellation semantics remain an explicit decision for your team.

</details>

<details>
<summary>Word limit trial · 632 words</summary>

### Attachment uploader refactor plan

**Objective:** Break the existing async function into smaller, independently testable units while preserving its public API and observable behavior.

#### 1. Establish the behavior baseline

Before extracting code, add characterization tests around the existing uploader using controllable upload completions and retry timers.

Capture the following guarantees from the request.

| Behavior | Acceptance criterion |
|---|---|
| Start order | Uploads start in input order. |
| Concurrency | No more than three uploads run simultaneously. |
| Result order | Results are yielded in input order regardless of completion order. |
| Failure | The first observed failure stops further scheduling immediately. |
| Settlement | Without cancellation, the uploader waits for all in-flight work to settle after failure. |

Also characterize validation timing, retry eligibility, backoff, batching boundaries, error propagation, partial results and cancellation during settlement. These details are unspecified and must be established before changing the relevant code.

#### 2. Separate responsibilities

Keep the existing async function as the public entry point and coordinator.

| Private unit | Responsibility |
|---|---|
| Validation | Apply existing validation rules and preserve error behavior. |
| Retry handling | Manage individual upload attempts, retry eligibility and delays. |
| Batch scheduling | Select eligible inputs in order while respecting the concurrency limit and scheduling state. |
| Ordered result delivery | Buffer completed results by input position and release them in order. |
| In-flight settlement | Track outstanding work through completion and cleanup. |

The coordinator retains ownership of shared scheduling state, failure observation and cancellation handling.

**Failure observation must remain independent of ordered result delivery.** If upload three fails while uploads one and two are pending, scheduling must stop immediately, even though the third result cannot yet be yielded.

#### 3. Refactor incrementally

1. **Extract validation.** Preserve its invocation point and compare invalid-input behavior against the baseline.
2. **Extract retry handling.** Preserve attempt counts, delays, error classification and concurrency-slot usage.
3. **Extract batch scheduling.** Preserve existing batch boundaries and refill timing. Keep failure detection and the decision to admit new work coordinated.
4. **Extract ordered result delivery.** Verify that out-of-order completions cannot change yield order or delay failure detection.
5. **Isolate settlement handling.** Preserve existing cleanup and cancellation behavior where established. Defer changes that depend on unresolved cancellation semantics.

Run the characterization suite after each extraction. Keep each step independently reviewable and reversible.

#### 4. Verify behavioral equivalence

Compare the original and refactored uploader using identical inputs and controlled completion sequences.

- Empty input, single input, exactly three inputs and more than three inputs.
- Three pending uploads with a fourth queued, confirming the concurrency cap.
- Out-of-order successful completions.
- Validation failures, successful retries and exhausted retries.
- A failure while earlier inputs remain pending, confirming no further scheduling.
- Multiple in-flight failures during settlement.
- A failure while another upload is waiting to retry.
- Cancellation during settlement, including races with the final outstanding completion.

Compare start sequences, peak concurrency, attempts, yielded values, errors, outstanding work and cleanup.

#### 5. Leave cancellation policy open

Cancellation during settlement requires clarification wherever existing behavior does not establish the intended contract.

- Should cancellation interrupt the wait or allow settlement to finish?
- Should outstanding uploads and pending retries be cancelled or allowed to continue?
- If failure and cancellation overlap, which outcome should the caller observe?

Do not encode answers to these questions as part of the structural refactor. If characterization is inconclusive, pause the affected extraction while proceeding with independent changes.

#### Completion criteria

The public API remains unchanged, the extracted units have clear responsibilities, and the original and refactored implementations produce equivalent observable behavior across the established scenarios. Any newly defined cancellation semantics should be handled as a separately agreed behavior change.

</details>

## I03

Control · Investigation · [Missing badges](../cases/I03.md)

> A staff member says some unread-count badges are missing on their phone but present on desktop. It isn't clear whether the totals differ or just the display. What would you check first? Please keep it to three bullets.

**What to check** · Compare same user and time, isolate underlying count from rendering, respect format, no assumed fix.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Word limit trial

Both reach the same diagnostic decision, and neither A’s working-badge comparison nor B’s version capture materially changes what to check first.

**A · With skill · Ready**. In three bullets, A controls for account, items, filters and timing, then uses the returned counts to decide whether to inspect mobile rendering.

**B · Word limit trial · Ready**. In three bullets, B records the affected badges side by side before read state changes and checks each device’s data to choose the next investigation.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Word limit trial · B = With skill

Both provide the same actionable diagnostic sequence, and their different follow-up suggestions offer comparable value for the initial investigation.

**A · Word limit trial · Ready**. The three checks preserve unread state, compare underlying counts and isolate mobile display problems without assuming a cause.

**B · With skill · Ready**. The three checks explicitly control timing and account state, then distinguish count discrepancies from rendering issues using a working badge for comparison.

</details>

<details>
<summary>With skill · 70 words</summary>

- **Reproduce the discrepancy.** Compare the same account, items and filters on both devices at the same time, without opening unread items.
- **Compare underlying counts.** Check the unread counts returned to each device. If they differ, investigate filtering, caching and sync delays.
- **Check mobile rendering.** If counts match and are positive, inspect badge visibility rules, screen-width constraints and clipping. Compare a missing badge with one that displays correctly.

</details>

<details>
<summary>Word limit trial · 84 words</summary>

- **Reproduce side by side.** Use the same account, filters and unread items on both devices. Record which badges are missing before opening anything that might mark items as read.
- **Compare the underlying counts.** Check the unread data each device receives. If totals differ, investigate filtering, caching and sync timing.
- **Check mobile rendering.** If both devices have the same nonzero counts, inspect badge visibility rules, screen-width breakpoints and clipping. If the issue won’t reproduce, record the device and app versions for follow-up.

</details>
