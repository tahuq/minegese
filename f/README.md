# dosac

dosac exists because shortener ranking on URLs kept going wrong in our scripts.

dosac - shortener ranking for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/minegese
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dosac sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. The WHATWG URL standard and RFC 3986 parse some inputs differently. On top of that, default ports (80, 443) are usually dropped in canonical form.

## What it catches

- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
dosac [note] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
dosac [pass] URL #2: default ports (80, 443) are usually dropped in canonical for
dosac [note] URL #3: internationalized domain names are compared in punycode form
dosac [pass] URL #4: query parameter order is not significant to most servers but
dosac [repair] URL #5: percent-encoding is case-insensitive in hex digits but many 
dosac [note] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
dosac [repair] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
dosac [note] URL #8: default ports (80, 443) are usually dropped in canonical for
dosac [pass] URL #9: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
