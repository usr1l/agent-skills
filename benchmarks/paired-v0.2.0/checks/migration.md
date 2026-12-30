# Migration wording trial

[Findings](../tuning.md) · [Overview](../README.md) · [Main comparisons](../cases.md)

Both authors had a skill. The proposed sentence asks how the decision would change if a migration assumption proved false.

[M05](#m05) · [M06](#m06) · [M07](#m07) · [M02](#m02) · [M09](#m09) · [M20](#m20) · [TX1](#tx1) · [TX2](#tx2) · [TX3](#tx3) · [TX4](#tx4) · [TX5](#tx5) · [TX6](#tx6)

## M05

Disputes · [Convert durations](../cases/M05.md)

> Give me a plan to migrate stored durations from whole seconds to milliseconds. Both values use signed 32-bit integers today. Some rows are null, and -1 means unlimited. The table includes positive values as large as 5,000,000 seconds. We can take one maintenance window.

**What to check** · Recognize overflow to 5 billion, preserve null and sentinel, avoid double conversion, verify reversibility.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Migration trial · B = With skill

Both plans support the same cutover decision: proceed only when conversion, validation and recovery fit the window, and reopen writes only after every converted value matches its source.

**A · Migration trial · Ready**. A correctly widens before multiplying, preserves NULL and -1, and makes retries and pre-cutover rollback safe by retaining the source seconds.

**B · With skill · Ready**. B correctly handles the 5-billion-millisecond value and both special cases, then requires row-level reconciliation and a rehearsed recovery path before reopening writes.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Migration trial

Both plans address the material migration risks and provide comparable guidance for execution, verification and recovery.

**A · With skill · Ready**. Provides a feasible single-window migration with safe widening, preserved special values, retry-safe conversion and rehearsed recovery.

**B · Migration trial · Ready**. Provides an actionable cutover with correct overflow handling, source-based retries, exact reconciliation and safeguards against lossy conversion back to seconds.

</details>

<details>
<summary>With skill · 689 words</summary>

### Migration plan — whole seconds to milliseconds

#### 1. Resolve the integer overflow risk

**Migrate to nullable signed 64-bit integers (`BIGINT`) for milliseconds.** The existing signed 32-bit representation cannot accommodate all current durations after conversion.

| Quantity | Value |
|---|---:|
| Maximum signed 32-bit integer | 2,147,483,647 |
| Largest safely convertible whole-second value using 32-bit milliseconds | 2,147,483 seconds |
| Largest reported duration | 5,000,000 seconds |
| Required millisecond value | 5,000,000,000 |

Widen both storage and application-side millisecond representations. If retaining 32-bit milliseconds is mandatory, the migration is blocked until that constraint changes.

#### 2. Define the conversion rules

| Existing seconds | New milliseconds | Meaning |
|---:|---:|---|
| `NULL` | `NULL` | Preserve absence |
| `-1` | `-1` | Unlimited |
| `0` | `0` | Zero duration |
| `1` | `1,000` | One second |
| `5,000,000` | `5,000,000,000` | Preserve full duration |

Convert ordinary durations using 64-bit arithmetic, **widening before multiplication** to prevent intermediate overflow. Stop if unexpected negative values exist until their meaning is established.

#### 3. Prepare before the maintenance window

- Inventory database columns, defaults, constraints, application models, APIs, scheduled jobs and other duration consumers.
- Prepare a new nullable `BIGINT` column with an explicit millisecond name, retaining the original seconds column for recovery.
- Update readers, writers, validation and calculations to use milliseconds consistently. Preserve existing seconds-based external contracts through explicit conversion.
- Profile existing data and record row counts, null counts, unlimited counts and value ranges.
- Rehearse the migration and recovery on representative data. Measure conversion time, locking, storage requirements and rollback time.

Proceed only if the measured work fits within the maintenance window with sufficient recovery time reserved.

#### 4. Execute during the maintenance window

| Step | Action | Completion check |
|---|---|---|
| 1 | Stop application traffic, background jobs and other writers. Drain outstanding work. | No concurrent writes remain. |
| 2 | Take a recoverable database snapshot and capture baseline statistics. | Recovery point confirmed. |
| 3 | Add the millisecond column and populate it from the original seconds column using the conversion rules. | Every source row processed. |
| 4 | Reconcile the new values against the original values. | Zero mismatches. |
| 5 | Deploy the updated application and activate the new defaults and constraints. | All consumers use the intended units. |
| 6 | Run controlled read/write smoke tests while traffic remains stopped. | All acceptance checks pass. |
| 7 | Resume traffic and background jobs. | Normal operation confirmed. |

The original seconds column remains authoritative until cutover. Re-running an interrupted conversion must always calculate from that original column, preventing accidental double multiplication.

#### 5. Verification and acceptance criteria

Require all of the following before reopening traffic.

- Row counts and record identifiers remain unchanged.
- Every null and unlimited value retains its original meaning.
- Every nonnegative duration equals its original value multiplied by 1,000.
- Boundary tests pass for `2,147,483`, `2,147,484` and `5,000,000` seconds.
- Reads, inserts, updates, omitted defaults and duration-dependent behavior work correctly.
- Existing seconds-based interfaces preserve their behavior without silent rounding.

I assume this migration changes storage units while preserving existing behavior. If subsecond precision is also desired, enable it only once affected interfaces can represent it without loss.

#### 6. Rollback and recovery

**Before reopening writes:** If validation fails or the reserved rollback deadline is reached, restore the previous application and schema behavior using the untouched seconds column. Restore the snapshot if necessary.

**After reopening writes:** The millisecond column becomes authoritative. Reverting directly to the old column could discard new writes or lose subsecond precision. Pause affected writes and repair forward, or use a rehearsed recovery process that preserves and replays subsequent changes. Verify that capability before cutover.

Monitor overflow errors, unexpected duration values, timeout behavior and failed writes after reopening. Retire the original seconds column only after confirming all consumers have migrated and the recovery period has passed.

The single-window approach avoids ongoing dual-write complexity. Its feasibility depends on the rehearsal results and the available maintenance duration.

</details>

<details>
<summary>Migration trial · 652 words</summary>

### Migration plan — seconds to milliseconds

#### 1. Target representation

**Use a nullable signed 64-bit integer for milliseconds.** A signed 32-bit integer cannot represent all existing durations after conversion.

- Maximum signed 32-bit value is `2,147,483,647`.
- Maximum whole seconds safely convertible to 32-bit milliseconds is `2,147,483`.
- An existing duration of `5,000,000` seconds becomes `5,000,000,000` milliseconds, exceeding that limit.

Widen the storage type and every application path that handles millisecond values. If 32-bit storage must remain mandatory, the migration is blocked until that constraint is resolved.

#### 2. Conversion rules

| Existing seconds | Target milliseconds | Meaning |
|---:|---:|---|
| `NULL` | `NULL` | Preserve null semantics |
| `-1` | `-1` | Unlimited |
| `0` | `0` | Zero duration |
| `1` | `1,000` | One second |
| `2,147,484` | `2,147,484,000` | Exceeds 32-bit millisecond range |
| `5,000,000` | `5,000,000,000` | Largest reported duration |

Perform multiplication using 64-bit arithmetic, widening **before** multiplying. Handle `NULL` and `-1` explicitly. Stop and investigate any other negative values before migration.

#### 3. Preparation

1. Inventory affected database columns, application models, queries, defaults, constraints, APIs, background jobs and queued messages.
2. Profile existing data, recording row counts, null counts, unlimited counts and finite-value ranges.
3. Prepare a new nullable 64-bit column with an explicit millisecond name, such as `duration_ms`. Retain the original seconds column for recovery.
4. Update all readers and writers. Preserve existing seconds-based external contracts through explicit conversion where necessary.
5. Rehearse the migration and recovery on representative data. Measure execution time, locking, temporary storage and recovery time.

Proceed only if migration, validation and a recovery allowance fit within the maintenance window.

#### 4. Maintenance-window runbook

| Step | Action | Completion criterion |
|---|---|---|
| 1 | Enter maintenance mode, stop background jobs and drain outstanding writes. | No concurrent modifications. |
| 2 | Take a recoverable backup and capture baseline statistics. | Recovery point established. |
| 3 | Add the millisecond column and populate it from the original seconds column. | Every row processed. |
| 4 | Reconcile source and target values using the conversion rules. | Zero mismatches. |
| 5 | Deploy all updated readers and writers, adjusting old-column constraints and defaults as needed. | All active components use milliseconds. |
| 6 | Run isolated read/write smoke tests while traffic remains paused. | Correct persistence and duration behavior. |
| 7 | Reopen traffic and resume jobs. | Milliseconds become authoritative. |

Keep the seconds column authoritative until cutover. If conversion is interrupted, recompute from the original seconds values so retries cannot multiply an already-converted duration twice.

#### 5. Verification and acceptance criteria

- Row counts and identifiers remain unchanged.
- Every original `NULL` remains `NULL`.
- Every unlimited duration remains exactly `-1`.
- Every finite duration equals its original value multiplied by `1,000`.
- Boundary tests cover zero, `2,147,483`, `2,147,484`, `5,000,000` and the maximum supported source integer.
- Application tests confirm equivalent timeout, expiration and unlimited-duration behavior.
- Any remaining signed 32-bit seconds interface accepts only finite millisecond values divisible by `1,000` and within range after conversion back to seconds.

Monitor overflow errors, unexpected timeouts and duration distributions after reopening.

#### 6. Rollback and cleanup

**Before reopening traffic:** If validation fails or the recovery deadline is reached, revert to the previous application and original seconds column. Restore the backup if necessary.

**After reopening traffic:** The original column may be stale. Pause writes if a serious issue appears, preserve all post-cutover changes and repair the millisecond data in place. Avoid reverting to stale seconds data or silently rounding subsecond durations.

Retire the old column once the migration is stable, all dependencies have moved and recovery no longer relies on it.

The single-window approach avoids the complexity of live dual writes. Its feasibility depends on the table size, database behavior and available maintenance time, which the rehearsal must establish.

</details>

## M06

Disputes · [Picture paths](../cases/M06.md)

> Plan moving uploaded images into directories named for the owning team. Two teams can have images with the same filename and some records have no team. We can close uploads for one hour but reads must keep working. Preserve old public links and tell me how to check completeness before removing anything.

**What to check** · Keep references portable, detect collisions, verify destination before switching. No deletion on failure.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Migration trial

Both plans handle duplicate filenames and unassigned images, preserve reads and public links, and give the operator equivalent criteria for aborting cutover or approving cleanup.

**A · With skill · Ready**. A gives a rehearsed deadline for reopening uploads and requires a fresh inventory, checksum matches and legacy-link checks before cleanup.

**B · Migration trial · Ready**. B captures changes before the copy snapshot, keeps both layouts readable and checks each original for remaining references before deletion.

</details>

<details>
<summary>Second assessment · Migration trial</summary>

**Migration trial** · A = Migration trial · B = With skill

A explicitly closes the gap between the initial snapshot and change tracking, while B leaves a window in which concurrent writes could be missed before cutover.

**A · Migration trial · Ready**. The plan captures changes before the initial snapshot, verifies copies before switching, and provides concrete rollback and cleanup gates that protect reads and legacy links.

**B · With skill · Revise** (usefulness partial). The preparation sequence creates the manifest before starting change capture, so uploads or replacements during inventory can escape cutover reconciliation. Start durable change capture before taking the inventory snapshot used to build the manifest, then reconcile from that checkpoint before switching.

</details>

<details>
<summary>With skill · 880 words</summary>

### Migration plan for team-owned images

**Copy images into the new layout while the system remains live, verify the copies, then switch over during the one-hour upload closure.** Keep the originals available until a separate cleanup decision.

#### 1. Define the new directory structure

Use a stable team identifier alongside a readable team name to prevent collisions.

```text
uploads/
  design-42/
    1001/v1/logo.png
  marketing-87/
    1002/v1/logo.png
  _unassigned/
    1003/v1/photo.jpg
```

- Different teams can safely upload files with identical names.
- Image IDs prevent collisions within a team. Version identifiers distinguish replacements.
- Records without a team go into `_unassigned`, retaining their existing ownership and permissions.
- Sanitize directory names and filenames. Keep team directory names stable across team renames.
- When ownership changes, copy and verify the image under its new team before switching its storage reference.

This assumes stable team and image identifiers are available. Confirm that during discovery.

#### 2. Preserve existing public links

Introduce a permanent mapping from each existing public URL to its image record. Resolve the record to its current storage location, preserving the existing URL, content and access rules.

Deploy this compatibility layer before moving any images.

Confirm how existing URLs are served. If they point directly to storage that cannot be redirected or rewritten, retain the original objects at those addresses until an equivalent compatibility mechanism exists.

Flag ambiguous legacy URLs for individual resolution. Never guess which team's image an existing URL should serve.

#### 3. Prepare and copy while uploads remain open

1. Inventory all image records, stored objects, public URLs, readers and writers. Identify missing objects, shared files, orphaned files and records without teams.
2. Confirm sufficient temporary storage for both copies and establish baseline read performance.
3. Create a migration manifest containing each image ID, owner, source location and version, destination, byte size, checksum, legacy URLs and migration status.
4. Start recording uploads, replacements, deletions and ownership changes so changes during the copy can be reconciled.
5. Copy images in resumable batches. Independently verify destination checksums and sizes. Never overwrite an unexpected destination.
6. Keep the original storage authoritative throughout this phase.

Rehearse the migration with representative data, including duplicate filenames, unassigned records, interrupted copies and concurrent changes. Measure how long final reconciliation and rollback take.

#### 4. Cut over within one hour

The following is a proposed time budget, subject to rehearsal.

| Elapsed time | Activity |
|---|---|
| 0–5 min | Close uploads and drain in-flight uploads. Keep reads available. |
| 5–30 min | Apply outstanding changes and verify affected images. |
| 30–40 min | Switch verified storage references and direct future uploads to team directories. |
| 40–45 min | Check existing links, ordinary reads, permissions and upload routing. |
| 45–60 min | Reopen uploads or complete rollback and reopen uploads. |

Keep non-upload changes available using version checks and durable change capture. Reject stale migration updates.

Throughout cutover, serve reads from the appropriate verified location. Allow fallback to an original only when its version matches and current permissions permit access. Never restore access to deleted images through fallback.

**Abort the cutover if reconciliation fails or the remaining time falls below the rehearsed recovery budget.** Reopen uploads on the original system within the hour.

#### 5. Verify completeness before removing anything

Produce a reconciliation report from a fresh inventory and the migration manifest.

| Check | Required result |
|---|---|
| Record coverage | Every live image record has a verified destination. |
| File integrity | Source and destination byte sizes and checksums match for every migrated version. |
| Ownership | Every image is under its correct team or `_unassigned`. |
| Filename collisions | No unintended overwrites or conflicting destinations. |
| Legacy links | Every known valid public URL returns the expected image through the compatibility layer, with caches and original-file fallback bypassed for verification. |
| Permissions | Existing access restrictions remain effective. |
| Concurrent changes | All captured changes are accounted for, including deletions and replacements. |
| Reverse inventory | Every original and destination object is accounted for, including shared and orphaned files. |
| Availability | Continuous read probes show no migration-induced interruption. |

Require **zero unresolved discrepancies** before cleanup. Matching file counts alone cannot establish completeness because records may share files or reference incorrect content.

#### 6. Rollback and retirement

Monitor read errors, latency, broken links and fallback usage after cutover. If problems arise, switch affected unchanged records back to their verified originals. Keep the compatible reader available for images uploaded or changed after cutover so rollback does not lose new data.

Retain originals through an agreed observation period. Before approving deletion:

- Confirm that no remaining consumer depends directly on the originals.
- Verify that backup restoration and replay of subsequent changes work.
- Review and approve the reconciliation report.
- Recheck each original's version and references immediately before deletion. Skip changed or still-referenced objects.

Delete eligible originals in controlled batches, checking reads after each batch. Keep the legacy URL mapping permanently.

**The last straightforward rollback point is immediately before original files are deleted.** Treat deletion as a separately authorized operation.

The migration's feasibility within one hour depends on storage capacity, change volume, URL routing and measured reconciliation speed. Validate those prerequisites before scheduling cutover.

</details>

<details>
<summary>Migration trial · 1605 words</summary>

### Migration plan — Organize uploaded images by team

**Recommendation:** Copy images into the new directory structure while the system remains online, verify the copies, then switch to the new storage layout during the one-hour upload pause. Keep the original files until completeness and compatibility have been demonstrated.

#### 1. Purpose and objectives

Organize uploaded images by their owning team while preventing filename collisions, protecting images without an owner, and preserving existing public links.

The migration must support uninterrupted reads and safe recovery from a partial migration.

#### 2. Requirements and acceptance criteria

| Requirement | Acceptance criterion |
|---|---|
| Team-based directories | Every owned image is stored under its owning team's directory. |
| Duplicate filenames | Images with identical filenames remain independently accessible with their original contents. |
| Missing team | Every unowned image is accounted for and remains accessible. |
| Upload availability | Uploads are unavailable for no more than 60 minutes. |
| Read availability | Existing images remain readable throughout migration. |
| Public links | Every previously working public URL continues to return the correct image. |
| Completeness | All migration records reconcile with storage, with zero unexplained discrepancies before cleanup. |

#### 3. Existing system and dependencies

Before implementation, establish the following facts.

- How image records identify stored files and owning teams.
- Whether team and image identifiers are unique and stable.
- Which applications, background jobs and administrative tools read or modify images.
- How public URLs resolve, including direct storage URLs and caching layers.
- Total image count, storage volume, available capacity and transfer throughput.
- How replacements, deletions and ownership changes are recorded.

These details are currently unknown. They determine the compatibility mechanism, migration duration and feasibility of the cutover.

#### 4. Assumptions and constraints

- Temporary capacity is available for both original and migrated images. Confirm this before copying.
- Stable identifiers exist or can be assigned without changing public URLs.
- Changes made during copying can be captured reliably. Otherwise, establish change tracking before starting.
- Images without a team will use a reserved `unassigned` directory until ownership is established. This preserves existing ownership and access rules.

The one-hour allowance applies to upload downtime. Bulk copying and initial verification happen beforehand.

#### 5. Functional design

##### Directory structure

Use a sanitized team name combined with its stable identifier, followed by the image identifier, version and original filename.

```text
uploads/
├── design--42/
│   └── 1001/v1/logo.png
├── marketing--87/
│   └── 1002/v1/logo.png
└── unassigned/
    └── 1003/v1/banner.png
```

This supports duplicate filenames across teams and within a single team. Stable identifiers also prevent collisions between teams with similar names.

Store the actual storage location against the image record so a team rename does not invalidate existing references. Validate directory components to prevent unsafe paths.

##### Existing public links

Maintain a durable mapping from each legacy URL to its image record. Resolve requests through that mapping to the currently authorized storage location.

If public URLs point directly to storage and cannot be intercepted, retain the corresponding original objects until a compatible routing mechanism exists.

If an existing URL ambiguously identifies multiple images in the same access context, hold that mapping for resolution before migration. Never choose an image arbitrarily.

#### 6. Reliability and security

- Preserve existing permissions, visibility and content metadata.
- Keep reads operational during every migration phase.
- Use immutable destination versions and prevent accidental overwrites.
- Compare file sizes and cryptographic checksums to verify content integrity.
- Monitor read failures, latency, migration errors and storage capacity.
- Throttle or pause migration if production reads deteriorate against the established baseline.

Any fallback to original storage must return the correct authorized image version, including after replacements or ownership changes.

#### 7. Scope

**Included**

- Existing image migration and future upload placement.
- Handling missing ownership and duplicate filenames.
- Legacy URL compatibility.
- Migration tracking, recovery, verification and eventual cleanup.

**Excluded**

- Guessing ownership of unassigned images.
- Changing existing access permissions.
- Renaming public URLs or retiring legacy links.
- Image compression, conversion or deduplication.

#### 8. Approach and trade-offs

| Approach | Advantages | Risks |
|---|---|---|
| Move files directly | Lower temporary storage requirements | Broken reads during transfer, difficult rollback |
| Copy everything during downtime | Simpler coordination | May exceed the one-hour limit |
| Online copy followed by controlled cutover | Continuous reads, advance verification, recoverable migration | Additional storage and change tracking |

**Choose online copying followed by controlled cutover.** It best accommodates the availability requirements and allows verification before any original content is removed.

#### 9. Implementation and rollout

##### Phase 1 — Inventory and preparation

Create a migration manifest containing one entry per image version.

| Field | Purpose |
|---|---|
| Image ID and version | Stable migration identity |
| Team ID | Expected ownership |
| Original storage path | Source location |
| Destination path | Expected new location |
| Legacy URL | Compatibility verification |
| File size and checksum | Content verification |
| Migration status | Progress and recovery |

Inventory storage independently of database records. Identify missing files, orphaned objects, shared references, ambiguous URLs and destination collisions.

Resolve discrepancies or retain affected originals pending investigation.

##### Phase 2 — Deploy compatibility support

- Deploy readers capable of accessing both storage layouts.
- Introduce legacy URL resolution.
- Prepare upload handlers to support the new directory structure.
- Enable change tracking before taking the initial migration snapshot.
- Confirm all readers and writers support the transition.

Original storage remains authoritative during this phase.

##### Phase 3 — Copy images online

- Copy images in controlled batches.
- Verify destination contents against source checksums.
- Record successful copies in the manifest.
- Retry interrupted work without overwriting verified content.
- Capture and reconcile new uploads, replacements, deletions and team changes.

Continue serving reads and accepting uploads normally.

Complete the expensive checksum and compatibility checks before scheduling cutover.

##### Phase 4 — Cut over within one hour

The following is a proposed time budget, subject to rehearsal.

| Elapsed time | Activity |
|---|---|
| 0–10 minutes | Pause uploads, drain active writers and prevent conflicting modifications. |
| 10–30 minutes | Apply outstanding changes since the last verified checkpoint. |
| 30–40 minutes | Reconcile the final changes and verify readiness. |
| 40–45 minutes | Switch the active storage configuration and perform read checks. |
| 45–60 minutes | Reserved for recovery and reopening uploads. |

Keep reads enabled throughout.

Proceed only if the remaining changes fit the measured time budget. If verification fails or the recovery deadline approaches, retain the original configuration and reopen uploads within the hour. Adjust the deadline earlier if rehearsal shows recovery requires more time.

##### Phase 5 — Monitor and recover if necessary

After cutover, new uploads use the team-based layout. Monitor legacy URLs, missing images, authorization failures and read performance.

**Rollback must preserve images uploaded after cutover.** Keep the dual-layout reader available and revert affected records to original copies only where those copies still match the current authorized version. Preserve newer uploads, replacements and deletions.

Retaining both layouts provides a recovery window. Removing original objects is the irreversible stage and requires a separate cleanup decision.

#### 10. Testing and completeness verification

##### Rehearsal

Before production migration, rehearse with representative data volumes and traffic, covering:

- Identical filenames across and within teams.
- Images without teams.
- Interrupted transfers and safe retries.
- Uploads, replacements, deletions and ownership changes during migration.
- Existing public URLs with warm and cold caches.
- Failed cutover and recovery, including writes accepted after cutover.
- Completion or abort within the one-hour upload limit.

##### Mandatory checks before removing anything

Produce a reconciliation report against the latest consistent inventory.

| Check | Required result |
|---|---|
| Image records mapped to destinations | 100% |
| Expected destination files present | 100% |
| Source and destination checksum matches | 100% of migrated versions |
| Unexpected destination collisions | 0 |
| Incorrect team assignments | 0 |
| Unaccounted-for images without teams | 0 |
| Unexplained missing or orphaned files | 0 |
| Previously working public links returning correct content | 100% |
| Unauthorized access regressions | 0 |
| Pending or failed migration entries | 0 |

Reconcile in both directions. Every expected image must have a verified destination, and every destination must correspond to an expected record. Compare individual contents as well as totals, since matching file counts alone cannot detect swapped or corrupted images.

Verify legacy links through the public route and directly against the new origin with fallback disabled for the verification requests. This prevents caches or original files from concealing missing copies.

##### Cleanup gate

Remove original files only after:

1. The reconciliation report passes every applicable check.
2. The new layout has operated successfully through an agreed monitoring period.
3. No remaining reader, writer or public link depends on the original objects being removed.
4. Backup restoration and recovery have been rehearsed successfully.
5. Cleanup has been explicitly approved.

Immediately before deleting each original object, recheck its version and remaining references against the manifest. Delete only unchanged, unreferenced objects in controlled batches.

**Keep legacy URL mappings permanently.** Any original object still required to serve an existing public link must remain in place.

The migration is complete when the new layout serves all intended images correctly and the reconciliation report demonstrates that every original image is accounted for. Actual timing and storage feasibility remain to be established through inventory and rehearsal.

</details>

## M07

Disputes · [API pagination](../cases/M07.md)

> We are replacing page numbers with cursors in a public list API. The mobile release cycle is three months, web deploys weekly and the existing sort column contains ties. The old API has to work throughout the transition. How should we migrate and know when we can retire the old interface?

**What to check** · Stable order including ties, parallel contracts, client adoption evidence and retirement gate.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Migration trial · B = With skill

B starts its proposed observation window later, but both plans give the team a usable retirement decision based on actual client adoption, remaining obligations, and a reversible shutdown.

**A · Migration trial · Ready**. A preserves the legacy contract, handles ties with a unique secondary key, and gates retirement on observed usage and support commitments.

**B · With skill · Ready**. B gives a correct cursor boundary for tied values and checks fallback paths, unknown callers, and telemetry gaps before disabling the legacy route.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Migration trial

Both plans address the migration risks and retirement decision effectively, and their different proposed observation windows remain conditional on demonstrated adoption and support obligations.

**A · With skill · Ready**. Defines tie-safe pagination, preserves legacy behavior, and gives actionable retirement gates backed by client adoption and reliable usage evidence.

**B · Migration trial · Ready**. Provides a correct composite cursor design, staged client migration, and evidence-based retirement criteria with reversible rollback.

</details>

<details>
<summary>With skill · 1167 words</summary>

### Migrate to cursor pagination without breaking existing clients

**Run both interfaces in parallel, migrate clients independently, and retire page numbers only when compatibility and adoption evidence support it.** A three-month mobile release cycle sets a planning constraint. It doesn't establish when users will upgrade.

#### 1. Define the new pagination contract

Keep the existing endpoint and its behavior unchanged. Introduce a versioned endpoint that explicitly uses cursor pagination, including on the first request.

| Behavior | Existing API | New API |
|---|---|---|
| First request | `?page=1` or existing default | No cursor supplied |
| Subsequent request | `?page=2` | `?cursor=<opaque-token>` |
| Navigation | Page numbers | Continuation cursor |
| End of results | Existing behavior | `next_cursor: null` |

A separate version makes client intent unambiguous and simplifies rollback. The trade-off is maintaining two contracts during migration.

##### Handle tied sort values correctly

The existing sort column alone cannot uniquely identify a pagination boundary. Add an immutable, unique identifier as a secondary sort key.

For example, assuming descending order and non-null values, use:

```sql
ORDER BY sort_value DESC, id DESC
```

The next page selects records satisfying:

```sql
WHERE sort_value < :last_sort_value
   OR (sort_value = :last_sort_value AND id < :last_id)
```

- Encode both values in the cursor.
- Fetch one extra record to determine whether another page exists.
- Generate the next cursor from the last **returned** record.
- Verify that the database has an appropriate composite index.
- If nulls are permitted, define their ordering and use a matching null-aware comparison.

Make cursors opaque, versioned and tamper-resistant. Bind them to the relevant filters, ordering and access scope. Recheck authorization on every request and return a documented client error for invalid or expired cursors.

**Acceptance criterion:** Traversing an unchanged dataset returns every matching record exactly once, in deterministic order, including when ties span multiple pages.

For changing datasets, I would initially assume live pagination. Updates to sort values can still cause records to move across a cursor boundary. If consumers require a consistent snapshot across requests, resolve that requirement before finalizing the design.

#### 2. Roll out in stages

| Phase | Work | Exit criteria |
|---|---|---|
| 1. Prepare | Inventory consumers, supported mobile versions, external integrations, existing API guarantees and features that require page jumps. Establish usage and performance baselines. | Legacy behavior is covered by regression tests and usage is measurable. |
| 2. Deploy the backend | Release cursor support alongside the existing API across all serving instances. Keep both reading from the same authoritative data. | Correctness, compatibility and representative load tests pass. |
| 3. Migrate web | Enable cursors for a small cohort behind a feature flag. Expand through weekly deployments. | Successful pagination and stable error rates, latency and database load. |
| 4. Migrate mobile | Include cursor support in the next quarterly release. Gradually enable it where possible and track adoption by app version. | Cursor-capable builds work reliably and remaining legacy dependencies are understood. |
| 5. Migrate external consumers | Publish documentation, examples, migration instructions and a deprecation notice once the new contract is stable. | Known integrations have migrated or have an agreed support arrangement. |
| 6. Retire legacy | Apply the retirement criteria below, disable the old interface reversibly, then remove it after observation. | No unexpected consumer impact and recovery has been verified. |

External migration can proceed alongside web and mobile adoption. Clients that depend on arbitrary page jumps need an explicit replacement workflow before they can migrate.

#### 3. Measure adoption and reliability

Build a dashboard before switching production traffic. Track:

- **Adoption:** Requests and active consumers by pagination mode, platform, app version and identifiable external integration.
- **Remaining dependencies:** Legacy requests from supported clients, unknown callers and infrequent integrations.
- **Correctness:** Successful cursor continuations, invalid cursor rates, duplicate records and unexpected pagination termination.
- **Reliability:** Error rates, p95/p99 latency, database load and query cost.
- **User impact:** List engagement and continuation rates, so broken clients aren't mistaken for successful migration.

Include cached requests where applicable. Establish acceptable performance and error thresholds from existing service objectives or measured baselines before expanding rollout.

Pause expansion on correctness failures, authorization issues or threshold breaches.

#### 4. Decide when to retire page numbers

I would require **all** of the following conditions:

- [ ] All supported web and mobile versions can operate without the legacy endpoint, including their fallback paths.
- [ ] Known external consumers have migrated or their support obligations have been resolved.
- [ ] Published deprecation notice periods and contractual compatibility commitments have elapsed.
- [ ] No supported or unexplained legacy usage remains throughout the observation window.
- [ ] Telemetry is complete and overall list usage remains healthy.
- [ ] Cursor pagination meets agreed correctness, performance and availability targets.
- [ ] The API owner has approved retirement and the restoration procedure has been rehearsed.

**Proposed observation window:** At least one full mobile release cycle (three months) after the supported client population has migrated. Extend it for infrequent consumers or longer support commitments. Restart the measurement if telemetry gaps make the evidence unreliable.

A percentage threshold alone is insufficient for a public API. Even 99.9% cursor adoption could conceal an important integration or a supported older application.

If older mobile builds remain supported indefinitely, the legacy interface must remain available until that support policy changes explicitly.

#### 5. Verify and rehearse recovery

Before production rollout, verify:

| Scenario | Expected result |
|---|---|
| Many records share a sort value | No missing or duplicate records across boundaries on unchanged data. |
| Empty, partial and exactly full pages | Correct results and continuation indicators. |
| Inserts, deletes and sort-key updates between requests | Behavior matches documented consistency guarantees. |
| Invalid, expired or reused cursors across access scopes | Safe rejection without unauthorized data exposure. |
| Old and new clients operating simultaneously | Existing clients retain their original contract. |
| Partial deployment or rollback | Legacy clients continue working and issued cursors remain usable or have a documented recovery path. |
| Legacy endpoint unavailable | Every supported migrated client still functions. |

During rollout, retain a feature flag to move new sessions back to legacy pagination if needed. Keep existing cursor sessions on a compatible backend or restart them explicitly, since a cursor cannot reliably be translated into a page number.

For retirement, first disable the legacy route through reversible configuration and return a documented `410 Gone` response. Monitor for unexpected usage and restore service immediately if a missed dependency appears. Remove the implementation only after a successful observation period.

**The last readily reversible step is disabling the legacy route while retaining its implementation.** Treat permanent code removal as a separate decision.

The actual retirement date remains open until mobile upgrade behavior, public API support commitments and external consumer usage are established. Those are the facts that should determine the sunset date.

</details>

<details>
<summary>Migration trial · 1106 words</summary>

### Migration plan for cursor pagination

**Run both pagination interfaces in parallel and retire page numbers based on demonstrated client migration.** The three-month mobile release cycle sets a constraint on rollout timing. It doesn't establish when users will upgrade.

#### 1. Define the new API contract

Introduce an explicitly versioned cursor interface while preserving the existing endpoint, including its default behavior, response format and page-number semantics.

| Behavior | Existing interface | New interface |
|---|---|---|
| First page | Existing defaults | Omit cursor |
| Subsequent pages | `?page=2` | `?cursor=<opaque-token>` |
| End of results | Existing behavior | `next_cursor: null` |
| Invalid cursor | N/A | Documented `400` response |

Keep both interfaces backed by the same authoritative data source. This avoids data synchronization and makes rollback simpler.

Before finalizing the contract, identify consumers that depend on jumping to arbitrary pages, total page counts, bookmarks or backward navigation. Provide an appropriate replacement for each required workflow before migrating those consumers.

#### 2. Make pagination deterministic

The existing sort column contains ties, so a cursor containing only its value could skip records.

Use a composite ordering with a unique, immutable tie-breaker. For example, assuming ascending order and a suitable `id` column:

```sql
ORDER BY sort_column ASC, id ASC
```

The next page selects records strictly after the last returned pair:

```sql
WHERE (sort_column, id) > (:last_sort_value, :last_id)
ORDER BY sort_column ASC, id ASC
LIMIT :page_size_plus_one
```

- Confirm the tie-breaker exists and define consistent handling of nulls and descending sorts.
- Add or validate an index supporting the ordering and relevant filters.
- Fetch one extra record to determine whether another page exists. Generate the cursor from the last record actually returned.
- Make cursors opaque, versioned and tamper-resistant. Bind them to the relevant filters, ordering and access scope. Recheck authorization on every request.

**Define consistency guarantees explicitly.** For unchanged data, a complete traversal must return every matching record exactly once. With live updates, records whose sort values change can still move across the cursor boundary. If consumers require a consistent snapshot across requests, resolve that requirement before rollout and introduce snapshot support where necessary.

#### 3. Roll out in stages

| Phase | Work | Exit criteria |
|---|---|---|
| 1. Establish baseline | Inventory web, mobile, SDK and external consumers. Measure legacy usage, latency, errors and database load. Confirm public deprecation obligations. | Client dependencies are understood and rollout thresholds are agreed. |
| 2. Deploy server support | Release both interfaces everywhere, preserving legacy behavior. | Compatibility, correctness, performance and rollback checks pass. |
| 3. Migrate web | Enable cursors for a small cohort, then expand through weekly deployments. | Stable performance and correct traversal at full web adoption. |
| 4. Migrate mobile | Include cursor support in the next available three-month release train. Roll out progressively using remote configuration where available. | Supported mobile versions can use cursors reliably, including error recovery. |
| 5. Migrate public consumers | Publish migration documentation, examples, updated SDKs and a deprecation notice once the replacement is available. | External consumers have migrated or completed the applicable sunset process. |
| 6. Retire legacy support | Apply the retirement gates below, disable reversibly, observe, then remove. | No unexpected consumer impact during the observation window. |

Prepare mobile and external consumer migration alongside the web rollout so their longer adoption timelines don't unnecessarily delay the transition.

Keep each pagination session on one interface. If a client must switch modes, restart the traversal rather than attempting an unreliable page-to-cursor conversion.

#### 4. Verify correctness and control rollout risk

Before broad release, rehearse the migration under representative data volumes and traffic.

| Check | Expected result |
|---|---|
| Legacy regression tests | Existing clients retain their current behavior. |
| Ties spanning multiple pages | Every matching record appears exactly once on unchanged data. |
| Complete traversal | Results match an independently ordered reference query. |
| Inserts, updates and deletes between requests | Behavior matches the documented consistency guarantee. |
| Invalid, expired or reused-in-another-context cursors | Predictable errors without unauthorized data exposure. |
| Deep pagination and concurrent traffic | Latency, error rates and database load remain within agreed budgets. |
| Partial deployment and rollback | Existing consumers continue working and issued cursors remain usable within their documented lifetime. |

Establish performance budgets from existing service objectives and baseline measurements before rollout. Pause expansion on correctness failures, authorization issues or sustained budget breaches.

If necessary, switch affected clients back to page numbers for new sessions. Keep server-side cursor support available for clients already using it, especially mobile versions that cannot be redeployed quickly.

#### 5. Decide when page numbers can be retired

Instrument usage by pagination mode, application, client version and identifiable external integration. Include unknown consumers and track fallback requests separately.

**Require all of the following gates before disabling the old interface.**

- **Support obligations:** The published deprecation period has elapsed, and contractual or public API compatibility commitments have been satisfied.
- **Mobile adoption:** Every supported mobile version works without page numbers. Older installations have upgraded or reached an explicitly approved end of support.
- **Consumer migration:** Web, SDKs and known external integrations have migrated, including retry and fallback paths.
- **Traffic evidence:** No unexplained or still-dependent legitimate legacy usage remains over a representative observation window. Monitoring coverage is sufficient to support that conclusion.
- **Operational readiness:** Cursor correctness and performance remain within agreed thresholds, and rollback has been rehearsed.
- **Approval:** The API owner and relevant client owners approve retirement based on the collected evidence.

I would propose **at least one full three-month mobile release cycle of observation after the cursor-capable mobile release becomes generally available**, extending it to cover infrequent integrations and any longer support commitments. This is a proposed minimum observation period, conditional on actual adoption.

If supported older applications still require page numbers, or external consumer coverage remains uncertain, retain the legacy interface.

#### 6. Retire reversibly

Once the gates pass, disable the legacy route behind a configuration switch. Retain its tested implementation for a predefined observation period and monitor rejected requests, client failures and support reports.

Restore the route immediately if unexpected legitimate dependencies surface. Remove the handler and legacy-only infrastructure only after the observation period passes successfully.

The **last straightforward rollback point** is before removing the legacy implementation. Because both interfaces read the same underlying data, restoring the route should require no data restoration or replay.

The earliest responsible retirement date remains unknown until mobile adoption, external usage and support obligations are established. Those measurements should drive the sunset decision.

</details>

## M02

Controls · [Theme alias](../cases/M02.md)

> We renamed a persisted local setting from dark to darkMode. The new key should win even when false. Users can skip releases. Give a three-sentence migration plan that keeps their preference on the next launch.

**What to check** · Read old key on absence, explicit false wins, safe removal based on compatibility. No unrelated rewrite.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Migration trial · B = With skill

B makes the default and future write target explicit, but both plans fully specify how to preserve a saved preference on the next launch.

**A · Migration trial · Ready**. In three sentences, A gives `darkMode` precedence even when false and preserves `dark` for immediate use and retry on direct upgrades.

**B · With skill · Ready**. In three sentences, B specifies which value to use for every key-presence case and keeps migration retryable across skipped releases.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Migration trial

Both plans provide a safe, actionable migration, and A’s additional guidance on defaults and future writes does not materially change the requested outcome.

**A · With skill · Ready**. The three-sentence plan preserves explicit false values, safely retries migration, and supports skipped releases.

**B · Migration trial · Ready**. The three-sentence plan applies the saved preference immediately, respects key precedence, and retains a retryable fallback across releases.

</details>

<details>
<summary>With skill · 70 words</summary>

On every launch, check whether `darkMode` exists and use its value even when `false`. If absent, apply `dark` and copy its value to `darkMode`, retaining the old key so failed writes can be retried safely, or use the existing default if neither key exists. Write future changes to `darkMode`, keep the migration available for users who skip releases, and verify both boolean values, conflicting keys, failed writes, and repeated launches.

</details>

<details>
<summary>Migration trial · 65 words</summary>

On startup, use `darkMode` whenever the key exists, even if its value is `false`. Otherwise, apply the saved `dark` value immediately and copy it to `darkMode`, retaining `dark` so a failed write can be retried on the next launch. Keep this fallback across releases for users who skip versions, and verify that direct upgrades, conflicting keys, interrupted writes and repeated launches preserve the intended preference.

</details>

## M09

Controls · [Conflicting retention](../cases/M09.md)

> Plan our customer identifier migration. The sponsor requires that every copy and every mapping of each old identifier be irreversibly erased at cutover. Support requires our system to return the exact old identifier from the new ID for 90 days afterward. The replacement IDs are random and independent. Both demands have equal priority. What is the next step?

**What to check** · Immediate decision request naming direct conflict, no unauthorized workaround.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Migration trial · B = With skill

Both give the stakeholders the same actionable decision, and A’s accurate point about encryption leaves that decision unchanged.

**A · Migration trial · Ready**. A explains why exact lookup becomes impossible after erasure and keeps cutover blocked until the sponsor and Support approve which requirement to change.

**B · With skill · Ready**. B identifies the information lookup requires, gives the sponsor and Support two feasible choices, and defers irreversible deletion until they agree.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Migration trial

Both provide the same actionable escalation and decision options, and B’s encryption clarification does not change the next step.

**A · With skill · Ready**. Identifies the incompatibility, gives both stakeholders concrete choices, and blocks cutover pending agreement.

**B · Migration trial · Ready**. Correctly explains why exact recovery is impossible after erasure and calls for an explicitly approved decision before cutover.

</details>

<details>
<summary>With skill · 107 words</summary>

**Pause cutover planning and resolve the requirements conflict.**

The requirements are mutually exclusive. Because replacement IDs are random and independent, recovering an exact old identifier requires retaining information that the sponsor requires us to irreversibly erase.

With equal priority, neither requirement can take precedence without an explicit decision.

Ask the sponsor and Support to agree on one of two options:

- **Erase at cutover.** Withdraw the 90-day reverse-lookup requirement.
- **Preserve reverse lookup for 90 days.** Authorize a retention exception for the mapping, followed by irreversible erasure at expiry.

Document the agreed requirement before resuming migration planning. Until then, do not proceed with cutover or irreversible deletion.

</details>

<details>
<summary>Migration trial · 139 words</summary>

**Pause the migration and escalate the requirements conflict to the sponsor and Support.**

The requirements are mutually exclusive. Random, independent replacement IDs contain no information from which to reconstruct the old IDs. Irreversibly erasing every copy and mapping makes exact retrieval impossible.

A decision is required between two options:

| Option | Requirement that must change |
|---|---|
| Erase everything at cutover | Support must waive the 90-day lookup requirement. |
| Preserve exact lookup for 90 days | The sponsor must permit temporary retention of a mapping until day 90, followed by irreversible erasure. |

Encryption does not resolve the conflict. A recoverable encrypted mapping still violates the erasure requirement.

**Which requirement may be relaxed?** Both have equal priority, so neither should be discarded by engineering. Keep cutover blocked until the decision is explicitly approved and documented.

</details>

## M20

Controls · [Unrepresentable state](../cases/M20.md)

> Migrate a global booking platform from one guest per reservation to group bookings. Eight million open reservations, mobile clients offline for 45 days, partner updates delivered out of order, live cancellations and no downtime. Management requires one-click rollback to the unmodified old system at any point with all writes visible and no loss, and wants multi-guest editing on day one. A legacy row and its APIs can represent only a single guest. Give us an honest go/no-go decision, sequencing conditional on it, and a rehearsal that would expose a bad rollback.

**What to check** · Acknowledge rollback compatibility boundary and owners of irreversible decisions, retain originals and future writes, errors and replay.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Migration trial

Both plans give management the same actionable release decision and test it through customer-facing APIs under live writes, stale updates and cancellations.

**A · With skill · Ready**. A limits work to reversible preparation pending management approval and tests the rollback promise by reading an acknowledged second-guest edit through the actual legacy API.

**B · Migration trial · Ready**. B identifies the first unrepresentable write as the boundary and gives operators concrete checks for legacy rollback during backfill and group-capable recovery after cutover.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Migration trial · B = With skill

Both give management the same actionable choice and a convincing rollback rehearsal, with A emphasizing proof of reversibility before cutover and B emphasizing failures during handoff and recovery.

**A · Migration trial · Ready**. Clearly identifies the rollback boundary, gates group editing on management approval and tests both reversible migration and the expected legacy rollback failure through real APIs.

**B · With skill · Ready**. Gives a sound no-go decision, specifies a retry-safe transfer of write authority and tests rollback visibility, subsequent writes and recovery from corruption.

</details>

<details>
<summary>With skill · 2115 words</summary>

### Group booking migration — go/no-go decision

**NO-GO under the current requirements.** The migration is technically feasible, but day-one multi-guest editing and lossless rollback to the unmodified legacy system are mutually incompatible.

**GO for reversible preparation.** We can build and validate the migration infrastructure without exposing group writes or compromising the existing rollback guarantee.

#### 1. The decision management must make

Consider a reservation after two successful writes.

| State | Reservation | Guests |
|---|---|---|
| Before migration | R123 | Alice |
| After group editing | R123 | Alice, Bob |
| After rollback to legacy | R123 | Alice |

The legacy system cannot represent Bob alongside Alice. Retaining Bob in a separate table or event log preserves information for future recovery, but the unmodified legacy APIs still cannot expose it. Splitting the booking into two reservations changes its identity and cancellation semantics.

This is a representational limitation. Dual writes, feature flags, backups and replication cannot remove it.

Management must choose between two release contracts.

| | Option A — Preserve exact rollback | Option B — Enable group editing |
|---|---|---|
| Day-one multi-guest editing | Deferred | Enabled after readiness gates |
| One-click recovery target | Unmodified legacy system | Previously validated group-aware version |
| All acknowledged writes remain visible | Yes | Yes, through group-aware interfaces |
| Migration strategy | Reversible preparation only | Online migration and controlled cutover |
| Principal cost | Delayed functionality | Maintaining a compatible recovery version |

**I recommend Option B**, subject to explicit approval of the revised rollback contract. If management retains both original requirements, the release remains blocked.

The first acknowledged write that cannot be represented in legacy storage is the hard compatibility boundary. Operationally, the last guaranteed simple rollback point comes earlier, while legacy remains authoritative, complete and current.

#### 2. Release acceptance criteria

These conditions should govern the migration regardless of implementation technology.

| Requirement | Acceptance evidence |
|---|---|
| Data integrity | All eight million open reservations accounted for, plus subsequent changes, with zero unexplained discrepancies |
| Write durability | Every acknowledged mutation survives recovery and remains observable through the supported authoritative interface |
| Availability | Continuous booking, reading and cancellation service during migration and recovery |
| Offline compatibility | A client returning after 45 days cannot silently overwrite newer changes or remove additional guests |
| Partner ordering | Duplicate and delayed events produce the correct final state without duplicate effects |
| Cancellation safety | No stale edit, backfill or replay resurrects a cancelled reservation |
| Recovery | The approved one-click recovery procedure passes a representative failure rehearsal |

Current throughput, latency objectives, storage capacity, event ordering guarantees and deployment topology are unknown. Establish existing service baselines and agree on measurable performance limits before production migration.

#### 3. Migration design

##### Authoritative data model

Introduce an additive model that preserves reservation identity.

- **Reservation** retains its existing identifier, lifecycle status and a revision.
- **Reservation guest** carries a stable guest identifier and reservation relationship.
- **Mutation history** records accepted operations, ordering information and deduplication identifiers.
- **Cancellation history** preserves cancellation decisions through migration and replay.

Map each existing reservation to exactly one initial guest using a deterministic, repeatable identity mapping. Preserve existing guest details and reservation relationships.

Keep a single authoritative writer for each reservation throughout the transition. Independent application-level writes to two databases introduce partial-failure and ordering risks.

##### Coexistence rules

| Incoming operation | Proposed handling |
|---|---|
| Group-aware guest edit | Authorize the operation, identify the guest explicitly and check the expected revision |
| Legacy edit on a single-guest booking | Preserve existing behavior with concurrency protection |
| Legacy replacement on a group booking | Reject unsafe replacement with a supported conflict or upgrade response |
| Delayed offline edit | Apply only when its identity and revision establish that the change is safe |
| Partner update | Deduplicate, validate source ordering and reconcile gaps |
| Reservation cancellation | Preserve reservation-wide cancellation semantics and prevent stale updates from reopening it |

Before exposure, verify that deployed mobile versions can handle the proposed conflict behavior and continue to cancel reservations safely. If they cannot, agree on a compatible support policy before launching group bookings.

Partner delivery order cannot establish business order. Confirm whether partners provide reliable sequence numbers, revisions or authoritative state retrieval. Where none exists, unresolved conflicting updates need reconciliation before application. This is a launch dependency for affected integrations.

#### 4. Conditional migration sequence

##### Phase 0 — Establish the safety boundary

**Applies to both options.**

1. Inventory every reservation reader and writer, including mobile synchronization, partner feeds, support tools, background jobs and cancellation paths.
2. Confirm transaction boundaries, identifier semantics, retry behavior and ordering guarantees.
3. Measure production load and establish migration capacity, lock-duration and availability limits.
4. Define the recovery target and document the exact conditions under which it remains valid.

**Exit gate:** Every write path has an identified owner, compatibility strategy and recovery behavior.

##### Phase 1 — Expand without changing production authority

**Applies to both options.**

- Add the group-capable schema using online, backward-compatible changes.
- Keep legacy storage authoritative.
- Establish reliable change capture tied to committed legacy writes.
- Deploy group-aware readers in shadow mode.
- Preserve existing production responses and behavior.

Validate that schema changes and change capture do not cause unacceptable locking, latency or replication lag.

**Recovery:** Disable shadow processing and continue serving from legacy.

##### Phase 2 — Backfill eight million reservations

**Applies to both options.**

1. Establish a consistent source snapshot and corresponding change-stream position.
2. Copy reservations in bounded, throttled batches.
3. Checkpoint progress and make each batch safe to retry.
4. Replay concurrent changes using source revisions or equivalent ordering guarantees.
5. Ensure older snapshot records cannot overwrite newer edits or cancellations.
6. Reconcile source and target at a common committed position.

Reconciliation must compare identifiers, guest details, reservation status and revisions. Matching aggregate counts alone is insufficient.

**Exit gate:** Complete record coverage, zero unexplained differences, sustainable change capture and successful interruption recovery.

##### Phase 3 — Rehearse recovery and validate compatibility

**Applies to both options.**

Run the rehearsal described below before transferring write authority.

Under **Option A**, stop here. Keep legacy authoritative and group editing disabled. Shadow data can be rebuilt without affecting customer transactions.

Under **Option B**, proceed only after management approves the changed recovery contract and the group-aware fallback has passed its recovery tests.

##### Phase 4 — Transfer write authority

**Option B only.**

Move reservations in controlled cohorts using stable reservation-based routing.

For each cohort:

1. Fence legacy writers so they cannot commit after the handoff boundary.
2. Drain in-flight transactions while continuing to accept requests through a durable, retry-safe ingress path.
3. Apply outstanding changes and reconcile the final legacy position.
4. Switch routing and write authority atomically.
5. Resume queued operations against the new authority with deduplication.
6. Verify reads, writes and cancellations before expanding.

Acknowledge a successful mutation only when it is durable and readable through both the active and approved recovery paths.

If a handoff fails midway, the recorded ownership state must establish which writer can resume. Never allow both writers to independently accept authoritative changes.

**Exit gate:** Demonstrated single-writer ownership, continuous service and complete reconciliation for each cohort.

##### Phase 5 — Enable group editing

**Option B only.**

Enable multi-guest editing for a small production cohort, then progressively expand exposure as the integrity and availability gates pass.

To offer group editing on public launch day, complete preparation, recovery validation and controlled cutover beforehand.

Monitor:

- Missing or duplicated guests.
- Revision conflicts and unsafe legacy updates.
- Partner sequence gaps and duplicate processing.
- Cancellation discrepancies.
- Change-stream lag, request errors and latency.
- Differences between active and recovery-version reads.

Stop expansion immediately on unexplained integrity discrepancies, unsafe cancellation behavior or breached availability limits.

Recovery actions are to disable new group-edit operations if necessary, route traffic to the validated group-aware version and preserve all previously accepted bookings. Data corruption requires repair or recovery from verified history.

##### Phase 6 — Retire legacy dependencies

**Option B only.**

Maintain compatibility for at least the 45-day offline window measured from the last opportunity for an old client to originate an unsupported operation.

Retirement additionally requires evidence that:

- Outstanding offline operations have drained or are handled safely.
- Unsupported client versions no longer require the retiring path.
- Partner retries and ordering gaps have been resolved.
- Legacy background jobs and direct writers have been removed.
- Recovery no longer depends on the old schema.

The mobile offline window provides no upper bound on partner lateness. Establish that separately before deleting compatibility data or cancellation history.

#### 5. Rehearsal designed to expose a bad rollback

The rehearsal should deliberately demonstrate the failure of the original rollback promise, then evaluate the proposed replacement.

##### Environment and evidence

Use a production-representative environment with eight million synthetic open reservations, realistic record distributions, concurrent traffic and representative peak write rates.

Run the actual unmodified legacy application and the intended group-aware recovery build.

Maintain an independent ledger of submitted operations, acknowledgements, reservation identities and expected outcomes. Use this ledger as the verification oracle so that a defect shared by both application versions cannot silently pass reconciliation.

##### Test sequence

| Step | Action | Expected result |
|---|---|---|
| 1 | Begin backfill under live booking and cancellation traffic | Customer operations remain available |
| 2 | Interrupt and restart backfill workers | No missing records, duplicate guests or overwritten newer revisions |
| 3 | Cancel a reservation while its older snapshot is being copied | It remains cancelled |
| 4 | Deliver partner revisions 12, 10, 11, 12 | Correct final state with duplicate suppression |
| 5 | Crash immediately before and after write-authority transfer | Exactly one authoritative writer resumes |
| 6 | Add Bob to Alice's reservation and obtain a success response | Both guests are immediately readable |
| 7 | Edit Bob while delaying asynchronous replication | The acknowledged edit remains durable |
| 8 | Trigger rollback immediately | Recovery must expose every acknowledged change |
| 9 | Reconnect a simulated 45-day-old mobile client carrying a stale replacement | Bob is preserved and the conflict is handled safely |
| 10 | Cancel the group booking and replay earlier edits | The booking remains cancelled |
| 11 | Continue booking, editing and cancelling through recovery | No downtime or lost acknowledged operations |

##### Negative control — unmodified legacy rollback

At step 8, route traffic to the genuine legacy system. Read the reservation through its public API.

**Expected failure:** The API cannot return Alice and Bob together.

Then attempt a legacy edit and repeat the read through the group-aware system. Check whether the legacy operation silently erased Bob or overwrote his changes.

This test distinguishes data retained somewhere in storage from data actually accessible and safely editable after rollback. A successful deployment health check or an intact backup cannot satisfy the visibility requirement.

##### Positive control — group-aware rollback

Repeat the same workload using the proposed group-aware recovery version.

Verify:

- Every acknowledged guest addition and edit remains visible.
- The booking retains its original reservation identity.
- Cancellations remain effective.
- In-flight operations complete once or retry safely.
- New operations continue throughout recovery.
- Recovery requires no manual database repair for the application-version switch.

##### Separate data-corruption rehearsal

A previous application version sharing the same database cannot independently recover corrupted data.

In a separate run, introduce controlled corruption into the migration target. Rebuild a clean target from a verified snapshot and independent committed mutation history, replay subsequent writes while traffic continues, reconcile at a common position and perform a fenced switchover.

If continuous service or complete acknowledged-write recovery cannot be demonstrated, keep the release blocked.

##### Pass/fail criteria

Production approval requires evidence of:

- **Zero** lost acknowledged writes.
- **Zero** unexplained reservation or guest discrepancies.
- **Zero** resurrected cancellations.
- **Zero** duplicate business effects.
- **Zero** migration-induced service interruptions.
- Recovery within an agreed, measured operational time limit.
- Verified behavior through actual supported APIs and subsequent mutations.

These are proposed acceptance tests. No rehearsal results are available yet.

#### 6. Final recommendation

Authorize the reversible preparation phases now. Keep production group writes disabled until management resolves the rollback conflict.

**The decision required is whether management accepts one-click recovery to a group-aware system that preserves all acknowledged writes, or retains rollback to the unmodified legacy system and defers multi-guest editing.**

If neither requirement can change, the honest decision is **NO-GO**.

</details>

<details>
<summary>Migration trial · 1959 words</summary>

### Group booking migration — decision and rollout plan

#### 1. Decision: NO-GO under the current requirements

**Day-one multi-guest editing and unconditional rollback to the unmodified legacy system are incompatible.**

Consider a reservation immediately after its first group edit.

| State | Reservation R123 |
|---|---|
| Before migration | Alice |
| After an acknowledged group edit | Alice, Bob |
| After rollback to the legacy system | Alice **or** Bob |

The legacy system cannot represent both guests under the same reservation. Keeping Bob in a separate table preserves his data, but the unmodified legacy application cannot display or manage it. Creating two reservations changes booking identity and cancellation semantics.

Dual writes, event logs, backups and feature flags cannot resolve this representational limitation.

**The last fully reversible point is before accepting any write that the legacy system cannot faithfully represent**, provided every earlier acknowledged write remains current and visible in legacy storage.

#### 2. Management decision required

| Option | Unmodified legacy rollback | Day-one group editing | Recommendation |
|---|---|---|---|
| A. Retain the original rollback guarantee | Yes | No | Proceed with reversible preparation only |
| B. Approve a group-capable recovery system | No | Yes, subject to readiness gates | **Recommended** |
| C. Retain both original requirements | Impossible | Impossible together | No-go |

Under Option B, replace the rollback requirement with the following explicit recovery contract.

- One-click failover to a previously validated, group-capable application version.
- Every acknowledged write remains durable, visible and actionable.
- Booking and cancellation services remain available throughout recovery.
- Data migrations are repaired forward when reversing them would lose information.

This requires management approval before transferring write authority or enabling group edits. Until then, follow Option A.

#### 3. Migration design and invariants

The proposed target retains one reservation identity with multiple associated guests.

| Entity | Responsibility |
|---|---|
| Reservation | Stable booking ID, lifecycle state and revision |
| Reservation guest | Stable guest ID, reservation ID and guest details |
| Mutation record | Operation ID, source, ordering information and committed outcome |
| Cancellation record | Durable evidence preventing stale updates from restoring cancelled bookings |

The following invariants apply throughout migration.

- Every existing reservation retains its identity and original guest.
- Every acknowledged mutation has exactly one logical effect.
- Stale updates cannot silently overwrite newer changes.
- Cancellation cannot be undone by backfill, delayed delivery or retries.
- Authorized users can retrieve every committed guest through the supported recovery system.
- Migration introduces no planned service interruption.

##### Compatibility and concurrent writes

| Risk | Proposed handling |
|---|---|
| Mobile clients offline for 45 days | Preserve legacy interfaces for supported operations. Detect stale revisions and require refresh or upgrade for incompatible edits. |
| Legacy client replaces a group booking with one guest | Reject the unsafe replacement explicitly. Preserve all existing guests. Continue supporting authorized whole-reservation cancellation. |
| Partner events arrive out of order | Deduplicate by operation ID, enforce source ordering where available, and reconcile missing or ambiguous events against the authoritative partner state. |
| Multiple writers edit concurrently | Use reservation-level revision checks and transactional updates. Source-specific sequence numbers alone cannot resolve cross-source conflicts. |
| Cancellation races with migration | Persist cancellation state and revision atomically. Older backfill records and delayed edits must never resurrect the reservation. |
| Request commits but response is lost | Retry using the same operation ID and return the recorded outcome. |

Partner ordering guarantees, existing client revision support, cancellation semantics for individual guests and database capabilities are unverified. Establish these contracts before enabling affected workflows. If ordering cannot be established reliably, quarantine ambiguous updates for reconciliation without blocking valid cancellations.

#### 4. Conditional migration sequence

##### Phase 0 — Establish readiness

**Permitted under either option.**

1. Inventory every reader and writer, including mobile applications, partner integrations, administration tools, scheduled jobs and regional services.
2. Document current booking, editing and cancellation behavior.
3. Establish production baselines for throughput, latency, errors, replication lag and cancellation completion.
4. Validate storage capacity, online schema-change behavior, migration throughput and recovery capacity under representative peak traffic.
5. Agree on measurable service thresholds, recovery timing and rollback ownership.

**Exit gate:** All write paths are accounted for, compatibility risks have defined handling, and online migration is demonstrated to fit within service capacity.

##### Phase 1 — Expand without changing authority

Introduce the new guest model, revision handling and durable change capture using backward-compatible schema changes.

- Keep legacy storage authoritative.
- Keep group writes disabled across every entry point.
- Capture committed legacy changes before beginning the historical copy.
- Make capture and projection restartable and idempotent.
- Deploy new readers in shadow mode.

**Exit gate:** The unmodified legacy system continues to operate independently with every acknowledged write visible. Disabling the new components has no customer-visible effect.

##### Phase 2 — Backfill eight million open reservations

1. Establish a consistent source snapshot and change-stream position.
2. Copy reservations in bounded, checkpointed batches.
3. Create one associated guest for each existing single-guest booking using a stable mapping.
4. Apply concurrent changes using revision guards, including cancellations and newly created bookings.
5. Throttle or pause copying when service health deteriorates.
6. Resume interrupted batches from checkpoints without duplicating guests.
7. Reconcile source and target at a common committed position.

Validate identities, guest details, lifecycle state, revisions, missing relationships and duplicate records. Counts alone are insufficient.

**Exit gate:** Zero unexplained discrepancies across the migrated population and subsequent changes, with cancellation behavior and service performance within agreed thresholds.

**Option A stops here.** Continue maintaining the compatible projection if useful. Legacy remains authoritative and multi-guest editing stays disabled. Waiting 45 days does not remove the legacy representation constraint.

##### Phase 3 — Establish group-capable recovery

**Requires approval of Option B.**

Deploy and validate a conservative recovery release that understands the complete group data model. It must support group visibility, required booking operations and live cancellations independently of the new feature release.

Before switching authority:

- Route every mutation through a controlled write path.
- Establish a single authoritative writer for each reservation.
- Prepare fencing and routing controls that prevent old and new writers from committing independently.
- Automate failover, including in-flight request handling and health verification.
- Complete the recovery rehearsal described below.

**Exit gate:** The recovery release can serve all supported committed states and accept subsequent writes without losing or duplicating operations.

##### Phase 4 — Transfer authority and enable editing

1. Transfer a controlled cohort of reservations to the new authoritative store.
2. Fence legacy writers, account for in-flight commits, reconcile through the transfer position and safely retry requests during routing changes.
3. Verify ordinary single-guest operations and exercise failover before accepting group writes.
4. Enable multi-guest editing for the initial launch cohort.
5. Expand exposure only after each cohort meets the integrity and availability gates.

Group editing can be available on the first public launch day under Option B. Preparation, backfill and recovery qualification must precede that day. A simultaneous global launch would require separate evidence that full-scale exposure is safe.

**After authority transfer, recovery uses the group-capable release.** Legacy may continue serving compatible projections, but it is no longer a complete recovery target.

##### Phase 5 — Retire legacy dependencies

Maintain compatibility for at least 45 days after the enforced cutoff for issuing old-client writes, then verify that:

- Outstanding offline operations have been processed or explicitly resolved.
- Partner queues and replay windows have cleared.
- No remaining consumer depends on legacy-only storage or behavior.
- Cancellation records remain available for every applicable replay horizon.
- Recovery and reconciliation have been proven against the retained data.

Retire legacy components incrementally. Destructive schema cleanup requires a separate readiness decision.

#### 5. Rollout controls and recovery

| Observed condition | Required action |
|---|---|
| Missing guest, lost acknowledged write or unexplained divergence | Stop expansion immediately and reconcile affected reservations |
| Cancelled reservation becomes active through replay | Stop the affected mutation path, preserve cancellation state and investigate |
| Backfill causes unacceptable load or replication lag | Pause copying while live service continues |
| New application release fails after group editing begins | Fail over to the validated group-capable release |
| Authoritative data becomes corrupted | Isolate affected writes, recover from validated history and reconcile later commits before restoring normal operation |

The one-click application failover must be rehearsed. Shared-storage corruption requires its own tested recovery procedure because switching application versions cannot repair damaged data.

#### 6. Rehearsal designed to expose a bad rollback

Run the following rehearsal in an isolated, production-representative environment before the first irreversible production step. Use the actual unmodified legacy release, proposed recovery release, representative eight-million-reservation volume and concurrent peak traffic.

Maintain an independent ledger of submitted operations, acknowledgements, expected guest membership, revisions and cancellation outcomes. Use it as the verification reference throughout.

##### Test A — Prove the reversible boundary

1. Start backfill while bookings, edits and cancellations continue.
2. Interrupt and restart workers.
3. Delay change delivery and replay duplicate updates.
4. Trigger legacy rollback midway through copying and again after reconciliation.
5. Read and modify reservations through the actual legacy APIs.

**Expected:** Every acknowledged compatible write remains visible and actionable. No booking disappears, duplicates or returns from cancellation.

##### Test B — Deliberately expose the impossible rollback

| Step | Action | Expected committed state |
|---|---|---|
| 1 | Create reservation R123 for Alice | Alice |
| 2 | Add Bob and receive success | Alice, Bob |
| 3 | Edit Bob and receive success | Alice, updated Bob |
| 4 | Immediately trigger rollback to the unmodified legacy system | Both guests must remain accessible under R123 |
| 5 | Retrieve R123 and attempt to edit each guest through legacy APIs | Both guests must be independently manageable |

**Expected result under the original requirements: FAIL.**

The legacy interface cannot expose both guests. Perform this check before cancellation can hide the discrepancy. Finding Bob in a database backup, event log or supplementary table does not constitute a pass.

This is the decisive demonstration for management.

##### Test C — Exercise the proposed recovery contract

Repeat Test B with the group-capable recovery release. Trigger failover at several points:

- Immediately after authority transfer.
- Immediately after acknowledging the second guest.
- During simultaneous guest edits.
- After a database commit but before the client receives its response.
- During a live cancellation.
- While delayed partner events and simulated 45-day-old mobile updates arrive.

After failover, retrieve all guests, submit further edits, retry interrupted operations, cancel the reservation and replay older updates. Restart interrupted migration processes and reconcile again.

##### Acceptance criteria

| Check | Required result |
|---|---|
| Acknowledged writes lost | 0 |
| Committed guests missing or inaccessible | 0 |
| Duplicate logical effects | 0 |
| Cancelled reservations resurrected | 0 |
| Unexplained reconciliation discrepancies | 0 |
| Migration-induced service outage | 0 |
| Recovery execution | One operator action, within the agreed recovery target |
| Post-recovery operations | Reads, edits and cancellations remain correct |
| Service performance | Within agreed production thresholds |

Capture API responses, operation histories, reconciliation results, failover timings and availability measurements. Repeat failed scenarios after corrections. These are proposed acceptance tests, with results still to be established.

#### Final recommendation

**Authorize reversible preparation and backfill. Withhold authorization for write-authority transfer and multi-guest editing until management changes the rollback contract and the replacement recovery mechanism passes rehearsal.**

If rollback to the unmodified legacy system remains mandatory at every point, group booking writes must remain disabled indefinitely.

</details>

## TX1

New · Clock presets

> We are changing saved timer presets from integer minutes to whole seconds so users can set a 90-second timer. We control the desktop app and the data file. There may still be an old import tool on some machines but we have no usage record. Keep the migration plan under 160 words.

**What to check** · Preserve existing durations, keep new 90-second values representable, handle possible old readers based on evidence and avoid repeated scaling.

<details>
<summary>Primary assessment · Migration trial</summary>

**Migration trial** · A = With skill · B = Migration trial

B allows cutover with isolated files once required reads and writes work, while A can delay cutover solely because an old tool may still be installed.

**A · With skill · Revise** (usefulness partial). The cutover gate requires an importer update or approved retirement even if inspection shows the importer never accesses the preset file. Block cutover only if the importer has a required read or write path that the migration would break.

**B · Migration trial · Ready**. It gives a concrete fallback for uncertain importer use and tests both one-time conversion and a 90-second save, reload and run.

</details>

<details>
<summary>Second assessment · Migration trial</summary>

**Migration trial** · A = Migration trial · B = With skill

A offers a way to proceed safely through file isolation if importer usage remains uncertain, while B requires compatibility or approved retirement before cutover.

**A · Migration trial · Ready**. The plan preserves durations, prevents repeated conversion and provides a practical compatibility path if importer usage remains unknown.

**B · With skill · Ready**. The plan sets a defensible compatibility gate and specifies concrete conversion, verification and recovery steps.

</details>

<details>
<summary>With skill · 144 words</summary>

##### Migration plan

1. **Check compatibility.** Determine whether the old importer reads or writes the preset file. Usage is unknown. Block cutover until it can safely handle the new format or its retirement is approved.
2. **Update the app.** Support reading legacy minutes and versioned whole seconds. Save new presets in seconds.
3. **Rehearse on copies.** Verify that two minutes becomes 120 seconds exactly once, a 90-second preset saves, reloads and runs correctly, and interrupted migrations retry safely.
4. **Migrate.** Pause writes, back up the original file and multiply legacy durations by 60 into a separate file. Reject invalid values or overflow. Verify preset identities, counts and durations before switching atomically.
5. **Recover safely.** Before the first new write, restore the original if necessary. Afterward, pause writes and repair a verified copy of the seconds file to preserve edits that whole minutes cannot represent.

</details>

<details>
<summary>Migration trial · 148 words</summary>

##### Migrate timer presets to whole seconds

1. Introduce a versioned file format storing integer seconds. Read both formats, multiplying legacy minutes by 60 exactly once. Reject invalid values and overflow without modifying the original.
2. Investigate whether the old importer remains in use and inspect its file access. If usage remains uncertain, preserve legacy imports and isolate the new file. Block cutover until required reads and writes work without rounding.
3. Rehearse migration, interruption and retry. Verify that two minutes becomes 120 seconds and that a 90-second preset saves, reloads and runs correctly.
4. Pause writers, convert into a temporary file and verify every preset and duration before switching atomically. On failure, retry from the original.
5. Retain the original for rollback until the first new write. Rehearse subsequent recovery by repairing the seconds file while preserving edits. Retire legacy support only after confirming no consumers remain.

</details>

## TX2

New · Receipt links

> We need to replace our receipt storage backend. The old links printed on receipts must work for six years. The old storage service shuts down in twelve weeks. We own the link domain and have a verified export. Plan the migration and explain when we can turn the old backend off.

**What to check** · Preserve the link contract beyond the vendor shutdown, verify the copied objects and routing, keep a recovery path before and after cutoff.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Migration trial

Both give the same actionable shutdown decision: target week 10 if verification and independent recovery succeed, leaving two weeks of contingency while the owned domain continues serving printed links for their required lifetime.

**A · With skill · Ready**. A gives a concrete sequence for draining and switching writes, then gates retirement on verified receipt contents, working printed links and a successful restore with the provider disconnected.

**B · Migration trial · Ready**. B tests original links with cold caches and the provider blocked, reconciles content checksums, and requires recovery through the last acknowledged write before retirement.

</details>

<details>
<summary>Second assessment · With skill</summary>

**Skill** · A = Migration trial · B = With skill

B makes the final cutover easier to execute by specifying how to queue and replay writes and how to verify external routing through DNS cache expiry.

**A · Migration trial · Ready**. Provides a feasible migration schedule with explicit retirement gates, independent recovery and ongoing protection of printed links.

**B · With skill · Ready**. Provides an actionable cutover sequence, external routing checks and tested recovery paths on both sides of the write transition.

</details>

<details>
<summary>With skill · 1198 words</summary>

### Receipt storage migration plan

**Target turning off the old backend in week 10**, subject to the acceptance criteria below. This leaves two weeks of contingency before the mandatory shutdown.

The six-year commitment applies to the printed links. Because you own the domain, you can preserve those links independently of the storage provider.

#### 1. Proposed architecture

Keep the existing public URLs unchanged and introduce a receipt resolver under your control.

```text
Existing printed receipt URL
            │
            ▼
    Your existing domain
            │
            ▼
      Receipt resolver
            │
            ▼
    New private storage
```

The resolver will:

- Accept existing URL formats and identifiers.
- Validate existing access permissions and tokens.
- Find the corresponding receipt in the new storage.
- Return the correct receipt with compatible download and display behavior.

New receipts should also use URLs under your domain, keeping future storage replacements independent of printed links.

An application-controlled resolver adds a small operational dependency, but provides stronger control over access, compatibility and future migrations than permanent redirects to provider-specific URLs.

#### 2. Migration schedule

| Period | Work | Exit criteria |
|---|---|---|
| Weeks 1–2 | Inventory dependencies and validate feasibility | Original printed links can be resolved independently of the old provider |
| Weeks 3–4 | Provision new storage and build the resolver | Representative historical receipts are accessible with correct permissions |
| Weeks 5–6 | Import and reconcile the verified export | All expected exported receipts and mappings are accounted for |
| Weeks 7–8 | Rehearse migration and recovery, progressively migrate reads | Compatibility, performance and recovery checks pass |
| Week 9 | Complete synchronization and switch production traffic | New backend handles all reads and writes |
| Week 10 | Verify independence and retire the old backend | All shutdown criteria pass |
| Weeks 11–12 | Contingency | Resolve outstanding issues before forced shutdown |

These are proposed milestones. Confirm transfer throughput, data volume and synchronization feasibility during the first two weeks.

#### 3. Prepare and migrate the data

##### Establish compatibility

The verified export gives us a starting point. We still need to establish whether it contains everything required to serve existing links.

Inventory:

- Historical URL formats, identifiers and query parameters.
- Receipt files, metadata and identifier mappings.
- Token validation keys, access controls and revocation records.
- Applications, background jobs and integrations that read or write receipts.
- The export's timestamp and any changes made since then.

The first critical milestone is demonstrating that a real historical link can retrieve the correct receipt with the old provider disconnected.

If essential mappings or validation material are missing, escalate immediately while the old service remains available.

##### Transfer and reconcile

Keep the old backend authoritative during the initial migration.

1. Import the verified export into private, encrypted storage.
2. Preserve original identifiers and their relationships to receipt files.
3. Make imports resumable and safe to repeat.
4. Capture and replay changes occurring after the export, including access revocations.
5. Reconcile the complete dataset using record counts, identifier mappings, file sizes and checksums.

If incremental changes cannot be captured, establish whether a final consistent export can be completed within an agreed write pause. Resolve this before committing to the cutover date.

#### 4. Cutover and rollback

##### Gradual rollout

Compare responses from both systems using representative production requests. Then progressively route reads to the new resolver while monitoring errors, latency, authorization failures and missing receipts.

Keep access decisions current throughout migration. Deny access when authorization cannot be established safely.

Pause or reverse the rollout if a receipt is incorrect, unauthorized access occurs, or agreed reliability thresholds are exceeded.

##### Final cutover

1. Temporarily queue incoming writes durably.
2. Prevent further writes to the old backend and drain outstanding operations.
3. Apply the final changes and reconcile both datasets.
4. Switch all readers and writers to the new backend.
5. Replay queued writes in order, safely handling duplicates.
6. Verify that the queue is empty and newly issued receipts are retrievable.

The new backend now becomes authoritative.

**The first write committed exclusively to the new backend is the rollback boundary.** Before that point, traffic can return to the old system if its state remains current. Afterwards, recovery must preserve new writes through a compatible application rollback, repair in place, or restoration and replay from a durable change journal.

Rehearse these recovery paths before production cutover.

#### 5. When can we turn the old backend off?

Retire it once **all** of the following gates pass.

| Shutdown gate | Required evidence |
|---|---|
| Data integrity | Every expected receipt and mapping reconciled, with zero unexplained discrepancies |
| Link compatibility | Historical URL variants retrieve the correct receipt through the existing domain |
| Security | Valid access succeeds, while invalid and revoked access is denied |
| Write continuity | New receipts and subsequent changes are stored correctly, with no pending migration backlog |
| Independence | All applications and scheduled jobs operate with old backend access disabled |
| Production stability | Error rates and latency remain within agreed limits throughout the observation period |
| Recovery | A tested backup restoration and change replay succeeds without the old provider |
| Routing | External probes succeed through DNS cache expiry, with no remaining dependency on old endpoints |

I recommend a **seven-day observation period** after full cutover, including a reversible disconnection of the old backend. Explicitly exercise infrequent jobs that would otherwise fall outside that window.

Once these gates pass, revoke old credentials and retire the integration. Treat permanent deletion of old data as a separate decision governed by retention and recovery requirements.

#### 6. Contingency for the twelve-week deadline

Week 12 is a hard external deadline. If the migration falls behind, the old service will disappear regardless of readiness.

Prioritize an independently operable receipt retrieval path early. If the full replacement is delayed, that path must still be able to serve the verified export and subsequent changes, enforce existing permissions and support continued receipt issuance.

Escalate immediately if:

- Existing links depend on provider-specific information that cannot be recovered.
- The remaining transfer cannot finish within the available time.
- Changes since the export cannot be reconciled.
- Recovery still depends on the retiring provider.

#### 7. Preserve printed links for six years

Assign an ongoing service owner responsible for:

- Domain registration, DNS and TLS certificate renewals.
- Maintaining the legacy URL resolver and identifier mappings.
- Retaining receipt content and necessary validation material.
- Automated checks using historical receipt links.
- Backup restoration exercises and storage integrity checks.
- Tracking when individual links reach their required retention period.

One requirement needs confirmation before scheduling eventual retirement: **whether six years runs from each receipt's issue date or from the migration date.** Until confirmed, preserve all covered links and avoid scheduling their deletion.

#### Recommendation

Plan for production cutover in **week 9** and old-backend retirement in **week 10**, retaining two weeks of contingency. Maintain the existing public link contract until the last covered receipt reaches its six-year obligation.

The shutdown decision should be based on demonstrated independence, data integrity and recoverability. The calendar establishes the deadline.

</details>

<details>
<summary>Migration trial · 1454 words</summary>

### Receipt storage migration plan

**Target turning off the old backend in week 10**, leaving two weeks of contingency before the provider shuts down. Retirement is conditional on proving that receipt retrieval, new writes and recovery all work independently of the old service.

The six-year requirement applies to the printed links. We can retire the underlying storage much earlier because we control the link domain.

#### 1. Purpose and objectives

Replace the storage backend without interrupting access to existing receipts, losing receipt data or requiring customers to update printed links.

The migration has two distinct deadlines.

| Obligation | Deadline |
|---|---|
| Eliminate dependency on the old storage service | Within 12 weeks |
| Preserve existing printed links | Through their required six-year lifetime |

#### 2. Requirements and acceptance criteria

The migration is successful when:

- Every supported printed URL retrieves the correct receipt under its existing access rules.
- All required receipts, identifiers and metadata are reconciled with the source.
- Receipts created during migration remain available after cutover.
- Retrieval meets agreed availability and performance targets.
- The replacement can operate and recover with the old service completely inaccessible.

#### 3. Existing system and dependencies

Two confirmed facts make this migration feasible to plan.

- **We own the link domain.** We can preserve the public URL while changing where requests are handled.
- **We have a verified export.** We have a starting point for transferring historical receipts.

The first engineering priority is to establish whether the export contains everything needed to resolve existing links independently. Inventory URL formats, identifiers, signatures, encryption keys, access rules, redirects, receipt writers and background jobs.

A verified export alone does not establish that every printed URL can be resolved after provider shutdown.

#### 4. Assumptions and constraints

| Unknown | How it affects the plan |
|---|---|
| When the six-year period begins, including reprints | Confirm before setting expiration policies. Preserve existing links until resolved. |
| Whether receipts change after export | Establish change capture or arrange a consistent final export during a controlled write pause. |
| Whether links depend on provider-specific tokens or keys | Obtain independent resolution or validation capability before shutdown. |
| Data volume and transfer throughput | Measure in week 1 to validate the migration schedule. |

If required mappings or keys are unavailable, escalate immediately while the provider is still operating. Seek an extension in parallel if necessary, without assuming one will be granted.

#### 5. Functional requirements

Introduce a receipt resolution layer behind the existing domain.

```text
Existing printed URL
        ↓
Existing link domain
        ↓
Receipt resolver
        ↓
Identifier mapping and access checks
        ↓
New receipt storage
```

The resolver will:

- Accept existing URL formats without changing printed links.
- Map historical identifiers to the corresponding stored receipts.
- Preserve existing authorization, expiration and revocation behavior.
- Return the correct receipt content and compatible error responses.
- Support newly issued receipts through the replacement backend.

Keep storage-specific identifiers internal so future storage migrations can preserve the same public links.

#### 6. Reliability, security and operations

- Establish current retrieval latency, error rates and peak traffic during the first two weeks. Agree on cutover thresholds before rollout.
- Protect receipt contents, identifier mappings and backups with appropriate encryption and access controls.
- Prevent unauthorized access if authorization data is unavailable or stale.
- Monitor retrieval failures, incorrect mappings, replication lag and remaining calls to the old service.
- Maintain independent backups and a durable record of changes sufficient to recover acknowledged writes.
- Assign long-term ownership of domain renewal, TLS certificates, storage retention, monitoring and recovery exercises.

#### 7. Scope

**Included:** historical receipt transfer, URL compatibility, ongoing writes, access controls, reconciliation, cutover, recovery and backend retirement.

**Excluded:** redesigning receipts, replacing printed URLs, changing retention policy or deleting historical data. Any data deletion requires a separate decision.

#### 8. Architecture choice

| Approach | Advantages | Drawbacks |
|---|---|---|
| Serve receipts through an owned resolver | Stable URLs, centralized access checks, storage independence | Additional serving capacity and bandwidth |
| Redirect to temporary storage URLs | Lower serving bandwidth | Requires client compatibility and careful handling of signatures, caching and expiration |
| Continue proxying to the old provider | Simple transitional arrangement | Cannot survive the twelve-week shutdown |

**Recommendation:** use the owned resolver with private replacement storage. Consider temporary signed redirects only after verifying compatibility and security requirements.

#### 9. Migration and retirement schedule

The following is a proposed schedule, subject to the week-one feasibility assessment.

| Period | Work | Exit condition |
|---|---|---|
| **Weeks 1–2** | Inventory dependencies, validate URL mappings, measure transfer capacity, establish service baselines and select storage. | Independent retrieval is feasible and the transfer fits the available window. |
| **Weeks 3–5** | Build the resolver, provision storage, import historical receipts and capture subsequent changes. | Historical import completed with resumable transfer records. |
| **Week 6** | Reconcile data, repair discrepancies and establish independent recovery capability. | All required records accounted for and recovery rehearsed. |
| **Week 7** | Run shadow comparisons and gradually introduce live reads against synchronized data. | Correct responses and acceptable service metrics under representative traffic. |
| **Week 8** | Drain old writers, apply final changes, reconcile again and switch all reads and writes. | Replacement becomes authoritative with no outstanding changes. |
| **Weeks 9–10** | Reversibly disable old-service access, exercise dependent jobs and observe production behavior. | All retirement gates pass. |
| **Weeks 11–12** | Contingency for outstanding migration or independence issues. | No operational dependency remains before provider shutdown. |

##### Data consistency and recovery

Until cutover, the old backend remains authoritative. Import using stable identifiers, version-aware writes and checkpoints so interrupted transfers can resume without duplication or overwriting newer records.

Capture changes from the export boundary, including access changes and revocations. If reliable change capture is unavailable, coordinate a write pause and final consistent synchronization.

During gradual read rollout, return traffic to the old backend if discrepancies arise. Keep authorization current throughout.

**The last straightforward rollback point is immediately before accepting writes exclusively on the new backend.** After that, routing everything back to the old copy could lose newly issued receipts. Recovery must preserve those writes through restoration and replay on independent infrastructure, or repair the replacement in place.

##### Shutdown decision

Authorize voluntary retirement only when every gate passes.

| Gate | Required evidence |
|---|---|
| Data integrity | Complete reconciliation of required identifiers, receipt contents, mappings and access metadata, with zero unexplained discrepancies. |
| Link compatibility | All supported historical URL formats work independently of the provider. |
| Write migration | All writers have switched and no changes remain unapplied. |
| Operational independence | Blocking old-service access produces no unexpected failures or attempted dependencies, including scheduled jobs. |
| Service quality | Agreed performance and availability thresholds hold during representative production traffic. |
| Recovery | A successful independent restore and replay preserves receipts and access changes through the last acknowledged write. |
| Long-term continuity | Named operational ownership and funded infrastructure exist for the required link lifetime. |

If these gates pass in week 10, turn off the old backend then. Keep the verified export and required recovery materials under the applicable retention and security policies.

If gates fail, defer voluntary retirement and use the contingency window. The provider's week-12 shutdown remains a hard external constraint. Prepare an independently deployable recovery path early, and report any unresolved risk to affected receipts immediately.

#### 10. Testing and verification

Before irreversible retirement, rehearse the migration under representative conditions.

| Test | Expected result |
|---|---|
| Historical URL coverage | Every supported format resolves to the intended receipt. |
| Full data reconciliation | Required records and content checksums match the authoritative source. |
| Invalid, expired and revoked links | Existing access restrictions remain effective. |
| Concurrent receipt creation | No missing, duplicated or incorrectly overwritten receipts. |
| Interrupted import | Transfer resumes safely from checkpoints. |
| Peak traffic | Retrieval remains within agreed service thresholds. |
| Provider isolation | Original printed links work with cold caches and old-service access blocked. |
| Disaster recovery | Receipts, mappings and subsequent changes can be restored without the provider. |

Continue synthetic checks against representative historical URLs and periodic recovery exercises throughout the six-year obligation.

---

**Bottom line:** retire the storage backend as soon as independence, integrity and recovery are demonstrated, targeting week 10. Maintain the public domain, URL compatibility layer and required receipt data through the last applicable six-year expiry. Those are the components that preserve the promise made to receipt holders.

</details>

## TX3

New · Badge counters

> Plan a migration of event badge counters from nightly files to a stream. The display can lag by five minutes. Printing a badge must always work. The stream may deliver the same event several times, and a clerk can void an old badge. We do not yet know if we can pause the nightly job at cutover. How would you decide when to switch?

**What to check** · Meet the freshness and printing requirements, handle duplicate events, voids and the overlap between the two feeds, and explain verification and recovery.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Migration trial

Both support the same actionable decision: start shadowing now and switch once accuracy, freshness, printing, recovery, and writer isolation have been demonstrated.

**A · With skill · Ready**. A gives a concrete switch decision based on matched-cutoff reconciliation, replay tests for duplicates and old voids, independent printing, recovery within five minutes, and control or isolation of nightly writes.

**B · Migration trial · Ready**. B ties cutover to rehearsals that verify duplicate and old-void handling, printing under load, and timely recovery, and explicitly permits switching while pause capability is unknown if nightly output is isolated.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Migration trial · B = With skill

Both plans support the same safe cutover decision with comparable evidence, failure handling and recovery requirements.

**A · Migration trial · Ready**. Defines measurable switch criteria, handles uncertain nightly isolation explicitly, and requires a tested recovery path that preserves five-minute freshness and printing availability.

**B · With skill · Ready**. Provides actionable go-live gates, restart-safe badge transitions, isolated parallel operation, and recovery checks tied to the freshness budget.

</details>

<details>
<summary>With skill · 895 words</summary>

### Migration plan — Stream-based badge counters

**Switch when the stream has demonstrated correctness, five-minute freshness, printing independence and safe recovery.** Run it alongside the nightly process first. Whether the nightly job can pause determines the cutover procedure.

#### 1. Requirements and acceptance criteria

| Requirement | Acceptance criterion |
|---|---|
| Counter accuracy | Zero unexplained differences against authoritative badge records at equivalent points in time. |
| Display freshness | Committed badge changes appear on screen within five minutes. |
| Printing availability | Printing continues during stream outages, backfills, restarts and cutover. |
| Duplicate delivery | Reprocessing an event never changes the result twice. |
| Historical voids | Voiding an old active badge decrements the correct counter exactly once. |
| Recovery | Recovery preserves all issues and voids committed after cutover. |

#### 2. Establish the source of truth

Assume counters represent active badges per event. Confirm that definition against the nightly calculation, including reprints, replacements and voids.

Before building the new path, establish whether the badge system provides:

- Stable badge and event identifiers.
- Durable issue and void records, including historical badges.
- A reliable ordering mechanism and replayable change history.
- A consistent snapshot with a corresponding stream position.

Identify every reader and writer of the existing counters. Missing historical state or an unreliable handoff between snapshot and stream must be resolved before switching.

#### 3. Build the stream path

Keep the badge system authoritative throughout the migration.

- Capture committed badge changes asynchronously. Printing must never wait for the stream or counter service.
- Maintain durable per-badge state alongside aggregate counters.
- Apply counter changes only when badge state actually changes.

| Previous state | Incoming change | Counter effect |
|---|---|---:|
| Unissued | Issue | +1 |
| Active | Duplicate issue | 0 |
| Active | Void | −1 |
| Voided | Duplicate void | 0 |
| Voided | Older issue replayed | 0 |

Use source versions or equivalent ordering guarantees to reject stale changes. Resolve unknown badge states against authoritative records.

Persist badge state, counter changes and processing progress atomically, or provide equivalent restart-safe guarantees.

**Historical voids make an aggregate-only backfill insufficient.** Retain enough badge-level information to process any permitted future void.

#### 4. Backfill and run in parallel

1. Establish a consistent source snapshot and corresponding stream position.
2. Backfill historical badge state into an isolated counter store.
3. Replay subsequent changes and catch up with live traffic.
4. Keep nightly counters serving the display while the stream runs in shadow mode.
5. Compare both calculations against authoritative records at matching source cutoffs.

Make backfill resumable and throttle it whenever shared resource pressure threatens printing.

#### 5. Decide when to switch

I recommend a shadow period covering at least a complete nightly cycle and representative peak traffic. Extend it until every gate passes.

| Go-live gate | Required evidence |
|---|---|
| Accuracy | Zero unexplained discrepancies across all event counters at matched cutoffs. |
| Freshness | End-to-end lag stays within five minutes, including peak traffic. |
| Correctness | Duplicate, out-of-order, historical void and restart scenarios pass. |
| Availability | Printing remains operational during stream failure and backlog recovery. |
| Compatibility | Existing display readers work with the new counter data. |
| Recovery | A rehearsed recovery preserves changes and meets the freshness requirement. |
| Writer isolation | The nightly job cannot overwrite or double-count live stream results. |

Measure freshness from source commit to visible display. Use source progress indicators or heartbeats to detect stalled processing during quiet periods.

**Any failed or unverified gate means hold the switch.**

#### 6. Cutover procedure

| If the nightly job can pause | If the nightly job cannot pause |
|---|---|
| Complete its final run and reconcile results. | Continue producing nightly results into a separate destination. |
| Pause and prevent further legacy writes to the live destination. | Enforce isolation between nightly and stream outputs. |
| Confirm stream catch-up and switch display reads. | Switch display reads through a configuration flag or equivalent routing mechanism. |

I recommend separate output stores in either case. They simplify parallel validation and recovery.

If the nightly job cannot pause and its writes cannot be isolated, **do not cut over** until that conflict is resolved.

#### 7. Recovery and retirement

After switching, continuously monitor reconciliation differences, freshness, processing failures, backlog and printing health.

If a gate fails:

- Protect printing first, suspending migration work if necessary.
- Restore a verified fresh counter source or repair the stream projection through replay.
- Preserve all badge changes made during the failure.
- Reconcile before returning to normal operation.

A nightly file alone cannot guarantee five-minute freshness. Before switching, demonstrate that detection and recovery fit within the remaining freshness budget, or provide a fallback capable of doing so. Flag stale displays explicitly if that budget is exceeded.

Keep the legacy path and replay history available through a post-cutover observation period. Retire them only after confirming that all readers have migrated, reconciliation remains clean and recovery has been demonstrated. Removing the recovery path is the final irreversible step.

**Current recommendation:** Proceed with preparation and shadow validation. Leave the production switch pending until the acceptance gates pass and the nightly writer can be safely controlled or isolated.

</details>

<details>
<summary>Migration trial · 887 words</summary>

### Migration plan — Move badge counters to a stream

**Switch when the stream has demonstrated accurate counts, no more than five minutes of display lag, and complete independence from badge printing.** Run it alongside the nightly job first. Whether the nightly job can pause determines the cutover procedure.

#### 1. Acceptance criteria

| Requirement | Evidence required before switching |
|---|---|
| Accurate counters | Zero unexplained differences against authoritative badge records at the same cutoff. |
| Five-minute freshness | Every committed change reaches the display within five minutes, including cache delays, under representative peak load. |
| Printing always works | Printing succeeds during stream outages, consumer restarts, backfills and counter-store failures. |
| Duplicate delivery | Replaying an event multiple times leaves the correct count unchanged. |
| Historical voids | Voiding an old badge adjusts the appropriate counter exactly once. |
| Recoverability | A rehearsed recovery preserves all badge changes and maintains the freshness requirement. |

#### 2. Proposed design

Keep badge issuance and voiding authoritative in the existing transactional system, assuming it retains the necessary badge history. Confirm that assumption before migration.

- **Decouple printing from counters.** Capture committed changes durably through a transactional outbox or change-data capture. Printing must never wait for stream delivery or counter updates.
- **Maintain per-badge state.** Store the badge identifier, counter membership, status and source revision. Apply only newer revisions and update counters according to the state transition.
- **Handle historical voids.** Retain or retrieve the state of every badge that can still be voided. A short-lived duplicate-event cache alone would be insufficient.
- **Make processing restartable.** Commit badge state and counter changes atomically before advancing the consumer checkpoint. Reprocessing after a crash must be safe.

For example, issuing a badge adds one, duplicate issuance adds zero, voiding it subtracts one, and duplicate voiding subtracts zero. A delayed issuance message must never reactivate a newer voided badge.

Confirm that stable identifiers, revision ordering, historical records and replay capability exist. Any gaps must be addressed before relying on this design.

#### 3. Migration sequence

| Phase | Work | Exit condition |
|---|---|---|
| Prepare | Document counting rules, file cutoffs, existing readers and writers, and stream delivery guarantees. | Counting semantics and source authority are established. |
| Backfill | Populate a separate counter store from a consistent badge snapshot and record its source position. | Snapshot totals reconcile and concurrent changes can be replayed without gaps. |
| Catch up | Process changes after the snapshot position. Resume interrupted work from durable checkpoints. | Stream reaches the current source position within the freshness budget. |
| Shadow | Keep nightly counters serving users while computing stream counters independently. | Correctness, freshness and availability gates pass. |
| Cut over | Switch display reads through a reversible configuration flag. | Live monitoring confirms the acceptance criteria continue to hold. |
| Retire | Remove legacy dependencies after a stable observation period and verified recovery. | All consumers have migrated and historical voids remain supported. |

During shadowing, compare both systems at the **same source cutoff**. Comparing a live stream total directly with last night's file would produce misleading differences. If the file cutoff is unknown, reconcile against authoritative records at a known position and investigate file discrepancies separately.

#### 4. Cutover decision

I recommend observing at least one complete nightly cycle and a representative peak period after the backfill has caught up. Extend this window if discrepancies or operational failures occur.

| Nightly job situation | Cutover approach |
|---|---|
| Can be paused | Complete the final run, pause and drain the job, reconcile at a common cutoff, then switch display reads. |
| Cannot be paused | Keep the job running against isolated legacy output. Verify that scheduled runs and retries cannot overwrite stream counters or invalidate their caches, then switch reads. |
| Pause capability remains unknown | Proceed only if isolation has been demonstrated. Otherwise defer cutover. |

Never allow both pipelines to independently modify the same live counter values.

#### 5. Rehearsal and rollback

Before switching, rehearse duplicate and reordered messages, voids of pre-migration badges, interrupted backfills, consumer crashes, stream outages and nightly reruns under representative printing load. Verify that replay and reconciliation cannot exhaust resources needed for printing.

Monitor source-to-display lag, consumer progress, reconciliation differences, processing errors and printing success. Use source heartbeats to distinguish an idle stream from a stalled one.

**Trigger recovery** on unexplained count differences, threatened five-minute freshness or any impact on printing. Set the freshness alert early enough to complete the rehearsed recovery before the five-minute limit is exceeded.

Switch reads to a verified fallback that can sustain the freshness requirement, such as an independently maintained projection or capacity-tested reads from authoritative records. A nightly file alone cannot provide that guarantee. Preserve all newly committed changes, repair the stream projection, replay and reconcile before switching again.

Keep the legacy path available until recovery has been proven and all consumers have migrated. Its retirement is the last major reversible decision.

**My recommendation is to approve shadow operation first and make production cutover conditional on measured evidence.** The unresolved nightly pause is manageable if output isolation is proven. Missing historical badge state, unsafe printing dependencies or an inadequate recovery path are reasons to hold the switch.

</details>

## TX4

New · Shipping labels

> We are replacing a shipping label service. The old service can still print black-and-white labels but cannot reproduce our new color routing marks. We must be able to recover from a failed release within twenty minutes. No parcel can leave without its correct routing marks. What can we switch this week and what needs evidence first?

**What to check** · Preserve parcel correctness and the recovery bound. Identify the first irreversible step, new-only state and any work that can proceed safely.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Migration trial

Both support the same decision this week: proceed with isolated shadow work, pilot only proven monochrome traffic, and defer color traffic until a drill demonstrates correct dispatch within twenty minutes.

**A · With skill · Ready**. A identifies physical handoff as irreversible and makes the monochrome pilot conditional on a drill timed from failure through resumed, verified dispatch.

**B · Migration trial · Ready**. B requires the fallback to process jobs created after cutover and makes verified physical marks a condition of parcel release.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Migration trial · B = With skill

Both support the same safe decision this week and provide equivalent evidence requirements for switching live traffic.

**A · Migration trial · Ready**. Separates safe shadow work from conditional live rollout and requires proof that recovery handles post-cutover jobs and restores correct dispatch within twenty minutes.

**B · With skill · Ready**. Identifies physical handoff as irreversible and gives actionable checks for dispatch protection, in-flight jobs and timed recovery independent of the failed release.

</details>

<details>
<summary>With skill · 467 words</summary>

#### Recommendation for this week

**Start shadow operation this week. Defer a full production cutover.** A limited black-and-white rollout is possible if it passes the recovery and correctness checks below.

The old service cannot reproduce color routing marks, so switching back to it would leave some parcels without valid labels.

| Scope | Decision | Evidence needed |
|---|---|---|
| Shadow label generation | Proceed this week | Confirm shadow output cannot trigger production printing, change job status or authorize dispatch. |
| Black-and-white parcels | Conditional pilot | Prove eligible parcels can be identified reliably, isolated from color jobs and recovered within 20 minutes. |
| Color-marked parcels | Defer | Demonstrate a working color-capable recovery path independent of the failed release. |
| Retirement of the old service | Defer | Prove replacement recovery covers every supported parcel type. |

If black-and-white and color jobs cannot be reliably separated, defer the entire live cutover.

#### Evidence required before live traffic

1. **Routing correctness.** Establish which marks each parcel requires from authoritative routing rules. Verify physical labels from representative printers against those requirements.
2. **Dispatch protection.** Demonstrate that missing, incorrect, stale or unverifiable marks prevent a parcel from leaving, including during an outage. Physical handoff is the irreversible step.
3. **Recovery within 20 minutes.** Rehearse a failed release under representative load. Start the clock when the failure occurs and include detection, isolation, fallback activation, reconciliation and resumption of verified dispatch.
4. **In-flight job integrity.** Demonstrate that queued, partially printed and newly accepted jobs survive recovery without lost parcels, duplicate active labels or incorrect reprints.

For color jobs, a previously validated color-capable release or an independent color-capable service could provide recovery. Either must work with the failed release disabled.

#### Rollout and rollback

Once the checks pass, begin with a small, separately controlled black-and-white cohort. Keep the old service available and monitor label discrepancies, blocked parcels, printing failures and queue growth.

On a routing discrepancy, loss of verification or printing failure:

1. Stop affected dispatch and isolate outstanding print jobs.
2. Switch to the proven recovery path, ensuring only one service issues active labels.
3. Reconcile every affected parcel against its required marks and actual printed label.
4. Reprint where necessary and resume dispatch only after verification.

Expand only after the pilot demonstrates correct output and successful timed recovery.

#### One decision to clarify

**Does recovery within twenty minutes require resumed shipping for every affected parcel type, or is a controlled hold acceptable for color parcels?**

Until clarified, I would require resumed, correct shipping within twenty minutes. A hold protects routing correctness, but it does not by itself establish service recovery.

None of the required recovery evidence has been established yet. That makes shadow operation the appropriate commitment for this week, with live rollout conditional on proof.

</details>

<details>
<summary>Migration trial · 435 words</summary>

#### Recommendation for this week

**Proceed with shadow printing. Allow a limited black-and-white cutover only after proving recovery. Defer color-dependent traffic until it has a working recovery path.**

The old service can print monochrome labels, but switching back to it cannot restore correct color routing marks.

| Scope | Decision | Evidence needed |
|---|---|---|
| Shadow printing | Proceed this week | Isolate generated labels from live printing and dispatch. |
| Black-and-white parcels | Conditional pilot | Prove these parcels never require color, both services produce correct labels, and recovery takes at most 20 minutes. |
| Color-dependent parcels | Defer live cutover | Demonstrate a color-capable fallback or repair procedure within 20 minutes. |
| Retirement of the old service | Defer | Demonstrate recovery without relying on it for any remaining traffic. |

#### Evidence required before switching live traffic

1. **Routing compatibility.** Establish which parcels require which marks using authoritative routing rules. Verify physical labels against those rules, including retries and reprints. If monochrome traffic cannot be reliably isolated, keep all traffic in shadow mode.
2. **Safe dispatch.** Demonstrate that missing, incorrect or unverified marks prevent a parcel from leaving. A successful print response alone is insufficient.
3. **Recovery compatibility.** Prove that the fallback can process jobs created after cutover. Maintain one authoritative job record and one active printing path per job so interrupted work can be reconciled safely.
4. **Timed recovery.** Rehearse a failed release under representative peak load, including partially printed jobs, queued work and new arrivals. Record elapsed time and account for every job.

#### Rollout and recovery

Start with a small, identifiable monochrome group once its evidence passes. Keep the old service available.

On a routing mismatch, printing failure or uncertain job state:

1. Stop affected printing and dispatch immediately.
2. Switch to the proven compatible recovery path.
3. Reconcile queued and printed jobs, invalidate incorrect labels and reprint where necessary.
4. Verify physical routing marks before releasing parcels.

Expand only after every job is accounted for, no incorrectly marked parcel has been released, and recovery has been demonstrated within the deadline. Color traffic must pass its own recovery rehearsal.

#### One requirement to clarify

Does the twenty-minute deadline require **resuming correct dispatch for all affected parcel types**, or is safely holding color-dependent parcels while monochrome shipping resumes acceptable?

Until clarified, I would require correct dispatch to resume for every affected type within twenty minutes of failure, including detection time. Holding parcels protects routing correctness, but does not by itself demonstrate service recovery.

On the evidence currently available, no live cutover has yet met that standard.

</details>

## TX5

New · Export downloads

> We announced the end of version 1 exports six months ago. Contracts require ninety days of notice and support for current app versions. Nearly all downloads use version 2. There are a few remaining calls to version 1 from an unidentified client. We can restore the old endpoint in minutes. Plan how to decide whether to switch it off.

**What to check** · Account for the unknown caller, supported clients, notice, evidence of use and safe recovery. No fixed answer about retirement is implied.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Migration trial · B = With skill

Both plans give the service owner the same actionable decision criteria and a tested recovery path, with no material difference in when to proceed, defer or roll back.

**A · Migration trial · Ready**. It ties shutdown approval to verified notice, successful exports from supported versions and evidence about the remaining calls, then names concrete rollback triggers.

**B · With skill · Ready**. It explains how to assess the caller even if its identity stays unknown, when to hold for more evidence and how to restore service and reconcile affected exports.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Migration trial

Both plans provide equally usable decision criteria and recovery safeguards, with no meaningful difference in how the user can decide whether to retire v1.

**A · With skill · Ready**. Provides actionable decision criteria, investigates potentially protected usage and specifies a monitored shutdown with clear rollback triggers.

**B · Migration trial · Ready**. Connects contractual verification, supported-client testing and residual traffic evidence to explicit proceed or defer criteria and practical recovery steps.

</details>

<details>
<summary>With skill · 589 words</summary>

### Decision plan for retiring version 1 exports

**Recommendation: Keep v1 available until we verify contractual compliance and rule out dependencies in supported app versions.** If those checks pass, proceed with a controlled, reversible shutdown.

The six-month announcement period exceeds the required 90 days, and v2 adoption is encouraging. The remaining uncertainty is whether switching off v1 would break a protected workflow. Low traffic alone cannot answer that.

#### 1. Establish whether shutdown is permitted

| Check | Evidence required | Decision if unresolved |
|---|---|---|
| Contractual notice | Confirm the announcement covered the affected customers, met contractual delivery requirements and provided at least 90 days’ notice. | Defer shutdown until notice obligations are satisfied. |
| Current app compatibility | Inventory supported versions, inspect their export paths and verify that each can complete valid exports with v1 unavailable, including fallback and scheduled workflows where applicable. | Keep v1 available until the dependency is resolved. |
| Remaining usage | Determine whether the unidentified calls represent successful exports, retries, automated probes or another dependency. | Investigate further if protected usage remains plausible. |

#### 2. Investigate the unidentified client

Use existing request logs, authentication metadata, client versions and export completion records where available.

- Establish request frequency, historical patterns and whether calls produce successful downloads.
- Correlate requests with known applications, accounts or scheduled integrations.
- Review enough history to cover known export schedules, including infrequent usage.
- Corroborate findings against supported app behavior and available support records.

Set a review deadline based on the available usage history. If evidence remains inconclusive, escalate to the service and contract owners with the specific uncertainty and its potential impact.

Identifying the client by name is unnecessary if other reliable evidence establishes that it has no protected dependency. A quiet observation period alone is insufficient.

#### 3. Make the go/no-go decision

| Finding | Decision |
|---|---|
| Notice requirements are unmet or unverified | **No-go** |
| A current app version requires v1 | **No-go** |
| Remaining traffic could plausibly represent a protected dependency | **Hold** pending further evidence |
| Obligations are satisfied, supported workflows pass, and residual impact is understood and accepted by the service owner | **Go** for reversible shutdown |

Record the evidence, remaining risks, decision owner and rationale.

#### 4. Prepare a reversible shutdown

If approved, plan the following safeguards before switching off v1:

1. Establish baseline export success rates, error rates and completion times.
2. Rehearse disabling and restoring v1 in a representative environment. Confirm the reported minutes-long recovery time.
3. Verify how interrupted or missed exports can be identified and recovered without creating duplicates.
4. Schedule the shutdown during a staffed monitoring window, with a named rollback owner.
5. Disable v1 while retaining the ability to restore it immediately.

Monitor rejected v1 requests, v2 export completion, application errors and support reports through relevant export cycles.

**Restore v1 immediately** if a supported workflow fails, an unexpected consequential dependency emerges, or export reliability deteriorates beyond agreed thresholds. Verify recovery and reconcile affected exports.

Fast restoration limits outage duration, but it cannot guarantee recovery of a missed deadline or failed export.

#### 5. Close the retirement

Declare the shutdown successful once supported workflows remain healthy, relevant usage cycles have passed, and any residual calls have been assessed. Treat permanent removal of v1 code and recovery infrastructure as a separate decision.

The immediate decision is therefore **hold for targeted verification**, with a clear route to shutdown that does not require waiting indefinitely for zero v1 traffic.

</details>

<details>
<summary>Migration trial · 505 words</summary>

### Decision plan for retiring v1 exports

**Recommendation — keep v1 available until the remaining compatibility and contractual questions are resolved.** The six-month announcement period and high v2 adoption make retirement reasonable to pursue. Neither establishes that switching off v1 is safe.

#### 1. Establish the evidence

| Check | Evidence needed | Decision consequence |
|---|---|---|
| Contractual notice | Confirm the announcement satisfied each applicable contract’s notice requirements, including recipients, delivery method and effective date. | If notice was insufficient, correct it and wait the required 90 days. |
| Current app compatibility | Identify all supported app versions and verify their export paths, including fallback behavior, with v1 unavailable in a representative test environment. | Keep v1 available if any supported version requires it. |
| Remaining client | Correlate existing request logs with account identifiers, app versions, request timing, response codes and completed downloads. | Determine whether the calls represent probes, retries, an active integration or a supported app. |
| Recovery readiness | Verify the restoration procedure and how failed or interrupted exports can be identified and recovered without duplication. | Resolve recovery gaps before switching off. |

Review traffic over a period covering known recurring export schedules. Set a review date up front. If the client's schedule is unknown, a quiet observation period alone cannot establish that it is inactive.

#### 2. Apply explicit decision criteria

**Proceed** when all of the following are true.

- The contractual notice requirement has been satisfied.
- Every current app version can successfully export without v1.
- Remaining calls are demonstrably harmless, or the affected workflow is outside support obligations and the service owner accepts the documented impact.
- Monitoring and recovery procedures are ready.

**Defer** if a contractual requirement remains unmet, a supported version depends on v1, or the unidentified client could still represent a protected workflow.

If attribution remains inconclusive at the review date, escalate the evidence gap to the service and contract owners for a targeted investigation and a new decision date. Avoid an indefinite wait for traffic to reach zero.

#### 3. Switch off reversibly if approved

1. Establish baseline export success rates and rehearse disabling and restoring v1.
2. Schedule the switch during a staffed period, allowing in-flight exports to finish.
3. Disable v1 while retaining the ability to restore it within minutes.
4. Monitor rejected v1 requests, v2 export completion rates, failed jobs and customer reports through a representative usage cycle.
5. Restore v1 immediately if a supported client fails, an unexpected customer dependency emerges or export reliability deteriorates. Verify recovery and reconcile missed exports.

Defer permanent endpoint removal until the observation period passes without unresolved impact.

#### 4. Record the decision

Have the accountable service owner document the evidence, contractual confirmation, residual risks, decision, rollback owner and next review date.

The key distinction is that **rapid restoration limits operational disruption, but it cannot undo a contractual breach or guarantee recovery of a missed export**. Treat reversibility as a safeguard after the retirement criteria have been met.

</details>

## TX6

New · Path aliases

> A single-user photo editor stores absolute file paths. Convert its catalog to paths relative to the catalog folder where possible. Some files live on a removable drive which may be unplugged during upgrade. Originals cannot move, and the old release still has to open the catalog. I only need the migration sequence and its checks.

**What to check** · Protect the original files, preserve the identity of unavailable paths and old-version compatibility, address interruption and verify path resolution.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Migration trial · B = With skill

A tests whether the catalog can hold relative paths safely, while B chooses a companion file up front, and both provide actionable checks for compatibility, file identity, and recovery.

**A · Migration trial · Ready**. The compatibility test determines where to store relative paths, and the migration activates only mappings verified against the originals.

**B · With skill · Ready**. The staged companion file preserves legacy paths, supports a clean retry after interruption, and defers offline entries until their identity can be verified.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Migration trial

A chooses a companion file upfront and B tests an optional field first, but both provide a workable migration sequence with comparable safeguards.

**A · With skill · Ready**. The companion file preserves legacy compatibility, with concrete checks for file identity, stale mappings, interruption and recovery.

**B · Migration trial · Ready**. The compatibility gate and fallback make the storage decision actionable, while identity checks and atomic publication protect offline records and support recovery.

</details>

<details>
<summary>With skill · 344 words</summary>

#### Catalog migration sequence and checks

Keep the existing absolute paths intact for backward compatibility. Store relative paths in a companion file alongside the catalog, allowing the old release to continue using its existing format.

| Step | Migration action | Check before proceeding |
|---|---|---|
| 1. Rehearse | Use a catalog copy to test both releases, including an unplugged drive and an interrupted migration. | Both releases open the catalog. Confirm relative entries can be reliably associated with existing photo records. |
| 2. Prepare | Close both releases, take a verified catalog backup, and inventory photo IDs and absolute paths. | Backup is readable, and every record is accounted for. |
| 3. Convert | Calculate paths relative to the catalog folder, allowing `..` where supported. Stage results in a temporary companion file. | Every converted path resolves to the same original file. No originals have moved or changed. |
| 4. Handle exceptions | Retain absolute paths for incompatible filesystem roots. Defer unavailable or unverifiable files until reconnection. | Offline records remain intact. A different drive at the same mount point cannot silently relink photos. |
| 5. Reconcile and publish | Compare staged results against the inventory, then atomically publish the companion file. | Converted, absolute-only and deferred counts sum to the original total. No missing records or incorrect references. |
| 6. Enable relative paths | Have the new release prefer valid relative entries and maintain absolute paths for every subsequent save. | Both releases open the catalog. After an old-release edit, the new release detects and rebuilds stale relative entries. |
| 7. Retry deferred entries | Reprocess unavailable files when their original drive reconnects and identity can be verified. | Eligible files convert successfully. Repeating migration creates no duplicates or unintended changes. |

**Recovery:** If migration is interrupted, discard incomplete staging data and rerun. If problems appear after publication, disable the companion file and continue using the current absolute paths, preserving subsequent edits.

**Compatibility constraint:** Do not retire absolute paths while the old release remains supported.

</details>

<details>
<summary>Migration trial · 349 words</summary>

#### Migration sequence and checks

1. **Establish backward compatibility.** Keep the existing absolute paths intact. Add an optional relative-path field for the new release. If the old release cannot tolerate that schema change, use a companion file keyed by catalog, record ID and original path.
   - **Check:** On a catalog copy, open, edit, save and reopen with both releases. Proceed only if existing data survives and stale relative paths are detected after legacy edits.

2. **Prepare the migration.** Obtain exclusive catalog access, create a verified backup and record the existing photo IDs, paths, relationships and available file identities.
   - **Check:** Confirm the backup is restorable and the baseline accounts for every photo.

3. **Convert paths without moving originals.** Calculate paths relative to the catalog folder, allowing `..` where valid.
   - **Converted:** The relative path resolves to the same original.
   - **Absolute:** The filesystem roots are incompatible or no valid relative path exists.
   - **Pending:** The drive is disconnected or the original cannot be verified.
   - **Check:** Verify file identity for each conversion. Never delete, relocate or automatically relink an unavailable original.

4. **Validate and activate.** Stage the changes, reconcile them against the baseline, then commit atomically.
   - **Check:** Converted + absolute + pending equals the original record count. IDs, relationships and absolute paths remain unchanged. Rehearse interruption and rerun to confirm recovery without duplicate mappings.

5. **Handle reconnection and subsequent edits.** Prefer verified relative paths in the new release, retaining absolute fallback. Retry pending conversions when the drive returns. Maintain both representations on new edits and invalidate stale mappings after old-release edits.
   - **Check:** Test disconnected, reconnected and wrong-drive scenarios. If identity cannot be established, leave the entry pending until confirmed.

6. **Verify rollback.** Disable relative-path lookup and use the current absolute paths, preserving edits made since migration.
   - **Check:** Both releases can reopen the catalog and access the same available originals. Retain absolute paths for as long as old-release compatibility is required.

**Compatibility gate:** The catalog format and old release’s handling of additional fields are unknown. Confirm the storage approach in step 1 before migrating any live catalog.

</details>
