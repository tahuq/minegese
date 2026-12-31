# jexoq

jexoq is a Python utility that inspects Dockerfiles for sysctl sweep issues and returns a precise exit code.

jexoq - sysctl sweep for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/minegese
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jexoq sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Motivation

It is easy to assume this is solved. It is not: a .dockerignore file controls what reaches the build context, while the latest tag is mutable and breaks reproducible builds.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Questions

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
jexoq [pass] instruction #1: a .dockerignore file controls what reaches the build context
jexoq [pass] instruction #2: the latest tag is mutable and breaks reproducible builds
jexoq [repair] instruction #3: each RUN line creates a layer, so cleanup in a later line do
jexoq [note] instruction #4: build arguments declared before FROM are only visible to FRO
jexoq [note] instruction #5: ADD auto-extracts local tar archives while COPY does not
jexoq [note] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
jexoq [repair] instruction #7: a .dockerignore file controls what reaches the build context
jexoq [pass] instruction #8: the latest tag is mutable and breaks reproducible builds
jexoq [repair] instruction #9: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
