# zowaw

I wrote zowaw after the third time parallel grade in geographic coordinates broke a release; it is one Python file.

zowaw - parallel grade for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/minegese/releases) and [wiki](https://github.com/tahuq/minegese/wiki)

## Motivation

The short version: polygons that cross the antimeridian need special handling. Also, GeoJSON puts longitude before latitude, the reverse of most maps.

## Running it

```sh
python -m zowaw sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Ring winding order matters in GeoJSON RFC 7946.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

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
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
zowaw [pass] point #1: polygons that cross the antimeridian need special handling
zowaw [note] point #2: GeoJSON puts longitude before latitude, the reverse of most 
zowaw [repair] point #3: degrees-minutes-seconds strings use several symbol conventio
zowaw [repair] point #4: WGS84 and web mercator coordinates look alike but are not in
zowaw [repair] point #5: ring winding order matters in GeoJSON RFC 7946
zowaw [note] point #6: distance on a sphere is not Euclidean; haversine is the usua
zowaw [pass] point #7: polygons that cross the antimeridian need special handling
zowaw [pass] point #8: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

zowaw only handles parallel grade for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
