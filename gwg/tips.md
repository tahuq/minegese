# qatuq

qatuq is a TypeScript utility that inspects measured quantities for conversion hygiene issues and returns a precise exit code.

qatuq - conversion hygiene for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Motivation

The short version: US customary and imperial gallons differ by about 20 percent. Also, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Running it

```sh
npx qatuq sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:tahuq/minegese
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare.

## Sample output

```
qatuq [repair] quantity #1: US customary and imperial gallons differ by about 20 percent
qatuq [repair] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
qatuq [pass] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
qatuq [pass] quantity #4: floating-point rounding makes repeated unit conversion drift
qatuq [pass] quantity #5: the abbreviation m can mean metre or minute depending on con
qatuq [note] quantity #6: dimensionless ratios still need a stated base to compare
qatuq [pass] quantity #7: US customary and imperial gallons differ by about 20 percent
qatuq [repair] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

qatuq only handles conversion hygiene for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
