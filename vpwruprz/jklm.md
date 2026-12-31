# cejuh

cejuh checks measured quantities for mebibyte leak problems and prints a short, stable report you can diff in CI.

cejuh - mebibyte leak for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Motivation

The short version: dimensionless ratios still need a stated base to compare. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:tahuq/minegese
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cejuh sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N quantitys |

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Floating-point rounding makes repeated unit conversion drift.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
cejuh [pass] quantity #1: dimensionless ratios still need a stated base to compare
cejuh [note] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
cejuh [pass] quantity #3: US customary and imperial gallons differ by about 20 percent
cejuh [note] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
cejuh [note] quantity #5: floating-point rounding makes repeated unit conversion drift
cejuh [pass] quantity #6: the abbreviation m can mean metre or minute depending on con
cejuh [note] quantity #7: dimensionless ratios still need a stated base to compare
cejuh [note] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
cejuh [repair] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
