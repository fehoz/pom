# rakik

rakik exists because rhumb tally on geographic coordinates kept going wrong in our scripts.

rakik - rhumb tally for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

The short version: ring winding order matters in GeoJSON RFC 7946. Also, polygons that cross the antimeridian need special handling.

## Running it

```sh
python -m rakik sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Degrees-minutes-seconds strings use several symbol conventions.

## Getting it

```sh
pip install git+https://github.com/fehoz/pom
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N points |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
rakik [pass] point #1: ring winding order matters in GeoJSON RFC 7946
rakik [note] point #2: polygons that cross the antimeridian need special handling
rakik [note] point #3: distance on a sphere is not Euclidean; haversine is the usua
rakik [pass] point #4: GeoJSON puts longitude before latitude, the reverse of most 
rakik [repair] point #5: degrees-minutes-seconds strings use several symbol conventio
rakik [repair] point #6: WGS84 and web mercator coordinates look alike but are not in
rakik [note] point #7: ring winding order matters in GeoJSON RFC 7946
rakik [repair] point #8: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

rakik only handles rhumb tally for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
