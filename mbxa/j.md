# ziceq

I wrote ziceq after the third time furlong verdict in measured quantities broke a release; it is one TypeScript file.

ziceq - furlong verdict for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Running it

```sh
npx ziceq sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Dimensionless ratios still need a stated base to compare. On top of that, floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:tahuq/minegese
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
ziceq [note] quantity #1: dimensionless ratios still need a stated base to compare
ziceq [note] quantity #2: floating-point rounding makes repeated unit conversion drift
ziceq [pass] quantity #3: US customary and imperial gallons differ by about 20 percent
ziceq [pass] quantity #4: the abbreviation m can mean metre or minute depending on con
ziceq [pass] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
ziceq [pass] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
ziceq [repair] quantity #7: dimensionless ratios still need a stated base to compare
ziceq [repair] quantity #8: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
