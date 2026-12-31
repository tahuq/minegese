# sahub

sahub exists because rfc5322 leak on email addresses and headers kept going wrong in our scripts.

sahub - rfc5322 leak for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/minegese
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sahub sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |

## Motivation

The short version: display names with commas must be quoted. Also, the local part is case-sensitive by spec but almost never in practice.

## What it catches

- Header lines must be folded under 998 characters.
- A valid syntax says nothing about whether the mailbox exists.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
sahub [repair] address #1: display names with commas must be quoted
sahub [note] address #2: the local part is case-sensitive by spec but almost never in
sahub [repair] address #3: header lines must be folded under 998 characters
sahub [repair] address #4: a valid syntax says nothing about whether the mailbox exists
sahub [pass] address #5: plus addressing (user+tag) is supported by many providers bu
sahub [note] address #6: internationalized addresses need SMTPUTF8 support end to end
sahub [note] address #7: display names with commas must be quoted
sahub [repair] address #8: the local part is case-sensitive by spec but almost never in
sahub [pass] address #9: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
