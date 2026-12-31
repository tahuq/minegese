# dedez

I wrote dedez after the third time attachment sweep in email addresses and headers broke a release; it is one Python file.

dedez - attachment sweep for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Motivation

Background. Display names with commas must be quoted. On top of that, header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/tahuq/minegese
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dedez sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- A valid syntax says nothing about whether the mailbox exists.
- Internationalized addresses need SMTPUTF8 support end to end.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Display names with commas must be quoted. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
dedez [repair] address #1: display names with commas must be quoted
dedez [pass] address #2: header lines must be folded under 998 characters
dedez [repair] address #3: the local part is case-sensitive by spec but almost never in
dedez [repair] address #4: a valid syntax says nothing about whether the mailbox exists
dedez [pass] address #5: internationalized addresses need SMTPUTF8 support end to end
dedez [note] address #6: plus addressing (user+tag) is supported by many providers bu
dedez [note] address #7: display names with commas must be quoted
dedez [note] address #8: header lines must be folded under 998 characters
dedez [repair] address #9: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
