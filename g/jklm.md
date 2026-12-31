# fipeg

fipeg is a TypeScript utility that inspects version strings for invalid triage issues and returns a precise exit code.

fipeg - invalid triage for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Motivation

The short version: build metadata after + is ignored for precedence. Also, leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:tahuq/v
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx fipeg sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Numeric pre-release identifiers compare numerically, others lexically.
- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
fipeg [pass] version #1: build metadata after + is ignored for precedence
fipeg [pass] version #2: leading zeros in numeric fields are invalid
fipeg [repair] version #3: caret ranges treat 0.x versions differently from 1.x and abo
fipeg [note] version #4: numeric pre-release identifiers compare numerically, others 
fipeg [repair] version #5: pre-release versions sort before the release with the same c
fipeg [note] version #6: a leading v is common in tags but not part of the semver gra
fipeg [pass] version #7: build metadata after + is ignored for precedence
fipeg [note] version #8: leading zeros in numeric fields are invalid
fipeg [note] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
