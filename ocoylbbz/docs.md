# hevok

hevok is a Python utility that inspects geographic coordinates for bearing verdict issues and returns a precise exit code.

hevok - bearing verdict for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Running it

```sh
python -m hevok sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: ring winding order matters in GeoJSON RFC 7946. Also, GeoJSON puts longitude before latitude, the reverse of most maps.

## Getting it

```sh
pip install git+https://github.com/tahuq/minegese
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- Polygons that cross the antimeridian need special handling.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
hevok [repair] point #1: ring winding order matters in GeoJSON RFC 7946
hevok [repair] point #2: GeoJSON puts longitude before latitude, the reverse of most 
hevok [repair] point #3: degrees-minutes-seconds strings use several symbol conventio
hevok [repair] point #4: polygons that cross the antimeridian need special handling
hevok [note] point #5: distance on a sphere is not Euclidean; haversine is the usua
hevok [pass] point #6: WGS84 and web mercator coordinates look alike but are not in
hevok [repair] point #7: ring winding order matters in GeoJSON RFC 7946
hevok [repair] point #8: GeoJSON puts longitude before latitude, the reverse of most 
hevok [note] point #9: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
