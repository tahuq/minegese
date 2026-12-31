# dahew

I wrote dahew after the third time homoglyph sweep in URLs broke a release; it is one Python file.

dahew - homoglyph sweep for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/minegese
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dahew sample.url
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
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Motivation

The short version: internationalized domain names are compared in punycode form. Also, percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
dahew [pass] URL #1: internationalized domain names are compared in punycode form
dahew [pass] URL #2: percent-encoding is case-insensitive in hex digits but many 
dahew [note] URL #3: query parameter order is not significant to most servers but
dahew [pass] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
dahew [note] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
dahew [repair] URL #6: default ports (80, 443) are usually dropped in canonical for
dahew [note] URL #7: internationalized domain names are compared in punycode form
dahew [pass] URL #8: percent-encoding is case-insensitive in hex digits but many 
dahew [repair] URL #9: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
