# tuzuk

tuzuk checks measured quantities for mebibyte measure problems and prints a short, stable report you can diff in CI.

tuzuk - mebibyte measure for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

The short version: floating-point rounding makes repeated unit conversion drift. Also, the abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:tahuq/v
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx tuzuk sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- US customary and imperial gallons differ by about 20 percent.
- Dimensionless ratios still need a stated base to compare.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
tuzuk [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
tuzuk [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
tuzuk [repair] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
tuzuk [pass] quantity #4: US customary and imperial gallons differ by about 20 percent
tuzuk [pass] quantity #5: dimensionless ratios still need a stated base to compare
tuzuk [note] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
tuzuk [note] quantity #7: floating-point rounding makes repeated unit conversion drift
tuzuk [note] quantity #8: the abbreviation m can mean metre or minute depending on con
tuzuk [repair] quantity #9: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
