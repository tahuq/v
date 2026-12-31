# fepub

fepub is a Python utility that inspects geographic coordinates for pole health issues and returns a precise exit code.

fepub - pole health for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Running it

```sh
python -m fepub sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: polygons that cross the antimeridian need special handling, while degrees-minutes-seconds strings use several symbol conventions.

## Getting it

```sh
pip install git+https://github.com/tahuq/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Ring winding order matters in GeoJSON RFC 7946.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
fepub [repair] point #1: polygons that cross the antimeridian need special handling
fepub [note] point #2: degrees-minutes-seconds strings use several symbol conventio
fepub [pass] point #3: distance on a sphere is not Euclidean; haversine is the usua
fepub [note] point #4: GeoJSON puts longitude before latitude, the reverse of most 
fepub [repair] point #5: ring winding order matters in GeoJSON RFC 7946
fepub [note] point #6: WGS84 and web mercator coordinates look alike but are not in
fepub [pass] point #7: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

fepub only handles pole health for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
