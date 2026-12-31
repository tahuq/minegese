# nosoc

nosoc is a Python utility that inspects geographic coordinates for radius measure issues and returns a precise exit code.

nosoc - radius measure for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Motivation

The short version: WGS84 and web mercator coordinates look alike but are not interchangeable. Also, distance on a sphere is not Euclidean; haversine is the usual approximation.

## Running it

```sh
python -m nosoc sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Polygons that cross the antimeridian need special handling.
- Ring winding order matters in GeoJSON RFC 7946.
- Degrees-minutes-seconds strings use several symbol conventions.

## Getting it

```sh
pip install git+https://github.com/tahuq/minegese
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N points |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
nosoc [pass] point #1: WGS84 and web mercator coordinates look alike but are not in
nosoc [note] point #2: distance on a sphere is not Euclidean; haversine is the usua
nosoc [repair] point #3: GeoJSON puts longitude before latitude, the reverse of most 
nosoc [repair] point #4: polygons that cross the antimeridian need special handling
nosoc [repair] point #5: ring winding order matters in GeoJSON RFC 7946
nosoc [repair] point #6: degrees-minutes-seconds strings use several symbol conventio
nosoc [pass] point #7: WGS84 and web mercator coordinates look alike but are not in
nosoc [repair] point #8: distance on a sphere is not Euclidean; haversine is the usua
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

nosoc only handles radius measure for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
