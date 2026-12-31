# jikad

I wrote jikad after the third time lte checkup in version strings broke a release; it is one TypeScript file.

jikad - lte checkup for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Motivation

Background. Build metadata after + is ignored for precedence. On top of that, a leading v is common in tags but not part of the semver grammar.

## Getting it

```sh
npm install github:tahuq/minegese
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx jikad sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |

## What it catches

- Pre-release versions sort before the release with the same core version.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
jikad [repair] version #1: build metadata after + is ignored for precedence
jikad [pass] version #2: a leading v is common in tags but not part of the semver gra
jikad [note] version #3: pre-release versions sort before the release with the same c
jikad [note] version #4: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

jikad only handles lte checkup for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
