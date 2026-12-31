# jagar

I wrote jagar after the third time hour assay in measured quantities broke a release; it is one TypeScript file.

jagar - hour assay for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

It is easy to assume this is solved. It is not: the abbreviation m can mean metre or minute depending on context, while floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx jagar sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:tahuq/v
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare.

## Sample output

```
jagar [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
jagar [repair] quantity #2: floating-point rounding makes repeated unit conversion drift
jagar [note] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
jagar [pass] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
jagar [pass] quantity #5: US customary and imperial gallons differ by about 20 percent
jagar [repair] quantity #6: dimensionless ratios still need a stated base to compare
jagar [repair] quantity #7: the abbreviation m can mean metre or minute depending on con
jagar [repair] quantity #8: floating-point rounding makes repeated unit conversion drift
jagar [note] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

jagar only handles hour assay for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
