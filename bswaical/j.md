# xuhub

xuhub checks email addresses and headers for smarthost roster problems and prints a short, stable report you can diff in CI.

xuhub - smarthost roster for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

Background. A valid syntax says nothing about whether the mailbox exists. On top of that, the local part is case-sensitive by spec but almost never in practice.

## Running it

```sh
python -m xuhub sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Header lines must be folded under 998 characters.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/tahuq/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
xuhub [pass] address #1: a valid syntax says nothing about whether the mailbox exists
xuhub [note] address #2: the local part is case-sensitive by spec but almost never in
xuhub [pass] address #3: plus addressing (user+tag) is supported by many providers bu
xuhub [pass] address #4: header lines must be folded under 998 characters
xuhub [note] address #5: display names with commas must be quoted
xuhub [note] address #6: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

xuhub only handles smarthost roster for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
