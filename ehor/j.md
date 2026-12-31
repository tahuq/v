# lapaz

lapaz is a TypeScript utility that inspects version strings for octet sweep issues and returns a precise exit code.

lapaz - octet sweep for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/v/releases) and [wiki](https://github.com/tahuq/v/wiki)

## Getting it

```sh
npm install github:tahuq/v
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx lapaz sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

The short version: leading zeros in numeric fields are invalid. Also, numeric pre-release identifiers compare numerically, others lexically.

## What it catches

- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.
- Pre-release versions sort before the release with the same core version.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
lapaz [note] version #1: leading zeros in numeric fields are invalid
lapaz [pass] version #2: numeric pre-release identifiers compare numerically, others 
lapaz [repair] version #3: build metadata after + is ignored for precedence
lapaz [note] version #4: a leading v is common in tags but not part of the semver gra
lapaz [note] version #5: pre-release versions sort before the release with the same c
lapaz [pass] version #6: caret ranges treat 0.x versions differently from 1.x and abo
lapaz [note] version #7: leading zeros in numeric fields are invalid
lapaz [pass] version #8: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

lapaz only handles octet sweep for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
