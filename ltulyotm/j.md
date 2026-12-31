# jasac

jasac is a Python utility that inspects email addresses and headers for messageid roster issues and returns a precise exit code.

jasac - messageid roster for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

The short version: plus addressing (user+tag) is supported by many providers but not all. Also, display names with commas must be quoted.

## Running it

```sh
python -m jasac sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Internationalized addresses need SMTPUTF8 support end to end.
- Header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/tahuq/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
jasac [repair] address #1: plus addressing (user+tag) is supported by many providers bu
jasac [pass] address #2: display names with commas must be quoted
jasac [repair] address #3: the local part is case-sensitive by spec but almost never in
jasac [pass] address #4: internationalized addresses need SMTPUTF8 support end to end
jasac [note] address #5: header lines must be folded under 998 characters
jasac [repair] address #6: a valid syntax says nothing about whether the mailbox exists
jasac [repair] address #7: plus addressing (user+tag) is supported by many providers bu
jasac [note] address #8: display names with commas must be quoted
jasac [pass] address #9: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

jasac only handles messageid roster for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
