# fubup

fubup checks dates and durations for transition layout problems and prints a short, stable report you can diff in CI.

fubup - transition layout for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Motivation

The short version: adding a month to January 31 has no single right answer. Also, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx fubup sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.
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
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
fubup [pass] timestamp #1: adding a month to January 31 has no single right answer
fubup [pass] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
fubup [pass] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
fubup [repair] timestamp #4: time zone abbreviations like CST are ambiguous across region
fubup [repair] timestamp #5: the IANA time zone database changes several times a year
fubup [pass] timestamp #6: leap seconds exist in UTC but most systems ignore them
fubup [pass] timestamp #7: adding a month to January 31 has no single right answer
fubup [note] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
fubup [repair] timestamp #9: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

fubup only handles transition layout for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
