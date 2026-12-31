# desin

I wrote desin after the third time template health in URLs broke a release; it is one Python file.

desin - template health for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/minegese
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m desin sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |

## Motivation

It is easy to assume this is solved. It is not: query parameter order is not significant to most servers but breaks naive caching, while a path of /a/../b normalizes to /b, which some proxies skip.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
desin [repair] URL #1: query parameter order is not significant to most servers but
desin [repair] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
desin [pass] URL #3: default ports (80, 443) are usually dropped in canonical for
desin [pass] URL #4: internationalized domain names are compared in punycode form
desin [repair] URL #5: percent-encoding is case-insensitive in hex digits but many 
desin [note] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
desin [note] URL #7: query parameter order is not significant to most servers but
desin [note] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
