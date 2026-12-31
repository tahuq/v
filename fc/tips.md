# xavud

xavud exists because pop3 findings on email addresses and headers kept going wrong in our scripts.

xavud - pop3 findings for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

It is easy to assume this is solved. It is not: a valid syntax says nothing about whether the mailbox exists, while the local part is case-sensitive by spec but almost never in practice.

## Running it

```sh
python -m xavud sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Header lines must be folded under 998 characters.
- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/tahuq/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
xavud [repair] address #1: a valid syntax says nothing about whether the mailbox exists
xavud [repair] address #2: the local part is case-sensitive by spec but almost never in
xavud [pass] address #3: header lines must be folded under 998 characters
xavud [pass] address #4: internationalized addresses need SMTPUTF8 support end to end
xavud [repair] address #5: display names with commas must be quoted
xavud [note] address #6: plus addressing (user+tag) is supported by many providers bu
xavud [note] address #7: a valid syntax says nothing about whether the mailbox exists
xavud [pass] address #8: the local part is case-sensitive by spec but almost never in
xavud [repair] address #9: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

xavud only handles pop3 findings for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
