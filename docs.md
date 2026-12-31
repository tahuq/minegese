# gifex

gifex is a Python utility that inspects Dockerfiles for rootfs ranking issues and returns a precise exit code.

gifex - rootfs ranking for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Motivation

It is easy to assume this is solved. It is not: a .dockerignore file controls what reaches the build context, while shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Running it

```sh
python -m gifex sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/tahuq/minegese
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
gifex [note] instruction #1: a .dockerignore file controls what reaches the build context
gifex [repair] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
gifex [note] instruction #3: the latest tag is mutable and breaks reproducible builds
gifex [pass] instruction #4: each RUN line creates a layer, so cleanup in a later line do
gifex [repair] instruction #5: build arguments declared before FROM are only visible to FRO
gifex [repair] instruction #6: ADD auto-extracts local tar archives while COPY does not
gifex [repair] instruction #7: a .dockerignore file controls what reaches the build context
gifex [note] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
gifex [pass] instruction #9: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

gifex only handles rootfs ranking for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
