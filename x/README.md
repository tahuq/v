# ziwab

ziwab exists because starttls catalog on email addresses and headers kept going wrong in our scripts.

ziwab - starttls catalog for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

Background. Plus addressing (user+tag) is supported by many providers but not all. On top of that, internationalized addresses need SMTPUTF8 support end to end.

## Running it

```sh
python -m ziwab sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.
- Header lines must be folded under 998 characters.
- The local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/tahuq/v
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
ziwab [pass] address #1: plus addressing (user+tag) is supported by many providers bu
ziwab [repair] address #2: internationalized addresses need SMTPUTF8 support end to end
ziwab [repair] address #3: a valid syntax says nothing about whether the mailbox exists
ziwab [repair] address #4: display names with commas must be quoted
ziwab [pass] address #5: header lines must be folded under 998 characters
ziwab [note] address #6: the local part is case-sensitive by spec but almost never in
ziwab [repair] address #7: plus addressing (user+tag) is supported by many providers bu
ziwab [pass] address #8: internationalized addresses need SMTPUTF8 support end to end
ziwab [repair] address #9: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

ziwab only handles starttls catalog for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
