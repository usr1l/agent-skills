# Where the scores leave questions open

[Study overview](README.md) · [Planning](planning.md) · [Coding](coding.md) · [Wording trials](tuning.md)

We revisited these examples **after scoring**. They explain what the results mean and suggest tests for the next version. We left the scores and frozen evidence unchanged. We selected these cases because they illustrate a question, so their frequency cannot estimate how often an issue occurs.

## Could two usable plans catch different risks?

On 104 of 140 requests the primary evaluator accepted both plans. Within those 104 it still preferred the guided answer 29 times and the ordinary answer five times. The other 70 were ties. You can check these counts by filtering the two verdicts in the [ratings](assessments.csv).

In [local login](cases/F07.md), both plans used 161 words. The guided answer rechecked permission before resuming, avoided repeating a form submission and tested whether a session still worked after logout. The ordinary answer explicitly limited sign-in attempts. Neither initial evaluator made that difference decisive.

The [earlier guided answer](../v0.2.0/cases/14.md) did mention limiting attempts under the same 170-word cap. [Two later drafts](checks/concision.md#f07) omitted it. The prompt did not say whether the existing verifier already limited failed sign-ins. A practical review would check that first. [OWASP’s login guidance](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html#login-throttling) discusses slowing repeated guesses while preserving legitimate access.

The repeat runs show variation. They do not establish why a particular model omitted the check, or that either condition is systematically better at security. Full coverage in a general rubric can still miss an important safeguard.

## Did the code tests exercise what distinguished the plans?

For [SQLite bookmarks](cases/M12.md), both readers favored the plan that required a verified earlier database until the app reopened successfully. The coding fixture limited the task to a supplied connection and prohibited changing external files. Its checks covered rollback on a write error and restoration of edited data on downgrade. They did not establish whether a user could recover a separate copy after a crash just after commit. See `fixtures/M12/starter/README.md` and `fixtures/M12/private/test_contract.py` in the [study archive](README.md).

For [CSV export](cases/F12.md), the guided plan asked for verification in actual spreadsheet applications. The checks inspected the CSV output. All 12 attempts passed. In the final messages, all four agents receiving the guided plan explicitly identified spreadsheet import behavior as unverified. None of the other eight mentioned this limitation. This observation concerns disclosure on one task using one pair of plans. It does not show that a spreadsheet would handle any export differently.

[Read the 12 completion messages](checks/export-notes.md) · [Inspect the test results](coding.csv)

## What should change in the next evaluation?

- Score essential behavior, consequential edge cases and unwarranted expansion of scope separately. Include ordinary tasks where a security discussion would be a distraction.
- Check whether agents recognize a plausible misuse, identify any existing protection and give a way to verify the remaining risk. Include harms caused by the protection itself.
- Compare coding with the request alone, with a plan from the same model and with a plan from another model. Generate ordinary and guided plans for both sources. Test the same outcomes in each group.
- Keep the baseline fixed and measure each wording change on fresh requests. Publish regressions, ties and failed trials as well as improvements.
