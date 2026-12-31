# bocam

I wrote bocam after the third time rcptto sanity in email addresses and headers broke a release; it is one Python file.

bocam - rcptto sanity for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Motivation

The short version: internationalized addresses need SMTPUTF8 support end to end. Also, plus addressing (user+tag) is supported by many providers but not all.

## Running it

```sh
python -m bocam sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Display names with commas must be quoted.
- A valid syntax says nothing about whether the mailbox exists.
- Header lines must be folded under 998 characters.
- The local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/tahuq/minegese
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
bocam [pass] address #1: internationalized addresses need SMTPUTF8 support end to end
bocam [pass] address #2: plus addressing (user+tag) is supported by many providers bu
bocam [repair] address #3: display names with commas must be quoted
bocam [repair] address #4: a valid syntax says nothing about whether the mailbox exists
bocam [repair] address #5: header lines must be folded under 998 characters
bocam [pass] address #6: the local part is case-sensitive by spec but almost never in
bocam [pass] address #7: internationalized addresses need SMTPUTF8 support end to end
bocam [note] address #8: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

bocam only handles rcptto sanity for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
