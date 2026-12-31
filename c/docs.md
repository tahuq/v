# xonaq

xonaq checks geographic coordinates for simplify sweep problems and prints a short, stable report you can diff in CI.

xonaq - simplify sweep for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xonaq sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N points |

## Motivation

Background. GeoJSON puts longitude before latitude, the reverse of most maps. On top of that, ring winding order matters in GeoJSON RFC 7946.

## What it catches

- Polygons that cross the antimeridian need special handling.
- Degrees-minutes-seconds strings use several symbol conventions.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
xonaq [pass] point #1: GeoJSON puts longitude before latitude, the reverse of most 
xonaq [repair] point #2: ring winding order matters in GeoJSON RFC 7946
xonaq [note] point #3: polygons that cross the antimeridian need special handling
xonaq [note] point #4: degrees-minutes-seconds strings use several symbol conventio
xonaq [repair] point #5: WGS84 and web mercator coordinates look alike but are not in
xonaq [pass] point #6: distance on a sphere is not Euclidean; haversine is the usua
xonaq [pass] point #7: GeoJSON puts longitude before latitude, the reverse of most 
xonaq [pass] point #8: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

xonaq only handles simplify sweep for geographic coordinates. Anything else is left to other tools.
