# jebub

jebub is a TypeScript utility that inspects dates and durations for walltime lineage issues and returns a precise exit code.

jebub - walltime lineage for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Getting it

```sh
npm install github:tahuq/v
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx jebub sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |

## Motivation

Background. Time zone abbreviations like CST are ambiguous across regions. On top of that, the IANA time zone database changes several times a year.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer.

## Sample output

```
jebub [pass] timestamp #1: time zone abbreviations like CST are ambiguous across region
jebub [note] timestamp #2: the IANA time zone database changes several times a year
jebub [pass] timestamp #3: leap seconds exist in UTC but most systems ignore them
jebub [pass] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
jebub [repair] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
jebub [repair] timestamp #6: adding a month to January 31 has no single right answer
jebub [note] timestamp #7: time zone abbreviations like CST are ambiguous across region
jebub [repair] timestamp #8: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

jebub only handles walltime lineage for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
