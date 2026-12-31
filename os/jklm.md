# hidew

I wrote hidew after the third time milli findings in measured quantities broke a release; it is one TypeScript file.

hidew - milli findings for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Getting it

```sh
npm install github:tahuq/v
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx hidew sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: the abbreviation m can mean metre or minute depending on context. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.
- US customary and imperial gallons differ by about 20 percent.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
hidew [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
hidew [note] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
hidew [repair] quantity #3: floating-point rounding makes repeated unit conversion drift
hidew [note] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
hidew [repair] quantity #5: dimensionless ratios still need a stated base to compare
hidew [pass] quantity #6: US customary and imperial gallons differ by about 20 percent
hidew [pass] quantity #7: the abbreviation m can mean metre or minute depending on con
hidew [note] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
hidew [note] quantity #9: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
