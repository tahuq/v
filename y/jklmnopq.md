# decek

decek is a TypeScript utility that inspects dates and durations for lunar glance issues and returns a precise exit code.

decek - lunar glance for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Getting it

```sh
npm install github:tahuq/v
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx decek sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |

## Motivation

The short version: time zone abbreviations like CST are ambiguous across regions. Also, epoch timestamps can be seconds, milliseconds or microseconds.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
decek [pass] timestamp #1: time zone abbreviations like CST are ambiguous across region
decek [pass] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
decek [pass] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
decek [pass] timestamp #4: the IANA time zone database changes several times a year
decek [pass] timestamp #5: adding a month to January 31 has no single right answer
decek [note] timestamp #6: leap seconds exist in UTC but most systems ignore them
decek [pass] timestamp #7: time zone abbreviations like CST are ambiguous across region
decek [repair] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
decek [repair] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
