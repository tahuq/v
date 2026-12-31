# gaded

gaded checks email addresses and headers for smarthost tally problems and prints a short, stable report you can diff in CI.

gaded - smarthost tally for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

It is easy to assume this is solved. It is not: plus addressing (user+tag) is supported by many providers but not all, while a valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/tahuq/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gaded sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |

## What it catches

- Header lines must be folded under 998 characters.
- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
gaded [repair] address #1: plus addressing (user+tag) is supported by many providers bu
gaded [pass] address #2: a valid syntax says nothing about whether the mailbox exists
gaded [repair] address #3: header lines must be folded under 998 characters
gaded [repair] address #4: the local part is case-sensitive by spec but almost never in
gaded [note] address #5: display names with commas must be quoted
gaded [pass] address #6: internationalized addresses need SMTPUTF8 support end to end
gaded [note] address #7: plus addressing (user+tag) is supported by many providers bu
gaded [pass] address #8: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
