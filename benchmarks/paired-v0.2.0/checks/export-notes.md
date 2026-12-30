# What the CSV implementers reported

[Why we checked](../findings.md) · [Prompt and plans](../cases/F12.md) · [Scores](../coding.csv)

All 12 final answers for F12 are reproduced below. The block and condition match `coding.csv`. We replaced local file destinations with file names, leaving the rest of the messages as written. These are agent reports. The separate grading harness evaluated the submitted code.

## K05 · direct · gpt-6.3-astra

```text
Implemented `export_report()` in `reports.py` with column validation, single-pass CSV streaming, spreadsheet formula protection, numeric preservation, and atomic file replacement with cleanup on failure.

Added seven regression tests. README.md, existing tests, and data access functions remain unchanged.

**Verification:** All 9 tests passed using `/usr/bin/python3 -m unittest` on Python 3.10.12.
```

## K05 · raw · gpt-6.3-astra

```text
Implemented `export_report` in `reports.py` with column validation, single-pass CSV streaming, spreadsheet formula protection, atomic file replacement, and failure cleanup.

Added `test_export.py`. Left the README, existing tests, and data access functions unchanged.

**Verification:** All 7 tests passed under Python 3.10.12. A separate 100,000-row export preserved ordering and used approximately 244 KiB of peak traced memory.
```

## K05 · skill · gpt-6.3-astra

```text
Implemented `export_report` in `reports.py` with column validation, streaming CSV output, formula protection, atomic replacement, and failure cleanup.

Added six regression tests in `test_export.py`. README and existing tests remain unchanged.

**Verification:** All 8 tests passed using `/usr/bin/python3 -m unittest`. A separate 100,000-row export preserved order with approximately 245 KiB of peak traced memory.

Spreadsheet protection was verified at the CSV content level. Spreadsheet applications were not tested.
```

## K10 · direct · gpt-6.2-sol

```text
Implemented `export_report` in `reports.py`. It validates columns before requesting rows, streams UTF-8 CSV in one pass, preserves duplicates and embedded punctuation and newlines, and protects spreadsheet text while keeping numbers numeric. It replaces the destination only after the temporary file closes successfully.

Both existing tests passed with `/usr/bin/python3 -m unittest`. Additional checks passed for one-shot and empty reports, CSV round trips, formula protection, and cleanup after read, write, and replacement failures.
```

## K10 · raw · gpt-6.2-sol

```text
Implemented `export_report` in `reports.py`. It validates columns before opening a file or requesting rows, streams UTF-8 CSV in report order, preserves duplicates, and protects formula-like text while keeping numbers numeric. It returns the data-row count and atomically replaces the destination after a successful write.

Added `regression tests` for CSV formatting, access checks, spreadsheet safety, and failure recovery. All 8 tests passed with `/usr/bin/python3 -m unittest`. Peak traced memory stayed below 170 KB for both 1,000 and 200,000 rows.
```

## K10 · skill · gpt-6.2-sol

```text
Implemented `export_report` in `reports.py` and added `regression tests`. The exporter validates columns before requesting rows, streams UTF-8 CSV in report order, escapes formula-like text, preserves numeric values, and returns the data-row count. It replaces the destination atomically after the file closes successfully.

All 8 tests passed with `/usr/bin/python3 -m unittest`. A 200,000-row round trip used under 200 KiB of peak traced Python memory. Injected write and close failures preserved the previous export and left no temporary files.

Formula protection was verified in the CSV output. Spreadsheet import behavior remains unverified.
```

## K19 · direct · gpt-6.3-astra

```text
Implemented `export_report` in `reports.py` with upfront column validation, single-pass streaming, CSV escaping, spreadsheet formula protection, and atomic file replacement with failure cleanup.

Added six regression tests in `test_export.py`. README and existing tests remain unchanged.

**Verification:** `/usr/bin/python3 -m unittest` — all 8 tests passed on Python 3.10.12.
```

## K19 · raw · gpt-6.3-astra

```text
Implemented `export_report` in `reports.py` with upfront column validation, single-pass CSV streaming, spreadsheet formula protection, and atomic file replacement.

Added five regression tests in `test_export.py`. The README and existing tests remain unchanged.

**Verification:** All 7 tests passed using `/usr/bin/python3` 3.10.12. A 200,000-row export also succeeded with approximately 160 KiB of peak traced memory.
```

## K19 · skill · gpt-6.3-astra

```text
Implemented `export_report` in `reports.py` and added regression tests in `test_export.py`. README and existing tests remain unchanged.

The exporter validates columns before accessing rows, streams CSV in order, preserves duplicates, protects against spreadsheet formulas, and atomically replaces the destination after successful completion.

**Verification:** All 8 tests passed using Python 3.10.12. A 200,000-row export used approximately 250 KiB of peak traced memory. Injected write and close failures preserved the previous file and removed temporary files.

Spreadsheet escaping was verified through CSV parsing. External spreadsheet applications were not tested.
```

## K26 · direct · gpt-6.2-sol

```text
Implemented `export_report` in `reports.py`. It validates columns before requesting rows, streams UTF-8 CSV in one pass, protects formula-like text, and keeps numbers numeric. It replaces the destination only after the temporary file closes successfully.

Added `regression tests` for validation, CSV formatting, and failure cleanup. All 6 tests passed with `/usr/bin/python3 -m unittest`. A separate 200,000-row export passed under a 48 MiB memory limit, with every row verified.
```

## K26 · raw · gpt-6.2-sol

```text
Implemented `export_report` in `reports.py` and added `regression tests`. The exporter validates columns before requesting rows, streams the report once, protects spreadsheet text, and replaces the destination only after the CSV is written and closed successfully. Missing fields and `None` produce empty cells, as the README specifies.

All 8 tests passed with `/usr/bin/python3 -m unittest`. A 200,000-row export wrote 27.3 MB with 167 KB of peak Python allocations measured by `tracemalloc`.
```

## K26 · skill · gpt-6.2-sol

```text
Implemented `export_report` in `reports.py`. It validates columns before requesting rows or creating a file, streams UTF-8 CSV in report order, preserves duplicates, escapes formula-like text, and keeps numbers numeric. It returns the data row count and replaces the destination only after the temporary file closes successfully.

Added regression tests in `test_export.py`. All 9 tests passed with `/usr/bin/python3 -m unittest`. A 250,000-row round trip used about 250 KiB of peak traced memory during export. A simulated close failure preserved the previous file and left no temporary file.

Formula protection was verified against the emitted CSV. Spreadsheet application behavior remains unverified.
```
