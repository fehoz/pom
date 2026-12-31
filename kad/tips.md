# ticuq

ticuq checks geographic coordinates for track rating problems and prints a short, stable report you can diff in CI.

ticuq - track rating for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

The short version: degrees-minutes-seconds strings use several symbol conventions. Also, ring winding order matters in GeoJSON RFC 7946.

## Running it

```sh
python -m ticuq sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Polygons that cross the antimeridian need special handling.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/fehoz/pom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N points |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
ticuq [note] point #1: degrees-minutes-seconds strings use several symbol conventio
ticuq [repair] point #2: ring winding order matters in GeoJSON RFC 7946
ticuq [note] point #3: WGS84 and web mercator coordinates look alike but are not in
ticuq [repair] point #4: polygons that cross the antimeridian need special handling
ticuq [note] point #5: GeoJSON puts longitude before latitude, the reverse of most 
ticuq [repair] point #6: distance on a sphere is not Euclidean; haversine is the usua
ticuq [pass] point #7: degrees-minutes-seconds strings use several symbol conventio
ticuq [note] point #8: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

ticuq only handles track rating for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
