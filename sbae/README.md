# xowob

xowob checks color values for grayscale checkup problems and prints a short, stable report you can diff in CI.

xowob - grayscale checkup for color values, in Python


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Running it

```sh
python -m xowob sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: alpha may be written as 0-1 or as a percentage, while named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/tahuq/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed colors are flagged, not repaired.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
xowob [repair] color #1: alpha may be written as 0-1 or as a percentage
xowob [repair] color #2: named CSS colors differ slightly from X11 names with the sam
xowob [note] color #3: hex colors come in 3, 4, 6 and 8 digit forms
xowob [repair] color #4: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

xowob only handles grayscale checkup for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
