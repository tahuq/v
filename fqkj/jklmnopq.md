# gifum

I wrote gifum after the third time bulk sample in email addresses and headers broke a release; it is one Python file.

gifum - bulk sample for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

The short version: a valid syntax says nothing about whether the mailbox exists. Also, display names with commas must be quoted.

## Running it

```sh
python -m gifum sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Header lines must be folded under 998 characters.
- Plus addressing (user+tag) is supported by many providers but not all.
- Internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/tahuq/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
gifum [repair] address #1: a valid syntax says nothing about whether the mailbox exists
gifum [note] address #2: display names with commas must be quoted
gifum [note] address #3: the local part is case-sensitive by spec but almost never in
gifum [note] address #4: header lines must be folded under 998 characters
gifum [repair] address #5: plus addressing (user+tag) is supported by many providers bu
gifum [pass] address #6: internationalized addresses need SMTPUTF8 support end to end
gifum [note] address #7: a valid syntax says nothing about whether the mailbox exists
gifum [pass] address #8: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

gifum only handles bulk sample for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
