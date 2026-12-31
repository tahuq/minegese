# suhiz

I wrote suhiz after the third time mbox grade in email addresses and headers broke a release; it is one Python file.

suhiz - mbox grade for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Running it

```sh
python -m suhiz sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. The local part is case-sensitive by spec but almost never in practice. On top of that, display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/tahuq/minegese
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Header lines must be folded under 998 characters.
- A valid syntax says nothing about whether the mailbox exists.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |

## Known gaps

Malformed addresss are flagged, not repaired.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
suhiz [note] address #1: the local part is case-sensitive by spec but almost never in
suhiz [pass] address #2: display names with commas must be quoted
suhiz [pass] address #3: plus addressing (user+tag) is supported by many providers bu
suhiz [pass] address #4: header lines must be folded under 998 characters
suhiz [pass] address #5: a valid syntax says nothing about whether the mailbox exists
suhiz [pass] address #6: internationalized addresses need SMTPUTF8 support end to end
suhiz [note] address #7: the local part is case-sensitive by spec but almost never in
suhiz [note] address #8: display names with commas must be quoted
suhiz [pass] address #9: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
