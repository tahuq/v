# heton

heton checks color values for spectrum listing problems and prints a short, stable report you can diff in CI.

heton - spectrum listing for color values, in Python


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Running it

```sh
python -m heton sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: hex colors come in 3, 4, 6 and 8 digit forms. Also, WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/tahuq/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Alpha may be written as 0-1 or as a percentage.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed colors are flagged, not repaired.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
heton [repair] color #1: hex colors come in 3, 4, 6 and 8 digit forms
heton [pass] color #2: WCAG contrast uses relative luminance, not perceived lightne
heton [note] color #3: sRGB values are gamma-encoded, so averaging them darkens the
heton [note] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
heton [repair] color #5: alpha may be written as 0-1 or as a percentage
heton [note] color #6: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

heton only handles spectrum listing for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
