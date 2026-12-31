# wimap

wimap exists because lonecr outline on TOML files kept going wrong in our scripts.

wimap - lonecr outline for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

The short version: dotted keys and table headers can define the same table in conflicting ways. Also, inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/tahuq/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wimap sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Questions

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
wimap [note] table #1: dotted keys and table headers can define the same table in c
wimap [repair] table #2: inline tables cannot span multiple lines in TOML 1.0
wimap [note] table #3: local date-times carry no offset and are easy to misread as 
wimap [repair] table #4: integers are 64-bit, so larger values must be strings
wimap [repair] table #5: a table cannot be defined twice, even with the same keys
wimap [repair] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

wimap only handles lonecr outline for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
