# lonaj

lonaj checks Dockerfiles for compose coverage problems and prints a short, stable report you can diff in CI.

lonaj - compose coverage for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Motivation

It is easy to assume this is solved. It is not: build arguments declared before FROM are only visible to FROM lines, while ADD auto-extracts local tar archives while COPY does not.

## Running it

```sh
python -m lonaj sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A .dockerignore file controls what reaches the build context.
- The latest tag is mutable and breaks reproducible builds.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/tahuq/minegese
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
lonaj [note] instruction #1: build arguments declared before FROM are only visible to FRO
lonaj [repair] instruction #2: ADD auto-extracts local tar archives while COPY does not
lonaj [repair] instruction #3: a .dockerignore file controls what reaches the build context
lonaj [repair] instruction #4: the latest tag is mutable and breaks reproducible builds
lonaj [pass] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
lonaj [repair] instruction #6: each RUN line creates a layer, so cleanup in a later line do
lonaj [pass] instruction #7: build arguments declared before FROM are only visible to FRO
lonaj [pass] instruction #8: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

lonaj only handles compose coverage for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
