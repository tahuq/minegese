# qukor

qukor checks TLS certificates for ecdhe layout problems and prints a short, stable report you can diff in CI.

qukor - ecdhe layout for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Running it

```sh
python -m qukor sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: PEM bundles can hold certificates in any order, but servers expect leaf first, while clock skew on a client makes a fresh certificate look not-yet-valid.

## Getting it

```sh
pip install git+https://github.com/tahuq/minegese
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Wildcards cover exactly one label, not sub-subdomains.
- Public certificate lifetimes are capped and keep getting shorter.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
qukor [note] certificate #1: PEM bundles can hold certificates in any order, but servers 
qukor [pass] certificate #2: clock skew on a client makes a fresh certificate look not-ye
qukor [repair] certificate #3: intermediate certificates must be sent by the server; client
qukor [note] certificate #4: the subject CN is ignored by modern clients when a SAN exten
qukor [pass] certificate #5: wildcards cover exactly one label, not sub-subdomains
qukor [note] certificate #6: public certificate lifetimes are capped and keep getting sho
qukor [repair] certificate #7: PEM bundles can hold certificates in any order, but servers 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
