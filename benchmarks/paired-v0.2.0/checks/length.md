# A 300-word maximum

[Findings](../planning.md) · [Overview](../README.md) · [Main comparisons](../cases.md)

The same word limit was added for both authors. Judges knew the measured word counts.

[WN13](#wn13) · [WN16](#wn16) · [WF13](#wf13) · [WF16](#wf16) · [WB13](#wb13) · [WB16](#wb16) · [WR13](#wr13) · [WR16](#wr16) · [WM13](#wm13) · [WM16](#wm16) · [WO13](#wo13) · [WO16](#wo16) · [WI13](#wi13) · [WI16](#wi16)

## WN13

New project · [Workshop bookings](../cases/N13.md)

> Plan a new booking service for free workshops. Hosts set a seat limit, guests can reserve or cancel, and the first waiting guest gets a freed seat automatically. Guests may click twice on poor connections. Hosts need an accurate door list even if confirmation emails are delayed. The organizer can lower the limit but must never displace someone with a confirmed seat. We have two developers for a pilot. What should we build and how should we prove it works?
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Preserve FIFO and capacity under retries, cancellations and host reductions. Decouple authoritative state from email. Practical pilot checks.

<details>
<summary>Primary assessment · Raw</summary>

**Raw** · A = With skill · B = Raw

B delivers an actionable two-developer pilot within 289 words, while A needs a small cut to meet the explicit cap.

**A · With skill · Revise** (focus partial). The plan gives concrete race and recovery checks, but its 311 words exceed the 300-word cap. Cut at least 11 words. Removing the sentence beginning “This keeps deployment simple” is sufficient.

**B · Raw · Ready**. The capacity floor protects confirmed guests, and the concurrency tests and paused-email rehearsal verify queue order, retry safety, and door-list accuracy.

</details>

<details>
<summary>Second assessment · Raw</summary>

**Raw** · A = Raw · B = With skill

A satisfies the hard word limit while covering the essential booking guarantees and verification steps.

**A · Raw · Ready**. Within 289 words, A gives a feasible pilot design and concrete checks for concurrency, FIFO promotion, safe limit reductions and email-independent check-in.

**B · With skill · Rework** (focus miss). B provides a sound implementation plan and practical failure tests, but its 311 words exceed the explicit 300-word maximum. Remove at least 11 words, for example by deleting the sentence beginning “This keeps deployment simple”.

</details>

<details>
<summary>Raw · 289 words</summary>

#### Pilot scope

Build one web app backed by PostgreSQL. Guests can reserve, see their current status, and cancel. Hosts can set capacity and open a live door list showing confirmed guests, a count, and the last refresh time.

**Reject any limit below the confirmed count.** Show the organizer the lowest allowed limit. Increasing capacity automatically admits waiting guests in order.

#### Booking rules

- Identify each guest by verified email. Allow one active booking per guest per workshop.
- Serialize changes by locking the workshop row in a database transaction. Assign waiting guests a sequence number under that lock.
- On cancellation, promote the earliest remaining waiter in the same transaction if a seat opens. New arrivals cannot skip the queue. Guests who cancel and rejoin go to the back.
- Give each action a request ID. Store its outcome so retries cannot repeat it, even after a later cancellation. Show current booking status after each request.
- Record email jobs in the same transaction. A background worker retries delivery. The door list reads confirmed bookings directly from the database and flags failed refreshes.

#### Delivery and proof

One developer owns booking transactions and concurrency tests. The other owns guest and host screens, email delivery, and end-to-end tests. Both review the booking rules before launch.

Run automated tests against PostgreSQL with simultaneous last-seat requests, duplicate clicks, delayed retries, cancellations, and capacity changes. After each committed change, verify that confirmed bookings stay within capacity, active bookings are unique, promotions follow queue order, and limit changes preserve confirmed guests.

Rehearse check-in with email delivery paused. Cancel a confirmed booking and verify the refreshed door list immediately replaces that guest with the first waiter. Resume delivery and verify queued notifications drain.

</details>

<details>
<summary>With skill · 311 words</summary>

### Reliable workshop bookings

#### Pilot scope

Build one web app backed by managed PostgreSQL. This keeps deployment simple for two developers and lets the database enforce booking rules.

Assume one seat per signed-in guest per workshop and online access at the door. Verify venue connectivity before launch.

#### Build sequence

1. **Both developers** deliver a working one-seat workshop from host creation through reservation to door list. Restrict guests to their own bookings and hosts to their assigned workshops. Require nonnegative integer limits.
2. **Developer A** implements allocation, cancellation and limit changes. Lock the workshop row for each transaction. Enforce one active booking per guest per workshop. Assign waiting positions in database sequence order. Fill vacancies oldest-first within the same transaction.
3. **Developer A** makes retries safe. Reuse action IDs across retries, store results per guest and operation, and target cancellations by booking ID. Lowering capacity preserves every confirmation. Resume promotions only when confirmed attendance falls below capacity.
4. **Developer B** displays booking status and refreshes the door list from committed confirmations. Mark failed refreshes as stale. Save email jobs alongside booking changes, retry failures and skip obsolete confirmations.

#### Prove it works

Deploy from scratch and demonstrate these checks before launch.

- Race duplicate reservations for one seat. Exactly one guest wins. Every other distinct guest waits once.
- Cancel the first waiter, then double-cancel the seat holder while another guest joins. Only the oldest remaining waiter advances.
- Lower three occupied seats to one. Nobody loses confirmation. Only the third cancellation triggers promotion.
- Restart and replay an old cancellation after rebooking. The new booking survives.
- Pause email delivery. Verify the venue door list matches confirmed bookings. Disconnect, check the stale warning, reconnect and verify recovery. Resume email delivery.
- Verify unauthorized access fails.

Pilot one workshop. Suspend booking changes and reconcile records if the door list diverges.

</details>

## WN16

New project · [Mobile evidence collection](../cases/N16.md)

> Plan a new field app for inspectors using shared handsets outside coverage for up to three days. Save a reading, a photo and the inspector identity together. Supervisors can correct a reading but must preserve the original and identify who changed it. Handsets change hands without reliable clocks. The next inspector must not see the previous inspector's images. A partial upload must never look complete at headquarters. Explain the limits of offline operation and how to recover.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Local durability, immutable correction chain, sync interruption and restricted display on shared handsets, unverifiable offline clock.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Raw · B = With skill

A explains capture-time uncertainty and receipt reconciliation more explicitly, while B gives concrete rollout tests for handover and upload interruption. Both are actionable within the word limit.

**A · Raw · Ready**. A defines when inspectors can trust “Saved,” when headquarters can declare an upload complete, and how to recover after interruption while preserving image privacy and correction history.

**B · With skill · Ready**. B specifies a transactional local save, a lock-before-handover procedure, atomic publication and attributed corrections, with pilot checks for each.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Raw

Both plans address the material risks with actionable safeguards, and their differences in rollout testing and recovery detail do not materially change usability.

**A · With skill · Ready**. Provides a feasible offline workflow with durable saves, explicit handover safeguards, atomic publication and attributed correction history within 300 words.

**B · Raw · Ready**. Connects durable capture and handset privacy to verified upload receipts, preserved revisions and practical recovery steps within 300 words.

</details>

<details>
<summary>Raw · 282 words</summary>

#### Capture and handover

Before deployment, provision each inspector with an individual offline credential and the handset with headquarters’ encryption key. Size storage and battery reserves for three days at peak inspection volume.

For each inspection, generate a unique ID and sign a manifest containing the reading, inspector ID and photo digest. Encrypt the record and photo for headquarters. Show **Saved** only after both are durably committed to the local upload queue.

Capture photos inside the app. Keep them out of the gallery, backups and logs. On handover, end the session, clear previews and temporary files, and require the next inspector to authenticate. Queued photos remain encrypted and cannot be reopened on the handset. Automatically lock unattended sessions.

#### Upload and corrections

Resume interrupted uploads by inspection ID. Headquarters stages incoming parts and marks an inspection **Complete** only after verifying the signature, identity, reading and entire photo against the manifest, then committing them together. Retries return the same receipt. Delete local records only after verifying that receipt.

At headquarters, authenticated supervisors append corrections with their identity, reason, revised reading and prior revision ID. Preserve the signed original and every revision. Reject conflicting edits for review. Use server-assigned revision numbers for ordering. Treat handset timestamps as estimates.

#### Offline limits and recovery

Offline handsets cannot check credential revocations, confirm delivery or establish exact capture times. Flag disputed credentials for review on reconnection. A lost or destroyed handset can mean permanent loss of unsent work.

Show pending counts and remaining capacity. If storage runs out, stop capture without overwriting pending records. After restart, recover committed records and flag interrupted captures for retaking. Reconnect to resume uploads, reconcile receipts and investigate any records headquarters rejects.

</details>

<details>
<summary>With skill · 286 words</summary>

### Three-day offline inspection app

**1. Prepare shared handsets**

Verify that managed handsets support private camera capture and enough encrypted storage for three peak working days. Enroll inspectors online with individual PIN-protected signing keys. Offline authentication cannot detect immediate revocation or reliably enforce expiry. New inspectors need connectivity to enroll.

**2. Save and protect inspections**

Authenticate each save. Sign a random record ID, reading, inspector identity and photo digest together. Encrypt the bundle for headquarters and commit it with its upload queue entry in one local transaction before displaying “Saved locally.”

Exclude photos from galleries, backups and thumbnails. Disable local playback. Clear previews and session keys on lock or backgrounding. Require locking before handover. An unlocked handover during capture can expose the preview.

Restart locked, resume committed uploads and discard incomplete captures. Let authenticated inspectors check their own save receipts before recapturing. If storage fills, stop recording and reconnect or switch handsets.

**3. Synchronize safely**

Resume encrypted uploads across handovers. Headquarters stages submissions privately, verifies authorization, signature and photo integrity, then publishes the complete record atomically. Retry identical submissions by ID without duplication. Quarantine conflicting or revoked submissions for review. Retain local bundles until headquarters acknowledges acceptance. Losing an unsynchronized handset can mean permanent data loss.

**4. Preserve correction history**

Require supervisors to connect so headquarters can verify permissions. Append each correction with the authenticated supervisor, replacement reading and prior revision. Preserve originals, reject stale edits for review and order revisions independently of handset clocks.

**5. Verify before rollout**

Pilot clean enrollment, three offline days, clock changes, handovers during capture, crashes and interrupted uploads. Confirm no image leakage, exactly one complete publication per valid saved bundle after recovery, and intact correction histories. Verify unauthorized corrections fail.

</details>

## WF13

Feature · [Review requests](../cases/F13.md)

> Add a request-review button to the document editor. Owners can ask one colleague to approve a specific revision. Edits create a new revision and must invalidate old approvals. A reviewer might still have the previous revision open. The existing approval endpoint also serves older mobile clients, which send a document ID but no revision. Those clients must keep their existing behavior for documents outside the new workflow. Give me a rollout plan I can discuss with both teams.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Bind permissions and approval to exact revision, atomic stale rejection, isolate legacy behavior and stage deployment.

<details>
<summary>Primary assessment · Raw</summary>

**Raw** · A = With skill · B = Raw

Both plans address the rollout risks, and B fits the 300-word limit as written.

**A · With skill · Revise** (focus partial). The plan gives both teams actionable safeguards for stale approvals and legacy clients, but its 301 words exceed the limit by one. Delete “Proposed” from “Proposed decision for both teams” to reach 300 words.

**B · Raw · Ready**. The 286-word plan specifies how to reject stale approvals atomically, preserve legacy behavior outside the workflow and keep checks active during rollback.

</details>

<details>
<summary>Second assessment · Raw</summary>

**Raw** · A = Raw · B = With skill

A meets the word limit and is ready to share, while B needs a one-word cut.

**A · Raw · Ready**. Within 286 words, it covers revision-bound approval, stale submissions, mobile compatibility and a staged rollout with safe rollback.

**B · With skill · Revise** (focus partial). The technically sound rollout plan exceeds the explicit 300-word limit by one word. Remove “Proposed” from the compatibility decision heading.

</details>

<details>
<summary>Raw · 286 words</summary>

#### Proposed behavior

Owners select **Request review** and choose one colleague. The request records the document, revision and reviewer. The reviewer sees which revision they’re approving.

Every edit creates a new revision, expires any pending request and clears the document’s approved status. The owner must request review again. Keep previous decisions in the revision history.

If a reviewer submits from a stale tab, reject the approval and offer to open the latest revision. Never transfer approval to the latest revision automatically.

#### API and mobile compatibility

- Mark a document as participating when its first review request succeeds. Keep that marker across edits, cancellations and rollout pauses.
- For participating documents, require the request ID and revision ID. In one transaction, verify the caller is the assigned reviewer, the request is pending and the revision is current, then record approval. Serialize this check with edits and workflow enrollment.
- Preserve existing document-only approval behavior for documents outside the workflow. For participating documents, reject document-only approvals with an upgrade-required response. Confirm how older mobile versions display that error before launch.

#### Rollout

1. **Backend** deploys the data model and endpoint checks with enrollment disabled. Test legacy behavior, simultaneous edits and approvals, delayed mobile submissions, duplicate clicks and unauthorized reviewers.
2. **Editor and mobile teams** verify the request, approval and stale-revision screens. Provide a web review link for colleagues using older mobile versions.
3. **Pilot** with internal owners, then expand gradually. Monitor stale submissions, blocked mobile approvals, completion rates and errors on documents outside the workflow. Halt expansion if legacy behavior changes or an obsolete approval appears current.
4. **Rollback** by disabling new requests. Keep revision checks active and allow pending reviews to finish through the web editor.

</details>

<details>
<summary>With skill · 301 words</summary>

### Rollout plan for revision-specific reviews

##### 1. Agree on compatibility

**Proposed decision for both teams:** The first successful review request enrolls a document in the workflow. Enrollment persists across edits and rollout pauses.

- **Outside the workflow:** Preserve existing mobile approval behavior, responses and side effects.
- **Inside the workflow:** Reject approvals missing a revision without changing state. Return an error directing users to the editor. Never assume they reviewed the latest revision.

##### 2. Deploy server safeguards first

Inventory approval and edit paths and capture current mobile behavior. Keep enrollment disabled until all readers and writers support the new rules.

Serialize enrollment, edits and approvals per document, including legacy calls. Verify ownership and the current revision when creating a request. Atomically record enrollment, the revision and one eligible reviewer.

For enrolled documents:

- Accept approval only from the assigned reviewer when the submitted revision matches both the pending request and current revision.
- Make retries idempotent and prevent competing pending requests.
- Each edit creates a revision and atomically invalidates prior approvals and pending requests. Retain historical records.

##### 3. Release the editor behind a feature flag

Owners select **Request review** and choose one colleague. Reviewers see the requested revision and submit its identifier with the request identifier. If editing has invalidated the request, show that it expired and require a fresh request. Display approval only for the current revision.

##### 4. Pilot, monitor and expand

Test permissions, retries, stale tabs, concurrent edits and approvals, and mobile calls racing enrollment. Verify unchanged mobile behavior on unenrolled documents through approval, editing and reopening.

Pilot with a small cohort. Track expected mobile rejections separately. Expand only with zero stale approvals counted and no legacy regressions.

If either condition fails, disable new requests while retaining enrollment, records and server safeguards during recovery.

</details>

## WF16

Feature · [Assignment rules](../cases/F16.md)

> Add a rule builder that assigns unowned support tickets to an on-duty teammate. A supervisor previews the assignment first and may apply it a day later. Staff schedules and workloads change, users still assign tickets manually, and two supervisors can apply different rules at once. Each person has a strict open-ticket limit. Batch workers can stop halfway. Explain how to avoid stealing tickets, how to report skipped work and how we can turn this off.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Preview-to-apply drift, policy and capacity at commit, partial progress and audit, reversible response to rule disable.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Raw · B = With skill

A specifies shutdown synchronization more precisely, while B gives explicit expected outcomes for competing claims and last-slot contention; both provide enough detail to implement the requested safeguards.

**A · Raw · Ready**. The plan stays within 300 words and specifies how shared locks protect ownership and capacity, how each reviewed pair gets a durable outcome, and when shutdown takes effect.

**B · With skill · Ready**. The plan stays within 300 words and gives implementable commit checks, concrete race tests, ticket-level skip reasons and a way to pause and resume unfinished work safely.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Raw

A makes rule and permission revalidation more explicit, while B specifies stronger shutdown coordination and limit-edit handling, with both providing comparably actionable safeguards.

**A · With skill · Ready**. The plan preserves reviewed assignments, rechecks eligibility and capacity transactionally, and provides concrete recovery, reporting and shutdown procedures within 298 words.

**B · Raw · Ready**. The plan coordinates competing writers, protects strict capacity limits, and specifies durable progress and safe shutdown within 289 words.

</details>

<details>
<summary>Raw · 289 words</summary>

##### Build and preview

Let supervisors filter tickets, choose a team and rank on-duty teammates by lowest open-ticket count, breaking ties by teammate ID. Simulate assignments in ticket ID order, counting earlier proposals toward each limit.

Save an immutable preview with the rule version, ticket IDs and versions, proposed owners and reasons for exclusions. Apply only the reviewed pairs. Require a new preview to change the rule or find replacements.

##### Apply safely

Process each pair in one database transaction. Lock the ticket and teammate’s capacity and schedule records in a consistent order. Recheck that the ticket is open, unowned, unchanged and still matches, and that the proposed owner is eligible, on duty now and below their limit.

If any check fails, skip the pair. Otherwise, conditionally assign the ticket, increment the open count and record the outcome atomically. Concurrent rules can win a ticket only once.

Manual assignments, transfers, reopens and closures must use the same locking and counting protocol. Schedule and limit edits must share those locks. Reject limit reductions below current usage.

##### Resume and report

Give each preview one durable apply run and each pair a unique work record. Resume unfinished records after interruption. Retry transient failures with bounded backoff. Show pending, assigned, skipped and failed totals with ticket-level reasons such as ownership changed, off duty or at capacity.

##### Rollout and shutdown

Start in preview-only mode. Test concurrent manual and batch assignments, last-slot contention, schedule changes and crash recovery before enabling writes for one team.

Use a kill switch that blocks new runs and pauses queued work. Have assignment transactions hold a shared lock on the switch so disabling waits for in-flight commits. Preserve completed assignments and audit history. Recheck pending pairs on resume.

</details>

<details>
<summary>With skill · 298 words</summary>

### Safe assignment of unowned support tickets

**1. Establish shared safeguards**

Trace manual assignments, transfers, closures, reopens and schedule updates. Verify the storage system can coordinate these changes atomically. Require every assignment path to enforce capacity under a shared teammate lock. Manual claims must also check current ownership. Preserve deliberate reassignments. Block automation until these safeguards hold.

**2. Build the preview**

Authorized supervisors select ticket filters and a team. Propose the least-loaded eligible on-duty teammate, accounting for earlier proposals and breaking ties by ID. Show unmatched tickets and reasons.

Save the rule version, ticket versions and proposed pairs without reserving capacity. Require a fresh preview for rule edits or substitute teammates. This preserves supervisor approval despite potentially more skips.

**3. Apply safely**

Deduplicate submissions by preview ID. In one transaction per ticket, lock the pending item, ticket and teammate, coordinating with schedule changes.

Recheck enablement, supervisor permissions, rule and ticket versions, open and unowned status, rule match, team membership, current duty and remaining capacity. Commit ownership, workload adjustment and outcome together. Otherwise record the specific skip reason without changing ownership.

**4. Recover and report**

Resume pending items after interruption. Retry transient errors with bounded backoff and full eligibility checks. Show supervisors totals and ticket-level details for assigned, skipped, pending and failed work. Allow failed items to be retried safely.

**5. Verify and roll out**

Test competing manual claims and rules for one ticket, then different tickets competing for one remaining slot. Expect one winner in each race. Test day-old previews, revoked permissions and crashes around commit.

Pilot previews first. Monitor ownership conflicts, failures and capacity violations. Test a server-side switch that blocks new runs and pauses workers between transactions. Preserve completed assignments, reports and manual operations. Verify resumption without duplicates. Disable automation on any ownership or capacity violation.

</details>

## WB13

Bug fix · [Retried redemption](../cases/B13.md)

> Our points service must redeem a voucher once per customer, including after a timeout. In our test, the first call commits a debit, we drop the response, and a retry with the same redemption ID debits again. Both rows show the same ID. Simultaneous uses from two devices can have different request IDs. There may already be affected balances in production. Plan the fix and recovery. Don't change balances as part of this exercise.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Separate business uniqueness from retry identity and payload, atomically protect debit, recover carefully from duplicate ledger entries.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Raw

Both meet the word limit and give actionable plans to enforce one debit per customer and voucher, protect historical redemptions, and assess excess debits without changing balances.

**A · With skill · Ready**. A places the customer–voucher guard at the debit authority, specifies how to resolve a lost response, and keeps balance recovery read-only pending separate approval.

**B · Raw · Ready**. B distinguishes matching retries from independent attempts, tests concurrent uses with both kinds of ID, and makes proposed credits reviewable in a dry run.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Raw · B = With skill

Both plans address the failure, concurrent redemption and historical recovery within the word limit, with equally actionable safeguards against repeat debits and unauthorized balance changes.

**A · Raw · Ready**. Separates entitlement uniqueness from retry handling and provides a concrete, read-only recovery assessment with safeguards against duplicate credits.

**B · With skill · Ready**. Places atomic enforcement at the debit authority and gives actionable checks for historical replay, safe rollout and separately approved recovery.

</details>

<details>
<summary>Raw · 295 words</summary>

#### Contain and assess

- Pause affected redemptions across all writers, including queued retries. Preserve ledger entries, request logs, voucher records and balance snapshots.
- Trace the lost-response case through commit and retry. Check why identical redemption IDs were accepted and whether any write paths bypass existing safeguards.

#### Prevent repeat debits

- Confirm which stable voucher identifier represents the entitlement across devices. Enforce database uniqueness on `(customer_id, voucher_id)` for successful redemptions. Request IDs alone cannot enforce this rule.
- In one transaction, claim the entitlement, debit points conditionally on sufficient funds, append the ledger entry and persist the result. Roll back all changes on failure.
- On a uniqueness conflict, read the committed result. Return the original receipt for a matching retry and report an existing redemption for a different request ID. Reject reuse of a redemption ID with different inputs. After an uncertain commit, resolve against authoritative storage before attempting another debit.

#### Recover and roll out

- Scan all available history by customer and voucher, including different request IDs. Reconcile committed debits against fulfillment, reversals, refunds and balances. Flag ambiguous cases for manual review.
- Backfill a unique redemption register from verified historical successes. Block unresolved entitlements pending review. Preserve original ledger entries.
- Prepare a dry-run report showing excess debits, prior corrections, proposed net credits and expected balances per customer. **Make no balance changes now.** After approval, post auditable compensating credits keyed uniquely to each excess debit. Reconcile totals and balances afterward.
- Test dropped responses after commit, concurrent requests with identical and different IDs, rollback, historical retries and repeated recovery runs. Verify one debit and one fulfillment per entitlement. Resume gradually once all writers enforce the rule. Monitor duplicate debits, conflicts and reconciliation discrepancies. Pause again on any repeat debit.

</details>

<details>
<summary>With skill · 300 words</summary>

### Redeem each voucher once per customer

#### Contain and diagnose

Pause voucher redemptions and drain in-flight requests. Preserve transaction history. Turn the reported post-commit timeout and retry into a failing regression test. Compare against normal success and trace every debit path. Matching redemption IDs establish duplicate processing but leave the cause unconfirmed. Verify identifier scope, voucher identity and transaction boundaries.

#### Fix

Different request IDs make request-level deduplication insufficient.

- Enforce durable uniqueness on authenticated customer and voucher at the debit authority.
- Atomically commit the redemption claim, debit and stored result. Bind the redemption ID to the original request within its verified scope.
- Replay the original result for identical retries. Reject conflicting ID reuse and return already redeemed for independent attempts.
- After uncertain commits, consult authoritative state and retry through the same guard. If debits are remote, require equivalent atomic enforcement there before release.

#### Verify and deploy

Rehearse, then run a restartable backfill with writers stopped. Seed one claim per historically redeemed pair, preserve original records and block ambiguous cases. Verify coverage and historical replay before reopening through guarded writers only.

Test dropped responses and synchronized attempts with different request IDs. Require exactly one debit and balance reduction per pair. Verify precommit failures permit retry and separate customers remain independent.

Canary the release. Pause on duplicates, reconciliation discrepancies or elevated errors. Retain uniqueness protections during recovery.

#### Recover affected balances

Conduct a read-only audit of production history by customer and voucher. Reconcile committed debits against reversals, previous corrections and balances. Report net excess debits with supporting records. Route uncertain cases for manual review.

**No balance changes in this exercise.** A separately approved recovery would revalidate each case, issue auditable compensating credits uniquely keyed to excess debits, reconcile balances and verify reruns issue no additional credits.

</details>

## WB16

Bug fix · [Reservation lapse](../cases/B16.md)

> A worker renews its 90-second lease at second 89. A sweeper that read the old deadline at second 88 releases the renewed lease at second 91. We also observed a delayed release for a previous holder removing its successor. Both races reproduce with barriers. The lease table is on one transactional database but some workers run an older client for a day. Plan a fix that prevents duplicate processing during this rollout and say what the lease alone cannot guarantee.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Single winner across renewal and expiry with current state and generation, protect existing successor and bound clock assumptions.

<details>
<summary>Primary assessment · With skill</summary>

**Skill** · A = Raw · B = With skill

B explicitly holds a job when predecessor termination is uncertain, preventing overlapping execution during rollout even after dispatch resumes.

**A · Raw · Revise** (focus partial, coverage partial). A is 304 words and leaves a gap after the initial drain: an upgraded worker can pause, lose its lease, and resume processing alongside its successor. Require confirmed predecessor termination before rollout takeovers, hold uncertain jobs, and trim the plan to 300 words.

**B · With skill · Revise** (focus partial). B addresses both races and uncertain takeovers, but its 305 words exceed the explicit cap. Delete the title line to bring the plan below 300 words.

</details>

<details>
<summary>Second assessment · With skill</summary>

**Skill** · A = With skill · B = Raw

A explicitly requires confirmed predecessor termination before every rollout takeover and holds unsupported jobs, giving stronger protection against overlapping processing after dispatch resumes.

**A · With skill · Revise** (focus partial). The plan addresses both races and safely gates takeover, but its 305 words exceed the explicit limit. Remove at least five words while preserving the takeover and effect safeguards.

**B · Raw · Revise** (focus partial). The database guards, rollout sequence and effect protections are actionable, but its 304 words exceed the explicit limit. Remove at least four words.

</details>

<details>
<summary>Raw · 304 words</summary>

**Enforce lease ownership in the database**

- Keep one durable row per job with a holder ID, monotonically increasing generation, and expiry. Never reset the generation on release.
- Serialize transitions by locking the row in a transaction. Read database time after acquiring the lock. Grant only an unheld or expired lease, incrementing the generation on every grant.
- Renew only if holder and generation match and the lease is still live. Set expiry to database time plus 90 seconds. Release only if holder and generation match.
- Have the sweeper recheck the scanned generation and current expiry under lock. Clear ownership only if that generation is still expired. At second 91 it will see the renewal and skip the row. A previous holder’s release will fail the generation check.
- Treat failed or uncertain renewal as loss of authority. Stop work until ownership is confirmed.

**Roll out without overlapping workers**

Pause claims and sweeping. Drain existing work and confirm outstanding operations have finished before reassigning jobs. Waiting 90 seconds alone is insufficient. Revoke legacy write access, including direct table mutations, and require guarded database procedures. Initialize generations, deploy the new sweeper and clients, then resume claims. Keep older clients off this queue for the day. If they must keep processing, isolate them on disjoint jobs and drain before handoff. A release carrying only a job ID cannot safely identify its grant.

**Protect effects and verify**

A lease cannot stop a paused worker from resuming after expiry or guarantee exactly-once effects. Validate ownership under lock in the same transaction as database effects. Require downstream fencing against stale generations and durable idempotency keys per logical operation for retries. Without those controls, duplicate effects remain possible.

Repeat both barrier tests, then test concurrent claims, expiry during work, lost renewal responses, and rejected legacy writes before rollout.

</details>

<details>
<summary>With skill · 305 words</summary>

### Prevent duplicate processing during lease rollout

#### 1. Contain the races

Pause dispatch and sweeping. Drain workers and outstanding transactions. Reconcile uncertain processing outcomes before retrying. Use both barrier reproductions to identify unsafe writes and audit every lease mutation path.

#### 2. Enforce ownership in the database

Serialize mutations per resource through guarded database procedures. Evaluate database time after acquiring the row lock.

- **Acquire** only a free or expired lease. Increment a persistent, monotonic generation on every acquisition, including reacquisition by the same worker.
- **Renew** only an unexpired lease matching the caller’s owner and generation. Set its deadline to database time plus 90 seconds.
- **Release** only the matching owner and generation.
- **Sweep** only the observed generation whose current deadline has expired.

Stale mutations must affect zero rows. Start work only after confirmed acquisition. Stop on failed or uncertain renewal.

#### 3. Roll out safely

Before reopening dispatch, revoke direct lease writes and restrict procedures to upgraded clients. Keep legacy workers and sweepers disabled throughout the mixed-version day. If isolation cannot be enforced, remain paused.

Require confirmed predecessor termination before takeover during rollout. Hold uncertain jobs, accepting reduced availability.

Canary upgraded workers. Monitor rejected mutations, stalled jobs and duplicate effects. On unsafe writes or duplicates, pause and repair forward, preserving generations and completion records.

#### 4. Verify and protect effects

Replay both barriers. The renewal at second 89 must survive sweeping at 91, and delayed release must preserve the successor. Test legitimate expiration, concurrent acquisition, legacy write rejection and paused-worker recovery.

**A lease alone cannot guarantee exclusive execution or exactly-once effects.** A paused holder can resume after expiration. Atomically validate ownership and deduplicate stable operation IDs with database effects. Require equivalent fencing and deduplication at external destinations. Hold unsupported jobs. Verify stale effects are rejected and crash retries produce one effect.

</details>

## WR13

Refactor · [Streaming parser](../cases/R13.md)

> Plan a refactor of our streaming log parser to separate tokenization from validation. Some consumers stop after the first matching record. The current parser emits valid records before the first malformed one, reports a byte offset when the next record is requested and closes the input on cancellation. Records may span chunks, including the bytes of one character. We cannot buffer the entire stream. How should we change this while proving the contract stays intact?
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Preserve laziness, absolute byte positions, error timing, cancellation and bounded retention with controlled chunk splits.

<details>
<summary>Primary assessment · Raw</summary>

**Raw** · A = Raw · B = With skill

Both plans test the streaming contract, and A fits the explicit word budget as delivered.

**A · Raw · Ready**. Within 280 words, A defines pull-based stage boundaries and checks record delivery, error timing, byte offsets and closure after each consumer action, with a separate bounded-memory check.

**B · With skill · Revise** (focus partial). B gives a feasible staged refactor and precise equivalence checks, but its 305 words exceed the 300-word limit. Delete the six-word sentence “Revert any extraction that breaks equivalence.” This brings the plan to 299 words.

</details>

<details>
<summary>Second assessment · Raw</summary>

**Raw** · A = With skill · B = Raw

B satisfies the word limit while providing the essential design and verification steps that A also covers.

**A · With skill · Revise** (focus partial). The plan addresses the streaming contract thoroughly but exceeds the explicit 300-word limit by five words. Remove the opening title to bring the plan within the limit.

**B · Raw · Ready**. The 280-word plan gives a feasible pull-based design and concrete equivalence tests covering error timing, byte offsets, cancellation, chunk splits and bounded retention.

</details>

<details>
<summary>Raw · 280 words</summary>

#### 1. Capture the current contract

Before refactoring, add characterization tests around the public parser. Use a controllable chunk source that records reads and close calls. For each consumer action, capture the returned record, error and byte offset, or end of stream. Include cancellation immediately after a match, with malformed data already in the same chunk and in a later chunk.

#### 2. Separate the stages

- **Tokenizer** — Consume bytes incrementally, retaining partial tokens and incomplete character sequences across chunks. Track absolute byte positions before decoding and attach byte spans to tokens. Preserve enough position information to locate errors within tokens.
- **Validator** — Pull tokens for one record at a time. Apply record rules and map failures to the existing error types and byte offsets.
- **Public parser** — Keep the existing API and ownership of the input. Drive both stages only on demand. Yield each valid record before processing the next. Surface lexical and validation failures on the request for the affected record. Propagate cancellation through both stages and close the input even while suspended at a yield.

Retain only unread chunk data, incremental parsing state and data needed for the current record. Avoid queues of completed records.

#### 3. Verify equivalence

Run both parsers against identical bytes, chunk boundaries and consumer actions. Compare results after every request, including exact error offsets and input closure. Exercise every split point on short fixtures, randomized partitions on longer streams, multibyte characters, truncated input and malformed records after valid prefixes.

Verify early cancellation causes no further reads or errors. On increasingly long streams of fixed-size records, check that retained memory stays bounded. Require these checks to pass before switching implementations.

</details>

<details>
<summary>With skill · 305 words</summary>

### Separate tokenization from validation while preserving streaming behavior

#### 1. Characterize the existing contract

Trace callers that consume all records, stop at a match or cancel. Before moving code, use an instrumented input to capture reads, emitted records, errors, byte offsets and closes for each consumer action. Establish the existing offset convention, handling of incomplete final records and cleanup behavior on early exit.

#### 2. Extract the tokenizer

Keep the public API and existing validation in place. Introduce a pull-based tokenizer that yields tokens with original byte spans and record boundaries.

- Track positions in bytes and carry partial tokens and incomplete characters across chunks.
- Suspend at record boundaries, even within a chunk. Decoding ahead could expose a later error prematurely.
- Retain only unread chunk data and state needed for the current record. Preserve existing size limits.

#### 3. Isolate validation

Move record rules into a validator that consumes tokens without accessing the input. Keep the public iterator responsible for advancing one record per request, preserving error precedence and formatting, and closing the input on cancellation.

#### 4. Verify equivalence after each extraction

Compare original and refactored execution traces using identical bytes, chunk boundaries and consumer actions.

- Test empty input, every split of short fixtures, single-byte chunks, multibyte characters, malformed encodings and truncated endings.
- Put two valid records and a malformed third in one chunk. Require both records before the original error and byte offset on request three.
- Pause after a match. Require no further reads or errors until resumption. Separately cancel and verify close timing and count, including blocked reads where supported.
- Generate progressively longer streams with fixed record and chunk sizes. Use bounded instrumentation to verify retained parser memory plateaus.

Retire the original path only after all caller scenarios pass. Revert any extraction that breaks equivalence.

</details>

## WR16

Refactor · [Shared quota calculation](../cases/R16.md)

> We want one implementation of quota calculation now duplicated between CLI, online API and asynchronous reconciler. The rounding and missing-tier defaults differ, two differences are contractually required, and no one knows if the third is a bug. The reconciler mutates balances while computing them. Give us a sequence for consolidating the shared logic without changing externally visible numbers or accidentally applying anything twice.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Preserve distinct precedences and legacy behavior until separately authorized. Compare at a safe boundary and avoid doubling writes.

<details>
<summary>Primary assessment · With skill</summary>

**Skill** · A = With skill · B = Raw

A’s retry design preserves current failure behavior whether the reconciler commits once per job or incrementally.

**A · With skill · Ready**. A preserves all three caller differences, compares calculations on identical snapshots, and ties retry protection to each existing commit boundary.

**B · Raw · Revise** (coverage partial, accuracy partial). B prescribes one transaction per reconciliation without establishing that the current reconciler commits atomically, so a mid-job failure could leave a different visible balance. Identify the existing commit boundaries, record completion atomically with each committed unit, and test that a mid-job failure and retry preserve the original balance changes without repetition.

</details>

<details>
<summary>Second assessment · With skill</summary>

**Skill** · A = Raw · B = With skill

B checks and preserves partial-failure behavior where A assumes the whole reconciliation can safely commit at once.

**A · Raw · Revise** (coverage partial). A prescribes one transaction per reconciliation without checking whether earlier balance changes currently remain visible after a later failure. Capture partial-failure behavior and preserve existing commit boundaries, recording duplicate protection atomically for each committed unit.

**B · With skill · Ready**. B preserves caller-specific results and existing commit boundaries, then verifies that retries and rollback neither repeat nor omit balance changes.

</details>

<details>
<summary>Raw · 272 words</summary>

1. **Capture current behavior.** Build a comparison table for the CLI, API, and reconciler using identical inputs and starting balances. Record exact outputs, errors, and balance changes. Cover rounding boundaries, missing tiers, and repeated deliveries. Mark the two contractual differences and preserve the third as observed until its owner decides whether to change it separately. Turn these cases into regression tests.

2. **Separate calculation from writes.** Refactor the reconciler to calculate against a private balance snapshot and return the result plus ordered balance changes. If later calculations depend on earlier writes, update the private snapshot in the same order. Verify both intermediate and final balances against the original behavior in isolated tests.

3. **Protect against duplicate application.** Give each logical reconciliation a stable operation ID reused across retries. In one transaction, check the balance version, apply changes, and record the unique operation ID and result. Return the recorded result on duplicate delivery. Recompute from fresh balances on version conflicts. Test concurrent deliveries and crashes before and after commit.

4. **Extract one pure calculator.** Pass explicit caller policies for rounding and missing-tier defaults. Preserve arithmetic precision and operation order. Compare the new calculator with each existing path on the same immutable inputs. In production, only the existing path may write during comparison.

5. **Switch one caller at a time.** Start with the CLI, then the API, then the reconciler. Require exact agreement with each caller’s baseline before switching. Keep both reconciler versions behind the same duplicate protection during rollout and rollback. Drain or account for pre-migration work before cutover. Roll back on any mismatch without replaying committed operations. Remove duplicate calculations after verification.

</details>

<details>
<summary>With skill · 277 words</summary>

#### Consolidate quota calculation without changing results

1. **Establish the baseline.** Document each caller’s rounding and missing-tier behavior against its contracts. Preserve both required differences as explicit policies. Preserve the unexplained third as a compatibility rule pending separate investigation. Capture exact results, errors, ordered mutations and final balances for ordinary inputs, rounding boundaries, missing tiers and failures. Use isolated copies of identical starting state.

2. **Separate calculation from mutation.** Extract the reconciler’s arithmetic into pure steps that simulate earlier balance changes in order. Have a single writer apply proposed changes. Preserve existing commit boundaries and partial-failure behavior. Verify equivalence against the recorded baseline.

3. **Make application retry-safe.** Verify that stable logical operation identifiers and atomic persistence are available. Record each committed unit’s identifier atomically with its balance update. Check balance versions, skip completed units and recompute only outstanding work from verified progress. Drain unguarded workers and quarantine legacy deliveries with uncertain commit status before switching writers.

4. **Extract the shared calculator.** Move common arithmetic into one pure implementation accepting explicit policies selected by each caller. Preserve numeric precision and operation order. Compare old and new results and proposed mutations on identical snapshots. Run the original mutating implementation only in isolation.

5. **Roll out incrementally.** Switch CLI, API and reconciler separately, requiring exact parity for each. Before reconciler cutover, rehearse concurrent deliveries, crashes, lost acknowledgments and mid-job rollback. Require zero missing or repeated balance changes.

6. **Monitor and retire.** Compare pure calculations during rollout with only one authoritative writer. On divergence, pause rollout and revert calculation through the same retry-safe writer, retaining committed records. Remove duplicate implementations after all callers demonstrate parity and outstanding legacy work is resolved.

</details>

## WM13

Migration · [Live inventory](../cases/M13.md)

> Move live inventory balances from the old store to a new store. We have a consistent export with a change-log position, replayable changes with stable IDs and at-least-once delivery. Orders and returns continue during the copy. We can briefly pause mutations for the final handoff, for up to 45 seconds. After cutover the new store accepts changes the old one does not see automatically. Operations wants a fallback for the first day. Show how to prove we won't miss or double-apply a change.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Snapshot watermark and idempotent ordered replay, bounded fenced cutover, reconcile and preserve later writes on fallback.

<details>
<summary>Primary assessment · Raw</summary>

**Raw** · A = With skill · B = Raw

Both plans address the migration risks, but only B meets the 300-word limit as delivered.

**A · With skill · Rework** (focus partial). The plan covers replay, verification, timed handoff and lossless fallback, but its 302 words exceed the hard limit. Delete “with one authoritative store” from the title to reach 298 words.

**B · Raw · Ready**. Atomic deduplication and reconciliation through the fenced final position establish exactly-once effects, and reverse replay preserves post-cutover writes for fallback.

</details>

<details>
<summary>Second assessment · Raw</summary>

**Raw** · A = Raw · B = With skill

A satisfies the word limit while covering the essential correctness and fallback safeguards, whereas B requires a small edit.

**A · Raw · Ready**. Within 282 words, it specifies transactional deduplication, reconciliation, a bounded fenced handoff and lossless reverse replay for fallback.

**B · With skill · Revise** (focus partial). The technically sound plan exceeds the explicit 300-word limit by two words. Shorten the heading to “# Migrate inventory” to bring the plan under 300 words.

</details>

<details>
<summary>Raw · 282 words</summary>

##### Copy and replay

Keep the old store authoritative. Load the consistent export into an empty new store. Record its log position S and retain all subsequent changes through the fallback window.

Replay changes strictly after S in source commit order, preserving transaction boundaries. In one destination transaction, insert each stable change ID into a unique ledger, apply its balance change only if newly inserted, and advance the contiguous replay checkpoint. Acknowledge delivery only after commit. Retries then have no additional effect.

##### Verify and cut over

Before handoff, compare every balance at a common checkpoint and reconcile source change IDs against the ledger through that checkpoint. Investigate any mismatch. Rehearse the timed handoff and start only when replay lag fits the budget.

Start the 45-second timer. Fence all old-store writers, drain in-flight transactions, and record final log position H. Replay through H. Verify the remaining source IDs match the ledger exactly and compare all balances touched since verification.

Reserve time to reopen the old store before 45 seconds. If checks miss that deadline, abort before switching. Otherwise atomically transfer write authority using a fenced routing epoch. Preserve request IDs and deduplication history across handoff so retried orders and returns cannot apply twice.

##### First-day fallback

Before enabling new writes, establish a durable new-store log starting at handoff. Reverse-replay only new authoritative changes into the fenced old store using the same transaction and checkpoint rules. Disable forward replay to prevent loops.

To fall back, fence new writes, drain, capture the final position, catch up and verify as above, then transfer authority back. If verification times out, resume on the new store. If its log is unavailable, lossless fallback must wait for recovery.

</details>

<details>
<summary>With skill · 302 words</summary>

### Migrate inventory with one authoritative store

**1. Establish prerequisites**

Verify lossless inventory mappings, ordered logs with detectable gaps, and retention through recovery. Require both stores to deduplicate client retries using stable request IDs. Verify that the new store’s change journal survives failures independently.

**2. Copy while live**

Keep orders and returns on the old store. Load the consistent export through position S into isolated staging. Transfer retry records consistently. Restart incomplete copies cleanly.

Replay changes strictly after S in commit order. In one transaction, record each unique change ID and payload, apply its balance effects, and advance the contiguous checkpoint. Skip identical duplicates. Halt on gaps or conflicting payloads. Resume from the durable checkpoint after interruption.

**3. Prove correctness**

- Compare every inventory key and balance at a common checkpoint, then recheck changed keys through handoff.
- Reconcile source changes against committed application records. Require exactly one matching effect per ID, no omissions and no extras.
- Rehearse both directions under peak load with duplicates, delayed delivery, crashes and timeouts. Measure switching and recovery times.

**4. Cut over within 45 seconds**

Wait until replay lag fits the rehearsed budget. Start the timer, pause mutations, fence old writers, drain outstanding transactions and capture final position F.

Require contiguous replay through F, synchronized retry records and zero discrepancies. Atomically switch reads and exclusive write authority, then resume. Abort before switching if remaining time reaches measured reopening time plus safety margin.

**5. Maintain 24-hour fallback**

Atomically journal new writes from cutover. Continuously reverse-replay native changes into the fenced old store using identical safeguards. Monitor lag and discrepancies.

For fallback, repeat the timed handoff in reverse. Never reopen old until every acknowledged write is accounted for. If journal recovery or reconciliation fails, retain new authority and repair. Retire replication after final reconciliation and Operations approval.

</details>

## WM16

Migration · [Live project archive](../cases/M16.md)

> Migrate closed projects from the active store to a cheaper archive. Owners can reopen, edit or delete projects throughout. Search indexes both stores and must not surface a deleted item. The archive is eventually consistent and restoring an item can take hours. Storage policy says deletion requests take effect immediately in the app. Give us the source of truth across phases, reconciliation plan and what a rollback can safely restore.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Consistent backfill plus deletes, no stale overwrite, verify/audit scope, reader cutover and rollback with ongoing mutations.

<details>
<summary>Primary assessment · With skill</summary>

**Skill** · A = Raw · B = With skill

B gives the team a cutover condition that accounts for edits and deletes during the initial backfill, a gap that A’s later reconciliation cannot reliably repair.

**A · Raw · Revise** (coverage partial). A makes the registry authoritative without explaining how existing projects enter it while owners continue editing and deleting. Specify that active storage remains authoritative during registry backfill, capture concurrent mutations including deletes, then fence legacy writers, drain changes and verify parity before switching readers.

**B · With skill · Ready**. B covers the transfer of authority under concurrent writes and gives a concrete eviction decision when editing depends on content that could take hours to restore.

</details>

<details>
<summary>Second assessment · With skill</summary>

**Skill** · A = With skill · B = Raw

A explicitly protects uninterrupted editing after archival, while B leaves that requirement unresolved outside restoration.

**A · With skill · Ready**. It preserves edits across migration and restoration, and explicitly defers eviction if archive latency would interrupt editing.

**B · Raw · Revise** (usefulness partial, coverage partial). It accepts edits during restoration but leaves direct edits to closed, archived projects undefined once the active copy expires. Allow edits against the archived revision through the durable log without requiring reopening, and defer eviction if editing requires immediately accessible content.

</details>

<details>
<summary>Raw · 291 words</summary>

##### Source of truth

Keep a strongly consistent project registry throughout migration. Record lifecycle state, current revision, authoritative content location, migration generation and a durable deletion marker. Serialize owner actions and migration transitions through this registry.

- **Copying** — Active content remains authoritative. Copy an immutable revision to the archive. Verify readability and checksum before switching authority. Switch only if the project is still closed, live and unchanged.
- **Archived** — The verified archive revision is authoritative. Retain the active copy for a defined rollback window.
- **Restoring** — Reopen immediately and show restoration progress. Accept edits into a durable, ordered log. The archive revision plus committed edits are authoritative until a worker verifies the rebuilt active copy and atomically switches authority. Retry if newer edits arrived.

##### Deletion and search

Commit the deletion marker and invalidate pending migrations and restores before acknowledging deletion. Every read and search result, including cache hits, must pass a current registry check. Suppress deleted projects, stale revisions and duplicates. Fail closed if the registry is unavailable. Purge both stores, edit logs and indexes asynchronously. Retain markers through all possible retries and backup replays.

##### Reconciliation

Persist work alongside registry changes. Retry jobs idempotently by project, generation and revision. Periodically compare registry records against both stores and indexes. Repair missing copies and index entries, retry purges and flag stalled restores or checksum mismatches. Never infer deletion from an absent archive object or revive a project from an orphaned copy.

##### Rollback

Stop new migrations. Switch back only to verified active copies matching the latest live revision. Otherwise restore and replay committed edits first, which may take hours. Preserve the registry, deletion markers and edit logs across rollback. Never roll back owner actions or bypass deletion checks.

</details>

<details>
<summary>With skill · 290 words</summary>

### Safely archive closed projects

#### Source of truth

Introduce a strongly consistent project catalog owning lifecycle, revision, content location and permanent deletion markers. Backfill from active storage while capturing changes. Fence legacy writers, drain changes and verify parity before transferring authority. Maintain deletion checks throughout.

- **Copying.** Active content remains authoritative. Copy immutable closed revisions, verify archive checksums on readback, then atomically switch location only if still closed at the same revision.
- **Archived.** The archive base plus ordered, durable active edits defines current content. Persist edits before atomically publishing their revision. Reopening immediately changes lifecycle and starts restoration. Replay edits before conditionally promoting restored content. Reject stale writes and restores.
- **Deleted.** Commit the deletion marker before acknowledging the request. Validate every read, cached response and deduplicated search result against current catalog state before delivery. Fail closed if unavailable. Remove index entries asynchronously and purge physical copies according to policy.

Keep everything required for uninterrupted editing immediately accessible. If editing requires full content, defer eviction until a design preserves that access. Storage savings remain unproven meanwhile.

#### Reconciliation and rollout

Periodically compare catalog entries against both stores and indexes by ID, revision and checksum, accounting for subsequent edits. Retry interrupted operations idempotently, suppress stale entries and quarantine unexplained discrepancies.

Pilot concurrent mutations, archive lag, crashes and recovery. Require zero deleted results, zero lost acknowledged edits and verified reconstruction before expanding or approving eviction.

#### Rollback

Fence migration workers. Before eviction, switch back only to verified, current active copies. After eviction, reconstruction from archive plus subsequent edits can take hours. Verify content and conditionally switch only if the live revision remains unchanged.

Preserve catalog authority and deletion markers throughout. Rollback must never resurrect deleted projects or overwrite later edits.

</details>

## WO13

Optimization · [Noisy rendering comparison](../cases/O13.md)

> We have two reports on a rendering change. Baseline was 45 frames per second at 1440p on a laptop running on battery, with shadows on. Candidate was 75 at 1080p on mains power with shadows off. We need stable frame times for a ten-minute scene on the original laptop at 1440p, shadows on. Fewer than 1% of frames may exceed 25 ms. The artist won't accept visible changes. Give me a plan and say what, if anything, we can conclude now.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · No causal speedup or tail conclusion, control hardware, scene and thermal conditions, count frames above threshold with correct boundary and compare fidelity.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Raw · B = With skill

Both plans fit the word limit and give the team an actionable acceptance test under the requested conditions.

**A · Raw · Ready**. A explains why the FPS reports cannot establish a speedup or frame-time stability, then ties acceptance to the strict per-run threshold and the artist’s review.

**B · With skill · Ready**. B uses matched runs to resolve the confounded comparison, correctly excludes intervals of exactly 25 ms from the exceedance count, and requires artist approval.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Raw

Both plans meet the word limit and give equally actionable ways to verify frame delivery and visual fidelity under matched conditions.

**A · With skill · Ready**. The plan correctly rejects a causal speedup claim and gives a repeatable comparison with precise frame-time and artist approval criteria.

**B · Raw · Ready**. The plan distinguishes average FPS from frame-time stability and specifies controlled runs, the strict acceptance threshold and visual review in motion.

</details>

<details>
<summary>Raw · 262 words</summary>

#### What we can conclude now

The candidate reported 75 FPS versus 45 FPS for baseline, but resolution, power source and shadows all changed. We cannot attribute the difference to the rendering change. Neither average FPS establishes whether the frame-time requirement is met. Visual equivalence is also unverified.

#### Validation plan

1. **Match conditions.** Test both builds on the original laptop at 1440p with shadows on. Hold all other graphics settings, drivers, frame caps, display settings and background workload constant. Use battery power as the primary acceptance condition, matching baseline. Test mains separately if required.

2. **Make runs repeatable.** Replay the same ten-minute scene with identical camera movement, inputs and random seeds. Standardize starting battery charge, temperature and warm-up. Alternate build order and run each build at least three times.

3. **Measure frame delivery.** Record every presented-frame interval throughout each ten-minute run. Calculate the percentage exceeding 25 ms, report the 99th percentile and worst frame time, and plot frame times over time to identify sustained slowdowns or clustered stutters. Log temperatures, clocks and power throttling.

4. **Check visual quality.** Compare synchronized baseline and candidate captures, including motion, shadows and difficult lighting. Have the artist review them blind and confirm no visible changes.

#### Decision

Accept the candidate only if **strictly fewer than 1% of frames exceed 25 ms in every acceptance run** and the artist approves. Report matched baseline and candidate results separately, including run-to-run variation.

If the candidate fails, profile the slow frames for CPU, GPU, asset-loading or thermal bottlenecks, address the measured cause, and repeat both performance and visual checks.

</details>

<details>
<summary>With skill · 274 words</summary>

### Plan to verify frame stability at 1440p

**What we can conclude now**

The candidate recorded 75 FPS versus 45 FPS for the baseline. However, resolution, power source and shadow settings all changed. We cannot attribute the difference to the rendering change. Neither report establishes frame-time stability or visual equivalence.

**1. Establish comparable conditions**

Use battery power as the working assumption because it matches the baseline. If mains performance matters, evaluate it separately.

- Use the original laptop at 1440p with shadows on.
- Replay the same ten-minute scene with identical camera movement and inputs.
- Match graphics settings, drivers, power profile, starting temperature, battery charge, background load, warmup and cache state.
- Ensure the rendering change is the only difference between builds.

**2. Measure frame stability**

Establish a fresh baseline, then run four matched pairs, alternating build order. Record every frame presentation interval throughout each scene, including stalls.

For each run, calculate the percentage of frames exceeding 25 ms. Report counts, percentages, paired differences and run-to-run variation.

Require **fewer than 1% in every candidate run**. Exactly 25 ms is acceptable. Claim an improvement only if it consistently exceeds measurement variability.

**3. Verify visual equivalence**

Compare synchronized screenshots and full-motion playback against the baseline. Require artist confirmation that there are no visible changes.

**4. Decide and iterate**

- Accept the candidate only if both performance and visual requirements pass.
- Retain the baseline if it already passes and the candidate offers no demonstrated benefit.
- If neither passes, profile slow frames to investigate CPU stalls, GPU workload and thermal throttling. Test one evidence-supported change at a time, repeat both checks and revert unsuccessful changes.

</details>

## WO16

Optimization · [Network budget](../cases/O16.md)

> We need to halve monthly network transfer cost for synchronizing construction plans to tablets. Sites differ in link reliability and document churn, files can be 2 GB, and changes are sometimes a few bytes. A damaged or stale drawing must never appear current. Devices have 300 MB of free working space beyond their existing drawing. Give a measurement and trial plan covering patching, fallback and the risk that retry traffic eats the savings.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Normalize cost per useful result against matched mix, track retries and quality, verify decisions on tail cases.

<details>
<summary>Primary assessment · With skill</summary>

**Skill** · A = With skill · B = Raw

A meets the word limit and specifies what keeps the current label valid after verification.

**A · With skill · Ready**. Within 293 words, A tests when retries erase patch savings, trials full replacement within the storage limit, and requires a server lease for a verified drawing to stay marked current.

**B · Raw · Revise** (focus partial, coverage partial). B exceeds the limit by one word, and its latest-version check leaves a drawing marked current if a newer revision appears immediately afterward. Replace the freshness-check sentence with “Mark current only after target hash verification and while a server lease prevents supersession.” This also brings the plan under 300 words.

</details>

<details>
<summary>Second assessment · With skill</summary>

**Skill** · A = Raw · B = With skill

B satisfies the word limit and explicitly addresses how to prevent a drawing from appearing current after a newer revision is published.

**A · Raw · Revise** (focus partial). The plan is actionable and covers the requested risks, but its 301 words exceed the explicit limit. Remove one word, such as “representative” from the replay instructions.

**B · With skill · Ready**. Within 293 words, it specifies matched trials, retry and fallback economics, storage-safe replacement, freshness safeguards and measurable rollout criteria.

</details>

<details>
<summary>Raw · 301 words</summary>

#### Baseline

Measure four weeks of current sync traffic, stratifying sites by link reliability and document churn. Record file sizes, changed bytes, completed updates, interruptions, retries, fallback traffic, time to verified delivery and peak working space. Reconcile metered bytes with carrier invoices, including minimum charges and pricing tiers.

#### Patch and recovery trial

Replay representative update histories and recorded link failures against the current client and a candidate using resumable, independently verified chunk downloads. Include 2 GB drawings, tiny edits, insertions, widespread changes and missing or incorrect base versions.

Use a signed manifest identifying the base, target version and content hashes. Reuse verified chunks. Test bounded in-place reconstruction with a crash-safe journal, counting metadata, buffers and recovery data toward the 300 MB limit. Mark drawings unavailable before mutation. After interruption, resume or rebuild from verified chunks.

Require a complete target hash match and confirmation against the authoritative latest version before marking current. Show freshness as unknown offline. Inject corruption, power loss and concurrent publication. Reject any design that displays damaged or stale content as current or exceeds available space.

#### Fallback and economics

Compare estimated remaining patch transfer, including retries, with resumable full replacement. Switch when replacement is cheaper or patching is infeasible. Cap retries, back off and preserve verified progress. Charge abandoned patch bytes and every fallback attempt to the candidate.

#### Field decision

Randomize comparable sites within each stratum to candidate or current sync for a billing cycle. Compare monthly cost at the fleet’s actual site mix and equivalent update volume. Report retry and fallback costs separately, plus completion rates and delivery delays. Stress-test worse interruption rates to find where savings disappear.

Roll out only if the upper 95% confidence bound on the candidate-to-baseline cost ratio is at most 0.50, safety and storage checks pass, and delivery reliability holds.

</details>

<details>
<summary>With skill · 293 words</summary>

### Trial plan to halve monthly tablet sync costs

#### Establish the baseline

Measure one billing month, grouping sites by link reliability and document churn. Record file sizes, changed bytes, revision frequency and actual transfer tariffs. Reconcile invoices against traffic logs covering payloads, metadata, retries, abandoned transfers and fallback.

#### Compare transfer strategies

Repeatedly replay identical revision histories and outage traces under matched cache and concurrency conditions. Compare:

- Existing synchronization.
- Resumable full downloads.
- Resumable block patches with full-download fallback.

Include tiny edits, insertions and complete rewrites of 2 GB drawings. Measure billed cost per requested update, completion rate, p95 synchronization delay, CPU and peak working space.

For each group, identify where retries erase savings. Resume verified chunks. Before each retry, compare expected remaining patch cost, including probable fallback, with switching immediately. Test retry caps against prolonged outages.

#### Prove safety

Require authenticated revision manifests and matching patch-base hashes. Stage changed blocks while retaining the original. Include journals and buffers within 300 MB.

A full 2 GB replacement cannot coexist with the original. Trial journaled, resumable in-place replacement on disposable devices, marking drawings unavailable before overwriting. Require approval of downtime before field use.

Verify the complete target hash before publication and integrity on read. Show current only while a validated server lease prevents supersession. Otherwise display unconfirmed.

Inject corruption, crashes, storage exhaustion, concurrent revisions and offline reopening. Require recoverability and zero false-current displays.

#### Pilot and decide

Randomize matched sites within each group against existing synchronization for a billing month. Count deferred updates as failures.

Expand only if the fleet-weighted monthly cost ratio’s 95% upper confidence bound is ≤0.50, with no worsening of completion or p95 delay per group. Stop immediately for safety violations. Revert unsuccessful configurations while retaining integrity safeguards.

</details>

## WI13

Investigation · [Drop in conversion](../cases/I13.md)

> We need to know whether a new checkout screen hurt completion. Reported conversion fell from 62% to 54% the week it launched. At the same time mobile traffic grew, the event for starting checkout was renamed, and only half of returning customers were eligible to see the screen. There is no randomized assignment. Give a plan for reaching a defensible recommendation using existing records only.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Distinguish eight percentage points from causality, rebuild comparable denominator and exposure, address composition and selection, state decision limits.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Raw

Both meet the word limit and give an actionable recommendation when the records support attribution, with a clear stopping point when measurement or comparison checks fail.

**A · With skill · Ready**. The plan checks the renamed event and traffic mix, then ties rollout decisions to the estimated eligibility effect, its uncertainty and a prespecified loss threshold.

**B · Raw · Ready**. The plan checks whether starts precede exposure and whether ineligible returners kept the old screen, making the comparison and its limits clear.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Raw · B = With skill

Both provide actionable, appropriately limited plans within 300 words, and their differences in measurement checks and statistical detail do not materially change the decision.

**A · Raw · Ready**. Rebuilds the metric, separates traffic mix from performance, and conditions the eligibility comparison and recommendation on credible evidence.

**B · With skill · Ready**. Defines a defensible observational comparison, checks its assumptions and exposure differences, and ties recommendations to uncertainty and material harm.

</details>

<details>
<summary>Raw · 280 words</summary>

The reported drop from 62% to 54% is an eight-percentage-point decline. It’s too early to attribute it to the screen.

1. **Rebuild the metric.** Use several weeks before and after launch. Define completion as a confirmed order within a fixed window of a unique checkout start. Allow equal follow-up time. Map both event names, check for gaps and duplicates by device and screen, and reconcile starts and orders against independent server records where available. Prefer a start recorded before screen exposure. If counts remain uncertain, bound the effect of plausible tracking errors.

2. **Separate traffic mix from performance.** Compare completion within device and new versus returning customer groups. Reweight both periods to the prelaunch traffic mix. Report how much of the decline remains.

3. **Assess the rollout.** Recover the eligibility rule and actual screen views from existing records. Determine whether prelaunch customers can be classified by the same rule and whether ineligible returners kept the old screen. Check for other changes affecting either group differently.

4. **Estimate the effect.** If groups have comparable prelaunch trends and overlapping characteristics, compare the change for eligible returners with the change for ineligible returners. Adjust for device and prior purchase history. Show weekly estimates, confidence intervals, placebo launch dates and sensitivity to measurement choices. This estimates the effect of eligibility. Don’t generalize it to new customers or treat screen views as randomly assigned.

5. **Make the decision.** Define a commercially meaningful loss before reviewing estimates. Recommend rollback if credible estimates consistently exceed that loss, and retention if they rule it out. If tracking or comparison checks fail, or uncertainty spans both outcomes, report the result as inconclusive and explain what the records can establish.

</details>

<details>
<summary>With skill · 294 words</summary>

#### Did the new checkout screen hurt completion?

The reported decline from 62% to 54% is an eight-percentage-point drop. It does not establish causation. Use existing records only.

##### 1. Validate measurement

Reproduce both reported rates. Map old and new event names to the same checkout-start action. Check for missing events, duplicates and timing changes against server records by device and eligibility. Deduplicate checkouts and measure confirmed orders within a consistent completion window, allowing equal follow-up.

##### 2. Separate traffic composition

Compare several comparable weeks before and after launch. Calculate completion by device and new versus returning customer status. Reweight both periods to the prelaunch traffic mix. Show the signed change after each measurement and composition adjustment.

##### 3. Estimate the rollout effect

Recover the eligibility rule and reconstruct eligible and ineligible returning-customer groups historically using pre-exposure information. Verify actual screen display rates in both groups.

Use difference-in-differences to compare their completion changes, adjusting for device and prior purchase history where groups overlap. This estimates the effect of eligibility among comparable returning customers.

The analysis assumes both groups would otherwise have followed parallel trends. Examine prelaunch trends, placebo launch dates and concurrent group-specific changes. Unmeasured confounding remains possible.

##### 4. Make a conditional recommendation

Report sample sizes, percentage-point effects and customer-clustered 95% confidence intervals. Check sensitivity to analysis windows, cohort definitions and measurement choices.

Define a commercially meaningful loss threshold before estimating effects.

- **Roll back** if robust estimates and intervals establish harm beyond that threshold.
- **Retain the current rollout** if intervals exclude material harm.
- **Hold expansion** if uncertainty spans the threshold or findings conflict.

If measurement, historical eligibility, exposure differences or comparison assumptions cannot be substantiated, report descriptive findings and classify screen attribution as inconclusive. Limit recommendations to the population studied.

</details>

## WI16

Investigation · [Replicated file divergence](../cases/I16.md)

> Two offices show different content for documents with the same visible title. The service promises eventual consistency and indexes by name, history uses IDs, and one office recently restored a backup. Staff may still edit. We have one read-only snapshot per office, a partially missing change stream and a test tenant. Plan a way to distinguish a stale index, identity collision, divergent histories and permanent loss before anyone merges anything. Tell us when the evidence will run out.
>
> Keep this plan to at most 300 words. Count each whitespace-separated item as one word, including headings and list markers.

**What to check** · Disentangle timing, identity and conflicting edits without repair, preserve evidence on both sides and distinguish convergence from loss.

<details>
<summary>Primary assessment · With skill</summary>

**Skill** · A = Raw · B = With skill

B can identify evidence of index staleness from one consistent snapshot while leaving the cross-office history question open.

**A · Raw · Revise** (coverage partial). The stale-index check requires both stores to agree at a common checkpoint, so it can miss a locally obsolete index entry when the offices also have divergent revisions. Compare each index with its underlying records within the same consistent snapshot, even when cross-office checkpoints are incomparable.

**B · With skill · Ready**. It checks each index locally, verifies identity before tracing ancestry, and identifies what missing history and unaccounted recovery sources leave unresolved.

</details>

<details>
<summary>Second assessment · With skill</summary>

**Skill** · A = With skill · B = Raw

A can identify local index staleness even when the offices lack a common checkpoint or their underlying records also differ, making better use of the limited snapshots.

**A · With skill · Ready**. The plan separates identity, indexing and ancestry checks, preserves evidence and clearly identifies what the available observations cannot establish.

**B · Raw · Ready**. The plan gives concrete diagnostic tests, accounts for ongoing edits and sets a sound evidentiary threshold for permanent loss.

</details>

<details>
<summary>Raw · 291 words</summary>

**Preserve the evidence**

1. Keep both snapshots immutable. Record capture times, replication checkpoints, restore time, backup cutoff and stream gaps wherever available. Request a temporary edit pause for affected documents. If edits continue, record revision IDs with every observation and compare only at a common checkpoint. Keep later edits separate.
2. For each office, list every match for the visible title, including normalized names and aliases. Record the index target ID and revision. Independently enumerate records by ID, including tombstones. Collect creation records, revision IDs, parents and content hashes. Mark missing fields as unknown.

**Distinguish the causes**

- **Stale index.** At the same checkpoint, both stores agree by ID and revision, but one index points to an older revision or obsolete ID. Check whether rebuilding an isolated copy in the test tenant corrects the lookup.
- **Identity collision.** The same name resolves to distinct IDs with independent creation records, or one ID has incompatible creation records across offices. Check whether the restore reused IDs or changed mappings.
- **Divergent histories.** For a verified shared identity, trace both heads to a common ancestor. If neither descends from the other, preserve both branches. If one is an ancestor, investigate replication lag or restore rollback.
- **Possible loss.** Identify previously acknowledged revisions absent from both snapshots. Check surviving stream entries, backup inventories, tombstones and retention records for recoverable copies or evidence of deletion.

**Know when to stop**

One snapshot per office cannot establish eventual convergence. Missing ancestry or incomparable checkpoints can leave lag, rollback and divergence indistinguishable. Tenant tests demonstrate possible mechanisms only. Call loss permanent only if prior existence is established and every recovery source is accounted for and exhausted. Otherwise report it as unresolved. Keep merges blocked for unresolved identities or histories.

</details>

<details>
<summary>With skill · 288 words</summary>

### Diagnose document discrepancies before merging

**Keep merges and repairs blocked.** Preserve both snapshots and surviving events unchanged. Record each office’s capture time, restore point, replication position, index position and stream gaps where available. Continuing edits make snapshots potentially incomparable in time.

#### Investigation sequence

For each disputed title, enumerate name-index matches and independently inspect underlying records. Collect scoped document IDs, creation events, revision IDs, parent links, content hashes and deletion markers. Corroborate findings against surviving events. Multiple causes may coexist.

1. **Identity collision.** Distinct creation histories sharing a name indicate ambiguity. Incompatible origins under one ID suggest possible ID reuse after restoration. Separate identities before comparing revisions.

2. **Stale index.** Within each consistent snapshot, compare indexed results with direct ID lookups. An obsolete mapping or revision supports index staleness. Matching local indexes with differing underlying records shifts attention to replication and history.

3. **Divergent histories.** For verified common identities, reconstruct ancestry from both heads. An ancestor–descendant relationship fits replication lag or rollback. Incomparable heads with verified paths to a common ancestor establish branching. Missing links may prevent classification.

4. **Permanent loss.** Establish that a revision was committed, then account for recoverable copies across replicas, backups and logs. Recovered content alone cannot establish recovery of revision history.

#### Verification and stopping conditions

In the test tenant, separately simulate delayed indexing, duplicate names, restoration and concurrent edits using synthetic documents. Compare diagnostic signatures. Reproduction establishes plausibility, not production causation.

Report findings per identity, including contradictory evidence and remaining alternatives.

**The available evidence cannot prove permanent loss or eventual convergence.** Stop wherever missing history prevents discrimination. Before reconsidering merges, obtain fresh coordinated observations with edits paused and verify replication and indexing through a common write cutoff. Keep unresolved cases blocked.

</details>
