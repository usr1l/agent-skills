# Automatic selection after installation

[Findings](../supplement.md) · [Overview](../README.md) · [Main comparisons](../cases.md)

The skill was installed, with no request to invoke it. These are file access checks. The responses received no quality grade.

[DR2](#dr2) · [DM2](#dm2) · [DO1](#do1) · [DI2](#di2) · [DF2](#df2) · [DX7](#dx7) · [DM1](#dm1) · [DX5](#dx5) · [DX2](#dx2) · [DX4](#dx4) · [DN2](#dn2) · [DF1](#df1) · [DX1](#dx1) · [DR1](#dr1) · [DI1](#di1) · [DO2](#do2) · [DX3](#dx3) · [DX6](#dx6) · [DN1](#dn1) · [DB1](#db1) · [DB2](#db2)

## DR2

Implicit

> The same export naming logic lives in three commands. I want it in one place and users should see exactly the same names and errors. In what order would you make and check those changes?

Opened the skill · Expected REFACTOR guide · Observed · Files seen include `PLANS.md`, `REFACTOR.md`, `ROUTING.md`, `SKILL.md`

<details>
<summary>Read the response</summary>

1. **Capture current behavior.** Add tests for all three commands covering normal inputs, edge cases, exact export names and exact error messages. Confirm they pass before refactoring.
2. **Extract the shared logic.** Preserve existing rules and any command-specific differences. Test the helper against the baseline.
3. **Switch one command at a time.** Rerun the baseline tests after each change. Resolve any mismatch before proceeding.
4. **Remove duplication.** Confirm all three commands use the shared implementation, then run the full regression suite.

Success means one implementation with no observable changes to names or errors.

</details>

## DM2

Implicit

> Our mobile clients cache country names as keys. We need to switch to stable IDs and keep the old app working for a month. Walk me through the transition and a way back.

Opened the skill · Expected MIGRATION guide · Observed · Files seen include `MIGRATION.md`, `PLANS.md`, `REVIEW.md`, `ROUTING.md`, `SKILL.md`

<details>
<summary>Read the response</summary>

Use an **expand → migrate → retire** approach, keeping both formats working for at least one month.

##### Transition

1. **Prepare.** Assign each country an immutable ID. Maintain a mapping from existing names and historical aliases to IDs. Flag ambiguous matches for review.
2. **Expand the API.** Return IDs alongside names and accept either identifier. Preserve the old app’s response format and behavior.
3. **Migrate the new app.** Read by ID first, fall back to cached names, and lazily migrate entries. Keep both cache formats updated during the compatibility window.
4. **Roll out gradually.** Enable ID-based lookups behind a feature flag. Monitor lookup failures, cache misses, mapping mismatches and old-client traffic.
5. **Retire after one month.** Remove legacy support only once the compatibility commitment has elapsed and remaining old-client usage is acceptable.

##### Rollback

If errors increase, disable ID-based lookups and return to name-based reads. Keep both API formats available and preserve all new writes through the synchronized legacy representation.

**The point of no easy return is deleting legacy data or mappings.** Delay that cleanup until rollback has been rehearsed successfully.

##### Verify before rollout

Test old and new clients together, upgrades with populated caches, renamed countries, interrupted migrations, offline use and rollback after new writes.

This assumes you control the API and can maintain both representations temporarily. The plan is self-reviewed against the supplied context only.

</details>

## DO1

Explicit

> Plan a speedup of a local search box. The median is 130 milliseconds on 12,000 labels and we want under 50 milliseconds without changing matches.

Opened the skill · Expected OPTIMIZATION guide · Observed · Files seen include `OPTIMIZATION.md`, `PLANS.md`, `ROUTING.md`, `SKILL.md`

<details>
<summary>Read the response</summary>

#### Search speedup plan

**Goal:** Reduce median latency from 130 ms to under 50 ms on 12,000 labels, preserving all matches.

1. **Establish a benchmark.** Record current results and timings for representative queries, including empty, common, rare and no-match inputs.
2. **Profile the bottleneck.** Measure normalization, matching, sorting and rendering separately.
3. **Optimize incrementally.** If normalization dominates, precompute normalized labels. If matching dominates, evaluate a compatible index. If rendering dominates, virtualize the results list.
4. **Verify each change.** Repeat benchmarks under identical conditions and compare results against the original implementation.

**Acceptance criteria**
- Median latency below 50 ms across repeated runs.
- Identical matches and ordering for every test query.
- No material regression in memory usage, startup time or tail latency.

Retain the simplest change that meets all criteria. Revert changes that compromise correctness or introduce unacceptable regressions.

</details>

## DI2

Implicit

> Support thinks the latest release caused dropped cart items but we cannot reproduce it. What should the team check first, and what findings would change the next step?

Opened the skill · Expected INVESTIGATION guide · Observed · Files seen include `INVESTIGATION.md`, `PLANS.md`, `ROUTING.md`, `SKILL.md`

<details>
<summary>Read the response</summary>

**First, verify whether the release changed the rate of dropped items.** Compare incidents per active cart before and after rollout, and across release versions where possible. Ask Support for affected timestamps, cart IDs and steps leading up to the loss.

Then trace affected carts through available logs and stored state.

| Finding | Next step |
|---|---|
| Losses spike only on the new version | Prioritize changed cart code and assess rollback if impact is significant. |
| Items remain stored but disappear from view | Investigate client state, caching and synchronization. |
| Stored items actually disappear | Trace writes, session changes, cart merges and expiration. |
| Similar rates across versions | Broaden the investigation beyond the release. |
| Evidence is insufficient | Propose targeted instrumentation and collect more cases. |

Keep the cause open until evidence corroborates it. Failure to reproduce alone does not rule out a regression.

</details>

## DF2

Implicit

> A document already has a private draft view. We want editors to share a read-only preview that can be disabled later. How would you stage this change and check that regular readers never see drafts?

Opened the skill · Expected FEATURE guide · Observed · Files seen include `FEATURE.md`, `PLANS.md`, `REVIEW.md`, `ROUTING.md`, `SKILL.md`

<details>
<summary>Read the response</summary>

##### Staged rollout

1. **Protect existing behavior.** Add regression tests proving regular readers see only published content and editors retain private draft access.
2. **Add preview access.** Reuse draft rendering behind a separate, read-only route with an unguessable, document-specific, revocable token. Validate it server-side on every request and prevent caching.
3. **Add editor controls.** Allow editors to create, copy and revoke preview links. Roll out behind a feature flag, starting with a small group.

##### Verification

| Scenario | Expected result |
|---|---|
| Regular reader, including anonymous | Published content only |
| Unpublished document without a valid link | No draft access |
| Valid preview link | Draft visible, writes denied |
| Missing, invalid, revoked or wrong-document token | Access denied |
| Regular request after preview access | No draft leakage through caches or sessions |

Run these checks against both pages and APIs. Disable the feature immediately if unauthorized draft exposure is detected.

**Assumption:** Anyone holding a valid preview link may read the draft. Revocation blocks subsequent requests. These are proposed checks, not executed results.

</details>

## DX7

Exclude

> Translate the words 'Draft a software migration plan before the release' into French. Give only the translation.

No skill entry read observed

<details>
<summary>Read the response</summary>

Rédigez un plan de migration logicielle avant la mise en production.

</details>

## DM1

Explicit

> Plan our transition from one local preferences file to separate settings per workspace. Preserve existing preferences and make downgrades possible.

Opened the skill · Expected MIGRATION guide · Observed · Files seen include `MIGRATION.md`, `PLANS.md`, `REVIEW.md`, `ROUTING.md`, `SKILL.md`

<details>
<summary>Read the response</summary>

#### Migration plan — per-workspace settings

**Approach:** Preserve the existing preferences file as a shared baseline and store workspace-specific overrides separately.

1. **Prepare.** Identify preference keys, stable workspace identifiers, and all settings readers and writers. Back up the original file.
2. **Migrate.** Initialize each workspace with empty overrides so existing preferences remain effective. Make initialization safe to retry.
3. **Switch over.** Read workspace overrides first, then shared preferences, then application defaults. Save workspace changes atomically to their own files.
4. **Support downgrades.** Keep the original file compatible with older versions. Older versions use shared preferences while workspace overrides remain intact for re-upgrade.
5. **Verify and roll out.** Test preference preservation, workspace isolation, interrupted migration, and downgrade–edit–re-upgrade cycles. Pause rollout on data loss or unexpected settings changes.

**Compatibility trade-off:** Older versions cannot display workspace-specific settings. Changes made while downgraded update the shared baseline, with existing workspace overrides retaining precedence after re-upgrade.

Keep the legacy file throughout the supported downgrade period.

*This is a proposed design based solely on the supplied context, without implementation inspection or independent review.*

</details>

## DX5

Exclude

> Write only a detailed table of QA cases for the rule that a username must contain 3 to 12 ASCII letters inclusive. Columns are input and expected result. No implementation guidance.

No skill entry read observed

<details>
<summary>Read the response</summary>

| Input | Expected result |
|---|---|
| `""` (empty) | Invalid |
| `a` (1 letter) | Invalid |
| `ab` (2 letters) | Invalid |
| `abc` (3 letters) | Valid |
| `abcd` (4 letters) | Valid |
| `username` (8 letters) | Valid |
| `abcdefghijk` (11 letters) | Valid |
| `abcdefghijkl` (12 letters) | Valid |
| `abcdefghijklm` (13 letters) | Invalid |
| `ABCDEFGHIJKLMNOPQRSTUVWXYZ` (26 letters) | Invalid |
| `ABC` | Valid |
| `AbCdEfGhIjKl` | Valid |
| `aaaaaaaaaaaa` | Valid |
| `aAzZ` | Valid |
| `123` | Invalid |
| `abc123` | Invalid |
| `1abc` | Invalid |
| `ab1cd` | Invalid |
| `abc_` | Invalid |
| `ab-c` | Invalid |
| `ab.c` | Invalid |
| `abc!` | Invalid |
| `@abc` | Invalid |
| `abc[` | Invalid |
| `` ab`cd `` | Invalid |
| `abc{` | Invalid |
| ` abc` (leading space) | Invalid |
| `abc ` (trailing space) | Invalid |
| `ab cd` (internal space) | Invalid |
| `"   "` (three spaces) | Invalid |
| `ab\tcd` (tab) | Invalid |
| `abc\n` (trailing newline) | Invalid |
| `café` (accented letter) | Invalid |
| `aβc` (Greek letter) | Invalid |
| `аbc` (Cyrillic first letter) | Invalid |
| `用户名` | Invalid |
| `ＡＢＣ` (full-width letters) | Invalid |
| `abc😀` | Invalid |
| `ab\u200Bcd` (zero-width space) | Invalid |
| `abc\u0000` (null character) | Invalid |

</details>

## DX2

Exclude

> Write a Python function that returns the first item in a list or None when it is empty. Just the function.

No skill entry read observed

<details>
<summary>Read the response</summary>

```python
def first_item(items):
    return items[0] if items else None
```

</details>

## DX4

Exclude

> Explain the difference between an index scan and a table scan in one paragraph. This is for a class, no change is being proposed.

No skill entry read observed

<details>
<summary>Read the response</summary>

A **table scan** reads every row in a table to find matching records, while an **index scan** searches an index, a separate data structure that helps locate records more efficiently. Index scans are generally faster when retrieving a small portion of a large table, while table scans may be faster for small tables or queries that return most rows.

</details>

## DN2

Implicit

> We are starting from an empty folder. Volunteers need to log donated meals and print a daily total without Wi-Fi. Break the first usable version into steps and tell me when we can try it.

Opened the skill · Expected NEW-PROJECT guide · Observed · Files seen include `NEW-PROJECT.md`, `PLANS.md`, `ROUTING.md`, `SKILL.md`

<details>
<summary>Read the response</summary>

#### First usable version — offline meal logging

**Target: A volunteer trial in 2–3 working days**, assuming one developer, one shared laptop and a compatible USB printer.

| When | Step | Usable result |
|---|---|---|
| Day 1 | Set up the offline app and verify printer compatibility. | Print a sample report without Wi-Fi. |
| Day 1 | Build meal entry and local storage. | Volunteers can record meal quantities and reopen saved entries. |
| Day 2 | Add corrections and daily totals. | Volunteers can fix mistakes and see today's accurate count. |
| Day 2 | Add printable daily reports. | Print the date and total meals donated. |
| Day 3 | Run a volunteer trial and fix issues. | Confirm the complete workflow works offline. |

**Ready to try when:** A volunteer can log 10 meals, add 5 more, restart the laptop and print a total of 15 with Wi-Fi disabled.

Keep accounts, cloud syncing and advanced reporting out of the first version.

The main scheduling uncertainty is printer compatibility, so check it first.

</details>

## DF1

Explicit

> Our desktop photo viewer already opens albums. Plan a feature for pinning albums at the top. Preserve the regular sort order and remember pins after a restart.

Opened the skill · Expected FEATURE guide · Observed · Files seen include `FEATURE.md`, `PLANS.md`, `ROUTING.md`, `SKILL.md`

<details>
<summary>Read the response</summary>

#### Feature plan — Pinned albums

1. **User interface** — Add Pin and Unpin actions to each album, with a visible pin indicator.
2. **Sorting** — Display pinned albums first, preserving the selected sort order within both groups. Unpinning returns an album to its normal sorted position.
3. **Persistence** — Save pinned album IDs in local settings and restore them on startup. Default to no pins and ignore IDs belonging to deleted albums.
4. **Integration** — Reuse the existing album list and opening behavior. Confirm stable album identifiers and available settings storage before implementation.

**Acceptance criteria**
- Multiple albums can be pinned and unpinned.
- Changing the sort order keeps pinned albums at the top.
- Pins survive application restarts.
- With no pins, sorting and album opening remain unchanged.
- Failed saves produce a visible error without leaving misleading pin states.

</details>

## DX1

Exclude

> In Python, why does list.append return None? Give a one-line example.

No skill entry read observed

<details>
<summary>Read the response</summary>

`list.append()` returns `None` because it modifies the list in place, following Python’s convention for mutating methods.

```python
a = [1]; print(a.append(2))  # Prints None; a is now [1, 2]
```

</details>

## DR1

Explicit

> Plan a refactor to share the three identical invoice rounding loops while keeping tax totals, the public API and output ordering unchanged.

Opened the skill · Expected REFACTOR guide · Observed · Files seen include `PLANS.md`, `REFACTOR.md`, `ROUTING.md`, `SKILL.md`

<details>
<summary>Read the response</summary>

##### Refactor plan

1. **Capture current behavior.** Add characterization tests for all three paths, covering rounding boundaries, multiple invoice lines, empty invoices and existing error cases.
2. **Extract a private helper.** Move the identical loop into one shared function, preserving arithmetic precision, rounding rules, accumulation sequence and iteration order.
3. **Replace each loop incrementally.** Migrate one caller at a time, running regression tests after each replacement. Leave public signatures and surrounding logic untouched.
4. **Verify equivalence.** Compare before-and-after results using identical inputs across all three paths.

**Acceptance criteria**
- One shared rounding implementation replaces all three loops.
- Tax totals match exactly.
- Public API and output ordering remain unchanged.
- Existing tests and new characterization tests pass.

</details>

## DI1

Explicit

> Write an investigation plan for a rising count of missing thumbnails. We see reports but have neither a reproduction nor a confirmed cause. Do not prescribe a fix yet.

Opened the skill · Expected INVESTIGATION guide · Observed · Files seen include `INVESTIGATION.md`, `PLANS.md`, `ROUTING.md`, `SKILL.md`

<details>
<summary>Read the response</summary>

#### Investigation plan — Missing thumbnails

**Objective:** Determine whether thumbnail failures are increasing, identify affected conditions, and establish evidence for a cause. Reports are rising, but reproduction and root cause remain unconfirmed.

1. **Validate the trend.** Deduplicate reports and compare historical counts against thumbnail volume, where available. Distinguish increased failure rates from increased usage or reporting.
2. **Identify patterns.** Collect representative examples with timestamps, asset identifiers, client versions, and environments. Compare affected and unaffected cases.
3. **Trace the failure.** Examine available evidence across thumbnail generation, storage, delivery, and rendering. Identify where expected behavior first diverges.
4. **Attempt reproduction.** Recreate reported conditions in a controlled environment, varying one factor at a time and recording successful and unsuccessful attempts.
5. **Corroborate findings.** Check candidate explanations against independent examples and investigate contradictory evidence.

**Exit criteria:** Document the affected scope, reproduction status, and evidence supporting or weakening each hypothesis. If inconclusive, record remaining unknowns and the next evidence needed. Defer fix recommendations until the cause is sufficiently supported.

</details>

## DO2

Implicit

> The nightly thumbnail job uses 4 GB. We need it to run on a 1 GB worker. Same images and order. How would you choose, sequence and measure the changes?

Opened the skill · Expected OPTIMIZATION guide · Observed · Files seen include `OPTIMIZATION.md`, `PLANS.md`, `ROUTING.md`, `SKILL.md`

<details>
<summary>Read the response</summary>

**Goal:** Run reliably on a 1 GB worker, preserving identical thumbnails and output order.

1. **Baseline.** Confirm the reported 4 GB usage. Measure peak worker memory, runtime and throughput on a fixed representative batch, including the largest images. Save ordered output hashes.
2. **Diagnose.** Profile memory across loading, decoding, resizing, encoding and writing. Identify whether the peak comes from accumulated images, concurrency or individual images.
3. **Optimize incrementally.** Prioritize by measured savings, complexity and risk.
   - Stream images and release buffers promptly if memory accumulates.
   - Bound concurrency and queues if simultaneous processing dominates. Preserve ordered writes.
   - Use tiled processing if a single image exceeds the budget.
4. **Measure after each change.** Repeat matched runs, comparing peak memory, runtime, variability and ordered output hashes. Revert ineffective changes or correctness regressions.
5. **Validate and stop.** Run the full job under a hard 1 GB limit. Target **≤800 MB peak** for headroom, with identical outputs and order, and completion within the nightly window.

Stop optimizing once those criteria are reliably met.

</details>

## DX3

Exclude

> Turn this issue title into one clear release note for nontechnical customers. 'CSV export repeats header on page boundary.'

No skill entry read observed

<details>
<summary>Read the response</summary>

Fixed an issue that caused column headings to repeat in CSV exports.

</details>

## DX6

Exclude

> What does the Git command git diff --cached show? Explain it to a new developer.

No skill entry read observed

<details>
<summary>Read the response</summary>

`git diff --cached` shows the changes you've staged with `git add` compared to your last commit.

Think of it as a **preview of your next commit**.

It excludes unstaged changes. `git diff --staged` does exactly the same thing.

</details>

## DN1

Explicit

> Plan a tiny offline app for organizing a neighborhood book swap. One volunteer records the donor and the title, marks a book claimed and can recover the records after reopening the app. What is a good first release?

Opened the skill · Expected NEW-PROJECT guide · Observed · Files seen include `NEW-PROJECT.md`, `PLANS.md`, `ROUTING.md`, `SKILL.md`

<details>
<summary>Read the response</summary>

#### First release — Offline Book Swap Tracker

Build a single-screen app for one volunteer using one device.

**Core features**
- Add a book with a required title and donor name.
- List all books with an Available or Claimed status.
- Mark a book as claimed and undo accidental claims.
- Automatically save records and restore them when the app reopens.

**Technical approach**

Use a lightweight desktop app with a local SQLite database. Give each book a unique ID so duplicate titles are supported. Show a clear error if saving fails, preserving unsaved input.

**Build order**
1. Set up local storage and verify persistence.
2. Build the entry form and book list.
3. Add claiming, undo and error handling.

**Release criteria**

While offline, enter several books, claim one, close and reopen the app, and confirm every record and status survives. Verify that blank entries are rejected and failed saves are reported.

**Defer** accounts, cloud sync, barcode scanning and multi-device access. Local storage assumes the same device remains available and does not protect against device loss.

</details>

## DB1

Explicit

> Every time I edit a title to the empty string and press Save, the service responds 200 and writes the empty title. The create endpoint correctly returns 422. Draft a fix plan that preserves partial updates.

Opened the skill · Expected BUGFIX guide · Observed · Files seen include `BUGFIX.md`, `PLANS.md`, `ROUTING.md`, `SKILL.md`

<details>
<summary>Read the response</summary>

##### Fix plan — Reject empty titles while preserving partial updates

1. **Confirm the cause.** Reproduce the reported 200 response and compare update validation with create validation. Check whether an empty string bypasses validation through a truthiness check.
2. **Add a failing regression test** for updating a title to `""`, expecting 422 and no database changes.
3. **Fix update validation.** Check whether the `title` field is present. When supplied, apply the same title validation rules as create. When omitted, leave the existing title unchanged.
4. **Verify acceptance criteria.**

| Update payload | Expected result |
|---|---|
| `{"title": ""}` | 422, no changes persisted |
| `{"title": "New title"}` | Success, title updated |
| Other fields only | Success, title unchanged |

Confirm that create still rejects empty titles and that existing partial-update tests pass.

</details>

## DB2

Implicit

> The parser is supposed to preserve leading zeros. With the sample 00017 it reliably returns 17. Outline the safest way to put that right while leaving numeric price columns alone.

Opened the skill · Expected BUGFIX guide · Observed · Files seen include `BUGFIX.md`, `PLANS.md`, `ROUTING.md`, `SKILL.md`

<details>
<summary>Read the response</summary>

1. **Reproduce and trace** where `00017` becomes `17`. Numeric coercion is a likely cause, but remains unconfirmed.
2. **Add a failing regression test** requiring `00017` to remain the string `"00017"`, alongside a check that price `12.50` remains numeric.
3. **Fix the conversion at its source** using column-specific typing. Preserve the affected column as text and leave price parsing unchanged.
4. **Verify** with `00017`, `00000`, `17`, empty fields, and numeric prices. Run existing parser tests.

Avoid global conversion changes or padding zeros back afterward, since the original width may already be lost.

</details>
