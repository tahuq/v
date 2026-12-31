# gukul

gukul exists because walltime grade on dates and durations kept going wrong in our scripts.

gukul - walltime grade for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

The short version: time zone abbreviations like CST are ambiguous across regions. Also, leap seconds exist in UTC but most systems ignore them.

## Running it

```sh
npx gukul sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:tahuq/v
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year.

## Sample output

```
gukul [pass] timestamp #1: time zone abbreviations like CST are ambiguous across region
gukul [repair] timestamp #2: leap seconds exist in UTC but most systems ignore them
gukul [repair] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
gukul [note] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
gukul [note] timestamp #5: adding a month to January 31 has no single right answer
gukul [note] timestamp #6: the IANA time zone database changes several times a year
gukul [repair] timestamp #7: time zone abbreviations like CST are ambiguous across region
gukul [note] timestamp #8: leap seconds exist in UTC but most systems ignore them
gukul [pass] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

gukul only handles walltime grade for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
