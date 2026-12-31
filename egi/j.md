# zuqik

zuqik is a Python utility that inspects geographic coordinates for albers verdict issues and returns a precise exit code.

zuqik - albers verdict for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/pom/releases) and [wiki](https://github.com/fehoz/pom/wiki)

## Motivation

Background. Distance on a sphere is not Euclidean; haversine is the usual approximation. On top of that, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m zuqik sample.geo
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
| `--limit N` | inspect at most N points |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
zuqik [repair] point #1: distance on a sphere is not Euclidean; haversine is the usua
zuqik [note] point #2: WGS84 and web mercator coordinates look alike but are not in
zuqik [repair] point #3: GeoJSON puts longitude before latitude, the reverse of most 
zuqik [note] point #4: polygons that cross the antimeridian need special handling
zuqik [pass] point #5: degrees-minutes-seconds strings use several symbol conventio
zuqik [repair] point #6: ring winding order matters in GeoJSON RFC 7946
zuqik [pass] point #7: distance on a sphere is not Euclidean; haversine is the usua
zuqik [pass] point #8: WGS84 and web mercator coordinates look alike but are not in
zuqik [repair] point #9: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

zuqik only handles albers verdict for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
