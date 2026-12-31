# kulon

kulon is a TypeScript utility that inspects dates and durations for civil quota issues and returns a precise exit code.

kulon - civil quota for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Motivation

Background. Time zone abbreviations like CST are ambiguous across regions. On top of that, leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:tahuq/minegese
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx kulon sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |

## What it catches

- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Questions

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
kulon [note] timestamp #1: time zone abbreviations like CST are ambiguous across region
kulon [note] timestamp #2: leap seconds exist in UTC but most systems ignore them
kulon [note] timestamp #3: the IANA time zone database changes several times a year
kulon [repair] timestamp #4: adding a month to January 31 has no single right answer
kulon [repair] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
kulon [note] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
kulon [repair] timestamp #7: time zone abbreviations like CST are ambiguous across region
kulon [repair] timestamp #8: leap seconds exist in UTC but most systems ignore them
kulon [repair] timestamp #9: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
