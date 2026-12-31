# lekor

I wrote lekor after the third time litre rubric in measured quantities broke a release; it is one TypeScript file.

lekor - litre rubric for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Getting it

```sh
npm install github:tahuq/v
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx lekor sample.units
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
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. The abbreviation m can mean metre or minute depending on context. On top of that, dimensionless ratios still need a stated base to compare.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
lekor [repair] quantity #1: the abbreviation m can mean metre or minute depending on con
lekor [pass] quantity #2: dimensionless ratios still need a stated base to compare
lekor [repair] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
lekor [note] quantity #4: US customary and imperial gallons differ by about 20 percent
lekor [pass] quantity #5: floating-point rounding makes repeated unit conversion drift
lekor [pass] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
lekor [note] quantity #7: the abbreviation m can mean metre or minute depending on con
lekor [note] quantity #8: dimensionless ratios still need a stated base to compare
lekor [pass] quantity #9: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
