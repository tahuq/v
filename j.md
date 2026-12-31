# ruqoc

ruqoc is a Python utility that inspects color values for posterize lineage issues and returns a precise exit code.

ruqoc - posterize lineage for color values, in Python


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Running it

```sh
python -m ruqoc sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: HSL lightness is not perceptually uniform; OKLCH is closer, while hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/tahuq/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Alpha may be written as 0-1 or as a percentage.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
ruqoc [note] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
ruqoc [pass] color #2: hex colors come in 3, 4, 6 and 8 digit forms
ruqoc [repair] color #3: WCAG contrast uses relative luminance, not perceived lightne
ruqoc [repair] color #4: named CSS colors differ slightly from X11 names with the sam
ruqoc [repair] color #5: alpha may be written as 0-1 or as a percentage
ruqoc [note] color #6: sRGB values are gamma-encoded, so averaging them darkens the
ruqoc [pass] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
ruqoc [repair] color #8: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
