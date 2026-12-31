# tebic

tebic exists because utc overview on TOML files kept going wrong in our scripts.

tebic - utc overview for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

It is easy to assume this is solved. It is not: integers are 64-bit, so larger values must be strings, while dotted keys and table headers can define the same table in conflicting ways.

## Running it

```sh
python -m tebic sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Inline tables cannot span multiple lines in TOML 1.0.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Getting it

```sh
pip install git+https://github.com/tahuq/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
tebic [pass] table #1: integers are 64-bit, so larger values must be strings
tebic [pass] table #2: dotted keys and table headers can define the same table in c
tebic [note] table #3: a table cannot be defined twice, even with the same keys
tebic [note] table #4: inline tables cannot span multiple lines in TOML 1.0
tebic [note] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
tebic [pass] table #6: local date-times carry no offset and are easy to misread as 
tebic [note] table #7: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

tebic only handles utc overview for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
