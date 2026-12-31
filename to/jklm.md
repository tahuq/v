# secov

secov exists because workday catalog on dates and durations kept going wrong in our scripts.

secov - workday catalog for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

It is easy to assume this is solved. It is not: time zone abbreviations like CST are ambiguous across regions, while the IANA time zone database changes several times a year.

## Running it

```sh
npx secov sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:tahuq/v
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
secov [note] timestamp #1: time zone abbreviations like CST are ambiguous across region
secov [pass] timestamp #2: the IANA time zone database changes several times a year
secov [pass] timestamp #3: adding a month to January 31 has no single right answer
secov [note] timestamp #4: leap seconds exist in UTC but most systems ignore them
secov [repair] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
secov [pass] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
secov [repair] timestamp #7: time zone abbreviations like CST are ambiguous across region
secov [repair] timestamp #8: the IANA time zone database changes several times a year
secov [pass] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

secov only handles workday catalog for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
