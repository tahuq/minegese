# hihed

hihed checks URLs for shortener findings problems and prints a short, stable report you can diff in CI.

hihed - shortener findings for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Motivation

Background. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. On top of that, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Running it

```sh
python -m hihed sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Query parameter order is not significant to most servers but breaks naive caching.
- Internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/tahuq/minegese
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form.

## Sample output

```
hihed [note] URL #1: percent-encoding is case-insensitive in hex digits but many 
hihed [pass] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
hihed [note] URL #3: default ports (80, 443) are usually dropped in canonical for
hihed [pass] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
hihed [repair] URL #5: query parameter order is not significant to most servers but
hihed [repair] URL #6: internationalized domain names are compared in punycode form
hihed [repair] URL #7: percent-encoding is case-insensitive in hex digits but many 
hihed [note] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

hihed only handles shortener findings for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
