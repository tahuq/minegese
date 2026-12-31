# cexet

I wrote cexet after the third time cutoff recap in dates and durations broke a release; it is one TypeScript file.

cexet - cutoff recap for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Motivation

The short version: adding a month to January 31 has no single right answer. Also, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx cexet sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:tahuq/minegese
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
cexet [note] timestamp #1: adding a month to January 31 has no single right answer
cexet [pass] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
cexet [pass] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
cexet [note] timestamp #4: the IANA time zone database changes several times a year
cexet [note] timestamp #5: leap seconds exist in UTC but most systems ignore them
cexet [pass] timestamp #6: time zone abbreviations like CST are ambiguous across region
cexet [note] timestamp #7: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

cexet only handles cutoff recap for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

cexet only handles cutoff recap for dates and durations. Anything else is left to other tools.
