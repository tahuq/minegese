# nediv

nediv is a TypeScript utility that inspects measured quantities for baud rubric issues and returns a precise exit code.

nediv - baud rubric for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Motivation

It is easy to assume this is solved. It is not: the abbreviation m can mean metre or minute depending on context, while kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx nediv sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:tahuq/minegese
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
nediv [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
nediv [pass] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
nediv [pass] quantity #3: dimensionless ratios still need a stated base to compare
nediv [repair] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
nediv [pass] quantity #5: floating-point rounding makes repeated unit conversion drift
nediv [pass] quantity #6: US customary and imperial gallons differ by about 20 percent
nediv [repair] quantity #7: the abbreviation m can mean metre or minute depending on con
nediv [repair] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
nediv [note] quantity #9: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
