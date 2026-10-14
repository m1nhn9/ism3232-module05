# debug_log.md
# Author: Minh Nguyen

This walkthrough describes the two observed errors and the verification runs.

## Bug 1

Error type: `KeyError: 'amount'`.

File + line: `week8_buggy.py`, original line 12 in `get_total()`, called from
original line 21. The failing statement is `total += rec['amount']`.

What the error means: Dictionary access with square brackets raises `KeyError`
when the requested key is absent. The first record has `amout`, not `amount`.

What I told the duck (written walkthrough):

1. `def get_total(records):` defines a function taking a collection of records.
2. `total = 0` initializes the accumulator to zero for this function call.
3. `for rec in records:` assigns each dictionary to `rec` in turn.
4. `total += rec['amount']` looks up the literal key `amount` and adds its value
   to `total`. On the first dictionary, that lookup raises an exception before
   anything is added because its key is spelled `amout`.
5. `return total` returns the accumulated number after the loop; execution never
   reaches it during this failing run.

What I tried: Ran the original script without modifying it and read the traceback
from the final error line back to the failing dictionary access. Recorded this
diagnosis before changing the script, then added
`print(f'DEBUG: rec = {rec}')` before the lookup and ran the script again. It
printed `DEBUG: rec = {'id': 1, 'name': 'Taylor', 'amout': 1200}` before failing,
confirming the misspelled key. The program stops on the first record, so later
records are not printed in this failing run.

How it was fixed: Renamed the first record's `amout` key to `amount` and removed
the temporary DEBUG print. The next run printed
`Total: $5150.00 across 3 records`, confirming `get_total()` completed, then
revealed Bug 2.

## Bug 2

Error type: `TypeError: '>' not supported between instances of 'int' and 'str'`.

File + line: `week8_buggy.py`, original line 16 in `is_over_limit()`, called from
original line 23. The failing statement is `return amount > '1000'`.

What the error means: Python cannot order an integer and a string with `>`.
Here `amount` is the integer `5150`, while `'1000'` is a string because it has
quotes. This diagnosis was recorded before changing that statement.

What I told the duck (written walkthrough): The left side of `>` is an `int`
containing 5150; the right side is a `str` containing four characters. The rule
needs a comparison of two numbers, so the threshold must be the integer `1000`.
Exactly 1000 must remain False because the operator is `>`, not `>=`.

How it was fixed: Replaced `'1000'` with `1000`, making both sides numeric. The
script then completed successfully with the expected output below.

Also placed the executable statements under `if __name__ == "__main__":` so
pytest can import the functions without printing the script's demonstration.
Removed the outdated "do not fix yet" header and formatted the finished script
with Ruff. The traceback line numbers above refer to the original, unformatted
script; formatting and the added guard change the final line numbers.

## After Fixing Both Bugs

Final output from `.venv/bin/python week8_buggy.py`:

```text
Total: $5150.00 across 3 records
True
```

Did pytest pass? Yes. All 26 repository tests passed, including the five new
tests in `tests/test_week8.py`. The larger total includes tests from earlier labs.
Ruff formatting and lint checks also passed.

The five new tests check summation, amounts above and below the limit, the exact
1000 boundary, and the complete formatted summary.

Instruction inconsistency: The supplied script's header says "three bugs", but
the lab identifies two bugs and asks for an "After Fixing Both Bugs" section.
Both observed runtime errors were fixed; the supplied `format_summary()` already
produces the required text, so no third functional bug was invented.

## What I learned

Reading a traceback from
the bottom identifies the error type and the operation that failed, while a
temporary DEBUG print exposes the actual record reaching that operation.
Correcting one error can reveal another, so rerunning after each change is part
of debugging. Boundary tests confirm that an amount of exactly 1000 does not
exceed a strict approval limit.
