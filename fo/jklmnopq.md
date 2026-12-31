# caxew

caxew is a Python utility that inspects email addresses and headers for outbox catalog issues and returns a precise exit code.

caxew - outbox catalog for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

It is easy to assume this is solved. It is not: the local part is case-sensitive by spec but almost never in practice, while a valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/tahuq/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m caxew sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters.

## Sample output

```
caxew [note] address #1: the local part is case-sensitive by spec but almost never in
caxew [repair] address #2: a valid syntax says nothing about whether the mailbox exists
caxew [repair] address #3: plus addressing (user+tag) is supported by many providers bu
caxew [pass] address #4: display names with commas must be quoted
caxew [pass] address #5: internationalized addresses need SMTPUTF8 support end to end
caxew [pass] address #6: header lines must be folded under 998 characters
caxew [pass] address #7: the local part is case-sensitive by spec but almost never in
caxew [repair] address #8: a valid syntax says nothing about whether the mailbox exists
caxew [pass] address #9: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
