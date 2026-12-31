# suzic

suzic exists because clipping rubric on color values kept going wrong in our scripts.

suzic - clipping rubric for color values, in Python


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

It is easy to assume this is solved. It is not: WCAG contrast uses relative luminance, not perceived lightness, while HSL lightness is not perceptually uniform; OKLCH is closer.

## Running it

```sh
python -m suzic sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Alpha may be written as 0-1 or as a percentage.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/tahuq/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
suzic [pass] color #1: WCAG contrast uses relative luminance, not perceived lightne
suzic [repair] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
suzic [pass] color #3: hex colors come in 3, 4, 6 and 8 digit forms
suzic [pass] color #4: sRGB values are gamma-encoded, so averaging them darkens the
suzic [note] color #5: alpha may be written as 0-1 or as a percentage
suzic [repair] color #6: named CSS colors differ slightly from X11 names with the sam
suzic [pass] color #7: WCAG contrast uses relative luminance, not perceived lightne
suzic [pass] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
suzic [note] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

suzic only handles clipping rubric for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
