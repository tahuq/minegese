# doqiz

doqiz is a TypeScript utility that inspects measured quantities for stone rollup issues and returns a precise exit code.

doqiz - stone rollup for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Motivation

It is easy to assume this is solved. It is not: floating-point rounding makes repeated unit conversion drift, while US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx doqiz sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:tahuq/minegese
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
doqiz [repair] quantity #1: floating-point rounding makes repeated unit conversion drift
doqiz [pass] quantity #2: US customary and imperial gallons differ by about 20 percent
doqiz [pass] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
doqiz [pass] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
doqiz [pass] quantity #5: dimensionless ratios still need a stated base to compare
doqiz [pass] quantity #6: the abbreviation m can mean metre or minute depending on con
doqiz [repair] quantity #7: floating-point rounding makes repeated unit conversion drift
doqiz [repair] quantity #8: US customary and imperial gallons differ by about 20 percent
doqiz [repair] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

doqiz only handles stone rollup for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
