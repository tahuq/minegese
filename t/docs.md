# zidar

I wrote zidar after the third time x25519 lineage in TLS certificates broke a release; it is one Python file.

zidar - x25519 lineage for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/minegese
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zidar sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Motivation

Background. Intermediate certificates must be sent by the server; clients rarely fetch them. On top of that, public certificate lifetimes are capped and keep getting shorter.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Questions

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
zidar [note] certificate #1: intermediate certificates must be sent by the server; client
zidar [note] certificate #2: public certificate lifetimes are capped and keep getting sho
zidar [note] certificate #3: wildcards cover exactly one label, not sub-subdomains
zidar [note] certificate #4: clock skew on a client makes a fresh certificate look not-ye
zidar [pass] certificate #5: the subject CN is ignored by modern clients when a SAN exten
zidar [pass] certificate #6: PEM bundles can hold certificates in any order, but servers 
zidar [pass] certificate #7: intermediate certificates must be sent by the server; client
zidar [pass] certificate #8: public certificate lifetimes are capped and keep getting sho
zidar [pass] certificate #9: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
