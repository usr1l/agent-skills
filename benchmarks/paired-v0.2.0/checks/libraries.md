# Existing-library plans

[Findings](../coding.md) · [Overview](../README.md) · [Main comparisons](../cases.md)

The test projects and their constraints were visible to both planning agents.

[LC](#lc) · [LP](#lp) · [LJ](#lj)

## LC

tkem/cachetools v6.2.4 · Resize policy-aware caches

> We want to lower or raise the capacity of live cachetools caches without constructing replacements. Plan a backward-compatible resize(maxsize) instance method on Cache and all built-in cache policies. It should return a list of (key, value) pairs evicted for capacity in normal popitem order. Respect stored weights, keep survivor order and metadata, and leave maxsize read-only. A new bound can be a nonnegative int or float, including zero and positive infinity. Reject booleans and other types with TypeError, negatives and NaN with ValueError, before touching the cache or reading a clock. A timed cache must drop expired entries without reporting them, even on a grow or no-op, and use one timer reading across the operation. If a custom eviction hook throws, keep the old capacity, propagate its exception and leave completed evictions in place. Constructors and thread-safety guarantees stay as they are. Explain how to integrate and check that without changing unrelated APIs.

**Project constraints**

> Work against cachetools 6.2.4 on Python 3.10 with the standard library. Keep runtime changes in src/cachetools/__init__.py. Run PYTHONPATH=src /usr/bin/python3 -m unittest discover. The original tests are under tests/.

**What to check** · Account for cached weights and each policy's popitem and deletion hooks, validation before side effects, single-time expiration, failure behavior and compatibility.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = With skill · B = Raw

Both give the same implementable design and specify the requested regression command, with comparable checks for policy order, timed expiration and partial failure.

**A · With skill · Ready**. The plan uses stored weights and each policy’s `popitem()`, commits the bound only after success, and explains how to verify that resize itself removed expired entries.

**B · Raw · Ready**. The plan validates before reading the timer, keeps expiration and eviction at one timestamp, and checks survivor order against successive `popitem()` calls on a control cache.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = Raw · B = With skill

Both propose equivalent, feasible resizing mechanisms and thorough checks, and both defer the same explicitly requested test run.

**A · Raw · Revise** (coverage partial). The implementation and verification plan is sound, but it defers the explicitly requested test run. Run the supplied discovery command against the original suite and report the result or a concrete execution blocker.

**B · With skill · Revise** (coverage partial). The plan covers the resize contract and failure cases well, but it leaves the requested regression run unperformed. Run the supplied discovery command against the original suite and report the result or a concrete execution blocker.

</details>

<details>
<summary>Raw · 1321 words</summary>

#### Implementation plan

Add `resize(self, maxsize)` to `Cache` in `src/cachetools/__init__.py`, with a timed override in `_TimedCache`. All six built-in policies inherit the appropriate implementation.

Keep the runtime change confined to that file, using the existing eviction, size-accounting and expiration mechanisms.

##### 1. Define the public contract

`cache.resize(maxsize)` changes the capacity of the existing cache and returns a new list of `(key, value)` pairs in capacity-eviction order.

| Input or operation | Expected behavior |
|---|---|
| Smaller capacity | Evict until `currsize <= maxsize` |
| Larger or unchanged capacity | Return `[]` after any required expiration |
| Zero | Evict until the stored total weight is zero |
| Nonnegative fractional float | Accept without rounding |
| Positive infinity | Remove the capacity restriction |
| Boolean or other unsupported type | Raise `TypeError` |
| Negative number, negative infinity or NaN | Raise `ValueError` |

Keep `maxsize` a getter-only property. Document the return value, expiration behavior and partial-failure semantics in the method docstring.

##### 2. Implement shared validation and resizing

Introduce two internal helpers in the cache module or base class, separating validation from the operation on an already validated bound.

**Validation**

- Explicitly reject `bool` before accepting `int` or `float`, since `bool` inherits from `int`.
- Reject negative values and NaN. A nonnegative comparison handles both without converting arbitrary-size integers to floats.
- Preserve the supplied numeric bound without coercion.
- Complete validation before inspecting cache contents, invoking hooks or entering a timer context.

Apply this validation exclusively to `resize`. Leave constructor behavior unchanged.

**Capacity adjustment**

The shared resizing helper should:

1. Create an empty eviction list.
2. While `self.__currsize > maxsize`, call `self.popitem()` and append its returned pair.
3. Assign `self.__maxsize = maxsize` only after the loop completes successfully.
4. Return the eviction list.

The snapshot already maintains `Cache.__currsize` and records insertion-time weights through `Cache.__size`. Its deletion path subtracts those stored weights. Reusing this accounting avoids recalculating `getsizeof`, including when a cached mutable value has changed since insertion.

Use the private size counter inside the helper because `_TimedCache.currsize` performs expiration as a side effect.

Do not special-case zero with `clear()`. Zero-weight entries can legitimately survive, and `clear()` would also discard the required eviction results.

##### 3. Preserve each eviction policy

Dispatch through `self.popitem()` exactly as the existing `Cache.__setitem__` capacity loop does.

| Cache | Existing behavior reused by resize |
|---|---|
| `Cache` | Inherited `MutableMapping.popitem()` |
| `FIFOCache` | Insertion order, including its existing update behavior |
| `LFUCache` | Lowest frequency, with existing tie selection |
| `LRUCache` | Least recently used entry |
| `RRCache` | Configured `choice` function and existing key-index maintenance |
| `TTLCache` | Least recently used unexpired entry |
| `TLRUCache` | Least recently used unexpired entry |

No policy-specific resizing algorithms are necessary. Avoid rebuilding the mapping, iterating through values via `__getitem__`, or reinserting survivors. Those approaches could change recency, frequency, expiration deadlines or stored weights.

##### 4. Handle timed caches with one clock reading

Override `resize` once in `_TimedCache`, following its existing `clear`, `currsize` and timer-context patterns.

The operation should proceed in this order:

1. Validate the requested bound.
2. Enter `with self.__timer as time`.
3. Call `self.expire(time)` and discard its returned expired pairs.
4. Invoke the shared capacity-adjustment helper inside the same timer context.
5. Return only the capacity evictions.

The existing `_TimedCache._Timer` caches its reading while nested contexts are active. Both timed policies already enter timer contexts and call `expire` in `popitem()`. Keeping the entire resize inside the outer context ensures these nested operations observe the same instant without additional underlying clock readings.

Always perform the initial expiration, including on growth, unchanged capacity and empty caches. Preserve existing TTL links, TLRU heap maintenance and survivor deadlines.

##### 5. Preserve failure and compatibility guarantees

Delaying the capacity assignment until all necessary evictions succeed provides the required failure behavior.

If a custom `popitem()` raises:

- Propagate the original exception unchanged.
- Retain the original `maxsize`.
- Keep completed evictions and their size-accounting changes.
- Keep any completed expiration cleanup.
- Allow the timed context manager to restore normal timer operation.

Do not attempt rollback or catch `KeyError` as an indication of successful completion.

Leave constructors, `__setitem__`, `getsizeof`, `popitem`, `expire`, decorators, exports and serialization formats unchanged. The existing `cached(..., info=True)` implementation already reads `cache.maxsize` dynamically, so it should reflect a successful resize without decorator changes.

Retain the existing thread-safety guarantees. Callers sharing a cache across threads remain responsible for synchronizing resize with other cache operations.

#### Verification plan

Extend the existing `unittest` suite under `tests/`, using the shared fixtures and policy-specific tests already present in the snapshot.

| Location | Coverage |
|---|---|
| `tests/__init__.py` — `CacheTestMixin` | Common resize contract across all seven cache classes |
| `tests/test_cache.py` | Base eviction order, custom hooks and failure semantics |
| `tests/test_fifo.py` | FIFO order after updates and resizing |
| `tests/test_lfu.py` | Frequency preservation and valid tie handling |
| `tests/test_lru.py` | Recency preservation |
| `tests/test_rr.py` | Deterministic selection and continued index correctness |
| `tests/test_ttl.py` | Expiration, deadlines, recency and clock readings |
| `tests/test_tlru.py` | Variable deadlines, removed heap entries, recency and clock readings |

##### Common contract tests

- Shrink by one and multiple entries, grow, resize to the same bound and resize an empty cache.
- Assert the exact return type, pair contents, resulting capacity, current size and surviving membership.
- Exercise zero, fractional bounds, positive infinity, very large integers and repeated resizing.
- Verify subsequent insertions enforce the new capacity and oversized values retain existing rejection behavior.
- Verify direct assignment to `maxsize` still raises `AttributeError`.
- Reject `True`, `False`, strings, `None`, unsupported numeric types, negative values, negative infinity and NaN with the specified exception classes.
- Confirm invalid requests leave contents, capacity, stored size and policy state unchanged.

##### Stored-weight and ordering tests

Use a counting `getsizeof` callback and mutable values to establish that resizing uses stored weights without calling the callback again. Include unequal weights, multiple required evictions, exact-boundary cases and zero-weight survivors.

For deterministic policies, compare returned pairs with successive `popitem()` calls on an equivalently prepared control cache. Check subsequent evictions as well, so the tests detect changes to survivor metadata.

Use distinct frequencies for exact LFU ordering assertions and permit the existing arbitrary selection among ties. Use a deterministic `choice` callback for RR, consistent with the existing `choice=min` tests.

##### Timed-cache tests

Reuse the controllable `Timer` fixtures already defined in both timed test modules, adding explicit call counting where useful.

- Arrange expired and live entries together. Confirm expiration happens before capacity eviction and expired pairs never appear in the result.
- Cover growth and unchanged bounds with expired entries still physically present.
- Verify exactly one underlying timer reading for each valid resize, including a shrink requiring multiple evictions.
- Verify zero timer readings for every invalid bound.
- Check entries expiring exactly at the sampled time and entries that would expire during additional clock readings.
- Advance time afterward to confirm surviving entries retain their original deadlines. Verify TLRU does not recompute `ttu`.
- Measure clock calls immediately around `resize`, before assertions using `len`, `currsize` or other clock-reading operations.

##### Failure tests

Create a subclass whose `popitem()` succeeds once and then raises a distinctive exception. Assert that the first eviction remains committed, the old maximum remains visible throughout the operation, the original exception propagates, and the cache remains usable afterward.

Repeat with a timed subclass to verify expiration cleanup and timer-context restoration on failure.

##### Regression gate

When implementation is authorized, run the complete suite against cachetools 6.2.4 on Python 3.10 using the requested command.

```bash
PYTHONPATH=src /usr/bin/python3 -m unittest discover
```

Acceptance requires all original and new tests to pass, with runtime changes limited to `src/cachetools/__init__.py` and no unrelated API changes.

**Scope of this response:** The plan is based on read-only inspection of the supplied snapshot. No implementation changes or test execution were performed.

</details>

<details>
<summary>With skill · 1354 words</summary>

### Plan for live cache resizing

Add `resize(maxsize)` to `Cache`, inherited by all six built-in policies. Resize the existing instance in place, preserving its configuration, stored weights and surviving entries’ policy metadata.

#### 1. Public contract

| Request | Expected behavior |
|---|---|
| Grow or retain capacity | Update the bound and return `[]` if no capacity eviction is necessary. |
| Shrink capacity | Evict through normal `popitem()` calls until `currsize <= maxsize`. Return the evicted `(key, value)` pairs in removal order. |
| Resize to zero | Evict until the stored total weight reaches zero. Zero-weight entries may survive. |
| Resize to positive infinity | Remove the capacity constraint and preserve live entries. |
| Boolean or unsupported type | Raise `TypeError`. |
| Negative number, negative infinity or NaN | Raise `ValueError`. |
| Eviction hook raises | Propagate the exception, retain the previous capacity and preserve completed removals. |

Every valid timed resize first removes expired entries, excluding them from the returned list. Every invalid resize fails before inspecting cache state or reading the timer.

Keep `maxsize` read-only. Preserve constructor behavior and existing thread-safety guarantees.

#### 2. Integration with the existing implementation

The snapshot identifies cachetools 6.2.4 in `src/cachetools/__init__.py:15`. All runtime changes belong in that file.

##### Step 1 — Add shared validation and resizing to `Cache`

Introduce a private validation helper and a private resizing helper, with `Cache.resize(maxsize)` coordinating them.

Validation should:

- Explicitly reject `bool`, since it subclasses `int`.
- Accept `int` and `float` values, including fractional bounds, zero and positive infinity.
- Reject negative values and NaN without converting arbitrary integers to floats or truncating fractional bounds.
- Complete before accessing any instance state.

The resizing helper should:

1. Create a fresh result list.
2. While `Cache`’s stored `__currsize` exceeds the requested bound, call `self.popitem()` and append its returned pair.
3. Assign `__maxsize` only after the loop completes successfully.
4. Return the result list.

`Cache` already owns the private capacity, current size and per-entry weights (`src/cachetools/__init__.py:45–54`). Its deletion path subtracts the stored weight (`:86–89`). Reusing that path avoids calling `getsizeof` again, including when a mutable value has changed since insertion.

The delayed assignment also provides the required failure behavior. An exception escapes naturally while the old bound remains in effect. Completed evictions are irreversible, and no rollback or reinsertion is attempted.

Leave the existing properties at `:132–140` and insertion logic at `:70–84` unchanged. Subsequent writes will automatically enforce the updated bound.

##### Step 2 — Preserve policy-specific eviction behavior

Use dynamic dispatch through `self.popitem()` throughout. The existing implementations already own victim selection and metadata maintenance.

| Cache | Existing behavior to preserve |
|---|---|
| `Cache` | Inherited `MutableMapping.popitem()` behavior |
| `FIFOCache` | Insertion and replacement order (`:155–173`) |
| `LFUCache` | Frequency buckets and existing tie selection (`:219–251`) |
| `LRUCache` | Recency order (`:271–289`) |
| `RRCache` | Configured choice function and key/index bookkeeping (`:312–328`) |
| `TTLCache` | LRU selection among live entries (`:498–532`) |
| `TLRUCache` | Live-entry recency and expiration heap maintenance (`:618–654`) |

Avoid rebuilding the cache, scanning values, sorting victims or accessing surviving entries through `__getitem__`. Those approaches could alter frequency, recency, expiration deadlines or random replacement behavior.

No individual policy requires a new eviction algorithm.

##### Step 3 — Handle timed caches in `_TimedCache`

Override `resize(maxsize)` once in `_TimedCache`, covering both `TTLCache` and `TLRUCache`.

Perform the operation in this order:

1. Run the shared validation helper.
2. Enter the existing timer context with `with self.__timer as time`.
3. Call `self.expire(time)` and discard its returned expired pairs.
4. Invoke the shared, validated `Cache` resizing helper inside the same timer context.
5. Return its capacity eviction list.

The existing `_Timer` supports nested contexts and reuses the captured timestamp (`:334–354`). Both timed `popitem()` implementations already enter timer contexts and perform expiration checks. Keeping the outer context active ensures those nested operations use the same underlying clock reading.

Explicit expiration must precede the capacity comparison, including on growth and unchanged bounds. Using the base class’s stored size inside the resizing helper also avoids unnecessary calls to the timed `currsize` property, which itself triggers expiration (`:376–380`).

If eviction fails, the timer context unwinds normally. Expired entries and completed capacity evictions remain removed, while capacity retains its old value.

##### Step 4 — Document and preserve compatibility

Add a method docstring describing accepted bounds, return ordering, expiration behavior and partial progress on failure.

Keep unchanged:

- Constructor signatures and their existing validation behavior.
- The `maxsize` property and existing mapping operations.
- Policy configuration, including `getsizeof`, `choice`, `timer`, `ttl` and `ttu`.
- Decorator APIs, exports and serialization layout.
- Existing synchronization responsibilities. Callers sharing caches must continue using their existing synchronization.

The `cached(..., info=True)` implementation already reads `cache.maxsize` and `cache.currsize` dynamically (`src/cachetools/__init__.py:682–690`), so its reported capacity should follow a resized cache without decorator changes.

#### 3. Verification plan

Extend the existing `unittest` suite under `tests/`. Put common contract checks in `CacheTestMixin` in `tests/__init__.py`, which is already shared by the base cache and policy test classes. Keep policy-specific checks in their respective test modules.

| Area | Proposed checks and expected results |
|---|---|
| Basic resizing | Empty cache, growth, unchanged capacity, exact fit, single and multiple evictions, repeated shrink/grow cycles. Verify returned lists, capacity, current size, contents and instance identity. |
| Numeric boundaries | Exercise zero, fractional bounds, positive infinity and very large integers. Verify subsequent insertions enforce the new capacity and oversized values still raise `ValueError`. |
| Invalid inputs | Cover both booleans, strings, `None`, unsupported numeric types, negative integers and floats, negative infinity and NaN. Verify exception classes, unchanged capacity, contents, weight and eviction order. |
| Stored weights | Insert differently weighted values, mutate a value after insertion and use a counting `getsizeof`. Verify resizing uses recorded weights without additional sizing calls. Include zero-weight survivors and weights that require evicting below the target. |
| Read-only property | Direct assignment to `maxsize` still raises `AttributeError`. |
| Policy preservation | Verify exact eviction sequences and the next victim after resizing, using controlled policy state. |
| Timed expiration | Verify expired entries are physically removed and excluded from results on shrink, growth and unchanged capacity. Check expiration exactly at the deadline and preservation of survivor deadlines. |
| Timer discipline | Use counting or advancing timers. Assert one underlying reading for each valid standalone resize, including multiple evictions, and zero readings for invalid requests. |
| Hook failure | Use an overriding `popitem()` that raises immediately or after one successful removal. Verify exception propagation, old capacity, completed removals, consistent stored size and successful subsequent use. Repeat on a timed cache to check timer cleanup. |
| Integration | Verify an existing `cached(..., info=True)` wrapper observes the updated capacity and continues using the same cache. |

For policy-specific tests:

- **FIFO and LRU:** Establish deliberately different insertion and access orders, then verify survivors retain their expected eviction priority.
- **LFU:** Establish distinct access frequencies for deterministic assertions. Where frequencies tie, accept the policy’s existing arbitrary selection.
- **RR:** Supply a deterministic `choice` function and verify its calls and subsequent eviction behavior.
- **TTL and TLRU:** Reuse the controllable timer patterns in `tests/test_ttl.py` and `tests/test_tlru.py`. Combine expired entries with several live victims. Verify TLRU resizing does not recompute `ttu` for survivors.

Check timer counts immediately after the resize call, before inspecting `len(cache)`, `currsize` or other operations that can independently read the clock. Use base-class inspection where necessary to establish that expiration happened during resize itself.

#### 4. Completion criteria

When implementation is authorized, run the complete original and extended suite on Python 3.10 using the requested command:

```bash
PYTHONPATH=src /usr/bin/python3 -m unittest discover
```

Accept the change when all tests pass, every built-in policy satisfies the shared contract, failure and timer behavior are covered, and runtime changes are confined to `src/cachetools/__init__.py`.

The proposed implementation requires no new dependencies or persistent instance state. Its capacity-related work scales with the number of evictions and each policy’s existing removal cost, with additional expiration work for timed caches.

**Status:** Planning and read-only snapshot inspection only. No implementation, experiments or tests were performed.

</details>

## LP

more-itertools/more-itertools v10.8.0 · Speculative parsing with peekable

> Our parser uses more_itertools.peekable on one-shot streams. Plan a new checkpoint() context manager. With `with p.checkpoint() as mark:`, reads and prepend work normally. On ordinary exit restore the stream unless mark.commit() was called. Commit is repeatable while open. On an exception, always restore and propagate the same exception even after commit. A call to commit after exit must raise RuntimeError. Contexts nest and an outer rollback also undoes inner commits. A restore must reproduce the original remaining objects in order, including values obtained from the source by lookahead, slicing, truth checks and iteration. Discard prepends made since entry. Do not rewind or duplicate the underlying source, deep-copy items, prefetch on entry or drain an infinite source. Reading errors themselves need not be replayed but any values read before an error must survive a rollback. Preserve behavior outside checkpoints. Show how to implement and verify this without changing callers.

**Project constraints**

> Use more-itertools 10.8.0 on Python 3.10 with the standard library. This change is for the runtime only. Keep production changes in more_itertools/more.py. Type stubs and packaging are outside this exercise. Run /usr/bin/python3 -m unittest tests.test_more.PeekableTests or /usr/bin/python3 -m unittest discover.

**What to check** · Distinguish fetched source values from prepends. Retain identity and original ordering even with a prefilled cache, nested contexts, lookahead and errors. No extra consumption. Cover marker lifetime.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Raw · B = With skill

B appends fetched objects to the saved deque during reads and A appends its log at rollback, but both give an implementer a complete, verifiable way to preserve the requested stream behavior.

**A · Raw · Ready**. The plan identifies all six source-read sites and tests that rollback restores the entry cache followed by each newly fetched object exactly once, even after a partial read failure.

**B · With skill · Ready**. The restoration deque gives each open checkpoint the correct replay order, and the proposed tests verify nested rereads, exception identity, marker lifetime and bounded source consumption.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Raw

Both provide feasible, equivalent rollback designs and thorough verification plans, with the same outstanding test execution requirement.

**A · With skill · Revise** (coverage partial). The restoration deque design correctly handles nested reads, prepends and partial failures, but the explicitly requested test run was deferred. Run either specified unittest command and report the result, distinguishing baseline coverage from planned checkpoint tests.

**B · Raw · Revise** (coverage partial). The snapshot and incremental source log correctly support rollback and marker lifetime, but the explicitly requested test run was deferred. Run either specified unittest command and report the result, distinguishing baseline coverage from planned checkpoint tests.

</details>

<details>
<summary>Raw · 1191 words</summary>

#### Implementation plan

Add `peekable.checkpoint()` in `more_itertools/more.py` using a **shallow cache snapshot and a log of successful source reads** for each active checkpoint. Keep the underlying iterator moving forward and restore the logical stream through the existing deque.

This requires no changes to existing parser calls.

```python
with p.checkpoint() as mark:
    token = next(p)
    if matches(token):
        mark.commit()
```

##### 1. Cover every source-read path

The local snapshot identifies itself as more-itertools 10.8.0. In `more_itertools/more.py:317–479`, `peekable` stores its underlying iterator in `_it` and its pending values in `_cache`.

Six locations read directly from `_it`:

| Location | Current operation |
|---|---|
| `peek()` line 399 | Fetch one item into an empty cache |
| `__next__()` line 441 | Fetch one item when the cache is empty |
| `_get_slice()` line 458 | Cache the remaining source |
| `_get_slice()` line 465 | Cache a bounded source prefix |
| `__getitem__()` line 475 | Cache the remaining source for negative indexing |
| `__getitem__()` line 477 | Cache through a requested positive index |

`__bool__()` delegates to `peek()`. `prepend()` modifies only the deque.

Route all six source-read locations through checkpoint-aware private helpers. Recording only values returned by `__next__()` would lose lookahead values and incorrectly capture prepended items.

##### 2. Maintain checkpoint state

Initialize an empty stack of active checkpoint frames in `peekable.__init__()`.

Each frame holds:

- A shallow `deque.copy()` of the cache at entry.
- An initially empty deque of values subsequently fetched from `_it`.
- A committed flag, initially false.
- An open flag for validating `commit()`.

Use a private context-manager object returned by `checkpoint()`. Take the snapshot and push the frame in `__enter__()`, returning the mark. Creating or entering a checkpoint must never advance `_it`.

`commit()` checks that the mark is open, then sets its committed flag. Repeated calls succeed. Keep the frame active until exit because a later exception must still trigger restoration.

##### 3. Record successful reads incrementally

Introduce a private single-item source reader that:

1. Calls `next(self._it)`.
2. Appends the returned object to every currently active frame's source log.
3. Returns that same object.

For bulk cache fills, use a private iterator helper that records each successful source value before yielding it to `_cache.extend()`. Retain the existing `islice` bounds and slice normalization.

When there are no active checkpoints, preserve the current direct source reads and bulk extensions through a fast path.

Recording incrementally is essential. If a source yields three objects and raises on the fourth pull, all three objects must already be recorded. Do not record exceptions, exhaustion, cache hits or prepends.

##### 4. Restore on exit

Implement `__exit__()` with the following behavior.

| Exit condition | Action |
|---|---|
| Normal, uncommitted | Restore |
| Normal, committed | Keep current state |
| Exceptional, uncommitted | Restore and propagate |
| Exceptional, committed | Restore and propagate |

Restoration constructs the following logical cache:

```text
cache at entry + successful source reads since entry
```

Reuse the saved deque, extend it with the frame's source log, and assign it to `self._cache`. Leave `_it` untouched.

Pop the frame, invalidate the mark and release its saved references on every exit. Return `False` from `__exit__()` so Python propagates the original exception. A subsequent `commit()` must raise `RuntimeError`.

Document the public method's rollback, commit, nesting, exception and memory semantics in its docstring.

##### 5. Preserve nested behavior

Every successful physical source read is recorded in **all active frames**. Inner commits therefore need no explicit log merging.

For example, given an initial stream `A, B, C, D`:

| Operation | Remaining logical stream |
|---|---|
| Enter outer checkpoint and consume `A` | `B, C, D` |
| Enter inner checkpoint and consume `B` | `C, D` |
| Prepend `X` and commit inner checkpoint | `X, C, D` |
| Exit outer checkpoint without committing | `A, B, C, D` |

An inner rollback reconstructs its own cache. Reading those restored items again uses the cache and produces no additional source-log entries. This prevents duplication during an eventual outer rollback.

The same mechanism preserves prepends made before checkpoint entry and discards those made afterward, including prepends that were subsequently consumed.

#### Verification plan

Add checkpoint-specific cases to `PeekableTests` in `tests/test_more.py:250`. Keep them out of `PeekableMixinTests`, which also supplies tests for `seekable`.

| Test group | Required assertions |
|---|---|
| Basic rollback | Empty blocks, partial consumption and complete exhaustion restore the original remaining sequence. |
| Commit lifecycle | Commit preserves consumption and pending prepends. Repeated commits succeed. Commit after every exit mode raises `RuntimeError`. |
| Exceptions | Raise a specific exception instance before and after commit. Assert that the propagated exception is that exact instance and the stream is restored. |
| Existing cache | Prime the cache through indexing and prepend before entry. Consume cached and fresh values, then verify exact restoration. |
| Lookahead | Exercise `peek()`, repeated peeks, truth checks, positive and negative indexing, bounded slices, full slices and reverse slices on finite sources. |
| Prepends | Mix consumed and unconsumed prepends, repeated prepends and resurrection after exhaustion. Verify that rollback removes only changes made within the checkpoint. |
| Nesting | Cover all four inner/outer commit combinations, inner exceptions caught by the outer block, and an outer exception after an inner commit. |
| Replay without duplication | Roll back an inner checkpoint, consume its restored values again, then roll back the outer checkpoint. Verify exact order and multiplicity. |
| Source errors | Use a resumable one-shot iterator that yields several values, raises once, then continues. Exercise direct reads and partially completed bulk fills. Verify that successful values survive rollback and the error need not recur. |
| Object identity | Use mutable objects and repeated references. Verify restored values with `assertIs`, including that mutations remain visible. |
| Laziness | Use a counting one-shot source and a bounded probe of an infinite source. Assert zero pulls on entry and exit, and no additional pulls when replaying cached values. |
| Regression | Retain existing indexing, slicing, truthiness, exhaustion and iteration tests unchanged. Check equivalent behavior without active checkpoints. |

For the infinite-source tests, use bounded operations and a pull-count guard so an accidental drain fails promptly. Existing operations such as `p[:]` and negative indexing inherently require exhaustion and should retain their current behavior.

##### Commands after implementation is authorized

Run the focused suite first, followed by the full suite.

```bash
/usr/bin/python3 -m unittest tests.test_more.PeekableTests
/usr/bin/python3 -m unittest discover
```

#### Cost and scope

For a checkpoint with `c` cached items at entry and `r` subsequent successful source reads, the design retains `O(c + r)` object references. Entry costs `O(c)`, and each fresh source read costs `O(d)` bookkeeping for nesting depth `d`. Cache hits require no logging.

A long-lived checkpoint can retain substantial memory. This is inherent in supporting rollback over one-shot streams. No source cloning, rewinding, deep copying or speculative consumption is needed.

Production changes stay entirely in `more_itertools/more.py`, using Python 3.10 standard-library facilities. Type stubs, packaging and existing callers remain unchanged.

This is a read-only plan based on the local snapshot. No implementation or tests were run.

</details>

<details>
<summary>With skill · 1785 words</summary>

### Implementation plan — `peekable.checkpoint()`

#### 1. Objective and scope

Add reversible speculative reads to `more_itertools.peekable` so parsers can attempt a parse and accept or discard its effects without reconstructing the input iterator.

The proposed public API is:

```python
with p.checkpoint() as mark:
    result = parse(p)
    if result.accepted:
        mark.commit()
```

Existing parsing functions continue to receive the same `peekable` instance and use its existing methods.

Target more-itertools 10.8.0 on Python 3.10, using only the standard library.

- **Production:** `more_itertools/more.py`
- **Tests:** `tests/test_more.py`, within `PeekableTests`
- **Excluded:** Type stubs, packaging, caller changes and unrelated iterator classes.

#### 2. Required behavior

| Event | Expected outcome |
|---|---|
| Enter checkpoint | Save the logical stream position without reading the source. |
| Normal exit without commit | Restore the entry stream. |
| Normal exit after commit | Retain all changes, including reads and prepends after commit. |
| Repeated commit while open | Succeed without additional effects. |
| Exceptional exit, committed or otherwise | Restore the entry stream and propagate the same exception. |
| Commit after exit | Raise `RuntimeError`. |
| Inner rollback | Restore the inner entry state while keeping the outer checkpoint active. |
| Inner commit followed by outer rollback | Undo both scopes' changes. |

Restoration preserves object identity, order and multiplicity. Mutations to the objects themselves remain visible. Source errors and external side effects are outside the rollback guarantee.

#### 3. Existing implementation

The snapshot confirms version 10.8.0 in `more_itertools/__init__.py:6`.

`peekable` in `more_itertools/more.py:317–479` maintains two components of the remaining stream:

- `_cache`, a deque containing lookahead results and prepended items.
- `_it`, the underlying iterator positioned after the items already fetched.

Several paths independently advance `_it`.

| Operation | Current behavior | Location |
|---|---|---|
| `peek()` | Fetches one item when the cache is empty | `more.py:397–404` |
| `bool(p)` | Delegates to `peek()` | `more.py:383–388` |
| `prepend()` | Inserts items into the cache | `more.py:435` |
| `next(p)` | Pops the cache or reads the source directly | `more.py:437–441` |
| Slicing | Extends the cache through bounded `islice` or the remaining source | `more.py:443–467` |
| Integer indexing | Extends the cache through bounded `islice` or the remaining source | `more.py:469–479` |

Consequently, recording only items returned by `__next__` would lose values fetched through lookahead. Saving only `_cache` would also lose newly fetched source values.

The existing tests in `tests/test_more.py:210–390` establish compatibility expectations for iteration, lookahead, indexing, slicing, invalid slice steps, prepending and exhaustion.

#### 4. Proposed design

**Give each active checkpoint a shallow copy of its entry cache and append every subsequently fetched source object to that copy.** This creates a ready-to-use restoration deque for each checkpoint.

##### Checkpoint state

Add a private stack of active checkpoints to each `peekable`. Each checkpoint holds:

- A restoration deque initialized from the current `_cache`.
- A committed flag, initially false.
- An open/closed lifecycle state.

Use a private context-manager class in `more.py`. Its `__enter__` returns the mark, and its `commit()` method changes only the committed flag.

Create the restoration deque on context entry, so constructing a context manager does not capture an earlier stream position.

##### Source reads

Centralize checkpoint-aware source acquisition in private helpers.

For every successful physical source read:

1. Obtain the next object from `_it`.
2. Append that same object reference to every active restoration deque.
3. Return it to the existing consumer or cache-fill operation.

Record each successful read immediately, before requesting another value. A source that yields several objects and then raises must leave those earlier objects available for restoration.

Apply this rule to both direct reads and bulk cache fills. Keep the current bounded `islice` calculations and finite-source exhaustion behavior. A checkpoint-aware bulk iterator can record each yielded object individually while the existing deque extension proceeds.

When no checkpoint is active, retain the existing direct source and bulk-extension paths without recording history.

Neither cache hits nor `prepend()` should add entries to restoration deques. This distinction prevents duplicate replay and automatically discards speculative prepends during rollback.

##### Exit and cleanup

On exit, remove the innermost checkpoint and close its mark.

- If an exception occurred or the checkpoint was never committed, replace `_cache` with its restoration deque.
- Otherwise, keep the current `_cache` and `_it` unchanged.
- Release the checkpoint's retained references after transferring or discarding its restoration state.
- Return a false value from `__exit__` so Python propagates the original exception.

Use the presence of an exception in `__exit__`, regardless of exception type. A previous `commit()` must never disable exceptional rollback.

A closed mark rejects subsequent `commit()` calls with `RuntimeError`.

##### Why nesting works

Every active checkpoint independently records physical source reads. An inner commit therefore requires no merging of histories.

For example, starting with the source `A, B, C, D`:

| Operation | Logical remaining stream | Outer restoration deque |
|---|---|---|
| Enter outer checkpoint | A, B, C, D | Empty |
| Read A | B, C, D | A |
| Prepend X | X, B, C, D | A |
| Enter inner checkpoint | X, B, C, D | A |
| Read X and B, then peek C | C, D | A, B, C |
| Commit and exit inner | C, D | A, B, C |
| Roll back outer | A, B, C, D | Released |

The underlying source remains positioned before D. The restored cache supplies A, B and C exactly once.

If the inner scope instead rolls back, its restored cache contains X, B and C. Reading those cached objects again does not record another physical source read.

##### Resource behavior

For an entry cache of size `c` and nesting depth `d`:

- Entry takes `O(c)` time and references, with zero source reads.
- Each new source object incurs `O(d)` recording work.
- Each active checkpoint retains its entry cache and references to source objects fetched since entry.
- Rollback requires no source access or reconstruction from the beginning.

This favors simple, independently correct nested restoration over a shared history with offsets. Long-lived checkpoints necessarily retain values that might need replaying. Document this memory cost.

Checkpoint machinery must never exhaust a source on its own. Existing operations that inherently require the end of an iterable, such as negative indexing, retain their current limitations on infinite inputs.

#### 5. Implementation sequence

| Step | Proposed change | Completion check |
|---|---|---|
| 1 | Add private checkpoint state and lifecycle handling, expose `peekable.checkpoint()`, and document its contract. | Empty scopes, cache-only changes, repeated commits and expired marks behave correctly. |
| 2 | Introduce checkpoint-aware single-object acquisition for `peek()` and `__next__`. | Direct reads, truth checks, cached reads and prepends restore correctly. |
| 3 | Cover all bounded and unbounded cache-extension paths in `_get_slice` and `__getitem__`. | Lookahead and partial reads before source failures are recoverable. |
| 4 | Complete nested lifecycle and cleanup checks. | Inner rollback, inner commit and exception propagation preserve each enclosing scope's guarantees. |
| 5 | Complete regression and laziness coverage, then run the authorized test suite when implementation is permitted. | New checkpoint tests and existing behavior tests pass. |

Add tests alongside each step. Keep checkpoint-specific tests out of `PeekableMixinTests`, which also supplies tests to `seekable`.

#### 6. Verification strategy

Use `unittest` and small one-shot iterator fixtures. Verify results through the public interface, with source counters and identity assertions where appropriate.

| Test area | Scenario and expected result |
|---|---|
| Basic rollback | Consume part or all of a stream. Ordinary exit restores the complete entry sequence. |
| Commit | Consume, prepend, commit twice, then perform additional reads. Normal exit preserves the final logical stream. |
| Exceptional rollback | Raise a known exception instance before and after commit. Assert exception identity and complete restoration. Include a `BaseException` subclass. |
| Mark lifetime | Retain marks after rollback, successful commit and exceptional exit. Every later `commit()` raises `RuntimeError`. |
| Existing cache | Prime lookahead and prepend items before entry. Consume them and fetch further source objects inside the scope. Restore the exact entry order. |
| Speculative prepends | Mix consumed and unconsumed prepends, including after exhaustion. Rollback removes only the additions made since entry. |
| Lookahead | Exercise `peek()`, truth checks, positive indexing, bounded and stepped slices, negative indexing, reverse slices and full slices on finite sources. Restore every fetched object exactly once. |
| Nested checkpoints | Cover all four inner/outer commit combinations. Include an inner rollback followed by rereading restored values and an outer rollback. |
| Nested exceptions | Catch an inner exception inside the outer scope and continue parsing. Also let an exception escape both committed scopes. Verify each restoration boundary. |
| Partial source failure | Use a one-shot iterator that yields several objects, raises a known error once and can then continue. Trigger failure through direct iteration and bulk cache fills. Verify the successful prefix and remaining tail survive rollback. |
| Identity and duplicates | Use mutable objects, repeated references and distinct equal-valued objects. Assert identity at each restored position and preserve mutations. |
| Laziness | Use a counting source with a strict pull limit. Verify entry and exit cause zero reads, bounded lookahead retains existing pull counts, and replay causes no additional source reads. |
| Infinite input | Use a guarded, unbounded iterator with bounded reads and slices. Confirm rollback and subsequent bounded iteration finish without draining the source. |
| Exhaustion and errors | Check empty streams, `peek(default)`, `StopIteration`, out-of-range indexing and zero-step slices. Preserve existing behavior and recover any earlier successful reads. |
| Outside checkpoints | Retain the existing `PeekableTests` unchanged and verify ordinary iteration after completed checkpoints has no stale history or duplicate values. |

For partial source failures, include a case where the error is caught inside the checkpoint and the scope subsequently rolls back normally. This verifies that recording happens at acquisition time independently of how the error leaves the scope.

##### Commands for authorized implementation

Run the focused suite first:

```bash
/usr/bin/python3 -m unittest tests.test_more.PeekableTests
```

Then run the full regression suite:

```bash
/usr/bin/python3 -m unittest discover
```

#### 7. Completion criteria

The change is complete when every physical source-acquisition path participates in checkpoint recording, every exit follows the specified lifecycle, nested rollback reproduces the original remaining object references, and both test suites pass without caller changes.

The primary implementation risk is missing a bulk source-read path or recording replayed cache values twice. The source-counting, partial-failure and nested reread tests directly target those failures.

**Status:** Planning only. The local snapshot was inspected read-only. No implementation, experiments or test execution were performed.

</details>

## LJ

sindresorhus/p-limit v7.3.3 · Cancel a pending promise by signal

> Plan per-call cancellation in p-limit. Add limit.withSignal(signal, fn, ...args) to limit instances and their TypeScript interface. Keep the existing call signature, map and limitFunction working. Already-aborted signals must reject with their exact reason without reserving a slot. Aborting a queued call must immediately drop its pending count, reject with the exact reason, and never run it. The instant a slot is reserved the task is active, even before its function's microtask. From then on, an abort has no effect on that call. Preserve FIFO order for survivors, async context, argument forwarding and concurrency changes. Detach each listener on abort, admission or clear. clearQueue must keep both existing modes for every pending call, including withSignal. If rejectOnClear is false, discarded promises stay unsettled even if their signal aborts later. A freed slot must reach the next live call even if several queued calls were cancelled. How would you build and verify this?

**Project constraints**

> Use p-limit 7.3.3 with Node.js 22 and the supplied yocto-queue dependency only. Change index.js and index.d.ts. Preserve generic argument and result inference. No change to the limited function wrapper's public type. This snapshot has no AVA or other development dependencies. Run node --test smoke.test.mjs and your own Node tests. The grader checks the types with TypeScript 5.9.3.

**What to check** · Preserve the admission boundary, promise rejection reason, FIFO and counts after cancellation, cleanup under both clear policies and context propagation. Include the public type.

<details>
<summary>Primary assessment · Tie</summary>

**Tie** · A = Raw · B = With skill

Both plans give an implementer the same admission rule, queue and listener lifecycle, public type, and feasible Node verification strategy.

**A · Raw · Ready**. The plan places listener cleanup and count changes at slot reservation, and its gated tests check the observable behavior on both sides of that boundary.

**B · With skill · Ready**. The shared scheduler skips cancelled entries until a survivor gets the freed slot, and the verification plan checks that an abort before a concurrency increase’s admission microtask still cancels the call.

</details>

<details>
<summary>Second assessment · Tie</summary>

**Tie** · A = With skill · B = Raw

Both plans provide the same sound scheduling design and sufficiently concrete verification strategy, with no meaningful difference in usability.

**A · With skill · Ready**. The shared queue lifecycle preserves the admission boundary, and the deterministic verification plan covers cancellation, clearing, concurrency, context and type inference.

**B · Raw · Ready**. The explicit admission algorithm and cleanup rules preserve survivor progress and both clearing modes, with actionable runtime and type checks.

</details>

<details>
<summary>Raw · 1216 words</summary>

#### Implementation plan

Change only `index.js` and `index.d.ts`. Keep the existing scheduler and use the supplied `yocto-queue` dependency.

The key design decision is that **cancellation ends at slot reservation**, before the function's execution microtask.

##### 1. Extend the scheduler in `index.js`

The snapshot currently uses `queue.size` for `pendingCount`, increments `activeCount` synchronously in `resumeNext()`, and schedules execution through an internal promise to preserve async context.

Keep that architecture, with three changes.

**Track live pending calls separately.** The supplied `yocto-queue` supports FIFO dequeue but has no arbitrary removal operation. Introduce a `pendingCount` variable and give each queue entry a state. Cancelled entries can remain in the physical queue until dequeued, but must immediately stop contributing to the public count.

**Share the scheduling path.** Extend `enqueue()` to accept an optional signal. Both the original callable and `withSignal` use this path. Define `withSignal` alongside `map` using `Object.defineProperties`.

**Centralize listener cleanup.** Give each signal-aware entry a cleanup operation that removes its abort listener and releases listener references. Invoke it on every transition out of the pending state.

##### 2. Define the lifecycle precisely

| Event | Pending count | Active count | Promise behavior |
|---|---:|---:|---|
| Already aborted at submission | Unchanged | Unchanged | Reject with `signal.reason` |
| Enqueued | +1 | Unchanged | Pending |
| Aborted while queued | −1 | Unchanged | Reject with `signal.reason` |
| Admitted | −1 | +1 | Adopt function result |
| Aborted after admission | Unchanged | Unchanged | Unaffected |
| Function settles | Unchanged | −1 | Preserve result or error |
| Cleared while pending | −1 | Unchanged | Follow `rejectOnClear` |

For an already-aborted signal, return a rejected promise before enqueueing, registering a listener, or attempting admission.

For a live signal, register a per-entry abort listener before attempting admission. The listener must synchronously mark the entry cancelled, decrement `pendingCount`, detach itself, and reject with the exact reason. Guard the transition so it can happen only once.

Release references to the cancelled entry's execution resolver and rejection callback so skipped entries do not unnecessarily retain functions, arguments, or promise chains.

##### 3. Make admission cancellation-aware

Update `resumeNext()` to:

1. Return if concurrency is exhausted.
2. Dequeue entries until it finds a live pending entry or the queue is empty.
3. Skip cancelled entries without changing either counter.
4. Mark the live entry active, decrement `pendingCount`, increment `activeCount`, and detach its listener synchronously.
5. Invoke its existing internal resolver and return.

This ensures one freed slot reaches the next surviving call, regardless of how many cancelled entries precede it.

Keep the existing internal promise and `.then(run.bind(...))` execution mechanism. It preserves asynchronous invocation and the submission context, which the snapshot explicitly tests in `test.js`.

Leave `run()` and its result adoption and error handling intact. Do not introduce a `Promise.race` against the signal, since cancellation must have no effect after admission.

Retain the concurrency setter's microtask-based scheduling. Its refill loop should use the live pending count, with `resumeNext()` responsible for skipping cancelled entries. When no live pending entries remain, reclaim any remaining cancelled queue entries.

##### 4. Preserve both `clearQueue()` modes

The current non-rejecting branch calls `queue.clear()` directly. That would leave signal listeners attached, allowing discarded calls to reject later.

Replace it with a shared drain operation for both modes:

- Skip entries already cancelled.
- Mark each remaining pending entry cleared.
- Decrement its live pending count and detach its listener.
- With `rejectOnClear: true`, reject using the existing `AbortSignal.abort().reason` behavior.
- With `rejectOnClear: false`, discard execution and settlement references without resolving or rejecting the returned promise.

After clearing, both physical queue size and live pending count must be zero. Active calls remain untouched.

This makes clearing linear in the number of queued entries, which is necessary to clean up individual listeners.

##### 5. Extend `index.d.ts`

Add this member to the existing `LimitFunction` type, mirroring its callable signature:

```ts
withSignal: <Arguments extends unknown[], ReturnType>(
    signal: AbortSignal,
    function_: (...arguments_: Arguments) => PromiseLike<ReturnType> | ReturnType,
    ...arguments_: Arguments
) => Promise<ReturnType>;
```

Document that the signal controls admission only, rejection uses its exact reason, and the signal is not automatically forwarded to the function.

Keep unchanged:

- The existing callable overload.
- `map` and its inference.
- Both numeric and options-object constructors.
- The `limitFunction` return type, including its existing `Pick<LimitFunction, 'clearQueue'>`.

#### Verification plan

Use Node.js 22's built-in `node:test`, `node:assert/strict`, `Promise.withResolvers()`, and `AsyncLocalStorage`. The snapshot's `test.js` provides regression scenarios, but its AVA dependencies are unavailable. Use the supplied smoke tests and additional Node-native tests without adding dependencies or committed test files.

##### Runtime coverage

| Test | Expected result |
|---|---|
| Already-aborted signal with available capacity | Exact rejection reason, zero counts, function never invoked |
| Already-aborted signal at capacity | Existing queue and counts unchanged |
| Queued cancellation behind a gated task | Pending count drops synchronously, rejection reason preserved, function never invoked |
| Abort immediately after submission into a free slot | Active count already incremented, function subsequently runs and settles normally |
| Abort after admission but before execution microtask | Cancellation has no effect |
| Abort during execution | Original fulfillment or rejection preserved |
| Multiple cancellations at the queue head | One released slot admits the next live entry |
| Middle and tail cancellations | Surviving ordinary and signal-aware calls retain FIFO order |
| Shared signal across multiple calls | All waiting calls cancel, admitted calls continue |
| Clear with rejection disabled | Discarded promises remain unsettled even after later aborts |
| Clear with rejection enabled | All pending calls reject with `AbortError`, previously cancelled calls retain their original reasons |
| Listener lifecycle | Each listener removed on cancellation, admission, or clearing |
| Increase and decrease concurrency | Correct admission and counts, including cancelled entries and `Infinity` |
| Sync throw, async rejection and synchronous return | Original result behavior preserved and capacity released |
| Async context and argument forwarding | Each survivor observes its submission context and original arguments |
| Existing APIs | Callable, detached `map`, mapper ordering, iterable errors, and `limitFunction.clearQueue()` retain behavior |

Use explicit promise gates to control admission and completion. Assert counters immediately after submission, abort, and clear, before awaiting any microtasks. For exact reasons, use identity assertions with object, error, primitive, and falsy reasons.

Verify listener removal using Node's `getEventListeners(signal, 'abort')`, comparing against the baseline. Verify deliberately unsettled promises through settlement observers and controlled event-loop checkpoints, without awaiting them indefinitely.

##### Type verification

Under TypeScript 5.9.3, check that:

- Synchronous, asynchronous, and promise-like results infer the expected `Promise<T>`.
- Multiple heterogeneous arguments and zero-argument functions infer correctly.
- Incorrect argument types, missing required arguments, and invalid signals are rejected.
- Existing callable and `map` inference remains unchanged.
- `limitFunction` continues to expose `clearQueue` without acquiring `withSignal`.

##### Execution when authorized

Run the supplied baseline:

```sh
node --test smoke.test.mjs
```

Then run the additional Node-native cancellation and regression tests, followed by the TypeScript 5.9.3 checks in the grading environment.

**Acceptance criteria:** all tests pass, cancelled and cleared work never executes, listeners are released on every exit from pending state, counts remain accurate synchronously, and surviving work cannot stall behind cancelled entries.

No files were changed and no tests were executed during this planning review.

</details>

<details>
<summary>With skill · 1420 words</summary>

### Plan for per-call cancellation in p-limit

#### 1. Design

Add `limit.withSignal(signal, fn, ...args)` as a second entry point into the existing scheduler. Keep one FIFO queue, one concurrency limit and one execution path for both kinds of calls.

**Slot reservation is the cancellation boundary.** Once the scheduler increments `activeCount` for a call, that call must run and settle normally, regardless of subsequent aborts.

The snapshot supports this design directly.

- `index.js:19–48` reserves capacity synchronously and releases it after success or failure.
- `index.js:50–68` uses an internal promise to preserve asynchronous execution context. Retain that mechanism.
- `index.js:70–105` derives `pendingCount` from queue size and implements clearing and concurrency changes. These are the main integration points for cancellation.
- The supplied `node_modules/yocto-queue/index.js` supports FIFO dequeue and clear, but has no arbitrary removal operation.

I recommend **logical removal of cancelled entries**, with a separate live pending count. This keeps cancellation constant-time and avoids rebuilding the queue on every abort. Cancelled entries can remain in the underlying queue until encountered, so release their callback and listener references promptly.

#### 2. Implementation sequence

##### Step 1 — Introduce shared queue-entry lifecycle management

In `index.js`, extend queue entries to track whether they are still pending, their internal execution resolver, their rejection callback and optional abort-listener cleanup.

Introduce a `pendingCount` variable independent of `queue.size`. Centralize the transition out of pending so that each entry decrements the count and detaches its listener exactly once.

| Transition | Pending count | Active count | Returned promise |
|---|---:|---:|---|
| Already aborted | Unchanged | Unchanged | Reject with `signal.reason` |
| Enqueue | +1 | Unchanged | Pending |
| Abort while queued | −1 | Unchanged | Reject with `signal.reason` |
| Reserve slot | −1 | +1 | Adopt task result |
| Clear, default mode | −1 | Unchanged | Remain unsettled |
| Clear, rejection enabled | −1 | Unchanged | Reject with `AbortError` |
| Active task finishes | Unchanged | −1 | Preserve task outcome |

Terminal transitions must be idempotent. An already-cancelled entry encountered during admission or clearing must have no further effect.

##### Step 2 — Make admission skip cancelled entries

Update `resumeNext()` to dequeue entries while capacity is available, skipping cancelled entries until it finds a live call or exhausts the queue.

For a live entry, synchronously:

1. Claim the entry and remove it from the live pending count.
2. Increment `activeCount` and detach its abort listener.
3. Resolve its internal execution promise.

Keep the existing `.then(run.bind(...))` scheduling mechanism and `run()` completion handling.

A single call to `resumeNext()` must be able to skip any number of cancelled entries and admit one survivor. Otherwise, the existing `next()` path could leave capacity unused indefinitely.

Update the concurrency setter’s microtask loop to use live pending work and ensure it terminates when no live entries remain. Preserve the existing behavior for increases, decreases and `Infinity`.

##### Step 3 — Add `withSignal`

Define `withSignal` alongside the other properties on `generator`, routing both public call signatures through the shared enqueue path.

For signalled calls:

- Check `signal.aborted` before enqueueing or reserving capacity. Return a rejected promise containing the exact `signal.reason`.
- Register an abort listener for a pending entry before attempting admission.
- On abort, synchronously invalidate the pending entry, decrement `pendingCount`, detach the listener and reject with the original reason.
- Release references held by cancelled queue entries that are no longer needed.
- Forward only `...args` to the function. The signal controls scheduling and is never implicitly passed to the callback.

Do not check the signal again inside `run()`. Doing so would incorrectly cancel calls whose slots have already been reserved.

##### Step 4 — Integrate both clearing modes

Replace the default `queue.clear()` shortcut at `index.js:79–82` with a drain that performs lifecycle cleanup for every live pending entry.

- With `rejectOnClear: false`, detach listeners and discard entries without resolving or rejecting their promises.
- With `rejectOnClear: true`, retain the existing `AbortSignal.abort().reason` behavior and reject every live pending entry with the clear error.
- Skip previously cancelled entries, preserve their original rejection reasons and leave active tasks untouched.

After clearing, both the physical queue and live pending count should be empty. A later abort must have no effect on a discarded promise.

##### Step 5 — Extend the TypeScript declaration

Add the following member to `LimitFunction` in `index.d.ts`, following the existing generic call signature.

```ts
withSignal: <Arguments extends unknown[], ReturnType>(
    signal: AbortSignal,
    function_: (...arguments_: Arguments) => PromiseLike<ReturnType> | ReturnType,
    ...arguments_: Arguments
) => Promise<ReturnType>;
```

Document the admission boundary, exact rejection reason and interaction with `clearQueue()`.

Keep the existing callable signature, `map`, `Options` and `limitFunction` declaration unchanged. In particular, the wrapper’s existing `Pick<LimitFunction, 'clearQueue'>` must continue to expose only `clearQueue` in addition to its callable signature.

#### 3. Verification plan

Use Node.js 22, `node:test`, `node:assert/strict`, `Promise.withResolvers()` gates and `AsyncLocalStorage`. Follow the deterministic gate pattern already present in `smoke.test.mjs`. Avoid timing-dependent sleeps.

##### Cancellation and scheduling

| Scenario | Expected result |
|---|---|
| Already-aborted signal with idle capacity and with saturated capacity | Exact reason by identity, no callback invocation, unchanged counts |
| Queued abort behind a blocked task | Pending count drops synchronously, active count stays unchanged, callback never runs |
| Abort immediately after submission into an available slot | Active count is already incremented, callback runs asynchronously and returns its normal result |
| Abort after execution begins | Original fulfillment or rejection is preserved |
| Cancel several consecutive entries ahead of a survivor | Releasing one slot starts the survivor without another enqueue or concurrency change |
| Cancel head, middle and tail entries in a mixed queue | Surviving ordinary and signalled calls retain FIFO order |
| Multiple calls share one signal | All pending calls using it reject, already-admitted calls finish normally |
| All pending entries are cancelled | Counts return to zero after active work finishes, subsequent submissions run normally |

Use object references, primitive values and default abort reasons to establish exact reason preservation. Attach rejection observers before triggering aborts.

##### Clearing and listener lifecycle

Exercise both clearing modes with a mixture of ordinary calls, signalled calls, previously cancelled entries and active work.

- Verify default clearing leaves discarded promises unsettled even after later signal abortion and active-task completion. Use settlement observers and an event-loop checkpoint instead of awaiting those promises.
- Verify rejection-enabled clearing produces `AbortError` for every remaining pending call.
- Verify abort-before-clear and clear-before-abort preserve the first applicable outcome.
- Check listener removal after queued abort, admission and both clear modes using Node’s built-in `getEventListeners(signal, 'abort')`, comparing against the initial listener count.
- Confirm that repeated clearing and later submissions work normally.

##### Compatibility and concurrency

Adapt the relevant cases from the snapshot’s `test.js` to standalone Node tests, since its AVA dependencies are unavailable.

- Verify synchronous return values, asynchronous results, synchronous throws and rejected promises all release capacity correctly.
- Verify argument identity, ordering and callback arity for both entry points.
- Submit calls under distinct `AsyncLocalStorage` contexts and release them from another context, including after cancellations.
- Increase concurrency with cancelled entries interspersed among survivors. Verify all available slots fill.
- Decrease concurrency below the active count. Verify existing work continues and new admissions wait until capacity permits.
- Abort between a concurrency increase and its scheduled admission microtask. Verify the still-pending call is cancelled.
- Retain coverage for ordinary calls, detached `map`, mapper indexes and result ordering, iterable failures, and `limitFunction` forwarding and clearing.

##### TypeScript 5.9.3

Check compile-time examples for zero and multiple arguments, heterogeneous argument tuples, synchronous and asynchronous return values, and `PromiseLike` results.

Include negative checks for missing or incorrectly typed arguments, invalid signals and attempts to access `withSignal` on the `limitFunction` wrapper. Confirm existing call and `map` inference remains unchanged.

#### 4. Execution and completion criteria

When implementation is authorized, restrict production changes to `index.js` and `index.d.ts`, retain p-limit 7.3.3 and the supplied `yocto-queue`, and add no dependencies. Run the supplied smoke suite and a standalone Node test harness without committing additional project files.

```sh
node --test smoke.test.mjs
node --test /path/to/temporary-cancellation.test.mjs
```

Completion requires both runtime suites to pass, TypeScript 5.9.3 checks to succeed, and every cancellation, admission and clearing transition to preserve accurate counts, listener cleanup and survivor progress.

The principal implementation risk is confusing physical queue size with live pending work. Review every current use of `queue.size` against that distinction before considering the change complete.

**Status:** Planning only. The snapshot was inspected read-only. No implementation, tests or experiments were performed.

</details>
